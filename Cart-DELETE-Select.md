## 장바구니 선택 삭제

### PATH
  `DELETE : /api/cart/{cartId}`

Description
  - 로그인한 사용자의 장바구니 목록에 추가합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| cartId | Number | required | 삭제할 장바구니 ID |

### Response - 204
 - `none`

### Errors
`401 : 인증이 필요합니다.`
`403 : 삭제 권한이 없습니다.`
`404 : 장바구니 항목을 찾을 수 없습니다.`