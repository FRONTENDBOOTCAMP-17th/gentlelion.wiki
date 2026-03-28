## 사용자 상세 조회

### PATH
  `GET : /api/admin/users/{userId}`

Description
  - 관리자 권한을 갖는 사용자가 가입된 사용자의 상세정보를 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name   | Type   | Required | Description |
| ------ | ------ | -------- | ----------- |
| userId | Number | required | 조회할 사용자 ID  |

### Response Fields
| Field | Type | Description |
|---|---|---|
| id | Number | 사용자 ID |
| username | String | 사용자 이메일 |
| nickname | String | 사용자 닉네임 |
| role | String | 사용자 권한 |
| point | Number | 포인트 |
| createdAt | String | 가입 일시 |

### Response - 200
```json
{
  "id": 1,
  "username": "test@example.com",
  "nickname": "테스트유저",
  "role": "USER",
  "createdAt": "2025-01-15T10:30:00",
  "point": 0
}
```


### Errors
`401 : 인증이 필요합니다.`
`403 : 관리자 권한이 없습니다.`
`404 : 사용자를 찾을 수 없습니다.`