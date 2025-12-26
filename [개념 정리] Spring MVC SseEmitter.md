# SSE Emitter

`SseEmitter`는 Java Spring 진영에서 SSE(Server-Sent Events) 프로토콜을 구현하기 위해 Spring MVC 4.2부터 도입된 클래스입니다. 내부적으로 어떻게 데이터를 전송하고 연결을 유지하는지 심층 분석해 봅니다.

## 1. **동작 흐름**

`emitter.send(data)`를 호출했을 때, Spring 내부에서는 다음과 같은 일이 일어납니다.

1.  **동기화 (Synchronization)**: 
    - 내부적으로 `writeLock`을 사용하여 여러 스레드에서 동시에 전송하더라도 메시지가 섞이지 않도록 보장합니다.
2.  **데이터 직렬화 (Serialization)**:
    - `HttpMessageConverter`를 사용하여 Java 객체를 JSON 등의 문자열로 변환합니다.
3.  **SSE 포맷팅**:
    - 표준 규격인 `data: {JSON}\n\n` 형태로 포맷팅합니다.
4.  **즉각 전송 (Write & Flush)**:
    - 일반 응답과 달리 버퍼링하지 않고 즉시 `ServletOutputStream`에 쓴 뒤 `flush()`를 호출합니다.

> flush()는 Servlet 컨테이너 레벨의 버퍼를 비우도록 요청할 뿐,
> 실제 네트워크 전송 시점까지 보장하지는 않는다.
> TCP send buffer나 커널 스케줄링에 따라 지연될 수 있다.

## 2. 소스 코드 분석

`SseEmitter`와 그 부모 클래스인 `ResponseBodyEmitter`의 내부 구현을 통해 동작 방식을 확인해 보겠습니다.

```java
package org.springframework.web.servlet.mvc.method.annotation;

public class SseEmitter extends ResponseBodyEmitter {
// ResponseBodyEmitter를 상속합니다
....

	public void send(SseEventBuilder builder) throws IOException {
		Set<DataWithMediaType> dataToSend = builder.build();
		this.writeLock.lock();
		try {
			super.send(dataToSend);
		}
		finally {
			this.writeLock.unlock();
		}
	}
	...
}
```

```java
package org.springframework.web.servlet.mvc.method.annotation;
public class ResponseBodyEmitter {
...	
	protected final Lock writeLock = new ReentrantLock();
...	
	// SseEmitter가 호출하는 메서드
	public void send(Set<DataWithMediaType> items) throws IOException {
		Assert.state(!this.complete, () -> "ResponseBodyEmitter has already completed" +
				(this.failure != null ? " with error: " + this.failure : ""));
		this.writeLock.lock();
		try {
			sendInternal(items);
		}
		finally {
			this.writeLock.unlock();
		}
	}
	
	// 내부적으로 처리되는 메서드
	private void sendInternal(Set<DataWithMediaType> items) throws IOException {
		if (items.isEmpty()) {
			return;
		}
		if (this.handler != null) {
			try {
				this.handler.send(items);
			}
			catch (IOException ex) {
				throw ex;
			}
			catch (Throwable ex) {
				throw new IllegalStateException("Failed to send " + items, ex);
			}
		}
		else {
			this.earlySendAttempts.addAll(items);
		}
	}
	
	...
}
```

### 왜 Lock을 두 번 걸까요?

`SseEmitter` 소스 코드를 보면 `writeLock`을 획득한 후 `super.send()`를 호출하는데, 부모 클래스인 `ResponseBodyEmitter`에서도 다시 동일한 락을 잡는 것을 볼 수 있습니다.

**락은 하나입니다.**

- `ResponseBodyEmitter`의 `writeLock`은 `protected`로 선언되어 있으며, `ReentrantLock`(재진입 가능 락)을 사용합니다.
- `SseEmitter`는 부모의 이 락을 그대로 사용하므로 실제로는 하나의 락에 대해 재취득하는 구조입니다.

**그러면 왜 굳이 두 번 락을 거나요?**

`SseEmitter`가 보내는 데이터는 단순한 문자열 하나가 아니라, 여러 줄로 구성된 데이터이기 때문입니다.

SSE 표준 포맷은 다음과 같이 3~4줄의 텍스트가 **반드시 연속해서** 나가야 유효한 하나의 이벤트가 됩니다.

하나의 `SseEventBuilder`로부터 생성된 여러 데이터 조각이 다른 스레드의 send 호출과 섞이지 않고 논리적으로 하나의 이벤트로 원자적으로 전송되도록 보장하기 위함이다.

```java
id: 123
event: notification
data: {"message": "hello"}
\n\n
```

SseEmitter는 이 데이터가 다른 스레드의 간섭 없이 한 번에 전송됨을 보장하기 위해 명시적으로 락을 잡습니다.

## 3. SSE 연결 시점과 핸들러 주입

SSE는 객체가 생성된 시점이 아닌, **클라이언트에게 HTTP 응답을 처리하는 시점**에 실제 연결이 이루어집니다.

위 코드처럼 `ResponseBodyEmitter`의 `sendInternal`을 확인해보면, 실제로 `send`는 `handler` 객체가 담당합니다.

그리고 이 Handler 객체가 주입되는 시점이 바로 HTTP 응답을 처리할 때 입니다.

**주입 흐름**

1.  컨트롤러가 Emitter 객체를 **Return** 합니다.

2.  Spring MVC의 `ResponseBodyEmitterReturnValueHandler`가 이 리턴값을 가로챕니다.

3.  이때 실제 HTTP 응답(Response) 객체를 감싼 `Handler`를 Emitter에 주입(`initialize`)합니다.

4.  이 시점부터 send() 메서드가 실제 네트워크 스트림에 데이터를 전송할 수 있게 됩니다.

```java
package org.springframework.web.servlet.mvc.method.annotation;

public class ResponseBodyEmitterReturnValueHandler implements HandlerMethodReturnValueHandler {
...
	@Override
	@SuppressWarnings("resource")
	public void handleReturnValue(@Nullable Object returnValue, MethodParameter returnType,
			ModelAndViewContainer mavContainer, NativeWebRequest webRequest) throws Exception {
			
			// 다른 처리과정들 (생략..)
			// 1. 서블릿의 response 객체를 Spring의 ServerHttpResponse로 감쌉니다.
			// 2. 만약 ResponseEntity<SseEmitter> 형태로 리턴했다면, 상태 코드(200 OK 등)와 헤더를 먼저 설정하고 알맹이(SseEmitter)만 꺼냅니다.
			// 3. 리턴된 객체가 ResponseBodyEmitter (SseEmitter의 부모)인지 확인하고 변수에 담습니다.
			// 4. extendResponse: SseEmitter.extendResponse()가 호출되어 헤더에 text/event-stream이 박히는 순간입니다.
			// disableContentCaching: 스트리밍 응답이므로 ETag 생성을 위한 컨텐츠 캐싱(버퍼링)을 껍니다.
			//StreamingServletServerHttpResponse: 응답 객체를 한 번 더 감쌉니다. 이는 메시지 컨버터가 send() 할 때마다 불필요하게 Content-Length 등의 헤더를 건드리지 못하게 막는 역할을 합니다.
			
			// 5. Handler를 설정하는 부분
			try {
		    // 1. 타임아웃 설정을 곁들인 DeferredResult 생성 (비동기 상태 관리용)
			   DeferredResult<?> result = new DeferredResult<>(emitter.getTimeout());
    
		    // 2. 서블릿 비동기 모드 시작 (Start Async)
		    // 이 호출로 인해 서블릿 컨테이너(Tomcat)는 현재 스레드를 해제하고 연결은 유지 상태로 둡니다.
		    WebAsyncUtils.getAsyncManager(webRequest).startDeferredResultProcessing(result, mavContainer);
		    
		    // 3. 실제 전송을 담당할 Handler 생성 (Converter 목록, Response 객체 등을 주입)
		    FragmentHandler handler = new FragmentHandler(...);
		    emitterHandler = new DefaultSseEmitterHandler(this.sseMessageConverters, handler, outputMessage, result);
			}
			catch (Throwable ex) {
			    emitter.initializeWithError(ex); // 실패하면 에러 상태로 초기화
			    throw ex;
			}

		// 4. Emitter에 Handler 장착! (Connect)
		emitter.initialize(emitterHandler);
}
```

### 초기 연결 메시지와 earlySendAttempts

흔히 SSE 연결 성공을 알리기 위해 구독 시점에 첫 메시지를 보냅니다. 앞서 말했듯이 실제 연결은 컨트롤러에서 응답이 나갈 때 이루어지는데, 그전에 호출된 `send()` 메시지는 어떻게 처리될까요?

```java
    @Override
    public SseEmitter subscribe(Long userId) {
        SseEmitter emitter = new SseEmitter(1000000L);
        sseEmitters.put(userId, emitter);

        emitter.onCompletion(() -> sseEmitters.remove(userId));
        emitter.onTimeout(() -> sseEmitters.remove(userId));
        emitter.onError((e) -> sseEmitters.remove(userId));

        try {
            emitter.send(SseEmitter.event().name("connect").data("connected"));
        } catch (Exception e) {
            sseEmitters.remove(userId);
            emitter.completeWithError(e);
        }

        return emitter;
    }
```

SseEmitter의 상위 클래스인 ResponseBodyEmitter 클래스의 send() 메서드를 확인해보면 아래와 같습니다.

```java
	public void send(Object object, @Nullable MediaType mediaType) throws IOException {
		Assert.state(!this.complete, () -> "ResponseBodyEmitter has already completed" +
				(this.failure != null ? " with error: " + this.failure : ""));
		this.writeLock.lock();
		try {
			if (this.handler != null) {
				try {
					this.handler.send(object, mediaType);
				}
				catch (IOException ex) {
					throw ex;
				}
				catch (Throwable ex) {
					throw new IllegalStateException("Failed to send " + object, ex);
				}
			}
			else {
				this.earlySendAttempts.add(new DataWithMediaType(object, mediaType));
			}
		}
		finally {
			this.writeLock.unlock();
		}
	}
```

try 블럭을 확인 해보면, handler가 등록되지 않은 상태, sse 연결이 이루어 지지 않은 상태에서는 실제로 메시지를 전달하지 않고, `earlySendAttempts` 에 데이터를 추가하는 것을 볼 수 있습니다.

```java
/** Store send data before handler is initialized. */
	private final Set<DataWithMediaType> earlySendAttempts = new LinkedHashSet<>(8);
```

LinkedHashSet으로 선언된 자료구조로 데이터를 담고 있습니다. 그리고 해당 set에 저장된 데이터는 실제 sse 연결이 만들어질 때 보내집니다.

```java
	void initialize(Handler handler) throws IOException {
		this.writeLock.lock();
		try {
			this.handler = handler;

			try {
				sendInternal(this.earlySendAttempts); // 여기서 
			}
			finally {
				this.earlySendAttempts.clear();
			}

			if (this.complete) {
				if (this.failure != null) {
					this.handler.completeWithError(this.failure);
				}
				else {
					this.handler.complete();
				}
			}
			else {
				this.handler.onTimeout(this.timeoutCallback);
				this.handler.onError(this.errorCallback);
				this.handler.onCompletion(this.completionCallback);
			}
		}
		finally {
			this.writeLock.unlock();
		}
	}
```

`sendInternal(this.earlySendAttempts);` 에서 볼 수 있듯이 ResponseBodyEmitter 객체에 handler를 등록하는 과정에서 (실제 SSE 연결이 이루어지는 단계) 초기 메시지를 전달하게 됩니다.

## 4. Spring의 비동기 처리와 연결 유지

Spring MVC가 SSE 연결을 유지하기 위해 사용하는 핵심 메커니즘은 `DeferredResult`입니다.

```java
DeferredResult<?> result = new DeferredResult<>(emitter.getTimeout());
WebAsyncUtils.getAsyncManager(webRequest).startDeferredResultProcessing(result, mavContainer);
```

- `DeferredResult`를 생성하고 스프링의 **WebAsyncManager를 통해 비동기 처리를 시작(**startDeferredResultProcessing**)** 합니다.
- 이 호출로 인해 서블릿 컨테이너(Tomcat 등)의 **작업 스레드는 해제(release)**되지만, HTTP 연결은 끊지 않고 유지 상태(Open)가 됩니다.

### **DeferredResult**

Spring MVC에서 비동기(asynchronous) 요청 처리를 위한 클래스입니다. 

Spring 3.2부터 도입되었으며, 긴 러닝 타스크(예: I/O 집약적 작업)를 HTTP 워커 스레드에서 별도의 스레드로 오프로드(offload)하여 스레드 블로킹을 방지하고, 애플리케이션의 확장성을 높이는 데 사용됩니다.

**Callable과의 비교**

**Callable**

- Callable은 서블릿 컨테이너가 별도의 작업 스레드에 작업을 위임하는 방식입니다. 
- 즉, 비동기로 별도의 스레드에서 다른 복잡한 DB, 외부 API 요청, CPU 작업을 처리합니다.

**DeferredResult**:

- 작업에 필요한 스레드를 할당하지 않고, 서블릿 컨테이너는 즉시 `DeferredResult` 객체를 리턴하고, `DeferredResult` 객체는 스레드에 할당 되지 않고 메모리에 적재됩니다.
- 별도의 요청이나 외부 이벤트로 **`deferredResult.setResult("결과")`** 같이 호출이 일어났을 때 응답이 처리됩니다.
- 또한, **DeferredResult**는 `onTimeout`, `onError`, `onCompletion` 같은 콜백을 활용해 상태를 관리합니다.

즉, `SseEmitter.send()`를 사용해 원하는 시점에 메시지를 보낼 수 있는 것은 내부적으로 `DeferredResult`를 활용하기 때문입니다. 또한, `onCompletion`과 같은 메서드들도 핸들러의 메서드를 활용함을 알 수 있습니다.

```java
public class ResponseBodyEmitter {
	public void complete() {
		this.writeLock.lock();
		try {
			this.complete = true;
			if (this.handler != null) {
				this.handler.complete();
			}
		}
		finally {
			this.writeLock.unlock();
		}
	}
}
```

- 유지되는 연결을 끝내기 위해서 complete() 메서드를 사용하곤 하는데, 내부적으로는 deferredResult의 결과를 null로 설정해 줌으로 끝낸다.

```java
@Override
public void complete() {
    try {
        this.outputMessage.flush(); // 남은 데이터 모두 전송
        this.deferredResult.setResult(null); // 핵심!
    }
    catch (IOException ex) {
        this.deferredResult.setErrorResult(ex);
    }
}
```

### complete() 메서드는 언제 호출되는가?

1. **타임아웃 발생 시**:
   - 대부분의 경우 SSE 연결은 설정된 타임아웃에 도달하면 종료됩니다.
   - `DeferredResult`의 `timeoutValue` 필드에 지정된 값에 따라 서블릿 컨테이너가 주기적으로 체크하여 동작합니다.
2. **명시적 종료**: `emitter.complete()`를 직접 호출할 때 종료됩니다.
3. **전송 에러 발생 시**: 메시지 전송 중(`send`) 에러가 발생하면 내부적으로 완료 처리가 진행될 수 있습니다.

> **참고**: 서버 측에서는 네트워크 장애 등으로 클라이언트와의 연결이 끊긴 것을 즉시 감지하기 어렵습니다. 보통 다음 `send()` 시점에 `IOException`이 발생해야 연결이 끊겼음을 알 수 있습니다.

---

## 5. Best Practices & 주의사항

1.  **리소스 해제 (Memory Leak 방지)**:
    - `onCompletion`, `onTimeout`, `onError` 콜백을 반드시 구현하여 저장소(예: `ConcurrentHashMap`)에서 해당 Emitter 객체를 제거해야 합니다. 제거하지 않으면 메모리 부족(OOM)의 원인이 됩니다.
2.  **Heartbeat 전송**:
    - 프록시 서버(Nginx, L4)나 브라우저의 연결 끊김을 방지하기 위해 주기적으로 더미 데이터나 주석을 전송하여 연결이 살아있음을 알려야 합니다.
3.  **적절한 타임아웃 설정**:
    - 서버 리소스를 효율적으로 관리하기 위해 서비스 성격에 맞는 적절한 타임아웃을 설정하세요. 너무 길면 불필요한 연결이 유지될 수 있습니다.
4.  **프록시 버퍼링 해제**:
    - Nginx 등을 사용한다면 응답 헤더에 `X-Accel-Buffering: no`를 포함하거나 설정에서 버퍼링을 꺼야 실시간 전송이 가능합니다.
5. **단일 Emitter에 대한 동시 send 주의**   
    - 여러 스레드가 동시에 send()를 호출하면 writeLock 경합이 발생할 수 있습니다.
    - 이벤트 큐잉 후 단일 전송 스레드에서 flush 하는 구조가 대규모 트래픽에 더 유리합니다.
---

## SSE 메시지 변환 과정
### 4. Sse의 데이터 변환

- SseEmitter의 `send()` 메서드는 `SseEventBuilder`를 인자로 받습니다.
- Object 클래스를 인자로도 받는데 이는 내부에서 `send(event().data(object, mediaType))` 형태로 다시 매핑 됩니다.

```java
Object 클래스를 인자로 사용할 시
// 1. 단순 객체 전송
sseEmitter.send(object)
    ↓
// 2. MediaType 포함 오버로드로 위임
send(object, null)
    ↓
// 3. SseEventBuilder를 사용한 변환
send(event().data(object, mediaType)) // event().data(object, mediaType) 이 메서드는 SseEventBuilder를 반환
```

이 SseEventBuilder를 통해 데이터를 SSE 포맷으로 변환시킵니다.

- 정확히는 인자로 받은 object를 `DataWithMediaType` 클래스로 래핑합니다.
- 그 뒤 dataToSend 라는 set에 해당 데이터를 저장합니다.
    - 그 외의 id, name, comment, retry 같은 정해진 포멧에 대해서는 별도의 builder 메서드로 호출할 수 있습니다.

```java
		@Override
		public SseEventBuilder data(Object object, @Nullable MediaType mediaType) {
			if (object instanceof ModelAndView mav && !this.hasName && mav.getViewName() != null) {
				name(mav.getViewName());
			}
			// 1. StringBuilder에 "data:" 프리픽스 추가
			append("data:"); 
			saveAppendedText();
			// 2. 문자열인 경우 개행 처리
			if (object instanceof String text) {
				object = StringUtils.replace(text, "\n", "\ndata:");
			}
			// 3. DataWithMediaType으로 래핑
			this.dataToSend.add(new DataWithMediaType(object, mediaType));
			// 4. 마지막에 '\n' 추가
			append('\n');
			return this;
		}
```

**SseEmitter의 send**

- 위에서 변환 된 데이터를 가지고 `ResponseBodyEmitter`의 send를 호출 합니다.

```java
public void send(SseEventBuilder builder) throws IOException {
		Set<DataWithMediaType> dataToSend = builder.build();
		this.writeLock.lock();
		try {
			super.send(dataToSend); // ResponseBodyEmitter.send() 호출
		}
		finally {
			this.writeLock.unlock();
		}
}
```

여기서 builder.build()의 결과는 아래와 같습니다.

- id나 comment 같은 데이터가 추가 될 수 있습니다.

```java
// SseEventBuilderImpl의 build() 결과
Set<DataWithMediaType> {
    // SSE 프리픽스 부분 (문자열)
    DataWithMediaType {
        data: "data:",
        mediaType: MediaType.TEXT_PLAIN
    },
    // 실제 데이터 객체
    DataWithMediaType {
        data: NotificationDTO 객체,
        mediaType: null  // 기본값
    },
    // 마지막 개행
    DataWithMediaType {
        data: "\n",
        mediaType: MediaType.TEXT_PLAIN
    }
}
```

**ResponseBodyEmitter의 send**

- 처음 위에서 소개했던 코드 처럼 `ResponseBodyEmitter`는 `sendInternal` 메서드를 통해 메시지를 `handler`에게 위임합니다.

```java
	private void sendInternal(Set<DataWithMediaType> items) throws IOException {
		if (items.isEmpty()) {
			return;
		}
		if (this.handler != null) {
			try {
				this.handler.send(items);
			}
		}
		//... 생략
	}
```

- 해당 handler는 앞서 2번에서 `ResponseBodyEmitterReturnValueHandler` 가  `DefaultSseEmitterHandler` 클래스를 emitter 핸들러로 주입하는 것을 확인할 수 있습니다.

**DefaultSseEmitterHandler의 send**

```java
		@Override
		public void send(Set<ResponseBodyEmitter.DataWithMediaType> items) throws IOException {
			for (ResponseBodyEmitter.DataWithMediaType item : items) {
				sendInternal(item.getData(), item.getMediaType());
			}
			this.outputMessage.flush();
		}

		@SuppressWarnings("unchecked")
		private <T> void sendInternal(T data, @Nullable MediaType mediaType) throws IOException {
			if (data instanceof ModelAndView mav) {
				this.fragmentHandler.handle(mav);
				return;
			}
			 // 등록된 컨버터들을 순회하며 적합한 컨버터 찾기
			for (HttpMessageConverter<?> converter : this.messageConverters) {
				if (converter.canWrite(data.getClass(), mediaType)) {
					// 첫 번째로 매칭되는 컨버터로 변환 및 쓰기
					((HttpMessageConverter<T>) converter).write(data, mediaType, this.outputMessage);
					return;
				}
			}
			throw new IllegalArgumentException("No suitable converter for " + data.getClass());
		}
```

이 핸들러가 실질적인 메시지 전송을 담당합니다.

- `handler`의 `send` 메서드는 위와 같고, `sendInternal` 메서드에서 앞서 `DataWithMediaType` 형태의 데이터를 HTTP 응답 본문의 바이트로 변환하는 작업을 진행합니다.
- 이때 데이터 변환은 `HttpMessageConverter` 가 담당합니다.

**HttpMessageConverter**

- Spring Framework에서 HTTP 요청과 응답을 Java 객체로 변환하는 핵심 인터페이스 입니다.
    - 자주 사용하는 `@ResponseBody`를 HTTP 응답으로 직렬화하는 역할을 담당합니다.
- 여러 개의 기본 구현체가 존재합니다.
    - ByteArray, String, JSON(Jackson), XML(JAXB 또는 Jackson) 등
- `WebMvcConfigurer`를 통해 custom Converter를 등록할 수 있습니다.

> 
> 
> - **입력(읽기)**: Content-Type 헤더 기반으로 converter 선택 → canRead() 확인 → read()로 객체 생성.
> - **출력(쓰기)**: Accept 헤더 또는 produces 속성 기반으로 converter 선택 → canWrite() 확인 → write()로 응답 본문 작성.

**데이터 예제**

```java
emitter.send(SseEmitter.event()
    .id("123")
    .name("notification")
    .reconnectTime(5000)
    .data(new NotificationDTO("제목", "내용"))
);
```

내부에서 생성되는 DataWithMediaType 세트:

```java
[
    { data: "id:123\n", mediaType: TEXT_PLAIN },
    { data: "event:notification\n", mediaType: TEXT_PLAIN },
    { data: "retry:5000\n", mediaType: TEXT_PLAIN },
    { data: "data:", mediaType: TEXT_PLAIN },
    { data: NotificationDTO객체, mediaType: null },
    { data: "\n\n", mediaType: TEXT_PLAIN }
]
```

각 항목의 Converter 처리:

```java
StringConverter.write("id:123\n") 
→ id:123
(개행)

StringConverter.write("event:notification\n")
→ event:notification
(개행)

StringConverter.write("retry:5000\n")
→ retry:5000
(개행)

StringConverter.write("data:")
→ data:

JacksonConverter.write(dto)
→ {"title":"제목","content":"내용"}

StringConverter.write("\n\n")
→ (개행)(개행)

```

최종 클라이언트가 받는 데이터:

```
id:123
event:notification
retry:5000
data:{"title":"제목","content":"내용"}

```

### 참조

https://www.baeldung.com/spring-deferred-result

https://www.javacodegeeks.com/2015/07/understanding-callable-and-spring-deferredresult.html