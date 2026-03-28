## 리뷰 상태 수정

### PATH
  `PATCH : /api/admin/reviews/{reviewId}`

Description
  - 관리자 권한을 갖는 사용자가 등록된 리뷰의 상태를 수정합니다.
  - 수정된 리뷰 상태는 [관리자 리뷰 목록 조회](Admin-GET-review) 및 [사용자 리뷰 조회](Review-GET)에 반영됩니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| reviewId | Number | required | 상태를 수정할 리뷰 ID |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| status | String | required | 리뷰 상태 (`VISIBLE`, `HIDDEN`) |

### Response Fields
| Field | Type | Description |
|---|---|---|
| reviewId | Number | 리뷰 ID |
| productId | Number | 상품 ID |
| userId | Number | 작성자 ID |
| nickname | String | 작성자 닉네임 |
| content | String | 리뷰 내용 |
| rating | Number | 평점 |
| status | String | 리뷰 상태 |
| createdAt | String | 작성 일시 |
| updatedAt | String | 상태 수정 일시 |

### Response - 200
```json
{
  "reviewId": 1,
  "productId": 10,
  "userId": 3,
  "nickname": "홍길동",
  "content": "착용감이 좋습니다.",
  "rating": 5,
  "status": "HIDDEN",
  "createdAt": "2025-01-15T10:30:00",
  "updatedAt": "2025-01-16T12:00:00"
}
```

### Errors

`400 : 유효하지 않은 요청 값입니다.`  
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 리뷰를 찾을 수 없습니다.`