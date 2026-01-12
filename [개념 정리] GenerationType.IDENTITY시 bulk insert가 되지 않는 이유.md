
### 1. 개요

JPA/Hibernate에서 `GenerationType.IDENTITY` 전략을 사용할 경우,
**JDBC 배치(Batch Insert)가 사실상 비활성화**됩니다.

이 현상은 단일 계층의 한계가 아니라,

1. **ORM 계층(Hibernate)**
2. **JDBC 드라이버**
3. **데이터베이스(주로 Auto Increment)**

세 계층의 요구사항이 서로 충돌하기 때문에 발생합니다.

### 2. Hibernate 영속성 컨텍스트와 ID

Hibernate의 영속성 컨텍스트는 엔티티를 `(엔티티 타입, ID)` 조합으로 관리합니다.

- `entityManager.persist(entity)` 호출 시:
  - 엔티티는 Transient → Persistent 상태로 전환됩니다.
  - 영속성 컨텍스트에 **ID를 키로** 등록해야 합니다.
- 따라서 Hibernate는 **가능한 빨리 ID를 알고 싶어 합니다.**

ID 생성 전략에 따라 ID를 얻는 시점이 달라집니다.

#### 2.1 사전 생성 전략 (SEQUENCE, TABLE)

- INSERT 이전에 ID를 먼저 가져옵니다.
  - 예: `SELECT nextval('seq')` 같은 쿼리로 미리 PK 획득
- 엔티티에 ID를 세팅한 뒤,
  - INSERT 쿼리는 나중에 ActionQueue에 쌓았다가 batch로 실행 가능합니다.

#### 2.2 사후 생성 전략 (IDENTITY)

- MySQL의 AUTO_INCREMENT 처럼, **INSERT가 실행된 뒤**에야 ID가 생성됩니다.
- 즉:

```text
persist() 호출 시점 → 아직 ID 모름
INSERT 실행 후      → DB가 ID 생성 (AUTO_INCREMENT)
Statement.getGeneratedKeys() 로 ID 회수
```

- ID를 알기 위해서는 **INSERT를 즉시 실행**해야 합니다.
- 이 특성 때문에 IDENTITY는 ActionQueue 기반의 쓰기 지연(batch)을 방해합니다.

### 3. Hibernate의 ActionQueue와 Batch Insert

Hibernate는 쓰기 작업을 바로 DB에 보내지 않고,
`ActionQueue`라는 내부 버퍼에 쌓아두었다가 flush 시 한 번에 보냅니다.

- 동일한 형태의 INSERT들이 모이면,
  - JDBC `PreparedStatement.executeBatch()` 로 **배치 실행**합니다.
- 이 기능은 `hibernate.jdbc.batch_size` 설정으로 제어됩니다.

그러나 `GenerationType.IDENTITY`를 사용하는 엔티티에 대해서는,
Hibernate가 다음과 같이 동작합니다.

1. IDENTITY 엔티티를 `persist()` 하면,
2. 다른 대기 중인 INSERT 들을 먼저 **flush** 해서 ActionQueue를 비운 뒤,
3. 해당 INSERT를 **즉시 실행**하고 `getGeneratedKeys()` 로 ID를 가져옵니다.

즉, IDENTITY 엔티티가 등장하는 순간:

- ActionQueue에 쌓인 배치 작업이 강제 flush됩니다.
- 해당 INSERT는 **배치에 묶이지 않고 단발성**으로 실행됩니다.

> 이유: IDENTITY는 INSERT 후 바로 ID를 알아야 하고,
> 배치 실행(`executeBatch`) 후의 키 회수는 JDBC 스펙상 신뢰할 수 없기 때문입니다.

### 4. JDBC 표준과 `getGeneratedKeys()`

생성된 키를 회수하는 표준 API:

- `Statement.getGeneratedKeys()`

문제는 JDBC 4.1 스펙이,

- `executeBatch()` 호출 후 `getGeneratedKeys()`가
  어떤 형식으로 키를 돌려주는지에 대해
  **“implementation-defined(구현체마다 다름)”** 이라고 명시한다는 점입니다.

즉:

- 드라이버마다 동작이 다르고
- 배치 INSERT 후 생성된 키들을 신뢰성 있게 매핑하기 어렵습니다.

ORM 입장에서는:

- “배치 + IDENTITY + `getGeneratedKeys()`를 전제”로 엔진을 짜면
  DB / 드라이버 조합에 따라 깨질 위험이 큽니다.
- 그래서 **아예 IDENTITY 에 대해서는 배치를 꺼버리는** 전략을 택합니다.

### 5. 정리: 왜 IDENTITY + JPA 배치가 안 되는가

요약하면:

1. **Hibernate** 는 영속성 컨텍스트를 위해 엔티티 ID를 빨리 알고 싶어 합니다.
2. **IDENTITY** 는 INSERT 후가 되어야 ID를 알 수 있습니다.
3. **JDBC 배치 + getGeneratedKeys()** 는 표준상 동작이 보장되지 않습니다.
4. 따라서 Hibernate는:
   - IDENTITY 엔티티에 대해 INSERT를 ActionQueue에 지연시키지 않고
   - 즉시 실행 + `getGeneratedKeys()` 조합을 사용합니다.

그 결과:

- `batch_size` 를 켜더라도
- `GenerationType.IDENTITY` 를 사용하는 엔티티의 INSERT 는
  **실질적으로 N번의 개별 INSERT** 로 나가게 됩니다.

### 6. 부가적인 영향

- `saveAll()` 이 내부적으로 **N번의 `save()`와 큰 차이 없이 동작**하는 것처럼 보이는 이유도 동일합니다.
- IDENTITY 전략을 쓰는 한:
  - 쓰기 성능을 확보하기 위해서는
    - ID 전략 변경(SEQUENCE/Table), 또는
    - Native Query / JDBC 직접 사용
  - 같은 우회 전략이 필요합니다.

참고로 이 글에서 논의한 내용은:

- JPA/Hibernate의 ID 전략,
- JDBC 스펙,
- MySQL AUTO_INCREMENT

이 세 가지가 만나는 교차 지점에서 생기는 구조적인 제약이라고 이해할 수 있습니다.



