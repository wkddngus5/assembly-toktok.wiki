# API List
## ApiUserController
|method|api|body parameters|status code|response data or error_msg|
|---|---|---|---|---|
|POST|/users|{email, password, nickname}|[[https://rest.codes/flat/full/201.svg]]|{email, nickname, profile_img}|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|POST|/users/auth/email|{email, password}|[[https://rest.codes/flat/full/201.svg]]|{email, nickname, profile_img}|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|PUT|/users||[[https://rest.codes/flat/full/200.svg]]||
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|POST|/users/auth/email|{email, password}|[[https://rest.codes/flat/full/201.svg]]|{email, nickname, profile_img}|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|POST|/users/password|{password}|[[https://rest.codes/flat/full/200.svg]]||
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|


## ApiProjectController
|method|api|body parameters|status code|response data or error_msg|
|---|---|---|---|---|
|POST|/projects|{name, email, phone, author_desc, title, category_list, contents, image}|[[https://rest.codes/flat/full/201.svg]]|projects/preview/{id}|
|GET|/projects/sorted?by={by}&number={number}&category={catrgory}||[[https://rest.codes/flat/full/200.svg]]|[{id, title, status, count, percentage, img_url}]|
|PATCH|/projets/join|{id}|[[https://rest.codes/flat/full/204.svg]]|{status}|
|GET|/projets/committees?name={committee_name}||[[https://rest.codes/flat/full/200.svg]]|[assemblyman]|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|GET|/projects/{id}/{manId}||[[https://rest.codes/flat/full/200.svg]]|{name, words}|
|POST|/projects/{id}/{manId}|{message}|[[https://rest.codes/flat/full/200.svg]]||

## ApiAdminProjectController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|PUT|/administrator/projects/{id}|{name, email, phone, author_desc, title, category_list, contents, image, statusImg}|[[https://rest.codes/flat/full/200.svg]]|adminProjects|
|DELETE|/administrator/projects/{id}||[[https://rest.codes/flat/full/200.svg]]|adminProjects|
|POST|/administrator/projects/{id}/timelines/{id}|{date, contents, subject}|[[https://rest.codes/flat/full/200.svg]]|{id, date, contents, subject}|
|PUT|/administrator/projects/{id}/timelines/{id}|{date, contents, subject}|[[https://rest.codes/flat/full/200.svg]]|{id, date, contents, subject}|
|DELETE|/administrator/projects/{id}/timelines/{id}||[[https://rest.codes/flat/full/200.svg]]|{{id, date, contents, subject}}|
프로젝트 상임위원회
|POST|/administrator/projects/{id}/committees|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|
|PUT|/administrator/projects/{id}/committees|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|
|DELETE|/administrator/projects/{id}/committees||[[https://rest.codes/flat/full/200.svg]]|{id, name}|
프로젝트 상임위 의원
|POST|/administrator/projects/{id}/committees/{id}/assemblyman/{id}|{name, status, comment}|[[https://rest.codes/flat/full/200.svg]]|{id, name, status, comment}|
|PUT|/administrator/projects/{id}/committees/{id}/assemblyman/{id}|{name, status, comment}|[[https://rest.codes/flat/full/200.svg]]|{id, name, status, comment}|
|DLETE|/administrator/projects/{id}/committees/{id}/assemblyman/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, name, status, comment}|

## ApiAdminCommitteeController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|POST|/administrator/committees/{id}|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|
|PUT|/administrator/committees{id}|{name}|[[https://rest.codes/flat/full/200.svg]]|{id, name}|
|DELETE|/administrator/committees/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, name}|

## ApiAdminAssemblymanController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|POST|/administrator/assemblyman/{id}|{name, party, committee, email, profile}|[[https://rest.codes/flat/full/200.svg]]|{id, name, party, committee, email, profile}|
|PUT|/administrator/assemblyman/{id}|{name, party, committee, email, profile}|[[https://rest.codes/flat/full/200.svg]]|{id, name, party, committee, email, profile}|
|DELETE|/administrator/assemblyman/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, name, party, committee, email, profile}|

## ApiAdminCarouselController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|POST|/administrator/carousel/{id}|{img, url}|[[https://rest.codes/flat/full/200.svg]]|{id, img, url}|
|PUT|/administrator/carousel/{id}|{img, url}|[[https://rest.codes/flat/full/200.svg]]|{id, img, url}|
|DELETE|/administrator/carousel/{id}||[[https://rest.codes/flat/full/200.svg]]|{id, img, url}|

## ApiAdminManagerController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|POST|/administrator/managers|{email}|[[https://rest.codes/flat/full/200.svg]]|{id, email}|
|DELETE|/administrator/managers||[[https://rest.codes/flat/full/200.svg]]|{id, email}|