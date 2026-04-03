# gentlelion

젠틀몬스터 공식 웹사이트를 클론코딩한 프론트엔드 프로젝트입니다.

---

## 프로젝트 소개

**gentlelion**은

바닐라 프로젝트의 방식을 중점적으로 맞춰 [젠틀몬스터](https://www.gentlemonster.com/kr/ko) 홈페이지를 클론코딩하는것을 목적으로 합니다.

#### 공동 목표
- 팀원들간의 원활한 의사소통
- 코드 컨벤션 유지를 위해 노력
- 공통 컴포넌트, 디자인 요소를 유지
- 트러블 슈팅 발생시 팀원 모두가 해결책 제시
- 기능 명세서, 문서화 전략

---

### 핵심 목표

- REST API 기반 데이터 처리
- CRUD 흐름 이해 및 구현
- 시맨틱한 마크업 구조 설계
- 실제 서비스와 유사한 UI/UX 구현

---

## 팀원 소개

| 이름 | 역할 |
|------|------|
| [김도혁](김도혁) | 조장 |
| [최유종](최유종) | 팀원 |
| [장종호](장종호) | 팀원 |
  
- 이름을 누르면 진행한 내용들을 자세히 확인해볼 수 있습니다.

---

## 스크럼 캘린더

> 날짜를 클릭하면 해당 날짜의 스크럼 회의 내용을 확인할 수 있습니다.

### 2026년 3월

| 일 | 월 | 화 | 수 | 목 | 금 | 토 |
|----|----|----|----|----|----|----|
| 1  | 2  | 3  | 4  | 5  | 6  | 7  |
| 8  | 9 | 10 | 11 | 12 | 13 | 14 |
| 15 | 16 | 17 | 18 | 19 | 20 | 21 |
| 22 | 23 | 24 | 25 | **[26](2026-03-26)** | **[27](2026-03-27)** | 28 |
| 29 | [30](2026-03-30) | 31 |    |    |    |    |

### 2026년 4월

| 일 | 월 | 화 | 수 | 목 | 금 | 토 |
|----|----|----|----|----|----|----|
|    |    |    | 1  | **[2](2026-04-02)**  | **[3](2026-04-03)**  | 4  |
| 5  | 6  | 7  | 8  | 9  | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 | 18 |
| 19 | 20 | 21 | 22 | 23 | 24 | 25 |
| 26 | 27 | 28 | 29 | 30 |    |    |

```
프로젝트 기간(2026-03-26 ~ 2026-04-20 )
```

---

## 브랜치 전략

- main: 배포 브랜치
- develop: 개발 통합 브랜치
- feature/*: 기능 개발

예시:
feature/이슈번호-login-add
feature/이슈번호-product-list

---

## 커밋 컨벤션

- feat: 기능 추가
- fix: 버그 수정
- docs: 문서 수정
- design: 스타일 변경
- refactor: 리팩토링

---

## API

### GET /products
상품 목록 조회

### POST /products
상품 생성

### PATCH /products/:id
상품 수정

### DELETE /products/:id
상품 삭제

---

## 🛠️ 기술 스택

### UI / UX
![Figma](https://img.shields.io/badge/Figma-000000?style=for-the-badge&logo=figma&logoColor=white)

---

### Frontend
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)

---

### 개발 환경 / 번들러
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

---

### 의사소통
![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)

---

### 배포
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)