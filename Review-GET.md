## 리뷰 조회

### PATH
  `GET : /api/poducts/{productId}/reviews`
- [상품 API 하위 리소스 형태](Products-GET-LIST-id)


Description
  - 상품 목록에서 후기를 조회합니다.

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| productId | Number | required | 리뷰를 조회할 상품 ID |

### Response Fields
| Field | Type | Description |
|---|---|---|
| content | Array<Obj> | 리뷰 목록 |
| content[].reviewId | Number | 리뷰 ID |
| content[].productId | Number | [상품 ID](Products-GET-LIST-id) |
| content[].nickname | String | [작성자 닉네임](Auth-GET) |
| content[].rating | Number | 별점 |
| content[].content | String | 리뷰 내용 |
| content[].createdAt | String | 리뷰 작성 일시 |
| page | Number | 현재 페이지 번호 |
| size | Number | 페이지당 리뷰 수 |
| hasNext | Boolean | 다음 페이지 존재 여부 |

### Response - 200
```json
{
  "content": [
    {
      "reviewId": 1,
      "productId": 10,
      "nickname": "테스트유저",
      "rating": 5,
      "content": "착용감이 좋고 디자인이 깔끔합니다.",
      "createdAt": "2025-01-15T10:30:00"
    }
  ],
  "page": 0,
  "size": 10,
  "hasNext": true
}
```