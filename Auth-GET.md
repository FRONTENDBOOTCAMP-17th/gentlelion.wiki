## 내 정보 조회

### PATH
  `GET : /api/auth/me`

### Request Header
```js
Content-Type: application/json
```

Description
  - 현재 로그인한 사용자의 정보를 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Response - 200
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
`401 : 아이디 또는 비밀번호가 올바르지 않습니다.`