## 관리자 주문 목록 조회

### PATH
  `PATCH : /api/admin/orders`

Description
  - 관리자 권한을 가진 사용자가 전체 주문 목록을 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Query Parameters
| Name   | Type   | Required | Description                                                                    |
| ------ | ------ | -------- | ------------------------------------------------------------------------------ |
| status | String | optional | 주문 상태 필터 (`PENDING`, `PAID`, `PREPARING`, `SHIPPED`, `DELIVERED`, `CANCELLED`) |
| page   | Number | optional | 페이지 번호                                                                         |
| size   | Number | optional | 페이지 크기                                                                         |


### Response Fields
| Field                | Type          | Description |
| -------------------- | ------------- | ----------- |
| content              | Array<Object> | 주문 목록       |
| content[].orderId    | Number        | 주문 ID       |
| content[].userId     | Number        | 주문한 사용자 ID  |
| content[].nickname   | String        | 주문자 닉네임     |
| content[].status     | String        | 주문 상태       |
| content[].totalPrice | Number        | 총 주문 금액     |
| content[].orderedAt  | String        | 주문 일시       |


### Response Fields
| Field | Type | Description |
|---|---|---|
| orderId | Number | 주문 Id |
| status | String | 변경된 주문 상태 |
| cancelledAt | String | 주문 취소 일시 |

### Response - 200
```json
{
  "content": [
    {
      "orderId": 1,
      "userId": 3,
      "nickname": "홍길동",
      "status": "PAID",
      "totalPrice": 259000,
      "orderedAt": "2025-01-16T09:00:00"
    }
  ]
}
```

### Errors 
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  