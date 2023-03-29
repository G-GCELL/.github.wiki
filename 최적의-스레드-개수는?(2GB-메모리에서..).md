<br/>

### 🎯 주제

<br/>

주어진 엑셀 데이터 형식에 맞게 엑셀 생성 서버 기능을 구현한 후, <br/>

**실제 VM**에서 주어지게 될 메모리 크기(**2GB**)를 기준으로 가용한 스레드 개수를 측정하였습니다.

---

### 🌏 환경

<br/>

JVM Max Heap Size - **2048MB**

- _Intellij_ 실행 환경 설정에서 지정할 수 있음

![image](https://user-images.githubusercontent.com/55526071/228413006-44f75bca-4d88-4476-8b7d-659442febdfe.png)

<br/><br/>

![image](https://user-images.githubusercontent.com/55526071/228413023-1f90b504-817d-43c4-9594-6c46424ec870.png)

---

### 🔎 측정 도구

<br/>

**JConsole**

- 별도의 설치 및 설정이 필요 없음(**Jdk**와 함께 설치 됨)
- 로컬에서 돌아가는 **Jvm**의 **CPU, Memory, Thread**등의 현황 측정 용이

![image](https://user-images.githubusercontent.com/55526071/228413043-24dfe455-e567-4c90-bc5a-c5857ef4f492.png)

**레퍼런스**

- https://docs.oracle.com/javase/7/docs/technotes/guides/management/jconsole.html

---

### 🔑 결과 및 분석

<br/>

결론적으론 힙 크기가 첫 측정의 **반**으로 준 만큼,    

가용한 최적의 스레드 개수도 기존의 반인 **5개**로 확인되었습니다.

<br/>

약 158만개 데이터를 통해 엑셀을 만들고 스토리지 서버로 전송하는 요청을 1개 ~ 5개 수행시킨 측정 화면입니다

<br/>

- **CPU**

![image](https://user-images.githubusercontent.com/55526071/228413075-4fa15e5e-9f7b-42cf-95da-f521b35b71ec.png)

<br/>

- **Heap Memory**

![image](https://user-images.githubusercontent.com/55526071/228413089-6c95cde2-1c1c-456c-a83f-3f919501155b.png)

<br/>

위 굴곡에서 보이듯이 스레드 개수에 따라 **CPU 점유율은 비례하여 증가함**을 알 수 있고,   

**메모리**는 개수가 늘어남에 따라 증가하긴 하지만 **유의미하게 비례하진 않음**을 확인할 수 있습니다.


-> **Heap Memory** 를 최대한 활용하여 **CPU**의 부담을 최소화 하려고 하기 때문

하지만 기존 10개의 스레드를 감당하려고 하면,   

최대 CPU 점유율을 사용하여 GC를 수행해도 필요한 Heap Memory 를 감당할 수 없기 때문에 **OutOfMemory**가 발생합니다.

<br/>

- 10개 동시 요청

![image](https://user-images.githubusercontent.com/55526071/228413108-f7682c35-522f-4334-b0a2-bc4d94a01a7c.png)

<br/>

![image](https://user-images.githubusercontent.com/55526071/228413130-da0193f6-8863-4397-b940-5551fbfb5fcc.png)

하지만 실제 운영 서버에서 엑셀 생성 서버 인스턴스가 2개가 동작하게 된다면,   

안정성을 위해 3개 혹은 그 이하로 서버 최대 스레드 개수를 설정해야 할 수도 있기 때문에,

다수의 서버 인스턴스에 대한 측정도 진행할 예정입니다. 

<br/><br/><br/>

### ‼ 추가

<br/>

**FastExcel**을 활용하여 엑셀 파일을 작성할 경우,     

각 **WorkSheet**의 `flush()` 와 `finish()` 함수 호출이 가능한 것을 확인하였습니다.

<br/><br/>

해당 부분을 추가하여 ExcelWriter를 수정하였고,

```java
...
if (rowCount % MAX_ROWS == 0) {
    worksheet.finish();
    worksheet = setSheetWithHeader(workbook, columnNames, sheetIndex++);
}
...
if (rowCount % FLUSH_UNIT == 0) {
    worksheet.flush();
}
...
```

최대 요청으로 **동시에 10개의 스레드**가 문제 없이 수행 되는 것을 확인하였습니다!!     
**(MaxHeapSize: 1024MB)**

<br/>

- **CPU**

![image](https://user-images.githubusercontent.com/55526071/228413150-88dcd568-d5c5-4699-b339-c6d59e3655d0.png)

<br/>

- **Memory**

![image](https://user-images.githubusercontent.com/55526071/228413157-686f75c2-c3a2-4e08-a0ab-9bc178dc023e.png)

