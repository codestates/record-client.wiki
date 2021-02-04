<SR>

## 1. 프로젝트 선정
	< 개발자 블로그 > 
	velog 같은 개발자를 위한 간단하고 편리한 블로그 서비스
 

## 2. 팀장, 팀명, 프로젝트명
	팀장: 김윤성
	팀명: cloud9
	프로젝트명<<record>> 


## 3. 팀원별 role 설정(의견 취합)
- front-end: 전낙원님, 김윤성님
- back-end: 이정로님, 이영철님 


## 4. 프로젝트 기획 및 범위 설정
- 필요한 기능
 - 로그인 / 회원가입 
    - 로그인: 소셜로그인 / 일반 로그인
    - 회원가입 : 유효성검사 / 회원가입 페이지 
      - 모달창 
 - 로그인 후 글쓰기기능(새글 작성 버튼)
   - 글쓰는 페이지
 - 로그인 후 버튼 누르면 모달창
   - 내 블로그 이동 
   - 로그아웃
 - (advanced) 랜딩페이지 트렌딩 기능 + 컨텐츠 페이지 좋아요 기능 + 카테고리 기능 + 검색 기능
- 검색 기능
- 개발 환경 구축
  - Git Flow
  - package.json()
    - 클라이언트 사이드:  react / react-routerdom, axios, redux
    - 서버사이드: node.js / express / (express-session)/ mysql/ mysql2/ sequelize / sequelize-cli / nodemon
    - 배포: AWS, S3(클라이언트), E3(서버), RDS(데이터베이스), pm2
    - 인증: jwt
    - 기타: concurrently(클라 서버 동시에), dotenv, morgan, (body-parser, cookie-parser), cors
  - 버전 맞추기 : 최신버전, lts를 위주로
    - react / react-routerdom / axios / redux
    - node.js / express / (express-session) / mysql / mysql2 / sequelize / sequelize-cli / nodemon
    - AWS, S3(클라이언트), E3(서버), RDS(데이터베이스), pm2
    - jwt
    - concurrently(클라 서버 동시에), dotenv, morgan, (body-parser, cookie-parser), cors

  
## 5. 시스템 아키텍쳐 설계(와이어프레임 / 기능 플로우 )
- 와이어프레임
  - 렌더 페이지
  - 회원가입 페이지
    - 이메일
    - 패스워드
    - 패스워드 확인
    - 회원가입 버튼
    - 소셜 회원가입 버튼
  - 로그인페이지
  - 마이페이지 
  - 글쓰기 페이지
  - 블로그 메인페이지
  - 블로그 contents 페이지(제출된 글 보기)
  - (블로그 내) 검색 페이지
- 기능플로우
  - 화면간 관계도
  - 서버와의 관계?

## 6. 컴포넌트 구성
작성 완료

## 7. 데이터베이스 스키마 작성
작성완료

## 8. API 문서 작성

- users 요청 / 응답
  - POST / users / register : 회원가입
  - GET / users / logout : 로그아웃
  - GET / users / auth : 인증
  - POST / users / login : 로그인
  - GET / users / mypage : 회원정보 페이지
  - DELETE / users / mypage / resign : 회원탈퇴  

- posts 요청 / 응답
  - POST  / posts : 글등록 
  - PUT / posts:id / update : 글수정
  - DELETE / posts:id / remove : 글삭제
  - POST / posts / search : 검색 
  - POST / posts / comment : 댓글등록
  - POST / posts / comment:id / update   댓글수정
  - POST / posts / comment:id/ remove   댓글삭제 

## 9. 프로젝트 태스크 작성&분배	
- 가용 시간(캘린더 참조) 
  - ( 6h + 6.5h + 6.5h + 6.5h + 6.5h +6.5h + 3.5h ) * 4 = 168h(크리스마스, 신정휴일 빼고 계산한 값 )
  - sprint2 : 16h x 4 (64h)
  - sprint3 : 16.5h x 4 (66h)
  - 프로젝트 발표 준비 : 4 (20h)
- 단계적으로 필요한 작업들
  - 클라이언트(80h)
    -  컴포넌트 작업  (+css 포함)
      - SPRINT2: 1. 렌딩페이지 2. NAV 3.카드 4.로그인  5.회원가입(css, 라우팅설정 포함)
      - SPRINT3: 5. 검색   7. 컨텐츠(글내용) 8. 마이페이지 9.포스트 10. 코멘츠(css, 라우팅설정 포함)


- 클라이언트 시간배분 (총 30개의 task card 필요) 
  - 컴포넌트 / 컴포넌트css / 라우트설정 : 30h / 30h / 20h
  - 컴포넌트 갯수 10개 -> 개당 3시간  
  - 컴포넌트 css 갯수 10개 -> 개당 3시간 
  - 라우트설정 갯수 10개 -> 개당 2시간

- 서버(80h)
  - 서버에서 필요한 기능
  - 기능 구현을 일정별로 나눔 (sprint2, sprint3)
  - 배포 매일 2시간씩 x 7일


## 10. 마일스톤 작성
작성 완료

## 11. 팀 룰 작성
작성완료



