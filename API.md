## API 문서

- [ ] 메소드, 엔드포인트, 그 요청이 어떤 기능인지 부연 
- [ ] body가 있는 요청/응답이라면 body의 형식과 예제 등
- [ ] gitbook으로 형식 갖추어서 작성해서 업로드하기 


# users 요청 / 응답
- POST / users / register : 회원가입
- GET / users / logout : 로그아웃
- GET / users / auth : 인증
- POST / users / login : 로그인
- GET / users / mypage : 회원정보 페이지
- DELETE / users / mypage / resign : 회원탈퇴  

# posts 요청 / 응답
- POST  / posts / create : 글등록 
- PUT / posts / :id / update : 글수정
- DELETE / posts / :id / remove : 글삭제
- POST / posts / search : 검색 
- POST / posts / tags : 태그 등록 
- DELETE / posts / tags / :id / remove : 태그삭제 

# comments 요청 / 응답 
- POST / comments / create : 댓글등록
- PUT / comments / :id / update : 댓글수정
- DELETE /comments / :id / remove : 댓글삭제
