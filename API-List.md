# API List
## ApiUserController
|method|api|body parameters|status code|response data or error_msg|desc|
|---|---|---|---|---|---|
|POST|/users|{email, password, nickname}|[[https://rest.codes/flat/full/201.svg]]|{email, nickname, profile_img}|회원가입 기능|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}||
|POST|/users/auth/email|{email, password}|[[https://rest.codes/flat/full/201.svg]]|{email, nickname, profile_img}|email 로그인 기능|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}||
|PUT|/users||[[https://rest.codes/flat/full/200.svg]]||회원 정보 수정. 우선순위 낮음|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}||
|POST|/users/password|{email}|[[https://rest.codes/flat/full/200.svg]]||비밀번호 찾기 기능. 이메일을 입력하면 패스워드 변경 이메일 보내기|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}||
|PUT|/users/password|{token, password}|[[https://rest.codes/flat/full/200.svg]]||비밀번호 변경|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}||



## ApiProjectController
|method|api|body parameters|status code|response data or error_msg|desc|
|---|---|---|---|---|---|
|POST|/projects|{proposer, proposer_email, proposer_phone, proposer_description, title, category_list, body, image}|[[https://rest.codes/flat/full/201.svg]]|projects/preview/{id}|새 제안 작성|
|GET|/projects/sorted?by={by}&number={number}&category={catrgory}||[[https://rest.codes/flat/full/200.svg]]|[{id, title, status, count, percentage, img_url}]|파라미터 조건에 따라 정렬된 프로젝트 목록 반환|
|PATCH|/projets/join|{id}|[[https://rest.codes/flat/full/204.svg]]|{status}|회원별로 프로젝트에 참가|
|GET|/projets/committees?name={committee_name}||[[https://rest.codes/flat/full/200.svg]]|[assemblyman]|해당 제안의 상임위를 요청하면 그 상임위 소속 의원들 목록 반환|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}||
|GET|/projects/{id}/{manId}||[[https://rest.codes/flat/full/200.svg]]|{name, words}|제안과 의원 id로 요청하면 의원의 이름과 발언 응답|
|POST|/projects/{id}/{manId}|{message}|[[https://rest.codes/flat/full/200.svg]]||

## ApiAdminProjectController
|method|uri|body parameters|status code|response page|desc|
|---|---|---|---|---|---|
|PUT|/administrator/projects/{id}|{name, email, phone, author_desc, title, category_list, contents, image, statusImg}|[[https://rest.codes/flat/full/200.svg]]|adminProjects|제안 정보 수정|
|DELETE|/administrator/projects/{id}||[[https://rest.codes/flat/full/200.svg]]|adminProjects|제안 삭제|
|POST|/administrator/projects/{id}/timelines/{id}|{date, contents, subject}|[[https://rest.codes/flat/full/200.svg]]|{id, date, contents, subject}|제안 타임라인 작성|
|PUT|/administrator/projects/{id}/timelines/{id}|{date, contents, subject}|[[https://rest.codes/flat/full/200.svg]]|{id, date, contents, subject}|제안 타임라인 수정|
|DELETE|/administrator/projects/{id}/timelines/{id}||[[https://rest.codes/flat/full/200.svg]]|{{id, date, contents, subject}}|제안 타임라인 삭제|
프로젝트 상임위원회
|POST|/administrator/projects/{id}/committees|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|프로젝트 상임위 추가|
|PUT|/administrator/projects/{id}/committees|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|프로젝트 상임위 수정|
|DELETE|/administrator/projects/{id}/committees||[[https://rest.codes/flat/full/200.svg]]|{id, name}|프로젝트 상임위 삭제|
프로젝트 상임위 의원
|POST|/administrator/projects/{id}/committees/{id}/assemblyman/{id}|{name, status, comment}|[[https://rest.codes/flat/full/200.svg]]|{id, name, status, comment}|상임위 의원 추가|
|PUT|/administrator/projects/{id}/committees/{id}/assemblyman/{id}|{name, status, comment}|[[https://rest.codes/flat/full/200.svg]]|{id, name, status, comment}|상임위 의원 수정|
|DLETE|/administrator/projects/{id}/committees/{id}/assemblyman/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, name, status, comment}|상임위 의원 삭제|

## ApiAdminCommitteeController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|POST|/administrator/committees/{id}|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|상임위 추가|
|PUT|/administrator/committees{id}|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|상임위 수정|
|DELETE|/administrator/committees/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, name}|상임위 삭제|

## ApiAdminAssemblymanController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|POST|/administrator/assemblyman/{id}|{name, party, committee, email, profile}|[[https://rest.codes/flat/full/200.svg]]|{id, name, party, committee, email, profile}|상임위 추가|
|PUT|/administrator/assemblyman/{id}|{name, party, committee, email, profile}|상임위 수정|[[https://rest.codes/flat/full/200.svg]]|{id, name, party, committee, email, profile}|
|DELETE|/administrator/assemblyman/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, name, party, committee, email, profile}|상임위 삭제|

## ApiAdminCarouselController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|POST|/administrator/carousel/{id}|{img, url}|[[https://rest.codes/flat/full/200.svg]]|{id, img, url}|캐러셀 추가|
|PUT|/administrator/carousel/{id}|{img, url}|[[https://rest.codes/flat/full/200.svg]]|{id, img, url}|캐러셀 수정|
|DELETE|/administrator/carousel/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, img, url}|캐러셀 삭제|

## ApiAdminManagerController
|method|uri|body parameters|status code|response page|desc|
|---|---|---|---|---|---|
|POST|/administrator/managers|{email}|[[https://rest.codes/flat/full/200.svg]]|{id, email}|관리자 추가|
|DELETE|/administrator/managers||[[https://rest.codes/flat/full/200.svg]]|{id, email}|관리자 삭제|