
## :loudspeaker: Spring 에서 _FastExcel_ 을 이용하여 엑셀 파일 생성하기

<br/><br/>

> ### :rolling_eyes: 왜 **FastExcel** 인가?

- _Poi_ 는 (1) **데이터를 통해 객체 생성 후** -> (2) **해당 객체로 엑셀 파일을 생성함**
- _FastExcel_ 은 (1) **데이터를 통해 바로 엑셀 파일에 데이터를 채워 넣음**

즉, 실제 **엑셀 생성 진행률을 보다 정확** 하게 사용자에게 제공할 수 있음.

![fastexcel](https://user-images.githubusercontent.com/36028424/40173202-9a03d68a-5a03-11e8-9968-6b7e3b4f8a1b.png)

### 다른 대안으로는..

<br/>

**엑셀 파일 처리** 에 있어선 **Poi** 도 많이 사용되고 있는 라이브러리 중 하나임\
**Poi** 와 **FastExcel** 의 성능 비교가 필요함

<br/>

---

### 테스트를 통한 측정

<br/><br/>

실제 주어진 포맷 데이터로 100만건의 데이터를 엑셀 파일로 생성할 때

- POI

```java
public void makeDataSetExcelWithPOI(int number) throws FileNotFoundException {
    try {
        Class.forName("com.mysql.cj.jdbc.Driver");
        Connection conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/ci", "root", "12345678");

        Statement statement = conn.createStatement();
        statement.setFetchSize(Integer.MIN_VALUE);
        ResultSet resultSet = statement.executeQuery("SELECT * FROM dataset");
        SXSSFWorkbook workbook = new SXSSFWorkbook();
        SXSSFSheet ws = workbook.createSheet("Sheet 1");
        SXSSFSheet ws2 = workbook.createSheet("Sheet 2");

        ws.trackAllColumnsForAutoSizing();
        ws2.trackAllColumnsForAutoSizing();

        int r = 0;
        while (resultSet.next()) {
            String accountId = resultSet.getString("account_id");
            String cost = resultSet.getString("cost");
            String startDate = resultSet.getString("start_date");
            String endDate = resultSet.getString("end_date");
            String productCode = resultSet.getString("product_code");
            if (r < MAX_ROWS) {
                SXSSFRow row = ws.createRow(r);
                row.createCell(0).setCellValue(r);
                row.createCell(1).setCellValue(accountId);
                row.createCell(2).setCellValue(cost);
                row.createCell(3).setCellValue(startDate);
                row.createCell(4).setCellValue(endDate);
                row.createCell(5).setCellValue(productCode);
            } else {
                SXSSFRow row = ws2.createRow(r - MAX_ROWS);
                row.createCell(0).setCellValue(r);
                row.createCell(1).setCellValue(accountId);
                row.createCell(2).setCellValue(cost);
                row.createCell(3).setCellValue(startDate);
                row.createCell(4).setCellValue(endDate);
                row.createCell(5).setCellValue(productCode);
            }
            r++;
        }

        ws.autoSizeColumn(0);
        ws.autoSizeColumn(1);
        ws.autoSizeColumn(2);
        ws.autoSizeColumn(3);
        ws.autoSizeColumn(4);
        ws.autoSizeColumn(5);

        ws2.autoSizeColumn(0);
        ws2.autoSizeColumn(1);
        ws2.autoSizeColumn(2);
        ws2.autoSizeColumn(3);
        ws2.autoSizeColumn(4);
        ws2.autoSizeColumn(5);

        String fileName = "test_excel_write" + number;
        File f = new File("C://excel/" + fileName + ".xlsx");

        FileOutputStream fos = new FileOutputStream(f);
        workbook.write(fos);
        workbook.close();

        resultSet.close();
        statement.close();
        conn.close();
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

![poi_result](https://user-images.githubusercontent.com/55526071/216202223-c24598db-94cd-4f94-aafc-72e980e26fcb.PNG)

- FastExcel

```java
public void makeDataSetExcelWithFastExcel(int number) throws FileNotFoundException {

    String fileName = "test_excel_write" + number;
    File f = new File("C://excel/" + fileName + ".xlsx");

    FileOutputStream fos = new FileOutputStream(f);
    Workbook wb = new Workbook(fos, fileName, "1.0");
    Worksheet ws = wb.newWorksheet("Sheet 1");
    Worksheet ws2 = wb.newWorksheet("Sheet 2");

    try {
        Class.forName("com.mysql.cj.jdbc.Driver");
        Connection conn = DriverManager.getConnection("jdbc:mysql://localhost:3307/ci", "root", "12345678");

        Statement statement = conn.createStatement();
        statement.setFetchSize(Integer.MIN_VALUE);
        ResultSet resultSet = statement.executeQuery("SELECT * FROM dataset");

        int r = 0;
        while (resultSet.next()) {
            String accountId = resultSet.getString("account_id");
            String cost = resultSet.getString("cost");
            String startDate = resultSet.getString("start_date");
            String endDate = resultSet.getString("end_date");
            String productCode = resultSet.getString("product_code");
            if (r < MAX_ROWS) {
                ws.value(r, 0, r);
                ws.value(r, 1, accountId);
                ws.value(r, 2, cost);
                ws.value(r, 3, startDate);
                ws.value(r, 4, endDate);
                ws.value(r, 5, productCode);
            } else {
                ws2.value(r - MAX_ROWS, 0, r);
                ws2.value(r - MAX_ROWS, 1, accountId);
                ws2.value(r - MAX_ROWS, 2, cost);
                ws2.value(r - MAX_ROWS, 3, startDate);
                ws2.value(r - MAX_ROWS, 4, endDate);
                ws2.value(r - MAX_ROWS, 5, productCode);
            }
            r++;
        }
        wb.finish();
        resultSet.close();
        statement.close();
        conn.close();
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

![fast_result](https://user-images.githubusercontent.com/55526071/216202323-a03fde66-6a43-4d50-aeef-4ca828a843ca.PNG)

---

### 🔑 결론

<br/>

결과적으로 **FastExcel** 의 성능이 훨씬 좋은 것을 확인하였다.

왜? 

- FastExcel 최신 라이브러리의 비약적인 성능 향상
- FastExcel 은 엑셀 파일에 바로바로 데이터를 씀
- POI는 객체를 만들고 파일로 변환하는데, 메모리 이슈로 인해 _XSXXPoi_ 를 사용해야 하고, 이로 인해 성능이 저하

<br/>

**성능과 진행률의 정확성을 위해 FastExcel을 사용하는 것으로 결정하였습니다.**

<br/><br/><br/>