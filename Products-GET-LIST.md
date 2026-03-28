## 상품 목록 조회 + 검색 결과 조회

### PATH
  `GET : /api/products`
  `GET : /api/products?search=무스비`

Description
  - 등록되어있는 상품의 목록을 조회합니다.
  - 상품페이지에서 상품을 보여주는 용도로 사용됩니다.
  - 상품명을 검색했을때 텍스트와 일치하는 결과가 있다면 조회합니다.

### Query Parameters
| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| page | `Number` | optional | 0 | 페이지 번호(0부터 시작) |
| category | `Number` | optional | - | 상품 카테고리(0 = 안경, 1 = 선글라스) |
| color | `String`| optional | - | 상품 색상 코드 |
| search | `String`| optional | - | 상품명 검색어 |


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