## 주문 생성

### PATH
  `POST : /api/order`

Description
  - 로그인한 사용자가 상품을 주문합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Request Body
| Field             | Type          | Required | Description |
| ----------------- | ------------- | -------- | ----------- |
| items             | Array<Object> | required | 주문할 상품 목록   |
| items[].productId | Number        | required | 상품 ID       |
| items[].quantity  | Number        | required | 주문 수량       |
| address           | String        | required | 배송지 주소      |
| firstName         | String        | required | 주문자 성       |
| lastName          | String        | required | 주문자 이름      |
| phone             | String        | required | 주문자 연락처     |


### Request Example
```json
{
  "items": [
    {
      "productId": 1,
      "quantity": 2
    }
  ],
  "address": "서울시 성북구 ...",
  "firstName": "홍",
  "lastName": "길동",
  "phone": "01012341234"
}
```

### Response - 201
```json
{
  "orderId": 1,
  "totalPrice": 259000,
  "orderedAt": "2025-01-16T09:00:00"
}
```

### Errors
`400 : 잘못된 요청입니다. // 수량이 1미만, 배송 정보 누락`  
`401 : 인증이 필요합니다.`  
`404 : 상품을 찾을 수 없습니다.`  
`409 : 품절된 상품은 주문할 수 없습니다.`