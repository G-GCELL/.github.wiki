### 사용하게된 배경
---
파일 목록 조회에 있어 검색어, 조건, 정렬 등 사용자의 요구에 따라 다양한 경우의 수가 나온다. 이 모든 경우의 수를 조건 별로 개발하게 된다면 쉽지 않을 것이고, 요구사항 변경에 따른 유지보수도 어려울 것입니다. 

QueryDSL은 자바 코드로 쿼리를 작성할 수 있도록 도와주는 오픈소스 프로젝트입니다. 직접 쿼리를 작성해야하는 JPQL은 컴파일 시점에 잘못된 문법을 잡을 수 없지만, QueryDSL은 컴파일 시점에 문법 오류를 잡을 수 있고, 객체의 Null값에 따른 쿼리를 자동으로 생성해주어 조금 더 객체중심적인 코드를 짤 수 있다고 생각합니다.

---

### 설정
`spring boot` 버전을 고려하지 않고 QueryDSL을 설정하였다가 한참을 삽질하였습니다.. Spring boot 3.0 이상 버전은 QueryDSL 5.0 버전을 사용해야 하기 때문에, 다음 블로그를 참고하여 설정하였습니다. 

> https://sharplee7.tistory.com/7
```gradle
    // QueryDSL
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    implementation "com.querydsl:querydsl-core:5.0.0"
    annotationProcessor "com.querydsl:querydsl-apt:${dependencyManagement.importedProperties['querydsl.version']}:jakarta"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api"
```

**Qclass 생성**

QClass는 QueryDSL에서 사용되는 클래스로, 엔티티의 필드와 연관된 메서드를 정의하며, 이를 통해 Querydsl에서 사용할 수 있는 타입 안전한 쿼리를 작성할 수 있습니다.
**즉, QueryDSL을 사용하기 위해서는 QClass 생성이 필수입니다.**
Q타입 클래스는 컴파일시 자동으로 생성되므로 버전관리가 되지 않도록 `root/build` 경로로 지정하였습니다.

![image](https://user-images.githubusercontent.com/84563221/228409980-d20b531f-9f4f-47f6-a6cf-0310dfc6ca34.png)

**Custom Repository 구현**

기존에 JPA를 사용하고 있었기에 Repository 계층에서 JPA Repository와 QueryDSL Repository를 만들면 Service계층에서 2개의 Repository를 주입받아야 한다는 문제가 있습니다. 이는 스프링 공식문서에도 나와있는 방법으로 해결하였습니다. `CustomRepository` 인터페이스를 구현한 `QueryDSL`의 구현체를 JPA Repository에서도 사용할 수 있는 방법입니다.
> https://docs.spring.io/spring-data/jpa/docs/2.1.3.RELEASE/reference/html/#repositories.custom-implementations

![image](https://user-images.githubusercontent.com/84563221/228409997-8cbe6fee-1b6e-4773-8dd0-8ed9d97c681a.png)

---

### 동적쿼리

**BooleanExpression**

`BooleanExpression`은 `null`을 반환하더라도 `where`절에서 자동으로 제외가 됩니다. 따라서 조금 더 직관적인 코드를 작성할 수 있고 유지보수에 좋다고 생각합니다. `where`절에 모든 조건이 `null`인 경우 장애가 발생하지만, 조건절에 유저 정보를 꼭 포함시켜야 하는 로직이기에 문제없이 사용할 수 있었습니다.

```java 
                        // QueryDSL where 절
			.where(excelInfo.member.eq(member),
				conditionExcelInfoId(fileListRequestDto.excelInfoIdList(), fileListRequestDto.idCondition()),
				conditionExcelInfoName(fileListRequestDto.fileName(), fileListRequestDto.nameCondition()),
				conditionCreatedAt(fileListRequestDto.minCreatedAt(), fileListRequestDto.maxCreatedAt()),
				conditionStatus(fileListRequestDto.status())
			)
```

```java
	private BooleanExpression conditionExcelInfoId(List<Long> excelInfoId, IdCondition idCondition) {
		if (excelInfoId == null) {
			return null;
		}
		if (IdCondition.NOT_IN.equals(idCondition)) {
			return excelInfo.excelInfoId.notIn(excelInfoId);
		}
		return excelInfo.excelInfoId.in(excelInfoId);
	}
```

**OrderSpecifier**

`OrderSpecifier`는 QueryDSL에서 동적정렬에 사용되는 클래스인데, 엔티티의 `join`이 많이 들어가면 사용하기 어렵다는 제약이 있습니다.
하지만, 단일 테이블에서 사용할 것이기 때문에 문제없이 사용하였습니다. `order by`절에는 `null`이 들어갈 수 없으니 주의해야 합니다.

```java
	private List<OrderSpecifier> excelInfoSort(Pageable pageable) {
		List<OrderSpecifier> orderSpecifiers = new ArrayList<>();
		if (!pageable.getSort().isEmpty()) {
			for (Sort.Order order : pageable.getSort()) {
				Order direction = order.getDirection().isAscending() ? Order.ASC : Order.DESC;
				if (order.getProperty().equals("createdAt")) {
					orderSpecifiers.add(new OrderSpecifier(direction, excelInfo.createdAt));
				}
				if (order.getProperty().equals("name")){
					orderSpecifiers.add(new OrderSpecifier(direction, excelInfo.name))
				}
				if (order.getProperty().equals("id")){
					orderSpecifiers.add(new OrderSpecifier(direction, excelInfo.excelInfoId));
				}
			}
		}
		return orderSpecifiers;
	}
```
---

### 성능개선

현재 `limit` `offset` 방식을 이용하여 페이징 조회를 하고 있습니다.  `where`절에 인덱스가 걸려있지만, 페이지마다 `limit + offset`의 개수만큼 데이터를 읽기 때문에 `커버링 인덱스`를 적용한다면 `offset`의 개수 만큼만 데이터를 읽을 수 있어 성능 적으로 개선할 수 있다고 생각했습니다.

**커버링 인덱스**

`커버링 인덱스`는 조회에 필요한 데이터 컬럼들을 모두 인덱스를 걸어 직접적인 디스크 블록의 접근을 막아 성능을 향상 시키는 방법입니다. 쿼리문이 `커버링 인덱스`가 적용되었는지 여부는 실행 계획의 다음과 같이 `Using index`가 들어가 있다면 적용이 된 것입니다.

![image](https://user-images.githubusercontent.com/84563221/228410031-70e72960-30d9-434d-9296-1f9b2b6be801.png)

하지만, `커버링 인덱스`를 적용하기에 앞서 효과를 보기 위해서는 조회 결과의 데이터 수가 많아야 합니다. 정확히 얼마나 많은 데이터를 조회할 때 유의미한지 확인하기 위해 `1만 개` `10만 개` 의 데이터를 가지고 비교해보았습니다.


**기존 쿼리**
```mysql
   select
        e1_0.excel_info_id,
        e1_0.name,
        e1_0.created_at,
        e1_0.status 
    from
        excel_info e1_0 
    where
        e1_0.member_id=2
    order by
        e1_0.excel_info_id asc
        limit 15 offset 2 
```

**커버링 인덱스 적용 쿼리**
```mysql
select e.excel_info_id, name, created_at, status
from excel_info e
join (
   select
        e1_0.excel_info_id
    from
        excel_info e1_0 
    where
        e1_0.member_id=2
    order by
        e1_0.excel_info_id asc
        limit 15 offset 2 ) as tmp on tmp.excel_info_id  = e.excel_info_id
```
실제 쿼리 실행 시간은 `explain analyze`를 통해 각 쿼리 별 시간을 확인하고 모두 합친 값으로 하였습니다.

쿼리 구문 별 데이터들은 다음을 의미합니다.

- **actual time** : 첫번째 열을 얻는데 걸린 시간 ~ 모든 열을 얻는데 걸린 시간
- **row** : 읽어드린 열의 개수
- **loops** : 반복 회수

> 1만 개 

**기존 쿼리**
```text
-> Limit: 15 row(s)  (cost=19658.49 rows=15) (actual time=0.107..0.110 rows=15 loops=1)
    -> Index lookup on e1_0 using covering_index (member_id=100)  (cost=19658.49 rows=18488) (actual time=0.106..0.108 rows=15 loops=1)
```

**커버링 인덱스 쿼리**
```text
-> Nested loop inner join  (cost=123.76 rows=15) (actual time=0.288..0.314 rows=15 loops=1)
    -> Table scan on tmp  (cost=104.75..107.26 rows=15) (actual time=0.040..0.042 rows=15 loops=1)
        -> Materialize  (cost=104.57..104.57 rows=15) (actual time=0.039..0.039 rows=15 loops=1)
            -> Limit: 15 row(s)  (cost=103.07 rows=15) (actual time=0.027..0.029 rows=15 loops=1)
                -> Covering index lookup on e1_0 using covering_index (member_id=1)  (cost=103.07 rows=1000) (actual time=0.027..0.028 rows=15 loops=1)
    -> Single-row index lookup on e using PRIMARY (excel_info_id=tmp.excel_info_id)  (cost=1.01 rows=1) (actual time=0.018..0.018 rows=1 loops=15)
```


> 10만 개

**기존 쿼리**

```text
-> Limit: 15 row(s)  (cost=173530.42 rows=15) (actual time=11.273..11.277 rows=15 loops=1)
    -> Index lookup on e1_0 using covering_index (member_id=2)  (cost=173530.42 rows=174278) (actual time=11.271..11.274 rows=15 loops=1)
```

**커버링 인덱스 쿼리**

```text
-> Nested loop inner join  (cost=17788.31 rows=15) (actual time=0.055..0.086 rows=15 loops=1)
    -> Table scan on tmp  (cost=17769.85..17772.36 rows=15) (actual time=0.039..0.040 rows=15 loops=1)
        -> Materialize  (cost=17769.67..17769.67 rows=15) (actual time=0.038..0.038 rows=15 loops=1)
            -> Limit: 15 row(s)  (cost=17768.17 rows=15) (actual time=0.026..0.028 rows=15 loops=1)
                -> Covering index lookup on e1_0 using covering_index (member_id=2)  (cost=17768.17 rows=174278) (actual time=0.026..0.027 rows=15 loops=1)
    -> Single-row index lookup on e using PRIMARY (excel_info_id=tmp.excel_info_id)  (cost=0.97 rows=1) (actual time=0.003..0.003 rows=1 loops=15)

```

> 100만 개

**기존 쿼리**

```text
-> Limit: 15 row(s)  (cost=357305.78 rows=15) (actual time=0.634..0.638 rows=15 loops=1)
    -> Index lookup on e1_0 using covering_index (member_id=101)  (cost=357305.78 rows=2006522) (actual time=0.633..0.636 rows=15 loops=1)
```

**커버링 인덱스 쿼리**

```text
-> Nested loop inner join  (cost=204558.94 rows=15) (actual time=0.059..0.103 rows=15 loops=1)
    -> Table scan on tmp  (cost=204540.43..204542.94 rows=15) (actual time=0.045..0.046 rows=15 loops=1)
        -> Materialize  (cost=204540.25..204540.25 rows=15) (actual time=0.043..0.043 rows=15 loops=1)
            -> Limit: 15 row(s)  (cost=204538.75 rows=15) (actual time=0.029..0.032 rows=15 loops=1)
                -> Covering index lookup on e1_0 using covering_index (member_id=101)  (cost=204538.75 rows=2006522) (actual time=0.028..0.031 rows=15 loops=1)
    -> Single-row index lookup on e using PRIMARY (excel_info_id=tmp.excel_info_id)  (cost=0.97 rows=1) (actual time=0.003..0.004 rows=1 loops=15)
```

---

**결론**

1만 개의 경우에 커버링 인덱스를 탔지만, 오히려 느리다는 결과가 나왔습니다. 조회 결과의 데이터가 작을수록 `커버링 인덱스` 나 그냥 인덱스나 쿼리 실행 시간의 큰 차이가 없고 `커버링 인덱스` 를 적용하기 위해서 들어가는 `join`문으로 오히려 더 느린 결과라고 볼 수 있습니다.

데이터의 컬럼의 개수나 데이터베이스의 설정 상태에 따라 결과가 다르겠지만, 현재 조회에 사용하는 테이블은 데이터가 10만 개만 되어도 성능 향상을 확인할 수 있었습니다.

개발한 서비스의 경우 `member_id`라는 외래키 조회를 사용하게 되는데 사용자가 생성한 파일이 10만 개를 넘어가는 경우가 많지 않아 결국 실제 적용은 안 하기로 하였습니다.