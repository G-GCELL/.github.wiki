
## 📕 금주 수행 내역

### Woody

- Excel 서버 엑셀 파일 생성 요청 메시지 Consumer 예외 처리
- API 서버 파일 생성 에러 메시지, 파일 생성 진행률 메시지 Consumer 예외 처리
- Consumer 로그 출력 리팩토링
- Spring Security 적용 및 하이웍스 OAuth 로그인 구현(진행중)

### Aiden

- 로그 집약 인프라 구성
    - Promtail
    - Loki
    - Grafana

[로깅 · Wiki · mentee / mentee_2023.01 / 팀프로젝트 / WEAT / GCELL-api-server · GitLab](https://github.com/G-GCELL/.github/wiki/Loki-Stack-(-Promtail,-Loki,-Grafana-))

### Endo

- Excel 서버 **Csv File Parsing Component** 동작 방식 수정하여 구현
- Excel 서버 수행 시간 측정 로그 구현
- Excel 서버 개선(임시 파일 삭제, 대량 삭제 & 삽입 후 **optimize**)

### Tobi

- API 서버, Excel 서버 로그 출력 리팩토링
- API 서버 CSV 파일 업데이트 API 구현
- Excel 서버 수행 시간 측정 로그 구현
- 로그인 프론트엔드 개발 (진행중)

## 📰 프로젝트 변경점

- *Csv* 파일을 통한 업데이트 방식 변경(Redis Lock → MySQL Lock, DB → MQ)
- OAuth2 로그인 구현으로 인한 ERD Member Table
- Excel 서버 Timer Log 추가

[Log Format · Wiki · mentee / mentee_2023.01 / 팀프로젝트 / WEAT / GCELL-api-server · GitLab](https://github.com/G-GCELL/.github/wiki/Log-Format)

## 📑 프로젝트 진행 현황

### API 서버

- 엑셀 파일 생성 및 다운로드 기능
- 생성된 엑셀 파일 조회(페이징, 정렬, 검색)
- 엑셀 파일 논리적 삭제
- 엑셀 서버 오류 메시지 클라이언트로 전송
- **CSV 파일 업데이트 API 구현 (이번주)**
- **하이웍스 OAuth2 로그인 구현(진행중)**

### Excel 서버

- CSV 파일 파싱하여 DB 저장
- 생성 요청 메시지를 받아 엑셀 파일 생성
- 생성된 엑셀 파일 스토리지 서버(Minio) 전송
- 엑셀 파일 생성 진행률 메시지 전송
- 엑셀 파일 생성 실패에 대한 메시지 API 서버로 전송
- **스케쥴링된 데이터베이스 업데이트 동작(이번주 기능 개선)**
- **수행 시간 측정 로깅(이번주)**

### 프론트엔드

- 엑셀 파일 생성, 다운로드 기능 구현
- 생성된 엑셀 파일 조회 구현
- 각 파일별 다운로드, 이름 변경, 삭제 구현

### VM서버

- 모든 인프라 구성 배포완료
    - 애플리케이션 성능 모니터링
        - spring actuator
    - 로그 모니터링 파이프라인 추가
        - Promtail, loki
- 도커 컨테이너간 연동
- `main` branch에 대한 CD 구현 완료

## 🔔 이슈

- SERVER NAME 환경변수 주입 이슈
    - API서버에서 서버 이름을 기준으로 RabbitMQ에서 각각의 Queue(파일 생성 진행률 메시지, 파일 생성 에러 메시지)를 생성해야 하는데, 주입이 제대로 안되는 문제로 큐가 하나만 생성됨

 

## 📖 차주 수행 계획

### 공통

- **VM** 내 서버 성능 측정
- **VM** 서버 성능 최적화
- 최종 발표 준비
- API 문서화

### 프론트엔드

- 로그인 페이지 구현
