# API List
## ApiUserController
|method|api|body parameters|status code|response data or error_msg|
|---|---|---|---|---|
|POST|/users/auth/email|{email, password}|[[https://rest.codes/flat/full/200.svg]]|{email, nickname, profile_img}|
||||[[https://rest.codes/flat/full/406.svg]]|{msg}|

## ApiProjectController
|method|api|body parameters|status code|response data or error_msg|
|---|---|---|---|---|
|GET|/projets/sorted?by={by}&number={number}||[[https://rest.codes/flat/full/200.svg]]|[{title, status, count, percentage, img_url}]|
|POST|/projets/join|{id}|[[https://rest.codes/flat/full/204.svg]]|{status}|
|GET|/projets/committees?name={committee_name}||[[https://rest.codes/flat/full/200.svg]]|{status}|
