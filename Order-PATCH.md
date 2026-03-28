## 주문 취소

### PATH
  `PATCH : /api/order/{orderId}`

Description
  - 로그인한 사용자의 주문 상태를 취소로 변경합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| orderId | Number | required | 취소할 주문 ID |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| status | String | required | 변경할 주문 상태 (`CANCELLED`) |

### Response Fields
| Field | Type | Description |
|---|---|---|
| orderId | Number | 주문 Id |
| status | String | 변경된 주문 상태 |
| cancelledAt | String | 주문 취소 일시 |

### Request Example
```json
{
  "status": "CANCELLED"
}
```

### Response - 200
```json
{
  "orderId": 1,
  "status": "CANCELLED",
  "cancelledAt": "2025-01-16T10:30:00"
}
```

### Errors 
`401 : 인증이 필요합니다.`  
`403 : 취소 권한이 없습니다.`  
`404 : 주문을 찾을 수 없습니다.`  
`409 : 이미 취소된 주문입니다.`  
`409 : 배송이 시작된 주문은 취소할 수 없습니다.`