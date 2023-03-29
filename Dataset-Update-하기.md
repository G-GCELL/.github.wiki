<br/>

## 🚦 엑셀 서버 데이터셋이 업데이트가 이뤄지는 과정


### 목차

- **데이터셋 업데이트 작업**

- **업데이트 작업 수행 과정**

- **최적화**

<br/>

---

### ✒ 데이터셋 업데이트 작업

<br/><br/>


데이터셋 업데이트 작업은 크게 **2가지**로 구성됩니다.

1. `TargetDelete` 기존 데이터셋에 존재하는 데이터들 중 **yyyy년 mm월 데이터를 삭제**(`start_date` 기준)

2. `FileLocalte` 반영 대상 **csv**파일을 **Parsing**하여 데이터셋에 추가

<br/>

#### 왜 upsert(insert + update)를 하지 않는가?

> 새로 들어오는 csv파일 내에는 **PK가 포함되지 않기 때문**입니다.<br/>
>
> 따라서 삭제 대상 연월 데이터를 삭제하고 업데이트 된 데이터를 추가하는 방식으로 작업이 진행됩니다.

<br/><br/>

위 작업은 **하나의 트랜잭션 내에서 수행**됩니다.

따라서 해당 작업이 효율적으로 수행되려면 아래와 같은 조건이 충족되어야 합니다

- [x] 멀티 인스턴스 WAS 중 **하나의 WAS만 수행**되어야 함

- [x] **한 번에 하나**의 작업만 수행해야 함

- [x] **가용성**이 보장되고, 작업의 **유실이 없어**야 함

<br/>

위 조건을 충족하기 위해 **RabbitMQ의 SAC(Single Active Consumer)** 를 활용하였으며,

이는 다음 목차에 자세하게 기술하였습니다.

<br/>

---

### 🗳 업데이트 작업 수행 과정

<br/><br/>


**csv**파일 크기가 **1GB**가 초과되는 경우도 있으므로,

한 번에 메모리에 올려서 처리할 수 없습니다. 

그러므로 스토리지 서버를 통해 **API**서버에서 **Excecl**서버로 전달하는 방식으로 구현하였습니다.

<br/>

1. `POST /api/dataset` 방식으로 **csv**파일과 삭제 대상 연월(`YearMonth`)을 전달합니다.

![image](https://user-images.githubusercontent.com/55526071/228413646-5b55c9bd-ff5c-4c1c-b2a3-30e920e840c5.png)

2. **API**서버는 스토리지 서버로 **csv**파일을 전송하고 이름과 삭제 연월을 메세지로 **Excel**서버로 전송합니다.
- 위 과정에서 파일 이름에 현재 일월 시간을 추가합니다(`yyMMdd-HHmmss_{fileName}`) 

<br/>

3. **Excel**서버는 스토리지 서버로부터 **csv**파일을 임시 파일로 복사하고, 해당 파일을 읽으며 **DB**에 반영합니다.

<br/>

위 과정에서 중요한 부분은 **Excel Server로 메세지가 전달되는 부분이 SAC로 구현** 되어 있다는 것입니다.

<br/>

#### SAC란?

**Single Active Consumer**의 줄임으로,

여러 인스턴스 중 **하나의 컨슈머에게만 메세지를 전송**하는 방식입니다.

![image](https://user-images.githubusercontent.com/55526071/228413680-941fb894-f9c3-4f3b-a516-0e6fb811c6bf.png)

또한 통신하는 하나의 **컨슈머가 장애 상태**일 경우,

**대기하고 있는 다른 컨슈머에게 메세지를 전송**하는 방식으로 동작합니다.

![image](https://user-images.githubusercontent.com/55526071/228413700-1589d9af-be36-4736-81f4-1400a0f2b8ad.png)

따라서 SAC 방식에 **메세지 처리 단위를 1개로 지정**함으로써 위에 명시한

`업데이트에 필요한 3가지 조건`을 충족시킬 수 있게 됩니다.

<br/>

> **멀티 인스턴스 WAS 중 하나의 WAS만 수행되어야 함**

- **Single Active Consumer** 설정으로 인해 하나의 인스턴스가 수행될 때 다른 인스턴스는 작업 메세지를 가져가지 못함

<br/>

> **한 번에 하나의 작업만 수행해야 함**

- 업데이트 작업 컨슈머의 **Prefetch 개수를 1로 설정**하여, **한 번에 하나의 메세지만 처리**하도록 지정됨

<br/>

> **가용성이 보장되고, 작업의 유실이 없어야 함**

- 업데이트 작업을 수행하는 도중 API를 호출하면 **작업 큐에 대기**함으로서 **실행 순서가 보장** 됨

- 업데이트 작업을 수행하는 도중 인스턴스가 다운되면, **NAK메세지를 통해 다른 인스턴스가 해당 작업을 수행**함

- 모든 인스턴스가 다운되면, **작업 메세지가 큐에 대기**하게 되고 **복구 시 정상적으로 전달** 됨

<br/>

#### 데이터 작업이 완료되면?

- 로그를 통해 걸린 시간과 완료 여부를 확인할 수 있음

![image](https://user-images.githubusercontent.com/55526071/228413734-c595bc9a-7c93-4100-9a83-2cdcb7d1a334.png)

---

### 📈 최적화

<br/><br/>


- 직접 **connection**을 호출하고, `auto commit`을 끔으로써 **Transaction** 지정 및 `insert` 속도를 향상시킴.

```java
private Connection startTransaction() throws SQLException {
	TransactionSynchronizationManager.initSynchronization();
	Connection connection = DataSourceUtils.getConnection(dataSource);
	connection.setAutoCommit(false);
	return connection;
}
```

<br/>

- `inputStreamReader` + `BufferReader` 조합을 통해 Csv file I/O 속도를 향상 시킴

```java
try (FileInputStream fileInputStream = new FileInputStream(csvFile)) {
	excelDataJdbcRepository.deleteWithYearMonth(deleteTarget);
	InputStreamReader inputStreamReader = new InputStreamReader(fileInputStream, "UTF-8");
	BufferedReader bufferedReader = new BufferedReader(inputStreamReader);
```

<br/>

- **bulk insert** 후 **DB**내 물리적 파편을 제거하고 효율적인 I/O를 위해 `optimize` 수행

```java
public void optimization() {
	jdbcTemplate.update("set GLOBAL innodb_optimize_fulltext_only=ON");
	jdbcTemplate.query("optimize table excel_data", (RowMapper<String>)(rs, rowNum) -> null);
	jdbcTemplate.update("set GLOBAL innodb_optimize_fulltext_only=OFF");
}
```
- `optimize`작업 지연으로 인한 테이블 락(데이터 조회 불가) 발생할 가능성이 있지 않을까?

> `excel_data` 테이블은 **innoDB**엔진의 일반 테이블로,
>
> **fulltext index**가 없기 때문에 **optimize작업이 online(inplace 알고리즘)방식으로 수행됨**
>
> = **최초 수행 및 커밋 시점에만 메타데이터에 락**이 걸린다(사용자 조회 불가 이슈가 발생하지 않음)


<br/><br/>