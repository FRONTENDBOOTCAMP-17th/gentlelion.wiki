## 위시리스트 조회

### PATH
  `GET : /api/wishlist`

Description
  - 등록되어있는 위시리스트의 목록을 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Response Fields
| Field | Type | Description |
|---|---|---|
| content | Array<Object> | 위시리스트 목록 |
| content[].wishlistId | Number | 위시리스트 ID |
| content[].product | Object | 상품 정보 |
| content[].product.id | Number | 상품 ID |
| content[].product.title | String | 상품명 |
| content[].product.category | Number | 상품 카테고리 |
| content[].product.color | String | 상품 색상 코드 |
| content[].product.soldOut | Boolean | 상품 품절 여부 |
| content[].product.images | Array<String> | 상품 이미지 URL 목록 |
| content[].product.createdAt | String | 상품 생성 일시 |
| content[].notificationEnabled | Boolean | 재입고 알림 활성화 여부 |
| content[].notificationType | String | 알림 유형 |
| content[].addedAt | String | 위시리스트 등록 일시 |

### Response - 200
```json
{
  "content": [
    {
      "wishlistId": 1,
      "product": {
        "id": 1,
        "title": "무스비 02",
        "category": 0,
        "color": "#111111",
        "soldOut": true,
        "images": [
          "https://example.com/image1.jpg"
        ],
        "createdAt": "2025-01-15T10:00:00"
      },
      "notificationEnabled": true,
      "notificationType": "RESTOCK",
      "addedAt": "2025-01-16T09:00:00"
    }
  ]
}
```

### Errors
`401 : 인증이 필요합니다.`