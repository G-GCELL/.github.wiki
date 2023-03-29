## 1. **API Log**

- Format

```
[{SERVER_NAME}] {USER_IP} [{TRACE_ID}] {HTTP_METHOD} {API_URI}, {RESULT}, [{HTTP_STATUS}-{CUSTOM_STATUS}], times-{TIME}, input: {DTO}
```

- Example

```
성공) [API-SERVER-1] 0:0:0:0:0:0:1 [ad17fe] POST /excels, success[200-0], times-1000ms, input: { fileName : null }
실패) [API-SERVER-1] 0:0:0:0:0:0:1 [ad17fe] POST /excels, fail[404-14041], times-1000ms, input: { fileName : null }
```

## 2. **Error Log**

- Format

```
[{SERVER_NAME}] [{TRACE_ID}] {CLASS_NAME}-{METHOD_NAME}, cause: {EXCEPTION_NAME}, message: {MESSAGE}
```

- Example

```
[API-SERVER-1] [ad17fe] ExcelInfoService-createNewExcelInfo, cause: IOException, message: "ioException_message"
```

## 3. **Message Broker Log**

- Format



```
// Producer
[{SERVER_NAME}] [{TRACE_ID}] -----> ({EXCHANGE}) input: {DTO}
[{SERVER_NAME}] [{TRACE_ID}] --X--> ({EXCHANGE}) cause: {EXCEPTION_NAME}, message: {MESSAGE} input: {DTO}

// Consumer
[{SERVER_NAME}] [{TRACE_ID}] ({QUEUE_NAME}) -----> input: {DTO}
```

- Example

```
// Producer
[EXCEL-SERVER-1] [cIPOjDO] -----> (gcell.fanout.file-create-progress) input: {message : {"message":{"memberId":1,"messageType":"FILE_CREATION_COMPLETE","memberFileName":"43335252-1a30-4c54-9692-04bbb4050054.xlsx","progressRate":null},"traceId":"cIPOjDO"}}
[EXCEL-SERVER-1] [cIPOjDO] --X--> (gcell.fanout.file-create-progress) cause: IOException, message: "ioException_message" input: {message : {"message":{"memberId":1,"messageType":"FILE_CREATION_COMPLETE","memberFileName":"43335252-1a30-4c54-9692-04bbb4050054.xlsx","progressRate":null},"traceId":"cIPOjDO"}}

// Consumer
[EXCEL-SERVER-1][peNNHou] (file-create-request) -----> input: {message : {"message":{"memberId":1,"fileName":"334d71fb-21bb-4e78-ab23-5471dc648ebe.xlsx","columnNames":["account_id","start_date","end_date","product_code","cost"],"inAccountId":["732994"],"notAccountId":null,"inProductCode":["amazonS3"],"notProductCode":null,"startDateMin":[2022,1,1,0,0],"startDateMax":[2022,12,31,0,0],"endDateMin":[2022,1,1,0,0],"endDateMax":[2022,12,31,0,0],"costMin":0,"costMax":99},"traceId":"peNNHou"}, channel : Cached Rabbit Channel: PublisherCallbackChannelImpl: AMQChannel(amqp://guest@127.0.0.1:5672/,3), conn: Proxy@1a916120 Shared Rabbit Connection: SimpleConnection@2472ba04 [delegate=amqp://guest@127.0.0.1:5672/, localPort=51349], tag : 3}

```

## 4. **Timer Log**

- Format

```
[{SERVER_NAME}] [{TRACE_ID}] {METHOD_NAME}, time: {SECOND}s {MILLI_SECOND}ms type: {TYPE} input: {INPUT}

```

- Example

```
[EXCEL-SERVER-1] [peNNHou] insertWithCsv, time: 3s 246ms type: end input: { file : file }

```