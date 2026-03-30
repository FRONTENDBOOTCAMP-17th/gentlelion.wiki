## 리뷰 목록 조회

### PATH
  `GET : /api/admin/reviews`

Description
  - 관리자 권한을 갖는 사용자가 등록된 리뷰 목록을 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Response Fields
| Field               | Type          | Description |
| ------------------- | ------------- | ----------- |
| content             | Array<Object> | 리뷰 목록       |
| content[].reviewId  | Number        | 리뷰 ID       |
| content[].productId | Number        | 상품 ID       |
| content[].userId    | Number        | 작성자 ID      |
| content[].nickname  | String        | 작성자 닉네임      |
| content[].content   | String        | 리뷰 내용       |
| content[].rating    | Number        | 평점          |
| content[].status    | String        | 리뷰 상태          |
| content[].createdAt | String        | 작성 일시       |


### Response - 200
```json
{
  "content": [
    {
      "reviewId": 1,
      "nickname": "홍길동",
      "productId": 10,
      "userId": 3,
      "content": "착용감이 좋습니다.",
      "rating": 5,
      "status": "HIDDEN",
      "createdAt": "2025-01-15T10:30:00"
    },
    {
      "reviewId": 2,
      "nickname": "장영실",
      "productId": 12,
      "userId": 5,
      "content": "디자인이 마음에 들어요.",
      "rating": 4,
      "status": "VISIBLE",
      "createdAt": "2025-01-16T12:00:00"
    }
  ]
}
```


### Errors
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  