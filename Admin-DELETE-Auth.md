## 사용자 삭제

### PATH
  `DELETE: /api/admin/users/{userId}`

Description
  - 관리자 권한을 가진 사용자가 특정 사용자의 회원정보를 삭제합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name   | Type   | Required | Description |
| ------ | ------ | -------- | ----------- |
| userId | Number | required | 삭제할 사용자 ID  |

### Response - 204
  - `none`

### Errors
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 사용자를 찾을 수 없습니다.`  
`409 : 관리자 계정은 삭제할 수 없습니다.`