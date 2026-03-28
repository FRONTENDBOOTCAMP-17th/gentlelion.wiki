## 위시리스트 상품 삭제

### PATH
  `DELETE : /api/wishlist/{productId}`

Description
  - 로그인한 사용자의 위시리스트에 상품을 삭제합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| productId | Number | required | 삭제할 상품 ID (상품의 고유 ID를 참조) |

### Response - 204
```json
{}
```

### Errors
`403 : 삭제 권한이 없습니다.`