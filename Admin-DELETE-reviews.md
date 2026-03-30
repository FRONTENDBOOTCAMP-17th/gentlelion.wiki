## 리뷰 삭제

### PATH
  `PATCH : /api/admin/reviews/{reviewId}`

Description
  - 관리자 권한을 갖는 사용자가 등록된 리뷰를 삭제합니다.
  - 수정된 리뷰 상태는 [관리자 리뷰 목록 조회](Admin-GET-review) 및 [사용자 리뷰 조회](Review-GET)에 더 이상 조회되지 않습니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| reviewId | Number | required | 삭제할 리뷰 ID |

### Response - 204
 - `none`

### Errors

`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 리뷰를 찾을 수 없습니다.`