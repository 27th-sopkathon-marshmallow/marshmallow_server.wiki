## [GET] 방 결과 정보 가져오기
(시간 완료 후, 확인 버튼 눌렀을 때)

***방의 id***

| 메소드 | 경로          | 짧은 설명   |
| ------ | ------------- | ----------- |
| GET   | /room/:id/finish | 방 결과 정보 가져오기 |

### 요청 헤더

```json
Content-Type: application/json
```

### 응답 바디

| key      | 설명            | 타입   | 비고 |
| -------- | --------------- | ------ | ---- |
| participants    | 참여자 nickname, percent      | [ ] |      |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "방 결과 정보 가져오기 성공",
    "data": {
        "Participant": [
          {
            "nickname": "지현",
            "percent": 40
          },
          {
            "nickname": "재은",
            "percent": 20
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
    "message": "방 결과 정보 가져오기 실패"
}
```