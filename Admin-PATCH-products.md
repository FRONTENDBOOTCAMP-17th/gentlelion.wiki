## 상품 정보 수정

### PATH
  `PATCH : /api/admin/products/{id}`

Description
  - 관리자 권한을 갖는 사용자가 특정 상품의 정보를 수정합니다.
  - 관리자가 상품 정보를 변경하면 [상품조회API](Products-GET-LIST-id) 같은 리소스를 참조합니다.

### Request Header
| Name | Type | Required | Description |
|---|---|---|---|
| Authorization | String | required | Bearer access token |

### Path Parameters
| Name | Type | Required | Description |
|---|---|---|---|
| id | Number | required | 수정할 상품 ID |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| title | String | optional | 상품명 |
| content | String | optional | 상품 상세 설명 |
| color | String | optional | 상품 색상 코드 (예: #111111) |
| soldOut | Boolean | optional | 상품 품절 여부 |
| images | Array<String> | optional | 상품 이미지 URL 목록 |
| dimensions | Object | optional | 상품 치수 정보 |
| dimensions.lensWidth | Number | optional | 렌즈 너비 |
| dimensions.bridge | Number | optional | 브릿지 |
| dimensions.frameFront | Number | optional | 프레임 프론트 |
| dimensions.templeLength | Number | optional | 템플 길이 |
| dimensions.lensHeight | Number | optional | 렌즈 높이 |
| dimensions.unit | String | optional | 단위 (mm) |

### Response Fields
| Field | Type | Description |
|---|---|---|
| id | Number | 상품 ID |
| title | String | 상품명 |
| content | String | 상품 상세 설명 |
| color | String | 상품 색상 코드 (예: #111111) |
| soldOut | Boolean | 상품 품절 여부 |
| images | Array<String> | 상품 이미지 URL 목록 |
| dimensions | Object | 상품 치수 정보 |
| dimensions.lensWidth | Number | 렌즈 너비 |
| dimensions.bridge | Number | 브릿지 |
| dimensions.frameFront | Number | 프레임 프론트 |
| dimensions.templeLength | Number | 템플 길이 |
| dimensions.lensHeight | Number | 렌즈 높이 |
| dimensions.unit | String | 단위 (mm) |
| createdAt | String | 상품 등록 일시 |

### Response - 200
```json
{
  "id": 1,
  "title": "무스비 02",
  "content": "세부 정보",
  "color": "#111111",
  "soldOut": false,
  "images": [],
  "dimensions": {
    "lensWidth": 152.9,
    "bridge": 0,
    "frameFront": 162.9,
    "templeLength": 109.3,
    "lensHeight": 44.7,
    "unit": "mm"
  },
  "createdAt": "2025-01-15T10:00:00"
}
```

### Errors
`400 : 유효하지 않은 요청 값입니다.`  
`401 : 인증이 필요합니다.`  
`403 : 관리자 권한이 없습니다.`  
`404 : 상품을 찾을 수 없습니다.`