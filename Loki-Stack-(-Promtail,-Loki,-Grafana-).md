## 로그 모니터링 적용기

### 사용하게된 계기
---
VM 서버에 애플리케이션과 여러 모듈들(Nginx, db, rabbimq..)들을 올리고 테스트 하는 과정에 각각의 컨테이너에서 돌아가는 상황에서 에러 트래킹이 매우 어렵다고 느꼈습니다. 멘토님의 추천으로 와탭이라는 saas 로그 솔루션을 고려하였지만, 애플리케이션 로그의 경우 15일만 무료로 이용 가능하고 Nginx와 같은 웹서버는 지원하지 않아 결국엔 vm서버에서 로깅을 해야하기 때문에 사용하지 않게 되었습니다. 또한 와탭을 적용하기 위해서는 스프링 애플리케이션과 함께 이미지를 만들어야 해서 추후 와탭을 안쓰게 된다면 도커파일을 다시 작성해야 한다는 문제도 한몫 하였습니다.

elk가 유명한 로그 솔루션으로 사용되어 로컬에서 돌려보니 합쳐서 2gb가 넘는 메모리를 차지하는 것을 확인하였습니다. 결국 돌고돌아 `Loki`라는 모듈을 발견하였습니다.
![image](https://user-images.githubusercontent.com/84563221/228407897-02a795f9-d8a0-4a68-9f83-e1593fe8ccb8.png)
비교적 낮은 cpu와 메모리 사용률을 보여 선택하게 되었고, 이미 사용중인 그라파나와 호환이 좋아 사용하기 좋을 것이라고 판단하였습니다.

---
### 파이프라인

![image](https://user-images.githubusercontent.com/84563221/228407924-544f8c39-0752-4070-be1a-b4f8ef1dad32.png)

로그집약에 필요한 스택은 다음과 같습니다.
- promtail : 애플리케이션 로그를 loki로 보내는 역할
- loki : 로그 저장과 파싱 후 데이터를 api로 보내주는 역할
- grafana : 로키의 로그를 ui로 보여주는 역할

파이프라인은 다음과 같은 순서로 동작합니다.
1. 컨테이너가 stdout, stderr의 로그를 파일(.json)로 호스트에 저장한다.
2. 호스트에 저장된 경로를 promtail에서 마운트하여 로그 파일을 읽고 loki에게 전달
3. loki는 로그를 저장하고, grafana에서 api를 호출하면 파싱하여 전달
4. grafana에서 metric을 ui로 표현

![image](https://user-images.githubusercontent.com/84563221/228408030-8ff5e617-3f23-429b-8146-e0626b8438b2.png)



다음과 같은 과정의 결과로 컨테이너에서 저장된 로그의 정보를 grafana에서 확인할 수 있지만, 데이터들을 유의미하게 분류하기 위해서는 로그 라벨 정보에 컨테이너 이름과, 도커 컴포즈의 정보들이 필요합니다.

그러다가 발견하게 된 것이 `docker loki logging driver` 입니다.
> 참조 : https://grafana.com/docs/loki/latest/clients/docker-driver/configuration/

~~공식문서에 따르면, 해당 도커 드라이버를 설치하고 컨테이너에 로깅 설정을 `loki`로 하면 도커에서 로그를 읽어 loki로 api요청을 보내준다고 합니다. 게다가, 컨테이너의 메트릭 정보를 함께 보내줘 그라파나에서 컨테이너, 혹은 컴포즈 단위로 유연하게 로그 대시보드를 구성할 수 있습니다.~~

해당 플러그인을 적용해본 결과 도커 데몬 성능에 영향을 많이 끼친다는 것을 알았습니다. 따라서, 원래 파이프라인 계획대로 하고 `promtail`설정 파일에서 `label`설정들을 추가하였습니다. 

도커 컴포즈에서 로깅 옵션으로 다음과 같은 구문을 추가하고

```yml
    logging:
      driver: json-file
      options:
        tag: "{{.ImageName}}|{{.Name}}|{{.ImageFullID}}|{{.FullID}}"
```
promtail에서도 다음과 같은 구문으로 파싱하고 라벨링하는 작업을 추가하였습니다.

```yml
  - regex:
      expression: (?P<image_name>(?:[^|]*[^|])).(?P<container_name>(?:[^|]*[^|])).(?P<image_id>(?:[^|]*[^|])).(?P<container_id>(?:[^|]*[^|]))
      source: "tag"

  - labels:
      tag:
      stream:
      image_name:
      container_name:
      image_id:
      container_id:

```

---
### 보관주기

> 참조 : https://grafana.com/docs/loki/latest/operations/storage/retention/

```yml
table_manager:
  retention_deletes_enabled: true
  retention_period: 336h 

```
![image](https://user-images.githubusercontent.com/84563221/228408187-ef8f5506-7023-4e1e-b080-372753bf9e7e.png)
공식문서를 참조하여 14일이라는 보관기간을 가지고 대시보드에서 원하는 기간을 조회할 수 있습니다.

---
### 파싱

> 참조 : https://grafana.com/docs/loki/latest/logql/log_queries/

```json
{"log":"2023/03/12 17:30:40 [error] 30#30: *257 open() \"/usr/share/nginx/html/phpmyadmin/index.php\" failed (2: No such file or directory), client: 109.220.251.151, server: , request: \"GET /phpmyadmin/index.php?lang=en HTTP/1.1\", host: \"139.150.73.151\"\n","stream":"stderr","attrs":{"tag":"mentoring-gitlab.gabia.com:5050/mentee/mentee_2023.01/team/weat/gcell-frontend:latest|gcell-frontendtmp-fe-ws-1|sha256:54c19aa4e6a1f10ac1a55fc5da8b15db32af0338e90d6fe9f07024dd98c775be|bdae7b6c9c61fa2a6c3e82f9151fe14a279164b2da5c9a7a9bd4e5352d64ce74"},"time":"2023-03-12T08:30:40.355303708Z"}
```
![image](https://user-images.githubusercontent.com/84563221/228408261-0c2ed5db-efef-4896-905f-5127d8a758f6.png)
현재 로그를 확인하면 `log`필드를 제외하고 불필요한 필드들 때문에 가독성이 매우 떨어져 공식문서의 `Logql` 문법을 참고하여 파싱하였습니다.

```text
2023/03/12 17:30:40 [error] 30#30: *257 open() "/usr/share/nginx/html/phpmyadmin/index.php" failed (2: No such file or directory), client: 109.220.251.151, server: , request: "GET /phpmyadmin/index.php?lang=en HTTP/1.1", host: "139.150.73.151"
```
![image](https://user-images.githubusercontent.com/84563221/228408275-37dd3e83-2491-4b44-ae2e-460735beea7e.png)

비교적 이전보다 직관적으로 로그를 확인할 수 있게되었습니다. 한눈에 더 많은 데이터를 볼 수 있어 검색시에 유용할 것 같습니다.

---
### 결과

결과적으로 컨테이너 이름, 이미지 이름 등의 정보로 로그를 분류하였습니다. 분류에 따라 대시보드를 만들 예정입니다.

![image](https://user-images.githubusercontent.com/84563221/228408286-b8da5164-2135-4e38-b10c-4fbea561370a.png)

![image](https://user-images.githubusercontent.com/84563221/228408298-72dc5ee1-49e4-42f8-bd30-f26a0b832b31.png)

![image](https://user-images.githubusercontent.com/84563221/228408309-5ee33cb6-2248-475c-a273-38c38579f2fb.png)

### 대시보드
---
최종 대시보드 구성은 다음과 같습니다. [참조](http://139.150.73.151:3000/dashboards)
> 템플릿을 이용한 대시보드는 Public Dashboard로 공유할 수 없어, 읽기 전용 계정을 사용하시면 됩니다.

> Id : test / Password : test

---

**대시보드 종류** ( 호스트 리소스, 컨테이너별 로깅, 이미지별 로깅, was 리소스 )

![image](https://user-images.githubusercontent.com/84563221/228408326-ced3f4fd-23ca-44b7-b500-2c552b0462a3.png)

---

**이미지 단위 로깅**

![image](https://user-images.githubusercontent.com/84563221/228408352-2ee22dfa-a267-487b-97f9-55e14e1c80b5.png)

현재 Api 서버 이미지와 Excel 서버 이미지로 각각 2개의 컨테이너가 돌아가기 때문에, 하나의 통합된 로그 모니터링 대시보드도 구성하였습니다. 좌측 상단의 Service에서 원하는 이미지를 선택하여 조회할 수 있습니다.

---

**컨테이너 단위 로깅**

![image](https://user-images.githubusercontent.com/84563221/228408373-2fc37e19-d263-4291-b203-adf6b1fbebca.png)

각각의 컨테이너별로 로그를 조회할 수 있습니다. 좌측 상단의 Service에서 원하는 컨테이너를 선택하여 조회할 수 있습니다.