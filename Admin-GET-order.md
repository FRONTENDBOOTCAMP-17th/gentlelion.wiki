## 주문 목록 조회

### PATH
  `GET : /api/admin/orders`

Description
  - 관리자 권한을 갖는 사용자가 주문 목록을 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Response Fields
| Field                | Type          | Description |
| -------------------- | ------------- | ----------- |
| content              | Array<Object> | 주문 목록       |
| content[].id         | Number        | 주문 ID       |
| content[].userId     | Number        | 주문한 사용자 ID  |
| content[].nickname   | String        | 주문자 닉네임     |
| content[].totalPrice | Number        | 총 주문 금액     |
| content[].status     | String        | 주문 상태       |
| content[].createdAt  | String        | 주문 일시       |



### Response - 200
```json
{
  "content": [
    {
      "id": 1,
      "userId": 3,
      "nickname": "홍길동",
      "totalPrice": 258000,
      "status": "COMPLETED",
      "createdAt": "2025-01-15T10:30:00"
    },
    {
      "id": 2,
      "userId": 5,
      "nickname": "장영실",
      "totalPrice": 159000,
      "status": "CANCELLED",
      "createdAt": "2025-01-16T12:00:00"
    }
  ]
}
```


### Errors
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  