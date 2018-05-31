# URI List
## HomeController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/||[[https://rest.codes/flat/full/200.svg]]|index|

## UserController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/users/auth||[[https://rest.codes/flat/full/200.svg]]|login|
|GET|/users/form||[[https://rest.codes/flat/full/200.svg]]|user_form|
|GET|/users/auth/facebook||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/auth/twitter||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/auth/kakao||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/myProposals||[[https://rest.codes/flat/full/200.svg]]|myProposals|
|GET|/users/mySuggestions||[[https://rest.codes/flat/full/200.svg]]|mySuggestions|

## ProjectController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/projets/form||[[https://rest.codes/flat/full/200.svg]]|project form|
|POST|/projects|{name, email, phone, author_desc, title, category_list, contents, image}|[[https://rest.codes/flat/full/201.svg]]|projects/preview/{id}|
|PATCH|/projects/{id}||[[https://rest.codes/flat/full/204.svg]]|projects/{id}|
|GET|/projets/form/{id}||[[https://rest.codes/flat/full/200.svg]]|project form|
|GET|/projets/{id}||[[https://rest.codes/flat/full/200.svg]]|project|
|GET|/projets/search?keyword={keyword}||[[https://rest.codes/flat/full/200.svg]]|project list|
|GET|/projets/sorted?by={by}||[[https://rest.codes/flat/full/200.svg]]|[{title, status, count, percentage, img_url}]|

## AdministratorController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
프로젝트
|GET|/administrator/projects||[[https://rest.codes/flat/full/200.svg]]|adminProjects|
|GET|/administrator/projects/{id}/form||[[https://rest.codes/flat/full/200.svg]]|adminProjectsForm|
|PUT|/administrator/projects/{id}||[[https://rest.codes/flat/full/200.svg]]|adminProjects|
|DELETE|/administrator/projects/{id}||[[https://rest.codes/flat/full/200.svg]]|adminProjects|
프로젝트 의원 건의
|GET|/administrator/projects/{id}/mails||[[https://rest.codes/flat/full/200.svg]]|adminProjectsMails|
프로젝트 타임라인
|GET|/administrator/projects/{id}/timelines||[[https://rest.codes/flat/full/200.svg]]|adminTimeline|
|POST|/administrator/projects/{id}/timelines/{id}|{date, contents, subject}|[[https://rest.codes/flat/full/200.svg]]|adminTimeline|
|PUT|/administrator/projects/{id}/timelines/{id}|{date, contents, subject}|[[https://rest.codes/flat/full/200.svg]]|adminTimeline|
|DELETE|/administrator/projects/{id}/timelines/{id}||[[https://rest.codes/flat/full/200.svg]]|adminTimeline|
프로젝트 상임위원회
|GET|/administrator/projects/{id}/committees||[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
|POST|/administrator/projects/{id}/committees|{name}|[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
|PUT|/administrator/projects/{id}/committees|{name}|[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
|DELETE|/administrator/projects/{id}/committees||[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
프로젝트 상임위 의원
|POST|/administrator/projects/{id}/committees/{id}/assemblyman/{id}|{name, status, comment}|[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
|PUT|/administrator/projects/{id}/committees/{id}/assemblyman/{id}|{name, status, comment}|[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
|DLETE|/administrator/projects/{id}/committees/{id}/assemblyman/{id}||[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
상임위원회
|GET|/administrator/committees||[[https://rest.codes/flat/full/200.svg]]|committees|
|POST|/administrator/committees/{id}|{name}|[[https://rest.codes/flat/full/200.svg]]|committees|
|PUT|/administrator/committees{id}|{name}|[[https://rest.codes/flat/full/200.svg]]|committees|
|DELETE|/administrator/committees/{id}||[[https://rest.codes/flat/full/200.svg]]|committees|
의원
|GET|/administrator/assemblyman||[[https://rest.codes/flat/full/200.svg]]|assemblyman|
|POST|/administrator/assemblyman/{id}|{name, party, committee, email, profile}|[[https://rest.codes/flat/full/200.svg]]|assemblyman|
|PUT|/administrator/assemblyman/{id}|{name, party, committee, email, profile}|[[https://rest.codes/flat/full/200.svg]]|assemblyman|
|DELETE|/administrator/assemblyman/{id}||[[https://rest.codes/flat/full/200.svg]]|assemblyman|
캐러셀
|GET|/administrator/carousel||[[https://rest.codes/flat/full/200.svg]]|carousel|
|POST|/administrator/carousel/{id}|{img, url}|[[https://rest.codes/flat/full/200.svg]]|carousel|
|GET|/administrator/carousel/{id}|{img, url}|[[https://rest.codes/flat/full/200.svg]]|carousel|
|GET|/administrator/carousel/{id}||[[https://rest.codes/flat/full/200.svg]]|carousel|
운영자
|GET|/administrator/managers||[[https://rest.codes/flat/full/200.svg]]|managers|
|POST|/administrator/managers|{email}|[[https://rest.codes/flat/full/200.svg]]|managers|
|DELETE|/administrator/managers||[[https://rest.codes/flat/full/200.svg]]|managers|




