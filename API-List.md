# API List
## ApiUserController
|method|api|body parameters|status code|response data or error_msg|
|---|---|---|---|---|
|POST|/users|{email, password, nickname}|[[https://rest.codes/flat/full/201.svg]]|login|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|PUT|/users||[[https://rest.codes/flat/full/200.svg]]||
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|POST|/users/auth/email|{email, password}|[[https://rest.codes/flat/full/201.svg]]|{email, nickname, profile_img}|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|POST|/users/resetPassword|{email}|[[https://rest.codes/flat/full/200.svg]]||
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|POST|/users/editPassword|{password}|[[https://rest.codes/flat/full/200.svg]]||
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|


## ApiProjectController
|method|api|body parameters|status code|response data or error_msg|
|---|---|---|---|---|
|GET|/projets/sorted?by={by}&number={number}&category={catrgory}||[[https://rest.codes/flat/full/200.svg]]|[{title, status, count, percentage, img_url}]|
|PATCH|/projets/join|{id}|[[https://rest.codes/flat/full/204.svg]]|{status}|
|GET|/projets/committees?name={committee_name}||[[https://rest.codes/flat/full/200.svg]]|{status}|
||||[[https://rest.codes/flat/full/406.svg]]|{error_msg}|
|GET|/projects/{id}/{manId}||[[https://rest.codes/flat/full/200.svg]]|{name, words}|
|POST|/projects/{id}/{manId}|{message}|[[https://rest.codes/flat/full/200.svg]]||
