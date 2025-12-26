# What is Epoll?

리눅스에서 I/O 이벤트를 효율적으로 처리하기 위한 메커니즘이다.

---

## select / poll

초기의 I/O 멀티플렉싱 모델들은 **모든 파일 디스크립터(FD)를 하나씩 확인**하는 방식을 사용했습니다.

💡 **참고:** select/poll은 모든 Unix System에 호환 됩니다.

### Select

**동작 방식**
- 관찰 대상인 FD을 `fd_set`이라는 비트 배열에 설정하여 커널에 전달합니다. 
- 커널은 이 배열을 순회하며 변화가 있는지 확인하고, 결과를 다시 유저 공간으로 복사해줍니다.

**단점**
1. **Iterative Check (O(N))**: 매번 모든 FD를 확인해야 하므로 등록된 FD 수가 늘어날수록 성능이 선형적으로 저하됩니다.
2. **Data Copy**: 호출할 때마다 유저 공간과 커널 공간 사이에 `fd_set` 전체를 복사해야 하는 오버헤드가 큽니다.
3. **재초기화 비용**: 함수 호출 후 커널이 `fd_set` 내용을 변경(이벤트 발생 마킹)하므로, 다음 호출 시 매번 `fd_set`을 다시 초기화해야 합니다.
4. **FD 제한**: 일반적으로 1024개(FD_SETSIZE)로 감시 가능한 개수가 제한적입니다.

### Poll

- `select`와 유사하지만 `pollfd` 구조체의 배열을 사용하여 FD 개수 제한(1024)을 극복했습니다.
- 하지만 여전히 **전체 리스트를 순회**해야 하는 O(N) 문제와 데이터 복사 오버헤드는 해결되지 않았습니다.

---

### 💡 Select와 Poll의 소소한 상식

> Medium 블로그 글 발췌

**1. poll과 select는 근본적으로 같은 코드를 사용한다**

Linux 커널 소스에서 poll과 select의 정의를 직접 찾아봤다.

- [select 시스템 콜](https://github.com/torvalds/linux/blob/v4.10/fs/select.c#L634-L656)과 [do_select](https://github.com/torvalds/linux/blob/v4.10/fs/select.c#L404-L542)의 정의
- [poll 시스템 콜](https://github.com/torvalds/linux/blob/v4.10/fs/select.c#L1005-L1055)과 [do_poll](https://github.com/torvalds/linux/blob/v4.10/fs/select.c#L795-L879)의 정의

이 둘은 많은 동일한 함수들을 호출한다.

**poll은 파일 디스크립터에 대해 더 다양한 결과를 반환한다는 것**이다.

- 예를 들면 POLLRDNORM | POLLRDBAND | POLLIN | POLLHUP | POLLERR 같은 값들이다.
- 반면 **select는 단순히 "입력이 있다 / 출력이 가능하다 / 에러가 있다" 정도만 알려준다.**

select는 poll이 제공하는 더 상세한 결과들(예: POLLWRBAND)을 **일반적인 "쓸 수 있다"라는 정보로 변환**한다.

- Linux 4.10 소스 코드에서 이 변환이 이루어지는 부분을 실제로 확인할 수 있다.

**2. 파일 디스크립터가 sparse set인 경우에는 poll이 select보다 성능이 더 좋을 수 있다.**

> **sparse set**: 배열 안에 데이터들 중 필요한 데이터가 띄엄띄엄 있는 경우

이를 이해하려면 poll과 select의 함수 시그니처만 봐도 알 수 있다.

```c
int ppoll(struct pollfd *fds, nfds_t nfds,
          const struct timespec *tmo_p, const sigset_t *sigmask);

int pselect(int nfds, fd_set *readfds, fd_set *writefds,
            fd_set *exceptfds, const struct timespec *timeout,
            const sigset_t *sigmask);
```

**poll에서는** "내가 감시하고 싶은 파일 디스크립터는 1, 3, 8, 19 같은 것들이다"라고 명시적으로 전달한다(이게 pollfd 인자다).

**반면 select에서는** "나는 총 19개의 파일 디스크립터를 감시할 것이다. 그리고 이 3개의 비트셋이 각각 읽기 / 쓰기 / 예외를 감시할 대상이다"라고 전달한다.

즉, select는 실제로 관심 있는 디스크립터가 4개뿐이더라도 **0부터 19까지 전부 순회**하게 된다.

---

`select`와 `poll`을 사용한 방식에서는

```c
for x in all_fds:
    if has_new_input(x):
        process_input(x)
```

모든 fd를 순회하며 상태를 확인해야하니 당연히 CPU를 많이 사용할 것입니다.

---

## Epoll (Event Poll)

기존 Select / Poll의 한계를 극복하기 위해 만들어 졌습니다.

### 주요 특징

- **상태 기반 (Stateful)**: 커널이 관찰 대상 FD의 정보를 기억하고 있습니다. 매번 전체 리스트를 유저 영역에서 커널 영역으로 복사할 필요가 없습니다.
- **이벤트 기반 (Event-driven)**: 전체 FD를 순회하지 않고, 상태 변화가 발생한 FD만 반환합니다. (감시 대상 N개와 무관하게 동작)
- **데이터 복사 최소화**: `select/poll`처럼 호출 시마다 관찰 대상 전체를 복사하지 않습니다. 발생한 이벤트만 유저 공간으로 전달합니다.

💡 **중요:**
- 엄밀히 말해 **Epoll은 단일 시스템 콜이 아니라, 리눅스 커널 내에 I/O 이벤트를 저장하고 관리하는 데이터 구조(인스턴스)를 생성하고 제어하는 메커니즘**입니다.
- Epoll은 **O(발생한 이벤트 수)** 만큼의 시간 복잡도를 가집니다.

그렇기에 Epoll은 Linux에서만 지원 됩니다. (물론 다른 OS에서도 다른 방식으로 지원 됩니다)

---

## Epoll의 흐름

Epoll instance는 **3가지 주요 시스템 call**로 동작합니다.

### Step 1: `epoll_create(int size)` - 공간 생성

가장 먼저 Epoll 인스턴스(파일 디스크립터 저장소)를 생성합니다.

- 커널 내부에 이벤트를 관리할 공간을 할당하고, 이를 가리키는 FD를 반환합니다.
- 이 공간은 내부적으로 **Red-Black Tree(RB-Tree)** 구조로 되어 있어 FD의 삽입/삭제/검색이 빠릅니다.
- 이때 반환되는 **epfd**(Epoll File Descriptor)는 커널에 생성된 Epoll 인스턴스를 가리키는 **핸들(Handle)** 역할을 합니다.
- 이후의 `epoll_ctl`, `epoll_wait` 등 모든 조작은 이 `epfd`를 통해 이루어집니다.

```c
#include <sys/epoll.h>

int epoll_create(int size); // size는 힌트일 뿐, 리눅스 2.6.8 이후로는 무시됨
// 성공시 epoll 파일 디스크립터, 실패시 -1 반환
```

### Step 2: `epoll_ctl(int epfd, int op, int fd, struct epoll_event *event)` - 관찰 대상 등록

```c
#include <sys/epoll.h>

int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);

struct epoll_event {
    uint32_t     events;
    epoll_data_t data;
};

typedef union epoll_data {
    void        *ptr;
    int          fd;
    uint32_t     u32;
    uint64_t     u64;
} epoll_data_t;
```

**op 파라미터:**
- `EPOLL_CTL_ADD`: 등록
- `EPOLL_CTL_MOD`: 이벤트/설정 변경
- `EPOLL_CTL_DEL`: 제거

**자주 쓰는 events:**
- `EPOLLIN`: 읽기 가능(수신 데이터 존재 등)
- `EPOLLOUT`: 쓰기 가능(송신 버퍼 여유 등)
- `EPOLLERR`, `EPOLLHUP`, `EPOLLRDHUP`: 에러/종료/half-close 등 상태 변화
- `EPOLLET`: Edge Trigger 모드
- `EPOLLONESHOT`: 한 번 이벤트가 전달되면 비활성화(재설정 필요)

**등록 예시:**

```c
struct epoll_event ev;
ev.events = EPOLLIN;
ev.data.fd = sockfd;
epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);
```

**동작 설명:**

관찰하고 싶은 file descriptor(주로 소켓)를 등록, 수정, 삭제합니다.

- **epoll 인스턴스**(RB-Tree)에 해당 FD를 등록(`EPOLL_CTL_ADD`)합니다.
- 이때, **어떤 이벤트(READ, WRITE 등)를 감시할지**를 설정합니다.
- epoll에 등록된 file descriptor들은 **epoll set 혹은 interest list(관심 리스트)** 라고 칭합니다.
- 관심 리스트에 등록된 File Descriptor가 I/O에 대해 **준비(ready)가 되면, ready list 라고 칭합니다.**
- 해당 FD에 실제 데이터가 도착하여 **인터럽트가 발생하면**, 해당 이벤트를 **Ready List**로 이동시킵니다.

### Step 3: `epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout)` - 이벤트 대기

스레드는 epoll 인스턴스의 epoll set(interest list)에 등록된 디스크립터들에서 발생한 이벤트에 대해 epoll_wait 시스템 콜을 호출함으로써 알림을 받을 수 있습니다.

epoll_wait는 감시 중인 디스크립터 중 하나라도 I/O가 가능한 상태가 될 때까지 블로킹됩니다.

즉, **이 부분에서 실제 스레드가 대기 하게 되는 구간**입니다.

**epoll_wait 동작 흐름:**

- **Ready List(Double Linked List)**를 확인합니다.
- 데이터가 도착한 FD들은 이미 Ready List에 모여 있습니다.
- 따라서 `epoll_wait`은 전체 FD를 순회할 필요 없이, **Ready List에 있는 요소들만 유저 공간으로 전달**하면 됩니다.

**사용 예시:**

```c
int nfds = epoll_wait(epfd, events, MAX_EVENTS, -1);
```

- `timeout = -1`이면 무한 대기
- 반환값은 ready 이벤트 개수

```c
for (int i = 0; i < nfds; ++i) {
    // events[i].data.fd 에 대해 읽기/쓰기 처리
    // 실질적인 이벤트의 후속 처리를 여기서 함
}
```

⚠️ **주의:** Epoll은 모든 FD 유형을 지원하지 않습니다. 소켓, 파이프, FIFO, inotify 등은 지원하나, 일반 파일(regular files)은 지원하지 않습니다.

---

## Level Trigger(LT) vs Edge Trigger(ET)

`epoll`은 트리거 모드를 선택할 수 있습니다.

### LT (Level Trigger) — 기본

**동작:**
- 조건이 "유지되는 동안" 계속 이벤트를 반환

**예시(읽기):**
- 100바이트 도착 → 50바이트만 읽음 → 다음 `epoll_wait`에서도 계속 읽기 이벤트가 옴

**장점:**
- 구현이 쉬워 실수(이벤트 누락)가 적음

### ET (Edge Trigger)

**동작:**
- 상태가 "변하는 순간"에만 이벤트를 한 번 전달

**예시(읽기):**
- 100바이트 도착 → 50바이트만 읽고 다시 대기 → 추가 상태 변화가 없으면 이벤트가 더 이상 오지 않을 수 있음

**필수 조건:**
- FD를 **non-blocking**으로 설정
- 이벤트를 받으면 **EAGAIN이 날 때까지 read/write/accept를 루프**로 처리해야 함

**의미:**
- 이벤트 호출 횟수를 줄일 수 있어 고성능에 유리할 수 있으나,
- 구현 난이도와 버그 리스크가 커짐("항상 더 빠르다"는 의미는 아님)

---

## 요약: Select vs Poll vs Epoll

| 특징 | Select | Poll | Epoll |
|------|--------|------|-------|
| **동작 방식** | Loop (O(N)) | Loop (O(N)) | Event-driven (O(1)) |
| **이식성** | 모든 Unix 호환 | Unix 표준 (System V) | Linux 전용 |
| **FD 개수 제한** | 1024개 (기본값) | 제한 없음 (시스템 리소스 내) | 제한 없음 (시스템 리소스 내) |
| **데이터 복사** | 매 호출 시 전체 `fd_set` 복사 | 매 호출 시 전체 `pollfd` 복사 | 이벤트 발생 시에만 전달 (Zero-copy 아님, 복사 최소화) |
| **Trigger 모드** | Level Trigger (LT) | Level Trigger (LT) | LT / ET 지원 |
| **재사용성** | 매번 `fd_set` 초기화 필요 | `pollfd` 재사용 가능 | `epoll_ctl`로 관리하므로 유지됨 |

---

## 참조

- https://sueshin.tistory.com/118
- https://jvns.ca/blog/2017/06/03/async-io-on-linux--select--poll--and-epoll/
- https://copyconstruct.medium.com/the-method-to-epolls-madness-d9d2d6378642
