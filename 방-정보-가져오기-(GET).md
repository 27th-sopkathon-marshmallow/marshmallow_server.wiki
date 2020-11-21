## [GET] 방 정보 가져오기
(코드번호 입력 후, 닉네임과 투두리스트 작성까지 끝낸 후 완료 버튼 눌렀을 때)

| 메소드 | 경로          | 짧은 설명   |
| ------ | ------------- | ----------- |
| GET   | /room/:id | 방 정보 가져오기 |

### 요청 헤더

```json
Content-Type: application/json
```

### 요청 바디

| key      | 설명            | 타입   | 비고     |
| -------- | --------------- | ------ | -------- |
| id       | 방 id   | Int | NOT-NULL |

### 응답 바디

| key      | 설명            | 타입   | 비고 |
| -------- | --------------- | ------ | ---- |
| title | 방 제목  | String |      |
| startTime | 시작 시간 | String |      |
| limitTime   | 제한 시간 | String |      |
| Participant | 참가자    | [ ]    |      |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "방 정보 가져오기 성공",
    "data": {
        "title": "오후 7시 축구 경기",
        "startTime": "2020-11-22 11:00:00",
        "limitTime": "2020-11-22 14:00:00",
      	"Participant": [
          {
            "nickname": "지현"
          }, 
          {
            "nickname": "재은"
          }
        ]
    }
}
```

#### 실패

* Request null values (id 값이 들어오지 않음) 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

* 서버 내부 에러

```json
{
    "status": 500,
    "success": false,
    "message": "방 정보 가져오기 실패"
}
```