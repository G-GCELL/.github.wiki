<br/>

> :bulb: **150만 건의 데이터를 동시에 처리하기**

<br/>

_GCELL_ 의 핵심 기능 중 하나 인 **대용량의 데이터를 기반으로 엑셀 파일을 생성**하는 과정에서,

**동시에 여러 사용자의 요청**을 통해 데이터들을 다룰 수 있는 방법에 대해서 알아보겠습니다.

<br/>

---

### 도메인

<br/><br/>

우선 테이블로 생성되고 150만 건의 데이터가 들어갈 학생 엔티티를 정의하였습니다.

```java
@NoArgsConstructor
@Getter
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private int grade;

    public Student(String name, int grade) {
        this.name = name;
        this.grade = grade;
    }
}
```
<br/>

1개의 _Long_ 과 1개의 _String,_ 1개의 _Integer_ 로 구성된 엔티티입니다.

<br/>

테스트를 위해 실제 1,500,000건의 데이터를 mysql db에 넣고 해당 데이터를 기반으로

테스트들을 수행하였습니다.

<br/>

```java
@Rollback(value = false)
@Test
void init() {
    ArrayList<Student> students = new ArrayList<>();
    for (int i = 0; i < 1500000; i++) {
        students.add(new Student("student", i));
    }
    students.stream()
            .parallel()
            .forEach(student -> {
                studentRepository.save(student);
            });
}
```
<br/>

![image](https://user-images.githubusercontent.com/55526071/228412227-088bde5f-b606-4e9b-989a-bcac5c68fe13.png)

---

### 1. JPA Repository 사용하기

<br/><br/>

우선 기본적인 **JPA Repository**의 `findAll()` 메서드를 통해 데이터를 다뤄보았습니다. 

<br/>

이론 상 150만 개의 학생 객체는 약 **30,000,000 (학생 객체 하나 당 20Byte) 바이트**이고,

JVM의 기본 힙 크기를 확인한 결과 약 **256,000,000 바이트** 이므로

![image](https://user-images.githubusercontent.com/55526071/228412248-89d3a1ea-65f4-4c55-a60f-29415456e6a7.png)

**최대 8개의 스레드**를 감당할 것으로 예상하였습니다.

<br/><br/>

- 테스트 코드

```java
public interface StudentRepository extends JpaRepository<Student, Long> {
}
```

```java
public void readList() throws InterruptedException {
    int count = 0;
    List<Student> students = studentRepository.findAll();
    for (Student student : students) {
        String name = student.getName();
        count++;
        entityManager.detach(student);
    }
    System.out.println("done:: " + count);
}
```

```java
@Test
void multiThreadTest() throws InterruptedException {
    int threadCount = 1;
    ExecutorService executorService = Executors.newFixedThreadPool(threadCount);
    CountDownLatch countDownLatch = new CountDownLatch(threadCount);

    for (int i = 1; i <= threadCount; i++) {
        executorService.execute(() -> {
            try {
                studentService.readList();
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                countDownLatch.countDown();
            }
        });
    }
    countDownLatch.await();
}
```

<br/>

우선 하나의 스레드만 생성하여 테스트를 수행하였습니다.

![image](https://user-images.githubusercontent.com/55526071/228412284-5c4fefc7-3444-4f20-9f89-9eaf910399f7.png)
예상대로 문제 없이 수행되는 것을 확인하였습니다. 

<br/>

이어서 스레드의 개수를 늘려서,

**동시에 다량의 데이터**를 가져오도록 설정하여 테스트를 수행하였습니다.

<br/><br/>

```java
@Test
void parallelCheckWithList() throws InterruptedException {
    int threadCount = 5;
		// int threadCount = 6;
    ExecutorService executorService = Executors.newFixedThreadPool(threadCount);
    CountDownLatch countDownLatch = new CountDownLatch(threadCount);

    for (int i = 1; i <= threadCount; i++) {
        executorService.execute(() -> {
            try {
                studentService.travelWithList();
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                countDownLatch.countDown();
            }
        });
    }
    countDownLatch.await();
}
```

<br/>

동시에 **5개**의 스레드 까지는 통과했지만 **6개**부터는 _OutOfMemory Exception_ 이 발생하였음을

확인하였습니다.

<br/>

![image](https://user-images.githubusercontent.com/55526071/228412306-efdb99e9-648f-4a48-963e-48b1b85318b6.png)

- **영속성 컨텍스트 및 다른 메모리를 쓰는 작업**으로 인해 예상보다 적은 스레드만 수행

<br/><br/>

기본적으로 `findAll()` 메서드를 사용하여 데이터를 가져오면 **전부 메모리에 올리고** 순차적으로

처리하기 때문에 메모리가 초과됩니다.

<br/>

이를 방지하기 위해 데이터를 **Stream** 형식으로 처리하는 방법을 찾아보았습니다.

<br/>

---

### 2. Jpa Repository (Stream) 사용하기

<br/><br/>

다량의 데이터를 한번에 메모리에 올리지 않고 스트림으로 처리하기 위해 **Jpa**에서 제공하는

**stream 리턴 활용 기능**을 사용하여 테스트를 수행해 보았습니다.

<br/>

[Spring Data JPA - Reference Documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.query-streaming)

<br/>

:loud_sound: **데이터 베이스 연결 최대 대기 시간은 3분으로 설정**

![image](https://user-images.githubusercontent.com/55526071/228412334-3b3c20be-6b05-4593-9b62-a88e0a169c97.png)

<br/>

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    @Query("select s from Student s")
    Stream<Student> findAllWithStream();
}
```

```java
public void travelWithStream() {
    Stream<Student> students = studentRepository.findAllWithStream();
    students.forEach(student -> {
        String name = student.getName();
        entityManager.detach(student);
    });
    System.out.println("done!");
}
```
<br/>

역시 1개의 스레드부터 수행하여 문제 없이 통과하는 것을 확인하였습니다.

![image](https://user-images.githubusercontent.com/55526071/228412355-4eada56c-d9fb-4608-82b5-26d98a4069e5.png)

<br/><br/>

**이어서 스레드를 늘리며 수행하였습니다.**

- 50개

![image](https://user-images.githubusercontent.com/55526071/228412379-ca22f3d5-368c-469a-933a-113699e69008.png)

- 100개

![image](https://user-images.githubusercontent.com/55526071/228412397-1f3f16fc-dde2-413a-9b85-35d4e1f1f76c.png)

- 150개

![image](https://user-images.githubusercontent.com/55526071/228412419-5a150100-1c90-41b7-b63c-a945cd2869b0.png)
**150개**의 스레드를 수행하였을 때 **데이터베이스 커넥션 타임 아웃**이 발생하였고,

메세지를 세어 본 결과 **112개의 스레드 까지만 정상 수행**된 것을 확인하였습니다.

---

### Jdbc 사용하기

<br/><br/>

더 좋은 성능을 위해 더 낮은 추상화 단계(Jdbc)에서 데이터베이스에

**stream 형태로** 요청하여 처리하는 방법으로 테스트를 진행하기로 하였습니다.

```java
public void readJdbc() {
    int count = 0;
    try {
        Class.forName("com.mysql.cj.jdbc.Driver");
        Connection conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/excel", ${user}, ${password});

        Statement statement = conn.createStatement();
        statement.setFetchSize(Integer.MIN_VALUE);
        ResultSet resultSet = statement.executeQuery("SELECT * FROM STUDENT");

        while (resultSet.next()) {
            count++;
            String name = resultSet.getString("name");
        }
        resultSet.close();
        statement.close();
        conn.close();
    } catch (Exception e) {
        e.printStackTrace();
    }
    System.out.println("done: " + count);
}
```
<br/>

데이터 베이스의 연결 설정을 세팅한 후,

**jdbc**의 `fetchsize` 를 음수로 설정하여 데이터베이스에 결과 집합을 **stream 형태로** 요청하도록 하였습니다.

```java
spring:
  datasource:
    hikari:
      connection-timeout: 180000
```
<br/>

이번 테스트 역시,

사용자가 최대 3분 정도는 대기할 수 있도록 **커넥션 타임 아웃을 3분으로 설정**하였습니다.

<br/><br/>

**Jpa가 실패했던 150개부터 테스트를 진행하였습니다.**

- 150개

![image](https://user-images.githubusercontent.com/55526071/228412452-75a6cee0-0309-4bfc-b4a3-1982f9276068.png)

- 300개

![image](https://user-images.githubusercontent.com/55526071/228412473-0492bd33-31c1-4c3c-af08-3ee94f210428.png)

- 400개

![image](https://user-images.githubusercontent.com/55526071/228412488-24d643b7-391c-4bd3-9cb4-1808a878d7a0.png)
jdbc의 경우, 최대 378개의 스레드 까지 견딜 수 있음을 확인하였습니다.

<br/><br/>

#### :pencil2: Jdbc를 직접 사용하는 방식이 Jpa보다 더 많은 스레드를 처리할 수 있는 이유

<br/>

- **영속성 컨텍스트**를 사용하지 않기 때문에 Jpa에서 객체 로드 및 각각 `detach` 등의 동작에서 필요한 자원이 절약됨

- Jpa는 **쿼리(메서드 -> jpql -> SQL)를 변환하는 과정**이 필요하기 때문에 추가적인 자원이 요구됨

<br/>

---

### 🔑 결론

<br/><br/>

성능은 **직접 Jdbc**를 사용하는 방법이 **Jpa**를 사용하는 방법보다 **약 3.375배 많은 스레드를 처리함**을 보였습니다.

<br/>

결론적으로,

**Jdbc**를 직접 활용하여 스트림 형식의 데이터를 처리하는 방법이 **제일 직접적이며 효율적**이였지만,

동적 쿼리를 작성하기 위해 조금 복잡한 로직이 요구된다는 점이 있습니다.

<br/>

또한, **커넥션 타임아웃** 외에도 **~~데이터 베이스의 커넥션 풀 개수~~** 등의 여러 조건을 부합하여

실제 요청의 개수에 따라 최적으로 동작할 수 있도록 설정하는 것이 중요하겠습니다.

<br/>

---

### 🔎 추가 실험 및 결과

<br/><br/>

#### 커넥션 풀 관련 실험

<br/>

데이터베이스 커넥션 풀을 늘리면 default 메모리가 더 요구되긴 하지만 보다 나은 성능을 보일 것이라고 예측 하였기 때문에,

실제로 커넥션 풀을 다르게 했을 때 결과를 측정하였습니다.

<br/>

**테스트 환경 [timeout=180second, threadCount=500\]**

<br/><br/>

- **default 스레드 풀(10개) = 395개 스레드 감당**

![image](https://user-images.githubusercontent.com/55526071/228412514-7ca885c0-7d40-4e09-aeae-011ef5ebf8d9.png)

- **스레드 풀 20개 = 380개 스레드 감당**

```
    hikari:
      connection-timeout: 180000
      maximum-pool-size: 20
```

![pool_result2](https://user-images.githubusercontent.com/55526071/215928514-8eac35dc-7f31-4dc1-9070-11413f92ee47.PNG)

- **스레드 풀 30개 = 382개 스레드 감당**

```
    hikari:
      connection-timeout: 180000
      maximum-pool-size: 30
```

![image](https://user-images.githubusercontent.com/55526071/228412562-4437487b-e9fd-4748-8071-a596bae40be0.png)

<br/><br/>

#### 예상과 다르게,

커넥션 풀을 늘린다고 해서 제한 시간 내에 **더욱 많은 스레드를 처리할 수 있는 것은 아님**을 확인하였습니다.

<br/>

#### 그 이유는?

- 동시에 많은 커넥션을 통해 많은 스레드를 처리할 수 있어도 **컨텍스트 스위치가 많아지기 때문**에 총 사용 시간은 큰 차이가 없음

- 즉, 하나의 커넥션을 잡고 수행되는 시간이 컨텍스트 스위치의 증가에 의해 발생되는 시간 지연보다 **큰 Task**가 수행될 때, 
  커넥션 풀을 늘리는 것이 의미가 있음

<br/><br/>
