# URI List
## HomeController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/||[[https://rest.codes/flat/full/200.svg]]|index|

## UserController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/users/auth||[[https://rest.codes/flat/full/200.svg]]|login|
|GET|/users/form||[[https://rest.codes/flat/full/200.svg]]|userForm|
|GET|/users/editForm||[[https://rest.codes/flat/full/200.svg]]|userEditForm|
|GET|/users/password||[[https://rest.codes/flat/full/200.svg]]|findPassword|
|GET|/users/auth/facebook||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/auth/twitter||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/auth/kakao||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/myProposals||[[https://rest.codes/flat/full/200.svg]]|myProposals|
|GET|/users/mySuggestions||[[https://rest.codes/flat/full/200.svg]]|mySuggestions|

## ProjectController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/projets/form||[[https://rest.codes/flat/full/200.svg]]|projectForm|
|POST|/projects|{name, email, phone, author_desc, title, category_list, contents, image}|[[https://rest.codes/flat/full/201.svg]]|projects/preview/{id}|
|PATCH|/projects/{id}||[[https://rest.codes/flat/full/204.svg]]|projects/{id}|
|GET|/projets/form/{id}||[[https://rest.codes/flat/full/200.svg]]|project form|
|GET|/projets/{id}||[[https://rest.codes/flat/full/200.svg]]|project|
|GET|/projets/search?keyword={keyword}||[[https://rest.codes/flat/full/200.svg]]|project list|
|GET|/projets/sorted?by={by}||[[https://rest.codes/flat/full/200.svg]]|[{title, status, count, percentage, img_url}]|

## AdministratorController
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/administrator/projects||[[https://rest.codes/flat/full/200.svg]]|adminProjects|
|GET|/administrator/projects/{id}/form||[[https://rest.codes/flat/full/200.svg]]|adminProjectsForm|
|GET|/administrator/projects/{id}/mails||[[https://rest.codes/flat/full/200.svg]]|adminProjectsMails|
|GET|/administrator/projects/{id}/timelines||[[https://rest.codes/flat/full/200.svg]]|adminTimeline|
|GET|/administrator/projects/{id}/committees||[[https://rest.codes/flat/full/200.svg]]|adminCommittees|
|GET|/administrator/committees||[[https://rest.codes/flat/full/200.svg]]|committees|
|GET|/administrator/assemblyman||[[https://rest.codes/flat/full/200.svg]]|assemblyman|
|GET|/administrator/carousel||[[https://rest.codes/flat/full/200.svg]]|carousel|
|GET|/administrator/managers||[[https://rest.codes/flat/full/200.svg]]|managers|