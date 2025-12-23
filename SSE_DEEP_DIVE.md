# What is SSE

> Polling, Websocket과의 비교는 많은 곳에서 다루었기 때문에 넘어가겠습니다!
> 

SSE는 HTTP 표준(HTML5)의 일부로, 웹 서버가 클라이언트에게 단방향으로 데이터를 스트리밍할 수 있는 메커니즘을 제공합니다. 

WebSocket처럼 새로운 프로토콜을 도입하지 않고 **기존 HTTP 인프라를 그대로 활용**하면서도, 롱 폴링보다 훨씬 효율적인 **지속적 연결**을 제공합니다. 

![1*ZOvd7h41rtYPVvxUcyP5Kw.png](attachment:82f72184-107a-4905-9a9b-81b58081963e:1ZOvd7h41rtYPVvxUcyP5Kw.png)

출처 : https://medium.com/deliveryherotechhub/what-is-server-sent-events-sse-and-how-to-implement-it-904938bffd73

# HTTP 계층에서의 동작원리

SSE는 표준 HTTP 요청으로 시작됩니다. 

클라이언트는 일반적인 GET 요청을 보내지만, 서버는 다음과 같은 특수 헤더로 응답하여 이 연결이 일반적인 요청이 아닌 이벤트 스트림임을 선언합니다.

- **`Content-Type: text/event-stream`**: 이것은 SSE의 핵심 식별자입니다. 이 MIME 타입을 수신한 브라우저나 HTTP 클라이언트는 연결을 닫지 않고, 들어오는 바이트 스트림을 라인 단위로 파싱하여 이벤트를 처리하는 모드로 전환합니다.
- **`Cache-Control: no-cache`**: 실시간 데이터는 특성상 캐싱되어서는 안 됩니다. 중간의 CDN이나 프록시 서버, 그리고 브라우저 내부 캐시가 오래된 데이터를 반환하지 않도록 명시적으로 캐시를 무효화해야 합니다.
- **`Connection: keep-alive`**: HTTP/1.1에서는 기본값이지만, 명시적으로 설정하여 로드 밸런서나 프록시가 연결을 조기에 종료하지 않도록 유도합니다.

# SSE의 메시지 처리 메커니즘

SSE 스트림은 UTF-8로 인코딩된 텍스트 데이터의 연속입니다. 각 메시지는 쌍으로 된 개행 문자(`\n\n`)로 구분되며, 각 라인은 `필드명: 값` 형식을 따릅니다.

### **주요 필드 구성**

**`data` :** 실제 전송할 이벤트 페이로드입니다. 여러 줄의 `data` 필드가 연속되면 클라이언트는 이를 개행 문자(`\n`)로 연결하여 하나의 문자열로 합칩니다. JSON 데이터를 보낼 때 유용합니다. 

**`event` :** 이벤트의 타입을 지정합니다. 기본값은 `message`이지만, 서버가 `event: update`와 같이 명시하면 클라이언트는 `addEventListener('update',...)`를 통해 해당 이벤트만 선별적으로 수신할 수 있습니다. 

**`id` :** 각 이벤트의 고유 식별자(ID)입니다. 이 필드는 연결 재수립 시 데이터 정합성을 보장하는 데 핵심적인 역할을 합니다. 

**`retry` :** 연결이 끊어졌을 때 클라이언트가 재연결을 시도하기 전 대기할 시간(밀리초)을 설정합니다. 서버가 클라이언트의 재접속 폭주를 제어할 때 사용됩니다. 

**`:` (주석) :** 콜론으로 시작하는 라인은 주석으로 처리되어 무시됩니다. 주로 네트워크 타임아웃 방지를 위한 Heartbeat(Keep-alive) 핑 용도로 사용됩니다. 

# 좀 더 자세한 SSE 연결 메커니즘

### **어떻게 서버만 데이터를 보낼 수 있는 것인가 ?**

SSE는 표준 TCP/IP 소켓을 사용합니다. TCP는 기본적으로 양방향 통신입니다. 그런데 왜 SSE에서는 클라이언트가 데이터를 보낼 수 없을까요 ?

그건 바로 **HTTP 프로토콜의 "요청-응답(Request-Response)" 규칙** 때문입니다.

SSE의 연결은 **끝나지 않는 파일 다운로드 라고 생각하면 됩니다.** 

- **클라이언트(브라우저):** "서버야, `/events`라는 파일 좀 줘." (HTTP GET 요청 전송)
- **서버:** "어, 줄게. 근데 이 파일은 좀 **특별해서 끝(EOF)이 없어**." (HTTP 응답 시작)
- **상태 고정:**
    - 이제 TCP 연결은 **"서버가 응답을 보내고 있는 중(Sending Response)"** 상태로 고정됩니다.
    - HTTP 규약상, 하나의 연결 안에서 **이전 요청에 대한 응답이 끝나지 않았는데, 클라이언트가 새로운 요청을 보낼 수는 없습니다.** (HTTP/1.1 기준)
- **결과:** 물리적으로는 클라이언트도 데이터를 보낼 수 있는 TCP 연결이 유지되지만, 논리적으로는 "**서버의 말이 끝날 때까지 듣고만 있어야 하는 상태"**가 됩니다. 그래서 단방향이 되는 것입니다.

### **그럼 TCP 연결은 어떻게 유지 되는 것일까?**

일반 적인 HTTP 요청은 `요청 -> 응답 -> 연결 끊기(FIN)` (3-way & 4-way handshake)의 과정을 거칩니다. 

SSE는 이 "연결 끊기"를 하지 않음으로써 연결을 유지합니다.

**A. TCP 계층: `ESTABLISHED` 상태의 지속**

- **3-Way Handshake:** 최초 연결 시 `SYN` -> `SYN-ACK` -> `ACK` 과정을 거쳐 소켓이 생성됩니다.
- **유지:** 서버는 데이터를 보낸 후 `FIN`(종료 패킷)을 보내지 않습니다. 클라이언트도 받기만 할 뿐 `FIN`을 보내지 않습니다.
- **커널 관점:** 리눅스 커널 입장에서 이 소켓은 여전히 `ESTABLISHED` (연결됨) 상태입니다. 커널은 애플리케이션(서버 코드)이 "연결 끊어(`FIN`)"라고 명령하기 전까지는 이 연결을 1시간이고 1년이고 계속 유지하려고 합니다.

**B. HTTP 계층: `Transfer-Encoding: chunked`**

서버는 응답을 보낼 때 **"전체 크기(Content-Length)"를 알려주지 않습니다.** 대신 `Transfer-Encoding: chunked`헤더를 사용합니다.

- **의미:** "데이터 크기를 미리 알 수 없으니, 조각(Chunk)내서 줄게. 내가 '끝'이라고 할 때까지 계속 받아."
- 브라우저는 이 헤더를 보고 연결을 끊지 않고 들어오는 데이터를 계속 기다리게 됩니다.

## 커널 관점에서 SSE 연결

### 1. TCP 연결 수립 단계

- **Socket 생성 (`socket()`)**:
    - 서버 프로세스가 시작되면 `socket()` 시스템 콜을 통해 듣기(Listening) 소켓을 만듭니다.
    - 커널은 메모리에 `struct socket`(BSD 소켓 인터페이스)과 `struct sock`(네트워크 계층 정보) 구조체를 할당하고 이를 **파일 디스크립터(FD)**와 연결합니다.
- **3-Way Handshake (Kernel Level)**:
    - 클라이언트(브라우저)가 SSE 요청을 보내면 SYN 패킷이 도착합니다.
    - **이 과정은 애플리케이션의 개입 없이 커널이 처리합니다.** 커널은 **SYN Backlog Queue**에 잠시 정보를 저장했다가, ACK를 받으면 **Accept Queue**로 연결을 옮깁니다.
- **연결 수락 (`accept()`)**:
    - 애플리케이션(Nginx, Node.js 등)이 `accept()`를 호출하면, 커널은 Accept Queue에서 완성된 연결을 꺼내 새로운 파일 디스크립터(Client FD)를 부여합니다.

### 2. 대기 상태 (Idle State)

1. **HTTP 헤더 전송**:
    - 애플리케이션은 `Content-Type: text/event-stream` 헤더를 포함한 응답을 `write()` (System Call) 합니다.
    - 이 시점부터 커널은 이 TCP 연결을 끊지 않고 유지합니다.
2. **유휴 상태 감시 (`epoll_wait`)**:
    - SSE는 데이터가 발생하기 전까지 대기 상태가 됩니다.
    
    > 참조 : [epoll](<[개념-정리]-Epoll.md>)
    
    - 대기 매커니즘은 epoll를 통해 구현 됩니다.
        - 서버 프로세스는 이 수만 개의 조용한 연결들을 일일이 확인하지 않고, `epoll_ctl`을 통해 커널에게 이벤트가 발생했을 때 확인하도록 합니다.
        - 이후 애플리케이션 스레드는 **`epoll_wait`** 상태가 되며 CPU를 거의 쓰지 않습니다.
3. **Keepalive (생존 확인)**:
    - 연결이 지속되지만 오랫동안 메시지가 전달되지 않으면 중간의 방화벽이나 로드밸런서(AWS ALB 등)가 연결을 끊을 수 있습니다.
    - **커널 레벨(`SO_KEEPALIVE`)**: 커널이 주기적으로 빈 TCP 패킷을 보냅니다. 하지만 애플리케이션이 죽었는지는 확인 못 할 수 있습니다.
    - **앱 레벨(Heartbeat)**: 애플리케이션이 주기적으로 `:\n\n` (SSE 주석)을 `write()` 합니다. 커널 입장에선 이것도 일반 데이터 전송과 똑같습니다.

### 3. 메시지 전송 단계 (Event Transmission)

- 당연히 TCP 연결을 사용하기에 기존 TCP의 메시지 전송 흐름과 같습니다.
- 다들 아시리라 생각합니다 ^^

## **SSE 인증과 보안**

EventSource는 HTTP 요청으로 연결을 시작하기 때문에, 브라우저는 해당 요청과 함께 **세션 쿠키를 자동으로 전송**합니다. 이 덕분에 서버는 사용자를 인증하고 인가할 수 있습니다.

하지만 **애플리케이션이 쿠키 대신 토큰 기반 인증을 할 떄는 문제가 있습니다.** 
요청에 이 토큰을 함께 전달할 수 있는 명확한 방법이 없습니다.

하나의 방법으로는 토큰을 **쿼리 스트링에 포함**시키는 것이 있지만, 쿼리 스트링에 민감한 정보를 담는 것은 보안상의 이유로 일반적으로 권장되지 않습니다.

현재로서 공식적으로 권장되는 방법은

[**Yaffle의 EventSource](https://github.com/Yaffle/EventSource) 같은 서드파티 라이브러리를 사용하거나, 직접 EventSource 클라이언트를 구현하는 것**뿐입니다.

Chrome 팀의 한 개발자에 따르면, 안타깝게도 EventSource가 **토큰을 네이티브하게 지원할 가능성은 거의 없다고 합니다.**


# SSE Emitter

- Java Spring 진영의 SSE 프로토콜을 구현하기 위한 Spring MVC 4.2부터 도입된 클래스입니다.

## 2. 동작 원리 (Internal Workflow)
`emitter.send(data)`를 호출했을 때, Spring 내부에서는 다음과 같은 일이 일어납니다.
1.  **동기화 (Synchronization)**:
    - 내부적으로 send()메서드는 동기화 처리가 되어 있습니다. 여러 스레드에서 동시에 메시지를 보내더라도 섞이지 않고 순차적으로 전송됩니다.
2.  **데이터 직렬화**:
    - `HttpMessageConverter`를 사용하여 Java 객체를 JSON 문자열 등으로 변환합니다.
3.  **SSE 포맷팅**:
    - 변환된 데이터를 `data: {JSON}\n\n` 형태의 표준 SSE 포맷으로 감쌉니다.
4.  **전송 및 플러시 (Write & Flush)**:
    - 데이터를 `ServletOutputStream`에 쓴 뒤, 즉시 **`flush()`**를 호출합니다.
    - 일반적인 HTTP 응답은 버퍼가 찰 때까지 기다리지만, SSE는 실시간성이 생명이므로 즉시 내보냅니다.

## 3. Handler 연결 시점 (Why Late Binding?)
우리가 `new SseEmitter()`로 객체를 생성한 시점에는 아직 클라이언트와 연결되지 않은 상태입니다.
1.  컨트롤러가 Emitter 객체를 **Return** 합니다.
2.  Spring MVC의 `ResponseBodyEmitterReturnValueHandler`가 이 리턴값을 가로챕니다.
3.  이때 실제 HTTP 응답(Response) 객체를 감싼 `Handler`를 Emitter에 주입(`initialize`)합니다.
4.  이 시점부터 [send()] 메서드가 실제 네트워크 스트림에 데이터를 쏟아낼 수 있게 됩니다.

---

## 참조

https://html.spec.whatwg.org/multipage/server-sent-events.html#server-sent-events

https://dev.to/abhivyaktii/understanding-server-sent-events-sse-and-why-http2-matters-1cj7

https://medium.com/@moali314/server-sent-events-a-comprehensive-guide-e4b15d147576

https://medium.com/@kaitmore/server-sent-events-http-2-and-envoy-6927c70368bb

https://d2.naver.com/helloworld/47667?nil_openapi=search

https://brewagebear.github.io/linux-kernel-internal-3/

https://medium.com/deliveryherotechhub/what-is-server-sent-events-sse-and-how-to-implement-it-904938bffd73

https://ably.com/topic/server-sent-events