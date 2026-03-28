## 장바구니 전체 삭제

### PATH
  `DELETE : /api/cart`

Description
  - 사용자의 장바구니 항목을 모두 삭제합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Response - 204
 - `none`

### Errors
`401 : 인증이 필요합니다.`