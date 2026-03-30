## 상품 상세 조회

### PATH
  `GET : /api/admin/products/{id}`

Description
  - 관리자 권한을 갖는 사용자가 등록된 상품을 상세 조회합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| id | Number | required | 조회할 상품 ID |

### Response Fields
| Field | Type | Description |
|---|---|---|
| id | Number | 상품 ID |
| title | String | 상품명 |
| price | Number | 가격 |
| stock | Number | 재고 |
| createdAt | String | 등록 일시 |
| lensWidth | Number | 렌즈 너비 |
| bridge | Number | 브릿지 |
| frameFront | Number | 프레임 프론트 |
| templeLength | Number | 템플 길이 |
| lensHeight | Number | 렌즈 높이 |
| unit | String | 단위 (mm) |

### Response - 200
```json
{
  "id": 1,
  "title": "무스비 02",
  "price": 298,000,
  "content": "세부 정보",
  "color": "#111111",
  "soldOut": true,
  "stock": 45,
  "images": [],
  "dimensions": {
    "lensWidth": 152.9,
    "bridge": 0,
    "frameFront": 162.9,
    "templeLength": 109.3,
    "lensHeight": 44.7,
    "unit": "mm"
  },
  "createdAt": "2025-01-15T10:00:00",
}
```


### Errors
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 상품을 찾을 수 없습니다.`