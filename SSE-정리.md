## SSE란?
SSE는 Server-Sent-Events의 약자로, HTTP를 통해 서버에서 클라이언트로 실시간 데이터를 전송하기 위한 표준화된 서버 푸시 기술로 오래 지속되는 단일 HTTP 연결을 통해 작동하므로 클라이언트가 지속적으로 새 데이터를 폴링할 필요 없이 서버가 클라이언트에 데이터를 전송할 수 있다. 또한 SSE는 단순하고 효율적이며 사용하기 쉽도록 설계되어있기 때문에 채팅 시스템, 온라인 게임 및 금융 티켓과 같은 실시간 웹 애플리케이션을 구축하는 데 적합하다.

## SSE 동작 방식
클라이언트는 Content-Type: text/event-stream 헤더와 함께 HTTP 요청을 발송하여 서버에 연결한다. 
```
// sse header 예시
Content-Type: text/event-stream	
Cache-Control: no-cache
Connection: keep-alive
```
처음 연결이 진행된 이후 파일 전송처럼 연결된 상태를 유지하여 서버가 클라이언트로 데이터를 전송하는 단방향 통신을 진행한다.

![image](https://user-images.githubusercontent.com/75138553/228407565-9b8fd99b-6b85-42e2-a64a-90b7cd8b34f6.png)

서버는 영구 HTTP 연결을 열고 연결을 통해 텍스트 기반 이벤트로 업데이트를 전송하여 응답한다. 각 이벤트는 선택적 이벤트 유형, 선택적 이벤트 ID 및 이벤트 데이터 페이로드로 구성되며, 모두 줄 바꿈 문자로 구분된다.

```
// 이벤트 스트림 형식
data: {"msg": "First message"}\n\n
event: userlogon\n
data: {"username": "John123"}\n\n
event: update\n
data: {"username": "John123", "emotion": "happy"}\n\n

// id가 존재하는 이벤트 형식
id: 12345\n
data: GOOG\n
data: 556\n\n
```
## SSE 주요 특징

- HTTP 프로토콜을 사용하기 때문에 확장에 용이.
- 접속에 대한 자동 재연결을 지원.
- 단방향 (Server → Client) 통신만 지원.
- IE를 제외한 대부분의 브라우저에서 지원 (Polyfills를 통해 지원 가능).
- UTF-8 데이터만 지원.

## SSE vs WebSocket

SSE(Server-Sent Events)와 WebSocket은 둘 다  네트워크를 통해 서버에서 클라이언트로 실시간 데이터를 전송하는 기술이다. 두 기술 모두 서버와 클라이언트 간의 실시간 통신을 허용하지만, 몇 가지 주요 방식에서 차이가 있다.

- SSE는 오래 지속되는 단일 HTTP 연결을 통해 작동하는 반면, WebSocket은 단일 TCP 소켓을 통해 전이중 연결을 사용한다. 이를 통해 웹소켓은 양방향으로 데이터를 전송할 수 있지만 SSE는 서버에서 클라이언트로만 데이터를 전송할 수 있다.
- SSE는 각각 선택적 이벤트 유형, 선택적 이벤트 ID 및 이벤트 데이터 페이로드가 있는 텍스트 기반 이벤트로 업데이트를 전송한다. 하지만 WebSocket은 Binary 형식이나 텍스트 메시지로 데이터를 전송한다.
- SSE는 대부분의 HTTP 서버에서 지원되며 기존 웹 애플리케이션에 쉽게 추가할 수 있다. 웹소켓은  WebSocket 프로토콜에 대한 서버 측 지원이 필요하며 지원을 위해 기존 인프라의 변경이 필요할 수 있다.
- SSE는 효율적이고 대기 시간이 짧은 통신을 위해 설계되었지만 WebSocket보다 오버헤드가 높을 수 있다. 반면에 웹소켓은 오버헤드가 낮고 대기 시간이 짧지만 구현과 사용이 더 복잡할 수 있다.
- SSE는 표준 HTTP 인프라에서 작동하며 SSL/TLS와 같은 표준 HTTP 보안 메커니즘을 사용하여 보안할 수 있다. 하지만 WebSocket은 별도의 보안 모델을 사용하며 안전한 통신을 보장하기 위해 추가적인 보안 조치가 필요할 수 있다.

### Socket과 SSE의 차이점 간단 요약

|  | Socket | Server-Sent-Event |
| --- | --- | --- |
| 브라우저 지원 | 대부분 브라우저에서 지원 | 대부분 모던 브라우저 지원 (polyfills 가능) |
| 통신 방향 | 양방향 | 일방향(서버에서 클라이언트로) |
| 리얼타임 | 지원 | 지원 |
| 데이터 형태 | Binary, UTF-8 | UTF-8 |
| 자동 재접속 | 미지원 | 지원 |
| 최대 동시 접속 수 | 브라우저 연결 한도는 없지만 서버 셋업에 따라 다름 | HTTP를 통해서 할 때는 브라우저당 6개 까지 가능 / HTTP2로는 100개가 기본 |
| 프로토콜 | websocket | HTTP |
| 배터리 소모량 | 큼 | 작음 |
| Firewall 친화적 | X | O |

## 우리 프로젝트에서 SSE를 선택한 이유

우리 프로젝트에서 Server Push가 필요한 이유는 사용자에게 엑셀 생성 진행률을 실시간으로 전송해주기 위함인데 해당 로직에서는 클라이언트에서 서버로 데이터를 전송해줄 필요가 없다. 그렇기 때문에 좀 더 쉽게 구현이 가능하고 더 간단한 프로토콜을 사용하는 SSE가 좀 더 좋은 선택이라고 생각하였다.

## 참고

[Stream Updates with Server-Sent Events](https://web.dev/eventsource-basics/)

[웹소켓 과 SSE(Server-Sent-Event) 차이점 알아보고 사용해보기](https://surviveasdev.tistory.com/entry/%EC%9B%B9%EC%86%8C%EC%BC%93-%EA%B3%BC-SSEServer-Sent-Event-%EC%B0%A8%EC%9D%B4%EC%A0%90-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B3%A0-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0)