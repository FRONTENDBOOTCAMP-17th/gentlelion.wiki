## 위시리스트 상품 추가

### PATH
  `POST : /api/wishlist`

Description
  - 로그인한 사용자의 위시리스트에 상품을 추가합니다.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| productId | Number | required | 위시리스트에 추가할 [상품 ID](Products-GET-LIST) (상품의 고유 ID를 참조) |

### Response - 201
```json
{
  "wishlistId": 1,
  "productId": 1,
  "createdAt": "2025-01-15T10:30:00"
}
```

### Errors
`401 : 인증이 필요합니다.`
`404 : 상품을 찾을 수 없습니다.`
`409 : 이미 위시리스트에 등록된 상품입니다.`