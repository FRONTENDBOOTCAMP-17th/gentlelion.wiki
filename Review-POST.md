## 리뷰 생성

### PATH
  `POST : /api/products/{productId}/reviews`

Description
  - 상품 상세 페이지에서 후기를 작성합니다.
  - 해당 상품을 구매한 사용자만 리뷰를 작성할 수 있습니다.
     - [OrderAPI]()에서 `productId` 데이터와 [ReviewAPI](Review-GET)에서 `productId` 데이터 값이 일치하는지 확인

### Request Header
| Name          | Type   | Required | Description         |
| ------------- | ------ | -------- | ------------------- |
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name      | Type   | Required | Description   |
| --------- | ------ | -------- | ------------- |
| productId | Number | required | 리뷰를 작성할 상품 ID |


### Request Body
| Field   | Type   | Required | Description |
| ------- | ------ | -------- | ----------- |
| rating  | Number | required | 별점        |
| content | String | required | 리뷰 내용   |

### Response Fields
| Field | Type | Description |
|---|---|---|
| reviewId | Number | 생성된 리뷰 ID |
| productId | Number | 상품 ID |
| nickname | String | 작성자 닉네임 |
| rating | Number | 별점 |
| content | String | 리뷰 내용 |
| createdAt | String | 리뷰 작성 일시 |

### Response - 201
```json
{
   "reviewId": 1,
   "productId": 10,
   "nickname": "테스트유저",
   "rating": 5,
   "content": "착용감이 좋고 디자인이 깔끔합니다.",
   "createdAt": "2025-01-15T10:30:00"
}
```

### Errors
`400 : 잘못된 요청입니다.`
`401 : 인증이 필요합니다.`
`403 : 구매 이력이 없는 상품입니다.`
`404 : 상품을 찾을 수 없습니다.`
`409 : 이미 리뷰를 작성한 상품입니다.`