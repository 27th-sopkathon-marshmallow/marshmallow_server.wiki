## [POST] 방 코드로 들어가기

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    | /room/join | 방 코드로 들어가기 |
### 요청 헤더
```json
Content-Type: application/json
```
### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
|code | 방 코드 | String | 방 들어갈 때 필요한 코드 |

### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |
| title         | 방 이름                  | String  |               |
| limitTime       | 제한 시간                 | String  |               |
| startTime       | 시작 시간                 | String  |               |

#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "방 코드로 들어가기 조회성공",
    "data": {
        "title": "adfad",
        "limitTime": "12:00:00p",
        "startTime": "13:00:00p"
    }
}
```

#### 실패
* Request null values (code 값이 들어오지 않음, 아무값도 들어오지 않은 경우) 
```json
{
    "status": 400,
    "success": false,
    "message": "방 코드가 제대로 되지 않았음"
}
```

* miss matched code (코드 불일치, 존재하지 않는 코드의 경우) 
```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 방입니다"
}
```

* 서버 내부 에러
```json
{
    "status": 500,
    "success": false,
    "message": ""
}
```
------
