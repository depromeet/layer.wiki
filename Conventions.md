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

### 상수

- `UPPER_CASE`

### 브랜치 전략
- main: 실서버 배포 브랜치
- develop: 개발서버 배포 브랜치
- 브랜치명: {feat}/{issue-number}/{subject}   (ex. `feat/11/input-label`)

### 커밋 메세지 예시
- feat: #22 아젠다 상태창 추가
* 커밋 메세지에는 헤더만 작성을 진행합니다.
* 커밋 메세지는 [유다시티 컨벤션](https://udacity.github.io/git-styleguide/)으로 진행합니다.

<br><br>
- **PR 제목**: 딱 보고 알아볼 수 있게 직접 작성

- export 방식: **named** / ~~default~~ export
- 컴포넌트: ~~화살표함수~~ / **함수선언문**
- 컴포넌트 props 타입 네이밍 : 컴포넌트 이름 + Props   (ex. `InputProps`)
- 디렉토리 구조
    - **공통 컴포넌트**: `component` 아래 공통 컴포넌트 이름으로 폴더를 만들고, 관련된 컴포넌트들을 해당 폴더에 작성 **+ 인덱스 파일!**
    <img width="246" alt="스크린샷 2024-07-13 오후 3 58 13" src="https://github.com/user-attachments/assets/60c4d30c-9829-463c-b656-3fe7988b5e99">

    - **페이지**: app > login (도메인 폴더) > LoginPage.tsx 등 도메인 관련 페이지 컴포넌트
      (cf. 페이지 관련 컴포넌트는 component > login (도메인 폴더) > [페이지 관련 컴포넌트].tsx)
    <img width="255" alt="스크린샷 2024-07-13 오후 4 02 18" src="https://github.com/user-attachments/assets/23bb467a-01e4-4a9a-a15e-8e64d8407d7b">  

    - **API**: tanstack query - use 훅으로 만들고, 도메인별로 폴더 분류. axios 호출도 훅과 같은 파일에 선언
    <img width="160" alt="스크린샷 2024-07-13 오후 4 11 53" src="https://github.com/user-attachments/assets/3615cf8e-87f6-44c3-8ef5-52f4f743edb6">  

    - **상태 관리**: context 는 사용하는 곳에서 바로 선언, jotai atom은 관련 있는 아톰끼리 폴더로 분류
    <img width="178" alt="스크린샷 2024-07-13 오후 4 08 19" src="https://github.com/user-attachments/assets/aceaba36-f4fc-4291-8550-ee4f85576d13">  

    - **타입**: types > 도메인 폴더 > 타입 파일들
    <img width="127" alt="스크린샷 2024-07-13 오후 4 14 09" src="https://github.com/user-attachments/assets/0b572ad3-2cc1-411f-82a1-b85e953df242">  
