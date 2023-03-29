## 1. AOP 정의

**AOP**는 Aspect-Oriented Programming의 약자로 관점 지향 프로그래밍이라고도 불린다.

애플리케이션에서 사용되는 비즈니스 로직은 **핵심 기능**과 **부가 기능**으로 나눌 수 있다. 

- **핵심 기능** :  해당 객체가 제공하는 고유의 기능
- **부가 기능** : 핵심 기능을 보조하기 위해 제공되는 기능 (로그 추적 로직, 트랜잭션 기능..)

이 중 공통된 부가 기능들을 **횡단 관심사(Cross Cutting Concerns)** 라고 하며, 이러한 횡단 관심사들을 재사용할 수 있도록 **모듈화** 하는 프로그래밍 방식이 **AOP**이다.

![image](https://user-images.githubusercontent.com/75138553/228408509-85d92f46-1742-4337-b3fd-b8f931e3ebc8.png)

AOP는 중복되는 코드 제거, 효율적인 유지보수, 높은 생산성, 재활용성 극대화, 변화 수용이 용이하다는 장점들이 있다.

**AOP**는 **OOP**를 대체하기  위한 것이 아니라 횡단 관심사를 깔끔하게 처리하기 어려운 OOP의 부족한 부분을 보조하는 목적으로 개발되었다. 

### Weaving

AOP에서 **Weaving**은 비즈니스 로직의 핵심 기능 코드와 부가 기능 코드를 연결하는 과정을 말한다.이 과정에서 핵심 기능 코드와 부가 기능 코드가 결합되어 실행 가능한 완전한 코드가 생성된다.

Weaving에는 대표적으로 **Compile-time** 방식, **Load-time** 방식, **Run-time** 방식이 존재한다.

- **Compile-time Weaving**  

![image](https://user-images.githubusercontent.com/75138553/228408553-9a961549-35e1-4e3c-8b61-fc6ad66f70db.png)

.java 소스 파일을 컴파일러를 통해 .class 로 컴파일하는 시점에 부가기능을 추가하는 방식이다. Weaving을 위해 기존 컴파일러가 아닌 전용 컴파일러를 사용해야한다.

- **Load-time Weaving**  

![image](https://user-images.githubusercontent.com/75138553/228408590-1837a17f-b021-49f6-8e81-b8d8ee0f8671.png)

클래스 로더를 통해 클래스가 JVM에 로딩되는 시점에 클래스의 바이트 코드를 조작하여 부가 기능을 추가하는 방식이다. 자바를 실행할 때 특별한 옵션( java -javaagent )을 통해 클래스 로더 조작기를 지정해야 한다.

- **Run-time weaving**  

![image](https://user-images.githubusercontent.com/75138553/228408605-de4c5239-6773-49e0-b9aa-dfb7839e01bc.png)

런타임 시점, 즉 자바의 메인 ( main ) 메서드가 이미 실행된 이후에 자바 언어가 제공하는 범위 안에서 부가 기능을 적용하는 방식을 의미한다. 보통 Proxy를 통해 부가 기능을 적용하여 실제 대상 코드가 그대로 유지되지만, 메서드 실행에 대한 Join Point만 지원한다.

|  | Compile-time | Load-time | Run-time |
| --- | --- | --- | --- |
| 장점 | - 실행 속도가 빠름. | - 소스코드를 변경하지 않고 적용 가능. | - 설정이 쉬움. |
| 단점 | - 설정이 복잡함.             - Compile시 영향이 있는외부 Plugin과 충돌 발생 | - 설정이 복잡함 | - 메서드 실행에 대한 JoinPoint만 지원<br>- private 메소드 적용 불가. |

## 2. AOP Framework

대표적으로 AOP를 구현하기 위해 많이 사용하는 Framework로 **AspectJ**와 **Spring AOP**가 있다.

### 1) AspectJ

- Java 언어에서 AOP 기능을 제공하기 위한 가장 대표적인 Framework.
- Compile-time Weaving과 Load-Time Weaving을 지원.
- Java 환경에서 완전한 AOP를 제공하는 것을 목적으로 만들어졌다.

### 2) Spring AOP

- Spring 환경에서 AOP를 구현하기 위해 사용되는 Framework.
- Run-time Weaving을 지원.
- Spring 환경에서 간단한 AOP를 구현하는 것을 목적으로 만들어졌다.

|  | AspectJ | Spring AOP |
| --- | --- | --- |
| 구현 | 추가적인 도구가 필요함 | 순수한 Java 언어로만 구현됨 |
| 설정 | 복잡한 설정이 추가적으로 필요 | 간단한 설정만으로 사용 가능 |
| Weaving | Compile-time, Load-Time 지원 | Run-time 지원 |
| 적용 위치 | 코드상 대부분의 위치에 적용 가능 | method 실행 시점만 적용 가능 |
| 적용 대상 | 모든 객체를 대상으로 적용 가능 | Spring Bean에만 적용 가능 |
| 방식 | 어플리케이션 실행 전 코드에서 Weaving됨 | 어플리케이션 실행 후 Proxy 기반으로 Weaving됨 |
| 성능 | Spring AOP에 비해 좋은 성능 | AspectJ에 비해 성능이 낮음 |
| 난이도 | 상당히 복잡하고 어려움 | 상대적으로 적용하기 쉬움 |

## 3. Proxy Pattern

Proxy Pattern은 객체 지향 디자인 패턴 중 하나로, 객체 간의 상호 작용에서 대리자 역할을 수행하는 클래스를 도입하여 객체의 접근을 제어하거나 객체의 동작을 제어하는 패턴이다. 

Proxy Pattern은 일반적으로 실제 객체의 Proxy 객체를 만들어 사용하며, Proxy 객체는 실제 객체와 같은 인터페이스를 가지고 있다. 이를 통해 클라이언트는 실제 객체 대신에 Proxy 객체를 사용하여, 실제 객체의 동작을 제어할 수 있다.

![image](https://user-images.githubusercontent.com/75138553/228408639-f10c3ae4-aac4-4a66-81aa-0cdaba9a051d.png)

Spring AOP 에서는 실제 핵심 기능을 가진 Target 객체에 대한 Proxy 객체를 만들어 핵심 기능과 부가 기능을 연결하는 방식으로 AOP를 구현하고 있다.

### Java 동적 Proxy

일반적인 Proxy 패턴을 사용하여 부가 기능을 연결할 경우 Target 객체마다 Proxy 객체를 모두 만들어줘야한다는 단점이 존재한다. 그래서 Java 언어에서는 동적으로 Proxy 객체를 생성할 수 있는 여러가지 방법을 제공해준다. 해당 방식에는 **JDK 동적 프록시** 방법과 **CGLIB** 방법이 존재한다.

![image](https://user-images.githubusercontent.com/75138553/228408661-e6774ba4-68c3-4452-a161-66e7e53de4f8.png)

- **JDK 동적 프록시**

JDK 동적 프록시는 자바에서 제공하는 기능으로, 프록시 객체를 생성하기 위해 Java Reflection API의 Proxy 클래스를 사용한다. JDK 동적 프록시는 인터페이스를 구현하는 클래스에 대한 Proxy 객체를 생성할 수 있으며, 생성된 Proxy 객체는 원본 객체와 동일한 인터페이스를 구현한다. Proxy 객체가 호출되면 실제로는 Proxy 객체 안에서 원본 객체의 메서드가 호출된다. JDK 동적 프록시는 인터페이스를 구현하는 클래스에 대해서만 동작하므로, 인터페이스를 구현하지 않은 클래스의 프록시 객체를 생성할 수 없다는 단점이 있다.

- **CGLIB 동적 프록시**

CGLIB는 Java의 코드 생성 라이브러리로, JDK 동적 프록시와 달리 인터페이스를 구현하지 않은 클래스의 Proxy 객체를 생성할 수 있다. CGLIB는 원본 객체를 상속받은 클래스를 생성하고, 이를 Proxy 객체로 사용한다. 이렇게 생성된 Proxy 객체는 원본 객체와 같은 이름과 메서드를 가지고 있지만, 메서드를 호출할 때는 먼저 프록시 객체의 메서드가 호출되며, 이 메서드에서 원본 객체의 메서드를 호출한다. CGLIB는 원본 객체가 final 클래스나 final 메서드를 가지고 있을 때에는 프록시 객체를 생성할 수 없다는 단점이 있다.

JDK 동적 프록시와 CGLIB는 각각의 특성에 따라 다른 상황에서 사용된다. 인터페이스를 구현한 클래스에 대한 Proxy 객체를 생성해야 할 때는 JDK 동적 프록시를 사용하고, 인터페이스를 구현하지 않은 클래스의 프록시 객체를 생성해야 할 때는 CGLIB를 사용한다.

## 4. Spring AOP 핵심 기술
Spring AOP에서는 Bean으로 등록된 객체들 중 사용자가 지정한 Advisor(Advice + Point-cut) 에 따라 **Spring Proxy Factory**를 통해 Target에 대한 Proxy 객체를 생성하고 해당 객체를 **Bean Post Processor**를 통해 이미 등록된 Bean 객체와 교체하는 방식으로 AOP 를 구현한다.

![image](https://user-images.githubusercontent.com/75138553/228408696-4185a402-1c4f-479a-b13d-be060d95e2a8.png)

- **Spring Proxy Factory**

Spring AOP에서는 동적으로 Proxy 객체를 생성하여 핵심 기능에 부가 기능을 연결합니다. 이를 위해 Spring에서는 Target 객체의 인터페이스가 존재할 경우 JDK 동적 프록시 방식으로 Proxy 객체를 생성하고, 인터페이스가 없을 경우 CGLIB로 Proxy 객체를 생성할 수 있도록 Proxy Factory를 제공합니다.

> Spring Boot 2.0 버전부터는 기본적으로 CGLIB만 사용하여 Proxy 객체를 생성하고 있다.
>

![image](https://user-images.githubusercontent.com/75138553/228408710-362d6e77-3bc0-42e7-a7ff-ab42b6afd946.png)

- **Bean Post Processor**

Bean Post Processor는 Spring이 Bean Container에 등록할 목적으로 생성한 객체를 등록하기 직전에 조작하고 싶을 때 사용하는 기능이다. Bean Post Processor를 통해 Bean Container에 등록되는 Bean 객체를 조작할 수도 있고, 완전히 다른 객체로 교체하는 것도 가능하다.

![image](https://user-images.githubusercontent.com/75138553/228408736-0a45babe-3ab8-44e0-9d65-f02c034f29de.png)
Spring AOP에서는 사용자가 Target 객체를 Bean으로 등록하면 Bean Post Processor를 통해 실제 Target 객체 대신 부가 기능이 추가된 Proxy 객체로 교체하여 AOP를 구현한다. 

## 5. 용어 정리

### **Advice**

- 부가 기능을 의미
- 특정 Join-point에서 Aspect에 의해 취해지는 조치
- Around(주변), Before(전), After(후)와 같은 다양한 종류의 Advice가 있음

### **Aspect**

- Advice + Point-cut을 모듈화 한 것
- 여러 Advice와 Point-cut이 함께 존재

### **Target**

- Advice를 받는 객체
- Point-cut으로 결정

### **Weaving**

- Point-cut으로 결정한 Target의 Join-point에 Advice를 적용하는 것
- Weaving을 통해 핵심 기능 코드에 영향을 주지 않고 부가 기능을 추가 할 수 있음
- AOP 적용을 위해 Aspect를 객체에 연결한 상태

### **Join-point**

- Advice가 적용될 수 있는 위치, 메소드 실행, 생성자 호출, 필드 값 접근, static 메서드 접근 같은 프로그램 실행 중 지점
- Join-point 는 추상적인 개념으로, AOP를 적용할 수 있는 모든 지점이라 생각하면 된다.
- Spring AOP는 Proxy 방식을 사용하므로 Join-point 는 항상 메소드 실행 지점으로 제한된다.

### **Point-cut**

- Join-point 중에서 Advice 가 적용될 위치를 선별하는 기능
- 주로 AspectJ 표현식을 사용해서 지정
- Proxy를 사용하는 Spring AOP는 메서드 실행 지점만 Point-cut 으로 선별 가능

### **Advisor**

- 하나의 Advice 와 하나의 Point-cut 으로 구성
- Spring AOP 에서만 사용되는 특별한 용어

### 참고자료
[스프링 핵심 원리 - 고급편 - 인프런 | 강의](https://www.inflearn.com/course/스프링-핵심-원리-고급편)  
[Comparing Spring AOP and AspectJ | Baeldung](https://www.baeldung.com/spring-aop-vs-aspectj)