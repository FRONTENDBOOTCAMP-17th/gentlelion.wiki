## 주문 상세 조회

### PATH
  `GET : /api/order/{orderId}`

Description
  - 로그인한 사용자의 주문을 상세 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| orderId | Number | required | 조회할 주문 ID |

### Response Fields
| Field                      | Type          | Description |
| -------------------------- | ------------- | ----------- |
| content                    | Array<Object> | 주문 목록       |
| content[].orderId          | Number        | 주문 ID       |
| content[].quantity         | Number        | 주문 수량       |
| content[].product          | Object        | 주문한 상품 정보   |
| content[].product.id       | Number        | 상품 ID       |
| content[].product.title    | String        | 상품명         |
| content[].product.category | Number        | 상품 카테고리     |
| content[].product.color    | String        | 상품 색상 코드    |
| content[].product.soldOut  | Boolean       | 상품 품절 여부    |
| content[].orderedAt        | String        | 주문 일시       |
| content[].address          | String        | 배송지 주소      |
| content[].firstName        | String        | 주문자 성       |
| content[].lastName         | String        | 주문자 이름      |
| content[].phone            | String        | 주문자 연락처     |
| content[].orderPrice | Number | 주문 금액 |


### Response - 200
```json
{
  "content": [
    {
      "orderId": 1,
      "quatity" : 1,
      "product": {
        "id": 1,
        "title": "무스비 02",
        "category": 0,
        "color": "#111111",
        "soldOut": true,
      },
      "orderedAtt": "2025-01-16T09:00:00",
      "address" : "서울시 성북구 ...",
      "firstname" : "홍",
      "lastname" : "길동",
      "phone" : "01012341234"
      "orderPrice" : 259000
    }
  ]
}
```

### Errors
`401 : 인증이 필요합니다.`
`403 : 조회 권한이 없습니다.`
`404 : 주문을 찾을 수 없습니다.`