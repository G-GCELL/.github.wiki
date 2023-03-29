## What is
### Kafka
> 로그 기반의 Pub/Sub 오픈소스 분산 이벤트 스트리밍 플랫폼(이벤트 브로커)

<p align="center">
<img src="https://user-images.githubusercontent.com/62663502/228409616-b59bff36-7855-4417-8379-59635b830c0f.png" width="40%" height="40%"/>
</p>

- **Topic** : 데이터를 구분하는 논리적 경계. 생산자는 토픽에 데이터를 쓰고 소비자는 데이터를 읽는다.
    - ex) 쇼핑몰 사이트 → 신규 회원 등록 데이터, 상품 주문 데이터
- **Partition** : 가장 작은 메시지 저장 단위. 일반적으로 토픽은 여러 파티션으로 나뉨.
    - 파티션을 통해 여러 소비자가 특정 주제의 데이터를 병렬로 처리 가능.
    - 토픽을 구성하는 파티션은 Kafka 클러스터 서버에 분산.
    - 파티션 오프셋 : 파티션 내의 레코드(메시지) 위치 지정을 위해 오프셋을 사용.
- **Broker** : 토픽과 해당 파티션을 내부에 저장하는 서버. Kafka 클러스터는 하나 이상의 브로커로 구성됨.
    - 동일한 데이터의 여러 복사본이 브로커에 분산됨.

<br>

### RabbitMQ
> 복잡한 라우팅에서 효율적인 메시지 전달을 용이하게 하는 오픈소스 분산 메시지 브로커

<p align="center">
<img src="https://user-images.githubusercontent.com/62663502/228409690-39aa1640-5cc5-44d3-869d-16994325e61f.png" width="50%" height="50%"/>
</p>

- **Queue** : 메시지 대기열. 수신된 메시지를 추적하는 역할.
    - 메시지 삭제는 자동 삭제, 명시적 삭제를 통해 이루어짐.
    - 자동 삭제 : 소비자가 메시지를 읽은 직후 대기열에서 메시지 삭제.
    - 명시적 삭제 : 소비자가 메시지를 받았다는 승인을 다시 보낸 경우 삭제.
    - 메시지에 대한 우선 순위 설정 가능.
- **Exchange** : 발행된 메시지를 전달해야 하는 위치(대기열)를 결정. 바인딩 규칙을 확인하여 메시지를 적절한 대기열로 전달.
    - Direct, Fanout, Topic, 헤더 방식이 존재.

<br>

## 소비자 모델(Consumer Model)
### Kafka
> Dumb broker/Smart consumer(멍청한 브로커/스마트 소비자)

- 소비자가 브로커에서 일괄적으로 데이터를 가져올 수 있는 **Pull 메커니즘.**
- 소비자는 스스로 새로운 메시지만 받도록 각 파티션에서 자신의 위치를 모니터링.

<br>

### RabbitMQ
> Smart broker/Dumb consumer(스마트 브로커/멍청한 소비자)

- 메시지에 대한 모든 라우팅 및 결정은 브로커에서 이루어진 다음, 메시지를 소비자에게 전달하는 **Push 메커니즘.**
    - 특정 소비자에 많은 부하가 몰리지 않도록 분배할 수 있음.
- 소비자가 메시지를 정상적으로 전달받았는지 소비자의 상태를 추적하고 **승인(ACK 메시지) 응답을 받으면 대기열에서 해당 메시지를 제거.**
    - NACK 메시지가 반환되면 대기열에 다시 메시지를 넣고 메시지 전달 재시도.

<br>

## 성능
### Kafka
> 초당 최대 약 1,000,000(백만)개 메시지 처리

- 순차 I/O를 사용하여 처리량 중심 설계

<br>

### RabbitMQ
> 초당 약 4,000~10,000개 메시지 처리

- 더 많은 리소스를 사용하여 처리량 향상 가능

<br>

## 메시징 처리
### Kafka
> **정책 기반**
>
> 소비자가 메시지를 가져갔는지 여부에 관계없이 보관 기간동안 토픽에 존재

- **소비자가 브로커에서 메시지를 Pull.**
    - 새로운 메시지를 받기 위해 오프셋을 통해 자신의 위치 추적.
- 보관 기간이 지나면 메시지 삭제.
- 모든 메시지의 우선 순위가 동일.
    - 항상 토픽으로 전송된 순서대로 메시지 수신.
    
<br>

### RabbitMQ
> **승인 기반**
>
> 소비자가 메시지를 성공적으로 확인하는 즉시 대기열에서 삭제

- **브로커가 소비자에게 메시지를 Push.**
- 소비자가 메시지를 수신하고 브로커가 이에 대한 ACK 메시지를 확인하면 메시지 삭제.
- 메시지에 우선 순위를 부여할 수 있음.
    - 우선 순위가 더 높은 메시지가 먼저 도착.
    
<br>

## 사용 사례
### Kafka
> 높은 처리량, 메시지 보존

- 규모가 크거나 많은 양의 데이터를 실시간으로 처리하는 시스템.
- 실시간 사용자 활동 추적.
- 대규모 시스템의 로그 또는 운영 모니터링 데이터 집계.

<br>

### RabbitMQ
> 소비자의 메시지 확인 보장, 복잡한 라우팅 처리

- 웹 서버가 요청에 신속하게 응답해야 하는 경우.
    - 처리 시간이 오래 소요되는 작업을 수행할 때, 사용자가 작업이 완료될 때까지 기다리지 않도록 함.
- 메시지 별로 일관성/보장에 대한 세밀한 제어.
- 소비자에 대한 복잡한 라우팅.
- 다양한 발행/구독 또는 엔드 간 요청/응답 메시지 기능이 필요한 애플리케이션.
- STOMP, MQTT, AMQP, 0-9-1과 같은 레거시 프로토콜을 지원해야 하는 애플리케이션.

<br>

## 💡 결론
> 🐇 **RabbitMQ 도입**

일반적인 상황에서 성능 자체는 Kafka가 RabbitMQ보다 뛰어납니다.

그러나 개발하려는 서비스의 설계상 **유의미한 성능 차이가 날 정도의 대량의 메시지 처리가 발생하지 않을 것**이라 판단하였고,

또한 RabbitMQ를 사용하면 API 서버와 Excel 서버 간 메시지 전송을 구현할 때

다양한 Exchange 타입을 통한 **유연한 메시지 라우팅이 가능**하다는 점을 유용하게 활용할 수 있을 것이라 생각했습니다.

추가적으로 RabbitMQ는 기본적으로 **노드 모니터링 및 관리 UI**(15672 포트)를 제공하기 때문에,

UI를 활용하면 테스트 및 디버깅 측면에서 좀 더 편리하게 개발을 진행할 수 있을 것으로 보입니다.

<br>

## 레퍼런스
### Kafka vs RabbitMQ
[Kafka vs RabbitMQ - A Head-to-Head Comparison for 2023](https://www.projectpro.io/article/kafka-vs-rabbitmq/451)

[Apache Kafka Vs RabbitMQ: Main Differences You Should Know](https://www.simplilearn.com/kafka-vs-rabbitmq-article)

[Kafka vs. RabbitMQ: Comparing Features and Use Cases | OpenLogic by Perforce](https://www.openlogic.com/blog/kafka-vs-rabbitmq)

[Kafka vs. RabbitMQ: Architecture, Performance & Use Cases | Upsolver](https://www.upsolver.com/blog/kafka-versus-rabbitmq-architecture-performance-use-case)

### 사용 사례
[Apache Kafka Use Cases: When To Use It? When Not To? | Upsolver](https://www.upsolver.com/blog/apache-kafka-use-cases-when-to-use-not#Little_Data)

[RabbitMQ Use cases: Explaining message queues and when to use them - CloudAMQP](https://www.cloudamqp.com/blog/rabbitmq-use-cases-explaining-message-queues-and-when-to-use-them.html)