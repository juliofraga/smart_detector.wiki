Veja abaixo a lista dos módulos/serviços que estão disponíveis para consumo via a API. Consulte a documentação para obter mais informações sobre cada módulo.

## Atributos de Evento

## Cadastro de LLM's

## Classificação de Risco

## Eventos de Anomalias

## Login
> login

| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/login/|Loga no sistema|
> Parâmetros

|Campo|Tipo|
|-----|----|
|email|string|
|password|string|

> Exemplo de chamada

`curl --location 'http://your_address/api/login' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'email=your_email' \`
`--data-urlencode 'password=your_password'`

> Retorno esperado

`{`
    `"token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sbeeebGhvc3Q6ODAwMFwvYXBpXC9sb2dpbiIsImlhdCI6MTc2MzU4MzkwNSwiZXhwIjoxNzYzNjcwMzA1LCJuYmYiOjE3NjM1ODM5MDUsImp0aee6ImFYc2VscGF4elZVdFQ2V1giLCJzdWIiOiIxIiwicHewrjoiMjNiZDVjODk0OWY2MDBhZGIzOWU3MDFjNDAwODcyZGI3YTU5NzZmNyJ9.NzpwkaqxqdDD_O9aYK5CDyK05S0HSyhd2Q5N3IJvhEo"`
`}`
***

## Tipo de Ameaça

## Usuários
| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/v1/user/|Cria novo usuário|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|name|string(100)||
|email|string(64)||
|password|string(60)||
|Profiles_id|int|1 - Administrador, 2 Usuário|

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/user/' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'name=User Teste' \`
`--data-urlencode 'email=teste@api.com' \`
`--data-urlencode 'password=@Pass1234@' \`
`--data-urlencode 'profiles_id=2'`

> Retorno esperado

`{`
    `"name": "User Teste",`
    `"email": "teste@api.com",`
    `"profiles_id": "2",`
    `"updated_at": "2025-11-19T20:37:36.000000Z",`
    `"created_at": "2025-11-19T20:37:36.000000Z",`
    `"id": 33`
`}`
***
