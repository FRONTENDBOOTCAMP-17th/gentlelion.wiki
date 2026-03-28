## 상품 목록 조회

### PATH
  `GET : /api/admin/products`

Description
  - 관리자 권한을 갖는 사용자가 등록된 모든 상품 목록을 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Response Fields
| Field | Type | Description |
|---|---|---|
| content | Array<Object> | 상품 목록 |
| content[].id | Number | 상품 ID |
| content[].title | String | 상품명 |
| content[].price | Number | 가격 |
| content[].stock | Number | 재고 |
| content[].createdAt | String | 등록 일시 |

### Response - 200
```json
{
  "content": [
    {
      "id": 1,
      "title": "무스비",
      "price": 129000,
      "stock": 10,
      "createdAt": "2025-01-15T10:30:00"
    },
    {
      "id": 2,
      "title": "부케 02",
      "price": 159000,
      "stock": 0,
      "createdAt": "2025-01-16T10:30:00"
    }
  ]
}
```


### Errors
`401 : 인증이 필요합니다.`
`403 : 관리자 권한이 없습니다.`