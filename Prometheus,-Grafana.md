### 리소스 모니터링


### 알람

리소스가 임계치를 넘어가는 경우 팀원들의 메일로 알림이 가도록 추가로 구현하였습니다. 우선 메일발송용으로 구글메일을 사용하기 위해 앱 비밀번호를 발급받았습니다. [참조](https://support.bespinglobal.com/ko/support/solutions/articles/73000545275--gmail-%EC%95%B1-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%83%9D%EC%84%B1%EB%B0%A9%EB%B2%95)

또한 그라파나의 설정파일에 smtp정보를 등록하여 그라파나에서 메일발송을 할 수 있도록 연동하였습니다.

```ini
[smtp]
enabled = true
host = smtp.gmail.com:587
user = ooo
# If the password contains # or ; you have to wrap it with triple quotes. Ex """#password;"""
password = ooo
;cert_file =
;key_file =
;skip_verify = false
from_address = ooo
from_name = Gabia Gcell
```

**Contact Point 설정**

![image](https://user-images.githubusercontent.com/84563221/228407397-c91e0e0a-49cf-4fcf-af0f-0d92172dc992.png)

위에서 smtp 정보를 설정하여 발송에 대한 정보를 저장하였다면, 해당 설정에서는 알람 발생 시 받을 엔드포인트를 지정할 수 있습니다. 팀원들의 사내 메일로 설정하였습니다.

---

**테스트 메일 발송화면**

![image](https://user-images.githubusercontent.com/84563221/228407451-5faf9eac-9eee-4a69-9c32-293eecc91c86.png)

테스트로 발송한 메일을 수신한 화면입니다.

---

**임계치 설정**

평상시 메모리 45% 사용률과 cpu는 사용률은 1~2%이기 때문에 기존의 호스트 리소스 대시보드에서 호스트의 cpu 사용률 80% 이상 혹은 메모리 사용률 85% 이상을 30초 넘게 유지하고 있는다면, 알람이 발생하도록 설정하였습니다.

![image](https://user-images.githubusercontent.com/84563221/228407500-cf7246dc-cfa2-476b-8576-72e1b0d97f70.png)

![image](https://user-images.githubusercontent.com/84563221/228407589-8deeb855-1fa2-4d55-b711-0e7bc4c2cc04.png)

![image](https://user-images.githubusercontent.com/84563221/228407624-a7eef7b0-0f80-4575-a95d-547500dfc745.png)

---

**부하테스트 검증**

실제로 호스트 자원이 임계치를 넘었을 때, 메일이 오는지 확인하기 위해 vm서버에 직접 부하를 걸어 테스트를 진행해보겠습니다.

`ubuntu`를 사용함으로 `apt-get install stress`명령어를 이용하여 설치하고 `stress -c 7 --timeout 1m` 명령어를 통해 cpu 사용률을 80% 이상으로 1분간 부하를 주었습니다.

![image](https://user-images.githubusercontent.com/84563221/228407647-e9196c06-09c5-40a7-add1-1b31505d62b8.png)

![image](https://user-images.githubusercontent.com/84563221/228407695-73b90eea-83ac-4e06-a5da-fc517b3b40c4.png)

결과적으로 메일이 적절히 오는 것을 확인하였습니다.