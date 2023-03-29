<br/>

### 🎯 주제

<br/>

약 **1200만 줄 Csv File**을 읽고 **ExcelData 로 파싱**하여 **DB에 저장하**는 과정에서,

**CPU** 점유율과 메모리 사용량을 측정하였습니다.

---

### 📤 파싱 과정

<br/>

**file**의 크기가 크기 때문에 stream 형식으로 읽어 파싱 후 저장해야 함

- **FileInputStream + Scanner**
- **FileInputStream + BufferReader**
- **Apache Common File Reader(stream)**

10만건 데이터 삽입 시간 측정 결과 **FileInputStream + BufferReader** 방식이 가장 빠름을 확인(10s)

<br/>

해당 방식으로 **file**을 읽고 `ExcelData` 객체를 10000건 씩 **Jdbc Bulk Insert** 수행

---

### 🔑 결과

<br/>

**1269**만 건 데이터 삽입 수행 시간: **약 17분**

파싱 및 삽입 中 CPU 점유율 및 메모리 사용량 측정

<br/>

- CPU

![cpu(insert)](https://user-images.githubusercontent.com/55526071/219231287-23c2ec91-208b-4fcc-9ff6-e6f265a74303.PNG)

<br/>

- Memory

![memory(insert)](https://user-images.githubusercontent.com/55526071/219231290-58815302-a399-4e8d-825f-d7dd6e999ed1.PNG)

삽입되는 데이터의 양에 따라 메모리 및 **CPU 사용율이 증가하거나 누적되지 않음**을 확인

-> **Stream** 방식으로 처리하기 때문

<br/>

    데이터의 크기가 늘어나도 시간이 더 걸릴 뿐 부하로 인한 문제가 발생할 확률은 낮음

<br/><br/><br/><br/>


