# [📚 Gitbook](https://soundbubble.gitbook.io/soundbubbl/) 보러가기

### 회원가입, 로그인
**회원가입**\
**POST** /users/signup

**로그인**\
**POST** /users/login     --> 유저 정보까지 응답

### 메인 페이지
**버블(작품) 업로드**\
**POST** /main/upload

### 팔레트 페이지
**모든 버블 조회**\
**GET** /bubble

### 버블 상세 페이지
**버블 상세 조회**\
**GET** /bubble/:id

**버블 댓글 조회**\
**GET** /bubble/:id/comments

**버블 댓글 입력**\
**POST** /bubble/:id/comments

**버블 댓글 삭제**\
**DELETE** /bubble/:id/comments

### 마이 페이지
**닉네임 변경**\
**PATCH/** /mypage/nickname

**비밀번호 변경**\
**PATCH/** /mypage/password

**자기가 작성한 버블 조회**\
**GET/** /mypage/bubble