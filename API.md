# SoundBubble API

### 회원가입, 로그인
**회원가입**\
**POST** /users/signup

**로그인**\
**POST** /users/login     --> 유저 정보까지 응답

### 메인 페이지
**아트(작품) 업로드**\
**POST** /main/upload

### 팔레트 페이지
**팔레트 조회**\
**GET** /palette

### 팔레트 상세 페이지
**팔레트 상세 조회**\
**GET** /palette/:id

**팔레트 댓글 조회**\
**GET** /palette/:id/comments

**팔레트 댓글 입력**\
**POST** /palette/:id/comments

**팔레트 댓글 삭제**\
**DELETE** /palette/:id/comments

### 마이 페이지
**닉네임 변경**\
**PATCH/** mypage/nickname

**비밀번호 변경**\
**PATCH/** mypage/password

**자기가 작성한 팔레트 조회**\
**GET/** mypage/palette