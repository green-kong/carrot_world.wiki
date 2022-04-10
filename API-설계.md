<details>
<summary><h1>Front</h1></summary>
<div markdown="1">

#### main
- :3000/ -> 메인페이지, 회원가입, 로그인

#### home 

- :3000/home ->

  1. 홈메인
  2. 사이드바 메뉴 클릭 시 -> 해당 데이터 보여줌(axios)
  3. 사이드바 유저정보 (판매중 물품, 내정보보기, 채팅알림, 로그아웃 버튼) 페이지 이동
  4. 상단헤더 -> 검색기능(axios)
  5. 판매물품 등록(sel/opt 경매로 || 일반거래)

- :3000/home/write 판매물품 등록

#### user

- :3000/user/profile 내가 올린 게시글, 내 글 보기, 댓글 수, 찜 목록,( 정보수정 또는 회원탈퇴 )

- :3000/user/profile/edit 회원정보 수정

- :3000/user/logout 로그아웃

#### chat

- :3000/chat ->
  좌측에 대화목록 클릭 시
  우측에 채팅방 내용 보여짐(axios)

#### qa

- :3000/qa/list -> 1:1 문의 목록

- :3000/qa/view -> 1:1 문의글 확인 페이지

- :3000/qa/write -> 1:1 문의글 작성 페이지

- :3000/qa/edit -> 1:1 문의글 수정

#### admin

- :3000/admin/login -> 관리자 로그인페이지

- :3000/admin/statistics -> 관리자 통계 페이지

- :3000/admin/user -> 관리자 회원관리 페이지

- :3000/admin/userprofile -> 관리자 회원정보 수정 페이지

- :3000/admin/sell -> 관리자 중고거래 게시물 관리 페이지

- :3000/admin/auction -> 관리자 경매 게시글 페이지

- :3000/admin/qa -> 관리자 1:1 문의글 관리 페이지


</div>
</details>

<details>
<summary><h1>Back</h1></summary>
<div markdown="1">

### back

#### user

- :4000/api/user/login -> 로그인

- :4000/api/user/auth -> 인증 성공한 유저 정보 프론트에 전달

- :4000/api/user/join -> 회원가입

- :4000/api/user/quit -> 회원탈퇴

- :4000/api/user/idCheck -> id 중복 체크 

- :4000/api/user/profile/check -> 회원정보 상단 메뉴 필요 정보 전달

- :4000/api/user/profile/edit -> 회원정보 수정

- :4000/api/user/profile/sell -> 내 정보보기 하단 메뉴 중 중고거래 클릭 시 해당사용자의 중고거래 등록 게시글 리스트

- :4000/api/user/profile/auction -> 내 정보보기 하단 메뉴 중 경매 클릭 시 해당사용자의 경매 등록 게시글 리스트

- :4000/api/user/profile/likes -> 내 정보보기 하단 메뉴 중 찜목록 클릭시 해당사용자가 찜 누른 게시글 리스트

- :4000/api/user/profile/qa -> 내 정보보기 하단 메뉴 중 1:1문의글 클릭 시 해당사용자의 1:1문의글 게시글 리스트

#### home

- :4000/api/home/ -> 경매 랜덤 8개, 일반거래 찜 많은순 8개

- :4000/api/home/list -> 카테고리 클릭 시 해당 카테고리에 등록 된 게시글 리스트

- :4000/api/home/write -> 경매등록인지 중고등록인지 확인 후 맞는 테이블에 데이터 등록

- :4000/api/home/search -> 입력된 내용 검색 후 일치하는 데이터 전달

- :4000/api/home/view -> 해당하는 게시글 보여주기 및 해당 게시글에 등록되어 있는 태그와 일치하는 게시물 랜덤으로 5개 전달

- :4000/api/home/tag -> 해당 태그가 들어가는 게시물 리스트 전달

- :4000/api/home/like -> 뷰페이지에서 찜 클릭시 동작 찜 카운트 올라가고/해당 게시글 올린 판매자 포인트 +3

- :4000/api/home/category -> 카테고리 리스트 전달

- :4000/api/home/chat -> 1:1 대화 클릭시 해당 사용자와 채팅이력 확인후 없으면 생성 후 전달 있으면 기존 데이터 전달

- :4000/api/home/edit -> 해당 게시물 내용 변경

- :4000/api/home/del -> 해당게시물 삭제

#### auth

- :4000/api/auth/kakao -> kakao 로그인

- :4000/api/auth/naver -> naver 로그인

- :4000/api/auth/google -> google 로그인

- :4000/api/auth/kakao/callback -> kakao 로그인 후 처리

- :4000/api/auth/naver/callback -> kakao 로그인 후 처리

- :4000/api/auth/google/callback -> kakao 로그인 후 처리

#### chat

- :4000/api/chat -> 로그인 된 사용자가 속해있는 채팅방 리스트 전달

- :4000/api/chat/renderchat -> 해당 채팅방의 채팅로그 전달

#### statistics

- :4000/api/statistics/graph -> chart.js 에 들어갈 카테고리별 판매율 백분률 전달

- :4000/api/statistics/main -> 그래프를 제외한 나머지 통계 내용

#### admin

- :4000/api/admin/login -> 관리자 로그인

- :4000/api/admin/auth -> 관리자 로그인 인증

- :4000/api/admin/sell -> 전체 중고거래 게시글 리스트

- :4000/api/admin/sellDel -> 해당 게시글 삭제

- :4000/api/admin/auction -> 전체 경매거래 게시글 리스트

- :4000/api/admin/auDel -> 해당 게시글 삭제

- :4000/api/admin/user -> 전체 회원정보 리스트

- :4000/api/admin/userProfile -> 해당 회원 정보 전달

- :4000/api/admin/userEdit -> 해당 회원 정보 수정

- :4000/api/admin/createCat -> 카테고리 생성

- :4000/api/admin/delCat -> 카테고리 삭제

- :4000/api/admin/editCat -> 카테고리 이름 변경

- :4000/api/admin/changeCat -> 해당 카테고리의 게시글 다른 카테고리로 일괄 이동


#### qa

- :4000/api/qa/list -> 1:1 문의글 목록

- :4000/api/qa/write -> 1:1 문의글 작성

- :4000/api/qa/edit -> 1:1 문의글 수정 페이지 해당 게시글의 데이터 전달

- :4000/api/qa/editPost -> 해당 문의글 내용 수정

- :4000/api/qa/delete -> 1:1 문의글 삭제

- :4000/api/qa/view -> 1:1 문의글 보기 + 댓글내용까지 자기가 쓴글 아니면 못들어가게

- :4000/api/qa/reply/write -> 댓글 쓰기

- :4000/api/qa/reply/update -> 댓글 수정

- :4000/api/qa/reply/delete -> 댓글삭제

</div>
</details>


