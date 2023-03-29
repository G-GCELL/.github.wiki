## 문제
Spring Boot 프로젝트를 생성하고 이전에 Toby가 공유한 [JaCoCo Gradle 설정 레퍼런스](https://techblog.woowahan.com/2661/)를 참고하여 JaCoCo를 추가했지만, 테스트를 돌려보니 test와 testClasses UP-TO-DATE Task에서 다음과 같은 엄청난 양의 에러 메시지가 발생했습니다.

![image](/uploads/735451c1d628f3c435f99793b2aaec9e/image.png)

78개의 에러가 발생하여 모든 에러 메시지를 확인하진 못했지만, **Unsupported class file major version 61** 에러 메시지를 공통적으로 확인할 수 있었습니다.

![image](/uploads/2c8027cdc781b0021140995ed270ddc5/image.png)

## 원인
> `Unsupported class file major version 61`

해당 에러 메시지는 로드 하려고 시도하고 있는 클래스 파일이 자바 17 혹은 그 이상의 버전에서 컴파일이 되었으며, 자바 17 이상에서만 사용 될 수 있을 때 발생한다고 합니다.

검색을 해보니 보통 **Gradle과 JDK 버전이 맞지 않아 발생하는 에러**라고 하며, 대부분 JDK 11로 다운그레이드 하여 해결하는 걸 확인했습니다.

그러나 이번 프로젝트에서 JDK 17을 사용하기로 해서 위와 같은 방법으로 해결할 수 없었고, 현재 프로젝트의 Gradle 버전은 7.6으로 Gradle과 JDK 버전의 호환 문제가 아니였습니다.

그래서 참고한 레퍼런스가 약 3년 전의 글인 것으로 보아, **JaCoCo 버전과의 호환 문제**를 추측해보았습니다.

JaCoCo 공식 문서에서 제가 사용한 **0.8.5 버전은 Java 13, 실험적으로 14 버전까지만 지원**하기 때문에 JDK 17과 호환되지 않는 것을 확인했습니다.

![image](/uploads/887ac16550536dc48faa606f6551a043/image.png)

## 해결
다음과 같이 0.8.8 버전부터 공식적으로 Java 17 버전을 지원하는 것을 알게 되었고, JaCoCo 버전을 0.8.8 버전으로 변경하여 테스트를 실행해 보았습니다.

![image](/uploads/cfd616a2bacd967e83decf771fbdc53c/image.png)

테스트가 문제 없이 실행되고, JaCoCo 레포트와 커버리지 측정이 잘 수행됩니다.

![image](/uploads/d4416fdd0d6f71ac65c3af33f57aa8b8/image.png)
![image](/uploads/77a8860f33c7966e924e8aa34cfe90f7/image.png)

## 레퍼런스
https://www.jacoco.org/jacoco/trunk/doc/changes.html

https://shanepark.tistory.com/402

@Aiden @Endo @Tobi 