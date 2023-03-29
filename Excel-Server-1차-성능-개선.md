<br/>

### 🎯 주제

<br/>

금주 **(23/02/20 ~ 23/02/23)** 에 엑셀 서버의 **속도 및 자원 사용량 개선 내용**에 대해 

측정한 **자료와 함께 기술**하였습니다.

---

### 💫 개선점

<br/>

#### 1. **FastExcel WorkSheet** `flush()` 및 `finish()` 활용

<br/>


기존에 사용하지 않던 `flush()` 및 `finish()` 메서드를 엑셀 생성 과정 중간에 추가하여

**보다 적은 Heap 메모리를 사용**하도록 하였음.

> 100줄 작성 후 `flush()`, 하나의 sheet 작성 후 `finish()` 수행 

```java
private void writeExcelRow(Worksheet worksheet, int rowCount, ResultSet resultSet,
                                      int[] columnTypes) throws SQLException, IOException {
    int currentRow = rowCount % MAX_ROWS;
    currentRow = currentRow == 0 ? currentRow + 1 : currentRow;
    for (int i = 0; i < columnTypes.length; i++) {
        switch (columnTypes[i]) {
            case ColumnType.BIGINT -> worksheet.value(currentRow, i, resultSet.getLong(i + 1));
            case ColumnType.VARCHAR, ColumnType.DATETIME -> worksheet.value(currentRow, i, resultSet.getString(i + 1));
            case ColumnType.DECIMAL ->
                worksheet.value(currentRow, i, String.format("%.20f", resultSet.getBigDecimal(i + 1)));
        }
    }
    // 추가
    if (rowCount % FLUSH_UNIT == 0) {
        worksheet.flush();
    }
}
```

```java
int sheetIndex = 0;
Worksheet worksheet = setSheetWithHeader(workbook, columnNames, sheetIndex++);

 int standard = calculateStandard(resultSetDto.resultSetCount());
int rowCount = 1;
while (resultSet.next()) {
    if (rowCount % standard == 0 && rowCount / standard < 10) {
        sendProgressRateMsg(dto, (rowCount / standard) * 10);
    }
    // 추가
    if (rowCount % MAX_ROWS == 0) {
        worksheet.finish();
        worksheet = setSheetWithHeader(workbook, columnNames, sheetIndex++);
    }
       writeExcelRow(worksheet, rowCount++, resultSet, columnTypes);
}
```
또한 위 코드와 같이 **WorkSheet** 사용 방식도 함께 수정(기존 미리 생성 -> 필요할 경우 추가적으로 생성)

<br/><br/>

#### 2. **Count Query** 속도 개선을 위한 **인덱스** 사용

진행률 측정을 위한 **Count** 쿼리의 응답 속도 향상을 위해 **DB Index**를 적용하였음.

`create index IDX1 on excel_data (account_id, start_date, end_date, product_code);`      
`create index IDX2 on excel_data (account_id, start_date, end_date, cost);`      
`create index IDX3 on excel_data (account_id, start_date, end_date, product_code, cost);`

기존 엑셀 파일 **생성 과정에서 40% 이상의 비중**을 차지하던 **Count** 쿼리 수행 시간을 **효과적으로 감소** 시켰음

- 약 120만건 Count 쿼리 처리 속도 (기존: 3분12초 -> 인덱스 적용 후: 7초)

---

### 🌏 환경

<br/>

JVM Max Heap Size - **1024MB**

요청 당 **약 120만개** 컬럼

---

### 🔎 측정 도구

<br/>

**JConsole**

---

### 🔑 결과 및 분석

<br/>

`flush()` 및 `finish()` 사용 전 Heap 사용량 및 CPU 점유율 (요청 스레드 1개, 5개)

- **cpu**

![no-flush(cpu)](https://user-images.githubusercontent.com/55526071/220800729-52d11203-904c-409b-9834-1ffab7bd1a55.PNG)

- **memory**

![no-flush(memory)](https://user-images.githubusercontent.com/55526071/220800730-37ea50dc-bd61-42c9-a954-a88118749a1b.PNG)

<br/><br/>

---

<br/><br/>

`flush()` 및 `finish()` 사용 후 Heap 사용량 감소 (요청 스레드 1개, 5개)

- **cpu**

![flush(cpu)](https://user-images.githubusercontent.com/55526071/220797144-a0a22766-a7bf-4e92-8755-c9173749f1f0.PNG)

- **memory**

![flush(memory)](https://user-images.githubusercontent.com/55526071/220797147-6f677861-1dab-4cb1-941e-6d8026a12e37.PNG)

- 성능 최적화 후 **Cpu 사용률 13% 감소** 및 **Heap Memory 사용량 40%** 감소

<br/><br/>
