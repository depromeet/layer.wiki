### 파일

- 컴포넌트: 파스칼 (Pascal)
- 나머지: 카멜 (camel)  

(폴더는 전부 카멜)

### 컴포넌트

- 파스칼 (Pascal)

### 타입

- 파스칼 (Pascal)

### 기타 로직 함수 (훅, util 등)

- 카멜 (camel)


<br><br>
- **named** / ~~default export~~
- 컴포넌트 ~~화살표함수~~/**함수선언문**
- 디렉토리 구조
    - **공통 컴포넌트**: `component` 아래 컴포넌트 이름으로 폴더를 만들고, 관련된 컴포넌트들을 해당 폴더에 작성 **+ 인덱스 파일!**
    - 페이지: app > login (도메인 폴더) > LoginPage.tsx 등, 로그인페이지 관련 컴포넌트는 component > login > [로그인페이지 관련 컴포넌트].tsx
    - **상태 관리**: context 는 사용하는 곳에서 바로 선언
- API: tanstack query - use 훅으로 만들고, 도메인별로 폴더 분류. axios 호출도 훅과 같은 파일에 선언
- 컴포넌트 props 타입 네이밍 컨벤션 : 컴포넌트 이름 + Props
- 상수: 대문자
- 타입: type > 도메인 폴더 > 타입 파일들
- 브랜치명: feat/11/branch-name (#은 커밋메시지에만)
- PR 제목: 딱 보고 알아볼 수 있게 직접 작성