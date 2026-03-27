## 회원정보 삭제

### PATH
  `DELETE: /api/auth/me`

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| password | String | required | 비밀번호 |


Description
  - 현재 로그인한 사용자의 회원정보를 삭제하고 회원 탈퇴를 처리합니다.

### Response - 204
  - `none`

### Errors
`400 : 비밀번호가 일치하지 않습니다.`
`401 : 인증이 필요합니다.` // 회원삭제 중간에 토큰 만료가되는 희박한 가능성이 있음