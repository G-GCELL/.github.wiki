## 소개

도커 컴포즈로 깃랩 러너 컨테이너를 띄우고 gitlab executor를 도커로 사용하여 스테이지별로 이미지를 사용하여 진행할 예정입니다.

협업 시 깃랩에 올린 코드를 빌드하고 테스트하는 과정을 자동화하고 MR을 통하여 dev브랜치로 통합되고 최종적으로 main에 머지된 코드들은 gitlab container repository에 이미지를 배포하는 패키징 과정과 배포한 이미지의 컨테이너를 띄우는 배포과정까지 진행할 예정입니다.

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409678-6642e6b2-d28f-4f8e-aeb2-631ac24b9bc1.png" width="70%" height="70%"/>
</p>

<br>

## 버전

각각의 설치 과정과 깃랩 러너 등록 과정은 생략하겠습니다.

- gitlab-runner: 15.8.0
- Docker: 20.10.23
- Docker Compose 1.29.2

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228408656-c36987b4-269d-4b8d-81e3-bded1c87ea47.png" width="60%" height="60%"/>
</p>

<br>

## 빌드

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228408677-96cd6acb-1762-4aeb-8040-a8f1d83cf541.png" width="60%" height="60%"/>
</p>

gitlab-ci 파일 작성은 깃랩 에디터를 이용하여 작성하였습니다. 민감정보 관리는 환경변수를 이용하여 관리할 예정입니다.

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228408715-68e2bd03-ca82-4bbb-9d97-bbfeb4d3b42b.png" width="60%" height="60%"/>
</p>

상단의 스크립트대로 빌드한 결과입니다.

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228408740-8ceb7484-341e-4726-a742-cc2896a66d8e.png" width="60%" height="60%"/>
</p>

```
$ git update-index --add --chmod=+x gradlew
```

윈도우 환경에서 파일 생성 시 기본 권한이 644로 되어있어, 실행 권한이 없어 다음과 같은 에러가 발생하는데, 다음 명령어로 실행 권한을 부여합니다

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409122-24bab85e-518f-4e13-8c98-398d53452c3e.png" width="50%" height="50%"/>
</p>

또한 해당 문제를 해결하기 위해 openjdk 오라클 버전 이미지를 사용해줍니다.

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409143-c06c9d6e-4e75-4896-8cb3-6cff6328d61a.png" width="80%" height="80%"/>
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409187-8453ca4b-3c9d-4f19-b111-e07ba13f4262.png" width="80%" height="80%"/>
</p>

빌드에 성공한 결과입니다. 각자 작업한 코드를 새로 만들어진 브랜치에 올라가면 빌드 과정이 수행되고 ./gradlew build 명령어에는 테스트 과정도 포함되어 빌드와 테스트가 통과된 코드만 MR을 올릴 예정입니다. 테스트 단계에서는 코드 스타일, 코드 커버리지 등을 검증할 예정입니다.

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409211-35fb4a05-bbe7-43ad-95b3-87dc289200e6.png" width="70%" height="70%"/>
</p>

 gitlab-ci.yml 의 각 단계를 통과하지 못한 코드는 MR을 올려도 Merge가 불가능한 것을 알 수 있습니다.

<br>

## 테스트

테스트 단계에서는 Junit을 통한 유닛테스트와 service 계층의 커버리지 적용을 한 jacoco를 통하여 검증하였습니다. 테스트 단계를 총 2개의 job으로 나누어 진행하였습니다.

```yml
test:
  stage: test
  image: openjdk:17-oracle
  tags:
    - weat
  before_script:
    - microdnf install findutils
    - echo "$APPLICATION_INFO" > "src/main/resources/application.yml"
  script:
    - ./gradlew test
  coverage: '/    - Instruction Coverage: ([0-9.]+)%/'
  artifacts:
    paths:
      - build/reports/jacoco/test/jacoco*.xml
    reports:
      junit: build/test-results/test/**/TEST-*.xml

coverage:
  stage: visualize
  image: registry.gitlab.com/haynes/jacoco2cobertura:1.0.7
  tags:
    - weat
  script:
    - python /opt/cover2cover.py build/reports/jacoco/test/jacoco*.xml $CI_PROJECT_DIR/src/main/java/ > build/cobertura.xml
  needs: ["test"]
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: build/cobertura.xml

```

우선 테스트 job입니다. 빌드 결과물을 가지고 테스트를 진행하고 Junit에서 생성하는 테스트 결과 파일을 넘겨줍니다.

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409323-587a8e51-adeb-4477-8c23-b23d861551cb.png" width="70%" height="70%"/>
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409337-1f15fb9a-d02b-4508-9b3f-b486f6038887.png" width="50%" height="50%"/>
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409349-f8c6926d-aeb4-46b3-ae40-376490fa9a7a.png" width="50%" height="50%"/>
</p>

또한 테스트 진행 시 커버리지가 측정되고 결과를 다음과 같이 콘솔창에 찍어주는데, Instruction Coverage를 정규식으로 추출하여 넘겨주면

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409370-33918d98-f2fd-4a03-b8fa-4b6f457a45c1.png" width="30%" height="30%"/>
</p>

다음과 같이 커버리지를 시각적으로 확인할 수 있습니다.

<br>

## 패키징

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409400-89980a5c-13a9-45b4-b4ee-a433a5318ddc.png" width="70%" height="70%"/>
</p>

테스트를 통과하고 빌드 단계에서 `artifacts` 로 넘어온 `.jar` 파일을 도커 이미지로 빌드하여 사설 레지스트리인 GItlab Container Registry에 넘겨줍니다. 해당 이미지는 배포 단계에서 VM서버에 컨테이너로 배포할 때 사용됩니다.

```yml
package:
  stage: package
  tags:
    - weat
  services:
    - docker:20.10.23-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER_NAME -p $CI_REGISTRY_TOKEN $CI_REGISTRY
  script:
    - docker build -t $CI_REGISTRY/mentee/mentee_2023.01/team/weat/gcell-api-server .
    - docker push $CI_REGISTRY/mentee/mentee_2023.01/team/weat/gcell-api-server
  only:
    - main
```

<br>

## 배포

사설 레지스트리로 올라간 이미지를 서버에 배포하는 방법에는 대략 3가지를 고려해보았습니다.

**SSH**

컨테이너 내부에서 SSH통신을 통하여 서버에 접속하여 직접 명령어 혹은 스크립트 파일을 통해 수행하는 방식입니다. 공개키를 받아야 하는 등 과정이 다소 복잡하여 이 방식을 사용하지 않았습니다. 추후에 CICD가 돌아가는 서버와 실제 배포해야 하는 서버가 다르다면 사용할 예정입니다.

**DinD**

깃랩 러너에서 단계별로 도커 컨테이너가 생성되고 죽고를 반복하기 때문에, 해당 컨테이너 안에서 도커를 실행하면 스테이지가 끝나고 실행한 도커가 사라지기 때문에 사용이 어렵습니다.

**DooD**

소켓 바인딩을 통하여 호스트의 시스템에서 도커를 실행시키는 방법입니다. 현재 단일 호스트에서 돌아가기 때문에 `SSH`를 사용하지 않아도 배포 단계에서 DooD 방법을 통해 쉽게 배포할 수 있습니다.

`DooD` 방식을 사용하기 위해서는 `gitlab runner`의 권한을 부여하고 소켓을 바인딩해야 합니다. 따라서 다음과 같이 설정하였습니다.

```conf
  [runners.docker]
    tls_verify = false
    image = "docker:20.10.23"
    privileged = true
    disable_entrypoint_overwrite = false
    oom_kill_disable = false
    disable_cache = false
    volumes = ["/var/run/docker.sock:/var/run/docker.sock", "/cache"]
    shm_size = 0
```

하지만 해당 설정은 컨테이너가 호스트 데몬에 대한 권한을 갖게하니 보안에 유의해야합니다.

설정이 끝났으니, 배포 단계 스크립트를 만들어 실행해보겠습니다.

```yml
deploy:
  stage: deploy
  tags:
    - weat
  services:
    - docker:20.10.23-dind
  before_script:
    - docker login 
  script:
    - docker ps -a
    - docker-compose -f $API_DOCKER_COMPOSE down
    - docker-compose -f $API_DOCKER_COMPOSE up -d 
    - docker ps -a
  after_script:
    - docker logout
```

<p align="center">
<img src="https://user-images.githubusercontent.com/84563221/228409611-90afe2b1-e6dd-403d-8a32-c528b492ff3c.png" width="70%" height="70%"/>
</p>

배포단계까지 거쳐 모든 단계가 완료되었습니다. 도커로 `CICD 파이프라인`을 구성하며 컨테이너를 더욱 이해할 수 있었고, 팀의 컨벤션을 기준으로 CI를 진행하여 팀의 생산성에 기여하고 CD를 통해 휴먼에러를 방지할 수 있었습니다.

