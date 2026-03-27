## 회원가입

### PATH
  `POST : /api/auth/signup`

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| username | String | required | 아이디 (4~20자, 영문/숫자) |
| password | String | required | 비밀번호 (4~20자) |
| nickname | String | required | 닉네임 (2~20자) |


Description
  - 회원 정보를 저장합니다.

### Response - 201
> 일반유저
```json
{
  "id": 1,
  "username": "test@example.com",
  "nickname": "테스트유저",
  "role": "user",
  "createdAt": "2025-01-15T10:30:00",
  "point" : 0,
}
```

> 관리자
```json
{
  "id": 2,
  "username": "admin@example.com",
  "nickname": "어드민",
  "role": "admin",
  "createdAt": "2025-01-165T10:30:00",
  "point" : 0,
}
```

### Errors
`409 : 이미 사용 중인 아이디입니다.`