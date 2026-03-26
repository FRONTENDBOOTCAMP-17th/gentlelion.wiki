# 스크럼 회의 내용

- 아이스브레이킹
- 프로젝트 주제 선정
- 프로젝트의 전반적인 그림을 그림

- 공통컴포넌트 구체화
- [Figma](https://www.figma.com/design/Wl4PONfUzYXLKX80Di2idD/GentleLion?node-id=0-1&t=a06E8ogu60RvJLMj-1) 활용을 통해 협업간에 필요한 UI/UX 작업 디테일링 개선

- 작업 분담
- 최유종: Index 페이지 → Header 작업중
- 장종호: Collection 페이지 작업중
- 김도혁: Sunglasses 페이지 작업중

---

## 폴더구조

```text
gentlelion/
├─ .github/
│  └─ ISSUE_TEMPLATE/      # 이슈 템플릿
├─ public/                 # 정적 파일
├─ src/
│  ├─ components/          # 재사용 컴포넌트
│  │  ├─ sunglasses/       # 예) 선글라스 관련 컴포넌트 스크립트
│  │  ├─ style.css         # 컴포넌트 전용 스타일
│  │  └─ submenu.html      # 서브메뉴 마크업
│  ├─ images/              # 이미지 에셋
│  ├─ pages/               # 페이지 단위 마크업
│  │  └─ sunglasses.html
│  ├─ main.js              
│  └─ style.css            # 전역 스타일
├─ .gitignore
├─ index.html             
├─ LICENSE
├─ package-lock.json
├─ package.json
└─ vite.config.js    