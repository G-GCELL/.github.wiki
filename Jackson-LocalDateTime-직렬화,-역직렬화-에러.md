## 문제
> 엑셀 파일 생성 요청 후 **메시지 브로커로 해당 요청 메시지 전송 시 MessageConversionException 발생**


![error](https://user-images.githubusercontent.com/62663502/218646645-0f7b7150-1550-40a7-abf7-f5253797473a.PNG)

## 원인
> `Java 8 date/time type java.time.LocalDateTime not supported by default`

해당 에러는 Jackson이 **Java 8에서 추가된 LocalDate, LocalTime, LocalDateTime 등의 타입을 필드로 가지는 객체**를 JSON으로 직렬화 또는 역직렬화하지 못해서 발생합니다.

## 해결
Java 8에서 새롭게 추가된 데이터 타입을 지원하기 위해 `com.fasterxml.jackson.datatype.jsr310.JavaTimeModule`을 추가하고, 해당 모듈을 RabbitMQ에서 사용하는 **Jackson2JsonMessageConverter의 ObjectMapper에 등록**했습니다.


```
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;

	@Bean
	MessageConverter messageConverter() {
		ObjectMapper objectMapper = new ObjectMapper();
		objectMapper.registerModule(new JavaTimeModule());
		return new Jackson2JsonMessageConverter(objectMapper);
	}
```

API 서버와 Excel 서버의 MessageConverter Bean을 모두 위와 같이 변경한 뒤, 다음과 같이 엑셀 파일 생성 요청 메시지와 생성 진행률 메시지가 정상적으로 발행, 소비되는 것을 확인할 수 있습니다.

### 엑셀 파일 생성 API
![test](https://user-images.githubusercontent.com/62663502/218650635-fcbb94f2-908c-488f-bb60-0220f64be176.PNG)

### API 서버
![test2](https://user-images.githubusercontent.com/62663502/218650681-7228f0d3-b97c-4eed-8d63-fd6b96f09cb8.PNG)

### Excel 서버
![test3](https://user-images.githubusercontent.com/62663502/218650713-135d3a03-6f6c-49d4-bf38-065c12ad905b.PNG)

@Aiden @Endo @Tobi 