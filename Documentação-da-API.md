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
