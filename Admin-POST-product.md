## 상품 등록

### PATH
  `POST : /api/admin/products`

Description
  - 관리자 권한을 갖는 사용자가 새로운 상품을 등록합니다.

### Request Body
| Field       | Type          | Required | Description               |
| ----------- | ------------- | -------- | ------------------------- |
| title       | String        | required | 상품명                       |
| price       | Number        | required | 가격                        |
| stock       | Number        | required | 재고                        |
| category    | Number        | required | 상품 카테고리(0 = 안경, 1 = 선글라스) |
| color       | String        | required | 상품 색상 코드                  |
| description | String        | optional | 상품 설명                     |
| images      | Array<String> | optional | 상품 이미지 URL 목록             |

### Response Fields
| Field       | Type          | Description   |
| ----------- | ------------- | ------------- |
| id          | Number        | 생성된 상품 ID     |
| title       | String        | 상품명           |
| price       | Number        | 가격            |
| stock       | Number        | 재고            |
| category    | Number        | 상품 카테고리       |
| color       | String        | 상품 색상 코드      |
| description | String        | 상품 설명         |
| images      | Array<String> | 상품 이미지 URL 목록 |
| createdAt   | String        | 등록 일시         |


### Response - 201
```json
{
  "id": 1,
  "title": "무스비 02",
  "price": 129000,
  "stock": 10,
  "category": 1,
  "color": "#111111",
  "description": "심플한 블랙 프레임 선글라스",
  "images": [
    "https://example.com/products/musubi-02-1.jpg",
    "https://example.com/products/musubi-02-2.jpg"
  ],
  "createdAt": "2025-01-15T10:30:00"
}
```


### Errors
`400 : 잘못된 요청입니다.`  
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  