## 회원가입

### PATH
  `POST : /api/auth/login`

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| username | String | required | 아이디 |
| password | String | required | 비밀번호 |


Description
  - 아이디와 비밀번호로 로그인하여 JWT 토큰을 발급 받습니다.

### Response - 200

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "testuser01",
    "nickname": "테스트유저",
    "createdAt": "2025-01-15T10:30:00",
    "point": 0
  }
  "admin": {
    "id": 1,
    "username": "Admin",
    "nickname": "어드민",
    "createdAt": "2025-01-15T10:30:00",
    "point": 0
  }
}
```

### Errors
`401 : 아이디 또는 비밀번호가 올바르지 않습니다.`