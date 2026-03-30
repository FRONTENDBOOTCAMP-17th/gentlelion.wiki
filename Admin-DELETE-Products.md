## 상품 삭제

### PATH
  `PATCH : /api/admin/products/{id}`

Description
  - 관리자 권한을 갖는 사용자가 등록된 상품을 삭제합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| id | Number | required | 삭제할 상품 ID |

### Response - 204
 - `none`

### Errors
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 상품을 찾을 수 없습니다.`