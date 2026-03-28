## 상품 상세 조회

### PATH
  `GET : /api/products/{id}`

Description
  - 등록되어있는 상품의 상세 정보를 조회합니다.
  - 상품의 미리보기를 눌러 상품의 자세한 정보가 포함되어있는 페이지에서 사용합니다.

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| id | `Number` | Required | 상품 ID |

### Response Field
| Field | Type | Description |
|------|------|-------------|
| soldOut | Boolean | 상품 품절 여부 (true = 품절, false = 판매중) |

### Response - 200
```json
{
  "id": 1,
  "title": "무스비 02",
  "content": "세부 정보",
  "soldOut": true,
  "images": [],
  "createdAt": "2025-01-15T10:00:00"
}
```