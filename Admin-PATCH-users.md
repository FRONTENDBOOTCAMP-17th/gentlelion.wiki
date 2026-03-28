## 사용자 상태 수정

### PATH
  `PATCH : /api/admin/users/{id}`

Description
  - 관리자 권한을 갖는 사용자가 특정 사용자의 상태(권한 등)를 수정합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| id | Number | required | 수정할 사용자 ID |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| role | String | optional | 사용자 권한 (USER, ADMIN 등) |
| point | Number | optional | 사용자 포인트 |

### Response - 200
```json
{
  "id": 1,
  "username": "test@example.com",
  "nickname": "테스트유저",
  "role": "ADMIN",
  "createdAt": "2025-01-15T10:30:00",
  "point": 1000
}
```

### Errors
`400 : 유효하지 않은 요청 값입니다.`  
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 사용자를 찾을 수 없습니다.`