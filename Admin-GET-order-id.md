## 주문 상세 조회

### PATH
  `GET : /api/admin/orders/{id}`

Description
  - 관리자 권한을 가진 사용자가 특정 주문의 상세 정보를 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|
| id | Number | required | 조회할 주문 ID |

### Response Fields
| Field                  | Type          | Description |
| ---------------------- | ------------- | ----------- |
| id                     | Number        | 주문 ID       |
| userId                 | Number        | 주문한 사용자 ID  |
| nickname               | String        | 주문자 닉네임     |
| status                 | String        | 주문 상태       |
| totalPrice             | Number        | 총 주문 금액     |
| address                | String        | 배송지 주소      |
| requestMessage         | String        | 배송 요청사항     |
| orderItems             | Array<Object> | 주문 상품 목록    |
| orderItems[].productId | Number        | 상품 ID       |
| orderItems[].title     | String        | 상품명         |
| orderItems[].price     | Number        | 상품 가격       |
| orderItems[].quantity  | Number        | 주문 수량       |
| orderItems[].subtotal  | Number        | 상품별 합계 금액   |
| createdAt              | String        | 주문 일시       |




### Response - 200
```json
{
  "id": 101,
  "userId": 3,
  "nickname": "홍길동",
  "status": "PAID",
  "totalPrice": 288000,
  "address": "서울특별시 강남구 테헤란로 123",
  "requestMessage": "문 앞에 놓아주세요.",
  "orderItems": [
    {
      "productId": 10,
      "title": "무스비 02",
      "price": 129000,
      "quantity": 2,
      "subtotal": 258000
    },
    {
      "productId": 12,
      "title": "부케 02",
      "price": 30000,
      "quantity": 1,
      "subtotal": 30000
    }
  ],
  "createdAt": "2025-01-15T10:30:00"
}
```


### Errors
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 주문을 찾을 수 없습니다.`