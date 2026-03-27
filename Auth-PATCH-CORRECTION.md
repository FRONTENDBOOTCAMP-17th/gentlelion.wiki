## 회원정보 수정

### PATH
  `PATCH: /api/auth/me`

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| nickname | String | required | 닉네임 (2~20자) |


Description
  - 회원정보가 저장된 내용을 변경합니다.

### Response - 200

```json
{
  "id": 1,
  "nickname": "테스트유저",
}
```

### Errors
`400 : 잘못된 요청입니다.`
`401 : 인증이 필요합니다.`