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

현재 `limit` `offset` 방식을 이용하여 페이징 조회를 하고 있습니다.  `where`절에 인덱스가 걸려있지만, `limit + offset`의 개수만큼 데이터를 읽기 때문에 `커버링 인덱스`를 적용한다면 `offset`의 개수 만큼만 데이터를 읽을 수 있어 성능 적으로 개선할 수 있다고 생각했습니다.

**커버링 인덱스**

`커버링 인덱스`는 조회에 필요한 데이터 컬럼들을 모두 인덱스를 걸어 직접적인 디스크 블록의 접근을 막아 성능을 향상 시키는 방법입니다. 쿼리문이 `커버링 인덱스`가 적용되었는지 여부는 실행 계획의 다음과 같이 `Using index`가 들어가 있다면 적용이 된 것입니다.

![image](https://user-images.githubusercontent.com/84563221/228410031-70e72960-30d9-434d-9296-1f9b2b6be801.png)

기존의 메서드의 경우 다음과 같은 쿼리가 나갑니다.

![image](https://user-images.githubusercontent.com/84563221/228410045-d3f3f6ae-c193-43b9-92f6-931b9ce7bb19.png)

`커버링 인덱스`를 적용해보기에 앞서 기존 쿼리와 커버링 인덱스를 적용한 쿼리의 성능 차이를 측정하기 위해 테스트를 진행하였습니다. 보다 정확한 테스트를 진행해보기 위해 조건에 들어가는 컬럼의 값을 1부터 100까지 10만개의 데이터를 `bulk insert`하였습니다. (총 1천만)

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


**기존 쿼리 explain analyze 분석 결과**

```text
-> Limit/Offset: 15/2 row(s)  (cost=208146.65 rows=15) (actual time=13.587..13.593 rows=15 loops=1)
    -> Index lookup on e1_0 using covering_index1 (member_id=2)  (cost=208146.65 rows=196042) (actual time=13.582..13.589 rows=17 loops=1)
```
기존 쿼리의 경우, 논클러스터링 인덱스, 클러스터링 인덱스를 통해 데이터 블록에 직접 접근하여 1만 개의 데이터를 읽고 정렬한 뒤 페이징 처리를 합니다.
<br>
**커버링 인덱스 정용 쿼리 explain analyze 분석 결과**

```text
-> Nested loop inner join  (cost=20206.90 rows=15) (actual time=0.086..0.168 rows=15 loops=1)
    -> Table scan on tmp  (cost=20186.48..20188.99 rows=15) (actual time=0.065..0.067 rows=15 loops=1)
        -> Materialize  (cost=20186.30..20186.30 rows=15) (actual time=0.063..0.063 rows=15 loops=1)
            -> Limit/Offset: 15/2 row(s)  (cost=20184.80 rows=15) (actual time=0.036..0.039 rows=15 loops=1)
                -> Covering index lookup on e1_0 using covering_index1 (member_id=2)  (cost=20184.80 rows=196042) (actual time=0.034..0.037 rows=17 loops=1)
    -> Single-row index lookup on e using PRIMARY (excel_info_id=tmp.excel_info_id)  (cost=0.97 rows=1) (actual time=0.007..0.007 rows=1 loops=15)
```
커버링 인덱스 쿼리의 경우, 논클러스터링 인덱스, 클러스터링 인덱스를 1만 개의 데이터를 읽고 나온 pk로 조회를 합니다.
