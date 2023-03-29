
### 액셀 생성 성능 개선기
---

현재 배포가 완료된 시점에 액셀 생성의 속도가 2만개 데이터 기준 1분이라는 시간이 걸려 개선하는 과정을 기록해보겠습니다.

성능 측정은 `k6`를 사용하여 스크립트 파일로 api호출에 대한 성능을 측정하였습니다.

또한 서버의 자원 상황을 모니터링 하기 위해`spring actuator`로 메트릭 정보를 가져와 그라파나로 확인하였습니다.

**기본 설정 ( heapsize 256M, cpu 0.5core )**
![image](https://user-images.githubusercontent.com/84563221/228412475-b018d202-4db8-4aeb-ba04-ad48c25953de.png)

![image](https://user-images.githubusercontent.com/84563221/228412489-d5c6ccdc-462f-4bbe-8008-82d6e5b7654b.png)

~~jvm 힙 메모리가 256mb 일 때, 컨테이너의 자원을 전부 사용하는 것을 볼 수 있습니다. 힙 사이즈의 증가에 따른 속도를 보기 위해 1gb까지 늘리고 다시 측정해보았습니다.~~

메모리를 늘리기 전에 `RabbitMQ`와 `OSIV`문제가 있어 성능이 제대로 나오지 않았다는 것을 알았습니다.

**RabbitMQ**

이전에 테스트들로 쌓여있던 메시지들이 삭제되지 않아 발생한 문제였습니다. 기존 메시지들을 삭제하여 문제를 해결하였습니다.

**OSIV**

배포된 `Application.yml`파일에 문법 문제가 있어 `OSIV`설정이 제대로 들어가지 않아 발생한 문제였습니다. 자세한 내용은 토비가 작성한 내용을 참고하시면 됩니다. [OSIV](https://github.com/G-GCELL/.github/wiki/SSE-%EC%97%B0%EA%B2%B0-%EC%8B%9C-DB-Connection-%EA%B3%A0%EA%B0%88-%EB%AC%B8%EC%A0%9C) 

해당 문제들을 해결하고 다시 테스트를 진행해본 결과 5초라는 시간이 걸렸음을 확인하였습니다.

---
<br>

1분만 2만개의 데이터와 30명의 동시요청을 테스트 해보면서 `GC`가 지나치게 많이 발생하는 것을 확인하였습니다. 

![image](https://user-images.githubusercontent.com/84563221/228412511-104c2b3e-df3e-4628-8d75-035d21357db9.png)

기본 힙 메모리인 256mb는 너무 적은 메모리로 트래픽이 조금만 발생하여 잦은 `GC`를 발생시킨다고 판단하였습니다. 

따라서 힙 메모리 영역을 1gb로 늘리고 `Endo`의 [액셀서버 성능 개선](https://github.com/G-GCELL/.github/wiki/Excel-Server-1%EC%B0%A8-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0) 으로 메모리 사용량이 대폭 감소하게 되었습니다. 하지만, 더 이상의 속도증가는 나오지 않았습니다. 

<br>
마지막으로 `cpu`의 제한을 7코어로 제한하니 2만개 가량의 데이터가 1~2초로 눈에 띄게 줄었습니다. 실제로 대규모 데이터(150만건)와 트래픽을 얼마나 감당할 수 있는지 `Tobi`가 테스트를 진행하였습니다.

![image](https://user-images.githubusercontent.com/84563221/228412530-f213169a-c4da-4954-894c-371bae24e533.png)

![image](https://user-images.githubusercontent.com/84563221/228412559-94aa4691-7482-4158-b42e-aca882d55ff7.png)

트래픽이 많이 발생하는 상황에서 호스트의 리소스를 확인해보았습니다. 사용자가 늘어날수록 처리속도가 느려지지만, 결국 모두 처리한것을 확인하였습니다. `cpu`점유율이 높긴하지만, 메모리 사용량이 준수 하였고 무엇보다 `OOM`이 발생하지 않았습니다. 