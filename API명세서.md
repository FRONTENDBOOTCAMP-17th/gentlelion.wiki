# 사용 가이드
 - [API동작흐름도](https://www.figma.com/design/Wl4PONfUzYXLKX80Di2idD/GentleLion?node-id=255-30&t=fuL3SLST6N9ZxutL-1)
 - [데이터 구조](데이터구조)
 - [사용법](사용법)
---

# Auth API

- GET  

  - [내 정보 조회](Auth-GET)

- POST

  - [회원가입](Auth-POST-SIGNUP)
  - [로그인](Auth-POST-LOGIN)

- PATCH

  - [회원정보 수정](Auth-PATCH-CORRECTION)

- DELETE

  - [회원탈퇴](Auth-DELETE)

---

# Product API
`상품`

- GET

  - [상품 목록 조회 및 검색](Products-GET-LIST)
  - [상품 상세 조회](Products-GET-LIST-id)
  - [카테고리별 상품 조회](Products-GET-LIST-category)

---

# Wishlist API
`찜하기`

- GET

  - [위시리스트 조회](Whishlist-GET-LIST)

- POST

  - [위시리스트 상품 추가](Whishlist-POST-LIST)

- DELETE

  - [위시리스트 상품 삭제](Whishlist-DELETE-List)

---

# Reviews API
`상품 페이지에 달리는 리뷰`

- GET

  - [리뷰 조회](Review-GET)

- POST

  - [리뷰 생성](Review-POST)

- PUT

  - [리뷰 수정](Review-PUT)

- DELETE

  - [리뷰 삭제](Review-DELETE)

---

# Cart API
`장바구니`

- GET

  - [장바구니 조회](Cart-GET)

- POST

  - [장바구니 상품 추가](Cart-POST)

- DELETE

  - [장바구니 상품 선택 삭제](Cart-DELETE-Select)
  - [장바구니 상품 전체 삭제](Cart-DELETE-All)

---

# Order API
`주문/결제`

- GET

  - [주문 목록 조회](Order-GET-List)
  - [주문 상세 조회](Order-GET-List-id)

- POST

  - [주문 생성](Order-POST)

- PATCH

  - [주문 취소](Order-PATCH)

---

# Admin API
`관리자 전용 기능`

- GET

  - [사용자 목록 조회](Admin-GET-users)
  - [사용자 상세 조회](Admin-GET-users-id)
  - [상품 목록 조회](Admin-GET-product)
  - [상품 상세 조회](Admin-GET-product-id)
  - [리뷰 목록 조회](Admin-GET-review)
  - [주문 목록 조회](Admin-GET-order)
  - [주문 상세 조회](Admin-GET-order-id)

- POST

  - [상품 등록](Admin-POST-product)

- PATCH

  - [사용자 상태 수정](Admin-PATCH-users)
  - [상품 정보 수정](Admin-PATCH-products)
  - [리뷰 상태 수정](Admin-PATCH-reviews)
  - [주문 상태 수정](Admin-PATCH-orders)

- DELETE

  - [사용자 삭제](Admin-DELETE-Auth)
  - [상품 삭제](Admin-DELETE-Products)
  - [리뷰 삭제](Admin-DELETE-reviews)