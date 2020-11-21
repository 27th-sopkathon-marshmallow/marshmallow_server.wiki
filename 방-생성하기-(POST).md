## [POST] 방 생성하기

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    | /room/create | 방 생성하기 |
### 요청 헤더
```json
Content-Type: application/json
```
### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| title | 방 제목 | String | -------- |
| limitTime | 제한 시간 | String | -------- |
| startTime | 시작 시간 | String | -------- |

### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |
| title | 방 제목 | String | -------- |
| limitTime | 제한 시간 | String | -------- |
| startTime | 시작 시간 | String | -------- |
| code | 생성된 방 코드 | String | -------- |


#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "방 생성 성공",
    "data": {
        "title": "test",
        "limitTime": "13:00:00p",
        "startTime": "12:00:00p",
        "code": "HLIwi3Ga6/WMVb0h/vOyfGeDPeXwepz0U6Q+XO4zbdUEQeK45OwwkhDwaMVx/JA5fizgjX36Ur025KgsyAVGew=="
    }
}
```

#### 실패
* Request null values (title, limitTime 값이 들어오지 않음) 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

* 서버 내부 에러
```json
{
    "status": 500,
    "success": false,
    "message": "로그인 실패."
}
```
------
