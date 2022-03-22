# 커밋 컨벤션

- 제목은 영어로 50자 이내

- back || front 구분 + 기능개발 큰 카테고리

  - such as ... [back/user] && [front/board]

- commit message
  - feat : 기능개발
    - such as ... [back/user]feat : login when user aleready sign-up keep processing login
    - [back/user]feat : login when user didnt sign-up insert user data to DB
  - bugFix : 버그 수정
  - style : 코딩스타일 수정 || 오타 수정
    - such as ... replay -> reply
  - docs : 문서수정
    - such as ... README.md
  - refact : 리팩토링