# URI List
## HomeController
|method|uri|body parameters|status code|response page|desc|
|---|---|---|---|---|---|
|GET|/||[[https://rest.codes/flat/full/200.svg]]|index|캐러셀 배열, 임박제한 5개, 베스트 제안 3개, 신규 제안 3개 index view에 담아서 전달|

## UserController
|method|uri|body parameters|status code|response page|desc|
|---|---|---|---|---|---|
|GET|/users/auth||[[https://rest.codes/flat/full/200.svg]]|login|로그인 페이지|
|GET|/users/form||[[https://rest.codes/flat/full/200.svg]]|userForm|회원가입 페이지|
|GET|/users/editForm||[[https://rest.codes/flat/full/200.svg]]|userEditForm|회원정보 수정(우선순위 낮음)|
|GET|/users/password||[[https://rest.codes/flat/full/200.svg]]|findPassword|비밀번호 찾기|
|GET|/users/passwordForm?token={token}||[[https://rest.codes/flat/full/200.svg]]|editPassword|비밀번호 변경|
|GET|/users/auth/facebook||[[https://rest.codes/flat/full/200.svg]]|index|페이스북 로그인|
|GET|/users/auth/twitter||[[https://rest.codes/flat/full/200.svg]]|index|트위터 로그인|
|GET|/users/auth/kakao||[[https://rest.codes/flat/full/200.svg]]|index|카카오 로그인|
|GET|/users/myParticipate||[[https://rest.codes/flat/full/200.svg]]|myProposals|내가 참여한 프로젝트 배열|
|GET|/users/mySuggestions||[[https://rest.codes/flat/full/200.svg]]|mySuggestions|내가 제안한 프로젝트 배열|

## ProjectController
|method|uri|body parameters|status code|response page|desc|
|---|---|---|---|---|---|
|GET|/projets/form||[[https://rest.codes/flat/full/200.svg]]|projectForm|프로젝트 작성|
|PATCH|/projects/{id}||[[https://rest.codes/flat/full/204.svg]]|projects/{id}|프로젝트 참여|
|GET|/projets/form/{id}||[[https://rest.codes/flat/full/200.svg]]|project form|프로젝트 수정(우선순위 낮음)|
|GET|/projets/{id}||[[https://rest.codes/flat/full/200.svg]]|project|특정 프로젝트 데이터 반환|
|GET|/projets/search?keyword={keyword}||[[https://rest.codes/flat/full/200.svg]]|project list|프로젝트 검색 결과 배열|
|GET|/projets/sorted?by={by}||[[https://rest.codes/flat/full/200.svg]]|project list|프로젝트 정렬 결과 배열|

## AdministratorController
|method|uri|body parameters|status code|response page|desc|
|---|---|---|---|---|---|
|GET|/administrator/projects||[[https://rest.codes/flat/full/200.svg]]|adminProjects|전체 프로젝트 목록|
|GET|/administrator/projects/{id}/form||[[https://rest.codes/flat/full/200.svg]]|adminProjectsForm|프로젝트 수정|
|GET|/administrator/projects/{id}/mails||[[https://rest.codes/flat/full/200.svg]]|adminProjectsMails|프로젝트 메일 목록|
|GET|/administrator/projects/{id}/timelines||[[https://rest.codes/flat/full/200.svg]]|adminTimeline|프로젝트 타임라인 목록|
|GET|/administrator/projects/{id}/committees||[[https://rest.codes/flat/full/200.svg]]|adminCommittees|프로젝트 상임위 목록|
|GET|/administrator/committees||[[https://rest.codes/flat/full/200.svg]]|committees|전체 국회 상임위 목록|
|GET|/administrator/assemblyman||[[https://rest.codes/flat/full/200.svg]]|assemblyman|전체 국회의원 목록|
|GET|/administrator/carousel||[[https://rest.codes/flat/full/200.svg]]|carousel|캐러셀 이미지 목록|
|GET|/administrator/managers||[[https://rest.codes/flat/full/200.svg]]|managers|관리자 계정 목록|
|GET|/administrator/messages||[[https://rest.codes/flat/full/200.svg]]|messages|의원 메세지 목록|