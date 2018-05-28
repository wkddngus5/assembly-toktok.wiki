# URI List
|method|uri|body parameters|status code|response page|
|---|---|---|---|---|
|GET|/||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/auth||[[https://rest.codes/flat/full/200.svg]]|login|
|GET|/users/form||[[https://rest.codes/flat/full/200.svg]]|user_form|
|POST|/users|{email, password, nickname}|[[https://rest.codes/flat/full/200.svg]]|login|
|GET|/users/auth/facebook||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/auth/twitter||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/users/auth/kakao||[[https://rest.codes/flat/full/200.svg]]|index|
|GET|/projets/form||[[https://rest.codes/flat/full/200.svg]]|project form|
|POST|/projects|{name, email, phone, author_desc, title, category_list, contents, image}|[[https://rest.codes/flat/full/200.svg]]|projects/preview/{id}|
|PATCH|/projects/{id}||[[https://rest.codes/flat/full/200.svg]]|projects/{id}|
|GET|/projets/form/{id}||[[https://rest.codes/flat/full/200.svg]]|project form|
|GET|/projets/{id}||[[https://rest.codes/flat/full/200.svg]]|project|
|GET|/projets/search/{keyword}||[[https://rest.codes/flat/full/200.svg]]|project list|
|GET|/projets/sorted/{by}|[[https://rest.codes/flat/full/200.svg]]|[{title, status, count, percentage, img_url}]|



# API List
|method|api|body parameters|status code|response data or error_msg|
|---|---|---|---|---|
|POST|/users/auth/email|{email, password}|[[https://rest.codes/flat/full/200.svg]]|{email, nickname, profile_img}|
||||[[https://rest.codes/flat/full/406.svg]]|{msg}|
|GET|/projets/sorted/?by={by}&number={number}||[[https://rest.codes/flat/full/200.svg]]|[{title, status, count, percentage, img_url}]|


