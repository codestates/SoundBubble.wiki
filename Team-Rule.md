## Rule
### 생활 관련
- 50분마다 스트레칭하기 (ex. 0950, 1050 ...)
- 너무 집중이 안될때는 꼭 얘기하고 쉬기 (남 눈치 보지 않기)
- 주말 이틀동안 편하게 있기
    - 월요일날 컨디션에 무리없게 놀기
- **다리꼬기 금지** -> 올바른 자세를 유지하기

### 프로젝트 관련
- **특별한 일이 없으면 회의시간은 16:00 1번만!**
- Feature 브랜치 꼭 생성해서 하기 (제발)
- 매일 Dev-Log 기록하도록 **노력** 하기
- 의견 충돌 시 팀장이 판단하여 중재하는 방향으로 가기. (서로서로 배려하기)
- 작업하다 문제 생기면 언제든 팀원한테 도움 요청하기. (이슈카드 생성)
- 에러를 만나면 에러 핸들링 카드에 기록하기!!!!!!

### 컴포넌트 이름 : PascalCase

- ex) HomeContainer.js

### 일반파일 이름 : camelCase

- ex) index.js
- ex) helloWorld.js

### 변수 이름 : camelCase

- loginHandler

### Prettier

```
// setting.json
"[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[css]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"prettier.semi": true,
"prettier.singleQuote": false,

```

## Issue Card Rule

[Client] [Server] [Database] 이슈 내용

## Commit Rule

- 커밋 메세지의 첫 글자는 대문자로 하기
- 커밋 메세지는 한글로 통일하기
- 커밋 메세지는 간결하게 적기 ex)댓글 추가기능 구현
- 문장 마지막에 . 찍지 않기
- [Refac] 프로젝트가 종료된 뒤에 기능을 수정할 때
- [Bug] 버그 수정시
- [Feat] 최초 기능 생성시
- [Style] CSS 수정시
- [Fixed] 그 외 수정시

### Node version : 16.2.0

### NPM version : 7.13.0