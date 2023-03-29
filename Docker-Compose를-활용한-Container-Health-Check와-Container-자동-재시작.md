도커 환경에서 컨테이너 실행 도중 애플리케이션에 장애가 발생할 경우 컨테이너는 정상이지만 애플리케이션은 작동하지 않는 상황이 발생할 수 있다.

Docker-Compose 환경에서 컨테이너를 실행하는 동안 컨테이너에서 실행되는 애플리케이션의 상태를 확인하고 재실행하는 방법을 찾아 정리해보았다.

## 1. 장애 발생 환경 조성

임의로 장애가 발생하는 환경을 구성하기 위해 Spring Boot를 통해 5분 단위로 1분동안 장애가 발생하는 API를 작성하였다.

- **테스트용 Health-Check Controller 코드**

```java
@RestController
public class TestController {

    @GetMapping("/health-check")
    public ResponseEntity healthCheck(){
        return this.check()? ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).build() : ResponseEntity.ok().build();
    }

    // 5분 단위로 1분간 장애가 발생!
    private boolean check(){
        LocalDateTime now = LocalDateTime.now();
        int minute = now.getMinute();
        return minute % 5 == 0;
    }

}
```

해당 API는 0, 5, 10 15… 55분에 요청시 500 에러를 응답하고 나머지는 정상 응답을 하도록 구성되었다.

- **정상 작동시**

![image](https://user-images.githubusercontent.com/75138553/228407942-550bcb8e-2bd9-482e-93b4-9d8b6fa4fa06.png)

- **장애 발생시**

![image](https://user-images.githubusercontent.com/75138553/228408015-1e9468bd-be26-4557-a7a6-1c5a128038a9.png)

## 2. Docker Container 실행을 위한 준비

위에서 작성한 Spring Boot 애플리케이션을 컨테이너에서 실행시키기 위해 Dockerfile을 작성하였다.

- **Dockerfile**

```docker
FROM openjdk:17-alpine
RUN apk --no-cache add curl
COPY build/libs/*.jar app.jar
ENTRYPOINT ["java","-jar","app.jar"]
```

해당 파일을 통해 이미지를 빌드하고 Docker-Compose를 통해 컨테이너를 실행할 예정이다.

![image](https://user-images.githubusercontent.com/75138553/228408088-78d34af3-3612-429d-b6e6-9f3c928b04c6.png)
빌드한 도커 이미지

- **docker-autoheal**

자료를 찾아보던 도중 컨테이너의 상태를 확인하고 문제가 있을 경우 자동으로 컨테이너를 재시작해주는 docker-autoheal이라는 이미지를 찾아 한번 사용해보기로 하였다.

![image](https://user-images.githubusercontent.com/75138553/228408130-7ef6dadd-0029-4860-9b69-1ec2e2bf9ef5.png)

- **docker-compose.yml**

docker-compose.yml을 통해 5초마다 health-check api 실행해서 컨테이너의 상태를 확인한다. timeout을 통해 3초안에 응답이 오지 않아도 비정상으로 판단하고 비정상적인 응답이 2번 올 경우 컨테이너의 상태를 비정상으로 판단하도록 작성하였다.

```yaml
version: '3'

services:
  autoheal:
    image: willfarrell/autoheal:latest
    tty: true
    container_name: autoheal
    restart: always
    environment:
      - AUTOHEAL_CONTAINER_LABEL=all
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
  healthcheck-test-api:
    image: docker-health-test:latest
    restart: on-failure
    ports:
      - "8080:8080"
    healthcheck:
      test: "curl --fail --silent http://localhost:8080/health-check || exit 1"
      interval: 5s
      timeout: 3s
      retries: 2
      start_period: 10s
```

docker-compose up -d 명령어를 통해 docker-autoheal 컨테이너와 healthcheck-test-api를 실행하였다.

## 3. 결과

- **재시작 성공**

![image](https://user-images.githubusercontent.com/75138553/228408176-95cc31db-a754-401b-886f-766aaa543242.png)

이미지를 통해 비정상 상태로 판단된 컨테이너가 docker-autoheal을 통해 재시작되어 다시 정상 상태가 된 것을 확인할 수 있다.

개발 시에는 spring actuator와 docker-autoheal을 같이 활용하여 간단한 장애 대응 환경을 구성할 수 있을 것으로 보인다.