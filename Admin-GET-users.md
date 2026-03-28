## 사용자 목록조회

### PATH
  `GET : /api/admin/users`

Description
  - 관리자 권한을 갖는 사용자가 가입된 사용자의 목록을 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Response Fields
| Field | Type | Description |
|---|---|---|
| content | Array<Object> | 사용자 목록 |
| content[].id | Number | 사용자 ID |
| content[].username | String | 사용자 이메일 |
| content[].nickname | String | 사용자 닉네임 |
| content[].role | String | 사용자 권한 |
| content[].point | String | 포인트 |
| content[].createdAt | String | 가입 일시 |

### Response - 200
```json
{
  "content": [
    {
      "id": 1,
      "username": "test@example.com",
      "nickname": "테스트유저",
      "role": "USER",
      "createdAt": "2025-01-15T10:30:00",
      "point": 0
    },
    {
      "id": 2,
      "username": "admin@example.com",
      "nickname": "어드민",
      "role": "ADMIN",
      "createdAt": "2025-01-16T10:30:00",
      "point": 0
    }
  ]
}
```


### Errors
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`