## 카테고리별 목록 조회

### PATH
  `GET : /api/products?category=0`

Description
  - 목록조회에서 카테고리별로 목록 조회가 가능하도록 합니다

### Query Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| category | Number | required | 상품 카테고리 (0 = 안경, 1 = 선글라스) |

### Response - 200
```json
{
  "content": [
    {
      "id": 1,
      "title": "무스비 02",
      "category": 0,
      "color": "#111111",
      "soldOut": false,
      "images": [],
      "createdAt": "2025-01-15T10:00:00"
    }
  ],
   "page": 0,
   "size": 20,
   "hasNext": true
}
```