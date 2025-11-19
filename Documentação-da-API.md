Veja abaixo a lista dos módulos/serviços que estão disponíveis para consumo via a API. Consulte a documentação para obter mais informações sobre cada módulo.

## Atributos de Evento
> ### Criar

| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/v1/event-attribute/|Cria novo atributo de evento|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|field_name|string(100)||
|display_value|string(100)||
|type_field|string(15)|Valores suportados: text ou textarea|

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/event-attribute/' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'field_name=ip_source' \`
`--data-urlencode 'display_value=IP de Origem' \`
`--data-urlencode 'type_field=text'`

> Retorno esperado

`{`
    `"field_name": "ip_source",`
    `"display_value": "IP de Origem",`
    `"type_field": "text",`
    `"updated_at": "2025-11-19T22:13:00.000000Z",`
    `"created_at": "2025-11-19T22:13:00.000000Z",`
    `"id": 21`
`}`
***
> ### Listar

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/event-attribute/|Retorna atributos de evento em paginação|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/event-attribute/' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"current_page": 1,`
    `"data": [`
        `{`
            `"id": 20,`
            `"position": 0,`
            `"field_name": "protocol",`
            `"display_value": "Protocolo",`
            `"type_field": "text",`
            `"show": 0,`
            `"enabled": 1,`
            `"created_at": "2025-11-17T22:02:51.000000Z",`
            `"updated_at": "2025-11-17T22:03:32.000000Z"`
        `},`
        `{`
            `"id": 21,`
            `"position": 0,`
            `"field_name": "ip_source",`
            `"display_value": "IP de Origem",`
            `"type_field": "text",`
            `"show": 1,`
            `"enabled": 1,`
            `"created_at": "2025-11-19T22:13:00.000000Z",`
            `"updated_at": "2025-11-19T22:13:00.000000Z"`
        `}`
    `],`
    `"first_page_url": "http://your_address/api/v1/event-attribute?page=1",`
    `"from": 1,`
    `"last_page": 1,`
    `"last_page_url": "http://your_address/api/v1/event-attribute?page=1",`
    `"links": [`
        `{`
            `"url": null,`
            `"label": "&laquo; Previous",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/event-attribute?page=1",`
            `"label": "1",`
            `"active": true`
        `},`
        `{`
            `"url": null,`
            `"label": "Next &raquo;",`
            `"active": false`
        `}`
    `],`
    `"next_page_url": null,`
    `"path": "http://your_address/api/v1/event-attribute",`
    `"per_page": 3,`
    `"prev_page_url": null,`
    `"to": 2,`
    `"total": 2`
`}`
***
> ### Listar Atributos Habilitados

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/event-attribute/show-enabled|Retorna todos atributos de evento que estão habilitados e podem ser exibidos|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/event-attribute/show-enabled' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`[`
    `{`
        `"id": 21,`
        `"position": 0,`
        `"field_name": "ip_source",`
        `"display_value": "IP de Origem",`
        `"type_field": "text",`
        `"show": 1,`
        `"enabled": 1,`
        `"created_at": "2025-11-19T22:13:00.000000Z",`
        `"updated_at": "2025-11-19T22:13:00.000000Z"`
    `}`
`]`
***
> ### Atualizar

| Método | Rota | O que faz? |
|------------|------------|------------|
|PATCH|/api/v1/event-attribute/{id}|Atualiza atributo de evento filtrando por ID|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|field_name|string(100)||
|display_value|string(100)||
|type_field|string(15)|Valores suportados: text ou textarea|

> Exemplo de chamada

`curl --location --request PATCH 'http://your_address/api/v1/event-attribute/21' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'field_name=ip_source' \`
`--data-urlencode 'display_value=IP Origem' \`
`--data-urlencode 'type_field=text'`

> Retorno esperado

`{`
    `"message": "Registro atualizado com sucesso"`
`}`
***
> ### Deletar

| Método | Rota | O que faz? |
|------------|------------|------------|
|DELETE|/api/v1/event-attribute/{id}|Deleta atributo de evento filtrando por ID|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location --request DELETE 'http://your_address/api/v1/event-attribute/21' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"message": "Registro deletado com sucesso"`
`}`
***

## Cadastro de LLM's
> ### Criar

| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/v1/llm/|Cria nova LLM|
> Parâmetros

|Campo|Tipo|
|-----|-----|
|name|string(255)|
|provider|string(255)|
|model_id|string(255)|
|api_base_url|string(255)|
|api_key|string(65535)|
|max_tokens|int|
|default_temperature|decimal(3,2)|
|context_length|int|
|pricing_prompt_token|decimal(10,6)|
|pricing_completion_token|decimal(10.6)|
|notes|string(65535)|

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/llm/' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'name=LLM Teste' \`
`--data-urlencode 'provider=Teste' \`
`--data-urlencode 'model_id=model_teste' \`
`--data-urlencode 'api_base_url=https://www.teste.com/api' \`
`--data-urlencode 'api_key=teste123' \`
`--data-urlencode 'max_tokens=10' \`
`--data-urlencode 'default_temperature=0.1' \`
`--data-urlencode 'context_length=10' \`
`--data-urlencode 'pricing_prompt_token=1.00' \`
`--data-urlencode 'pricing_completion_token=1.00' \`
`--data-urlencode 'notes=Teste'`

> Retorno esperado

`{`
    `"name": "LLM Teste",`
    `"provider": "Teste",`
    `"model_id": "model_teste",`
    `"max_tokens": "10",`
    `"default_temperature": "0.1",`
    `"context_length": "10",`
    `"pricing_prompt_token": "100",`
    `"pricing_completion_token": "100",`
    `"notes": "Teste",`
    `"api_base_url": "https://www.teste.com/api",`
    `"api_key": "eyJpdiI6IjQxekkwNDM1NTR1UU9ldWgvc21DeXc9PSIsInZhbHVlIjoiZmJjMlpic05jVXRYNCtSUkl6MTY4QT09IiwibWFjIjoiZmY3NGI0ZWU2YTFiNDBlMTUyOWVkOTJkM2Y1MjczMDcwNmUxMDA3ODdmYmEyN2RhNjMyMmNjN2Y2NWRjZWI2MSIsInRhZyI6IiJ9",`
    `"updated_at": "2025-11-19T22:35:29.000000Z",`
    `"created_at": "2025-11-19T22:35:29.000000Z",`
    `"id": 5`
`}`
***
> ### Listar

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/llm/|Retorna LLM's em paginação|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/llm/' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"current_page": 1,`
    `"data": [`
        `{`
            `"id": 2,`
            `"name": "Chat GPT",`
            `"provider": "OpenAI",`
            `"model_id": "gpt-4o-mini",`
            `"api_base_url": "https://api.openai.com/v1/responses",`
            `"api_key": "eyJpdiI6IklvMUhWakhQYjRkNmpGbDBtUEx6MHc9PSIsInZhbHVlIjoiN3pIcnR4WWI0d2h3ejJRZitLQWUzV2JrYnExUDBKWjJkM0M1WVpIaXJpYTFQblhxRGtITHBQTW1Rak9veUdhRks4TXEzbE4zK29JNlZLRVRncGVUUFd4TXR0TFk4MGp6TlhrU1VyL3NIbUFEeFR2YnduSW9VUFZyUjAvM3VxeGJvR0xPR2F4OEhOQzlHdjkyWXBTeUVFN1RtT252S2lSVERvK0M3Qmg4Y2FLR0s4aUR0eG5lVzAweFFGN0x0T0RmWjBUTDNRU2JlbytEVFd1a3Nib0NGc254cXMzQVZCbzZwS1RCRzZEaURTUT0iLCJtYWMiOiJjN2Y0ZGFlZTk4ZDg1ZThiNTllYzg4ZDEzM2JjODc4ODZhMmYwOTVjMjA1NjI2ZWE2MWRjMTU1NzU4ODQ2ZTMwIiwidGFnIjoiIn0=",`
            `"max_tokens": 100,`
            `"default_temperature": "0.00",`
            `"context_length": 100,`
            `"pricing_prompt_token": "1.000000",`
            `"pricing_completion_token": "1.000000",`
            `"notes": "Teste LLM",`
            `"active": 1,`
            `"created_at": "2025-11-13T23:30:00.000000Z",`
            `"updated_at": "2025-11-19T01:05:01.000000Z"`
        `},`
        `{`
            `"id": 3,`
            `"name": "Gemini",`
            `"provider": "Google",`
            `"model_id": "gemini-1.5-pro",`
            `"api_base_url": "https://generativelanguage.googleapis.com/v1beta",`
            `"api_key": "eyJpdiI6IlRFeTM3VHE0ZkFzUWFTeUdSdUszZnc9PSIsInZhbHVlIjoiR21tVTN0bGo1emhtOVE1SjZGSUlNQT09IiwibWFjIjoiZjNlODI2NWJkNzYxNTkzNTI4YjNhM2I4MDUwNGY1N2FkZWM4MTIxMGQ5MGU3ZjQwNTgwZGUxMzQ2NjA5OWM5MCIsInRhZyI6IiJ9",`
            `"max_tokens": 100,`
            `"default_temperature": "0.10",`
            `"context_length": 100,`
            `"pricing_prompt_token": "1.000000",`
            `"pricing_completion_token": "1.000000",`
            `"notes": "Teste Gemini",`
            `"active": 1,`
            `"created_at": "2025-11-13T23:32:53.000000Z",`
            `"updated_at": "2025-11-19T20:05:42.000000Z"`
        `},`
        `{`
            `"id": 5,`
            `"name": "LLM Teste",`
            `"provider": "Teste",`
            `"model_id": "model_teste",`
            `"api_base_url": "https://www.teste.com/api",`
            `"api_key": "eyJpdiI6IjQxekkwNDM1NTR1UU9ldWgvc21DeXc9PSIsInZhbHVlIjoiZmJjMlpic05jVXRYNCtSUkl6MTY4QT09IiwibWFjIjoiZmY3NGI0ZWU2YTFiNDBlMTUyOWVkOTJkM2Y1MjczMDcwNmUxMDA3ODdmYmEyN2RhNjMyMmNjN2Y2NWRjZWI2MSIsInRhZyI6IiJ9",`
            `"max_tokens": 10,`
            `"default_temperature": "0.10",`
            `"context_length": 10,`
            `"pricing_prompt_token": "100.000000",`
            `"pricing_completion_token": "100.000000",`
            `"notes": "Teste",`
            `"active": 1,`
            `"created_at": "2025-11-19T22:35:29.000000Z",`
            `"updated_at": "2025-11-19T22:35:29.000000Z"`
        `}`
    `],`
    `"first_page_url": "http://your_address/api/v1/llm?page=1",`
    `"from": 1,`
    `"last_page": 1,`
    `"last_page_url": "http://your_address/api/v1/llm?page=1",`
    `"links": [`
        `{`
            `"url": null,`
            `"label": "&laquo; Previous",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/llm?page=1",`
            `"label": "1",`
            `"active": true`
        `},`
        `{`
            `"url": null,`
            `"label": "Next &raquo;",`
            `"active": false`
        `}`
    `],`
    `"next_page_url": null,`
    `"path": "http://your_address/api/v1/llm",`
    `"per_page": 3,`
    `"prev_page_url": null,`
    `"to": 3,`
    `"total": 3`
`}`
***
> ### Listar Identificadores da LLM

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/llm/identifiers|Retorna todos identificadores (id, name, provider, model_id) de todas as LLM’s|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/llm/identifiers' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`[`
    `{`
        `"id": 2,`
        `"name": "Chat GPT",`
        `"provider": "OpenAI",`
        `"model_id": "gpt-4o-mini"`
    `},`
    `{`
        `"id": 3,`
        `"name": "Gemini",`
        `"provider": "Google",`
        `"model_id": "gemini-1.5-pro"`
    `}`
`]`
***
> ### Listar LLM Padrão

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/llm/default|Retorna dados da LLM padrão|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/llm/default' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`[`
    `{`
        `"id": 2,`
        `"name": "Chat GPT",`
        `"provider": "OpenAI",`
        `"model_id": "gpt-4o-mini",`
        `"api_base_url": "https://api.openai.com/v1/responses",`
        `"api_key": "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",`
        `"max_tokens": 100,`
        `"default_temperature": "0.00",`
        `"context_length": 100,`
        `"pricing_prompt_token": "1.000000",`
        `"pricing_completion_token": "1.000000",`
        `"notes": "Teste LLM",`
        `"active": 1,`
        `"created_at": "2025-11-13T23:30:00.000000Z",`
        `"updated_at": "2025-11-19T01:05:01.000000Z"`
    `}`
`]`
***
> ### Atualizar

| Método | Rota | O que faz? |
|------------|------------|------------|
|PATCH|/api/v1/llm/{id}|Atualiza LLM filtrando por ID|
> Parâmetros

|Campo|Tipo|
|-----|-----|
|name|string(255)|
|provider|string(255)|
|model_id|string(255)|
|api_base_url|string(255)|
|api_key|string(65535)|
|max_tokens|int|
|default_temperature|decimal(3,2)|
|context_length|int|
|pricing_prompt_token|decimal(10,6)|
|pricing_completion_token|decimal(10.6)|
|notes|string(65535)|

> Exemplo de chamada

`curl --location --request PATCH 'http://localhost:8000/api/v1/llm/5' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'name=LLM Teste' \`
`--data-urlencode 'provider=Teste 2' \`
`--data-urlencode 'model_id=model_teste' \`
`--data-urlencode 'api_base_url=https://www.teste.com/api' \`
`--data-urlencode 'api_key=teste123' \`
`--data-urlencode 'max_tokens=10' \`
`--data-urlencode 'default_temperature=0.1' \`
`--data-urlencode 'context_length=10' \`
`--data-urlencode 'pricing_prompt_token=1.00' \`
`--data-urlencode 'pricing_completion_token=1.00' \`
`--data-urlencode 'notes=Teste'`

> Retorno esperado

`{`
    `"message": "Registro atualizado com sucesso"`
`}`
***
> ### Deletar

| Método | Rota | O que faz? |
|------------|------------|------------|
|DELETE|/api/v1/llm/{id}|Deleta LLMfiltrando por ID|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location --request DELETE 'http://your_address/api/v1/llm/5' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"message": "Registro deletado com sucesso"`
`}`
***


## Classificação de Risco
> ### Criar

| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/v1/classification/|Cria nova classificação de risco|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|description|string(100)||
|visual_style|string(45)|Valores aceitos: primary, secondary, success, danger, warning, info, light, dark|

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/classification' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'description=Muito Alto' \`
`--data-urlencode 'visual_style=danger'`

> Retorno esperado

`{`
    `"description": "Muito Alto",`
    `"visual_style": "danger",`
    `"updated_at": "2025-11-19T21:46:45.000000Z",`
    `"created_at": "2025-11-19T21:46:45.000000Z",`
    `"id": 18`
`}`
***
> ### Listar

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/classification/|Retorna classificações de risco em paginação|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/classification/' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"current_page": 1,`
    `"data": [`
        `{`
            `"id": 1,`
            `"description": "Baixo",`
            `"visual_style": "success",`
            `"created_at": "2025-09-16T20:47:20.000000Z",`
            `"updated_at": "2025-10-29T03:19:54.000000Z"`
        `},`
        `{`
            `"id": 2,`
            `"description": "Médio",`
            `"visual_style": "warning",`
            `"created_at": "2025-09-16T20:56:33.000000Z",`
            `"updated_at": "2025-09-16T20:56:33.000000Z"`
        `},`
        `{`
            `"id": 3,`
            `"description": "Alto",`
            `"visual_style": "danger",`
            `"created_at": "2025-09-16T20:56:44.000000Z",`
            `"updated_at": "2025-09-16T20:56:44.000000Z"`
        `}`
    `],`
    `"first_page_url": "http://your_address/api/v1/classification?page=1",`
    `"from": 1,`
    `"last_page": 2,`
    `"last_page_url": "http://your_address/api/v1/classification?page=2",`
    `"links": [`
        `{`
            `"url": null,`
            `"label": "&laquo; Previous",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/classification?page=1",`
            `"label": "1",`
            `"active": true`
        `},`
        `{`
            `"url": "http://your_address/api/v1/classification?page=2",`
            `"label": "2",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/classification?page=2",`
            `"label": "Next &raquo;",`
            `"active": false`
        `}`
    `],`
    `"next_page_url": "http://your_address/api/v1/classification?page=2",`
    `"path": "http://your_address/api/v1/classification",`
    `"per_page": 3,`
    `"prev_page_url": null,`
    `"to": 3,`
    `"total": 4`
`}`
***
> ### Atualizar

| Método | Rota | O que faz? |
|------------|------------|------------|
|PATCH|/api/v1/classification/{id}|Atualiza classificação de risco filtrando por ID|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|description|string(100)||
|visual_style|string(45)|Valores aceitos: primary, secondary, success, danger, warning, info, light, dark|

> Exemplo de chamada

`curl --location --request PATCH 'http://your_address/api/v1/classification/18' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'description=Muito Baixo' \`
`--data-urlencode 'visual_style=success'`

> Retorno esperado

`{`
    `"message": "Registro atualizado com sucesso"`
`}`
***
> ### Deletar

| Método | Rota | O que faz? |
|------------|------------|------------|
|DELETE|/api/v1/classification/{id}|Deleta classificação de risco filtrando por ID|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location --request DELETE 'http://your_address/api/v1/classification/18' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"message": "Registro deletado com sucesso"`
`}`
***

## Eventos de Anomalias
> ### Criar

| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/v1/event/|Cria novo evento|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|description|text(65535)||
|ip_address|string(15)||
|type|text(65535)||
|classification|string(100)||
|event_date_time|timestamp|2025-11-18T18:55:20Z|
|intrusion_normal|string(10)|Valores aceitos: Intrusion, Normal ou ''|

* Obs.: Os campos acima são os parâmetros padrões do sistema, se você cadastrar novos atributos de eventos, deve informá-los nessa chamada com o nome do campo que você criou e o valor, para que eles possam ser adicionados ao evento de anomalia.

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/event/' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'description=Event Test' \`
`--data-urlencode 'ip_address=192.168.0.250' \`
`--data-urlencode 'type=Brute Force' \`
`--data-urlencode 'classification=Alto' \`
`--data-urlencode 'analysys=Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.' \`
`--data-urlencode 'event_date_time=2025-11-18T18:55:20Z'`

> Retorno esperado

`{`
    `"description": "Event Test",`
    `"ip_address": "192.168.0.250",`
    `"event_date_time": "2025-11-18T21:55:20.000000Z",`
    `"intrusion_normal": "Intrusion",`
    `"classifications_id": 3,`
    `"analysys_id": 1469,`
    `"types_id": 1,`
    `"created_at": "2025-11-19T21:15:45.000000Z",`
    `"id": 1568,`
    `"classification": {`
        `"id": 3,`
        `"description": "Alto",`
        `"visual_style": "danger",`
        `"created_at": "2025-09-16T20:56:44.000000Z",`
        `"updated_at": "2025-09-16T20:56:44.000000Z"`
    `},`
    `"analysys": {`
        `"id": 1469,`
        `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.",`
        `"created_at": "2025-11-19T21:15:45.000000Z",`
        `"updated_at": "2025-11-19T21:15:45.000000Z"`
    `},`
    `"type": {`
        `"id": 1,`
        `"description": "Brute Force",`
        `"created_at": "2025-09-17T01:11:49.000000Z",`
        `"updated_at": "2025-10-29T03:21:53.000000Z"`
    `}`
`}`
***
> ### Listar Últimos 100 Eventos

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/event/|Retorna os últimos 100 eventos registrados no dia atual|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/event/' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`[`
    `{`
        `"id": 1569,`
        `"description": "Event Test",`
        `"ip_address": "192.168.0.250",`
        `"event_date_time": "2025-11-19T21:55:20.000000Z",`
        `"created_at": "2025-11-19T21:18:44.000000Z",`
        `"classifications_id": 3,`
        `"analysys_id": 1470,`
        `"types_id": 1,`
        `"protocol": null,`
        `"intrusion_normal": "Intrusion",`
        `"classification": {`
            `"id": 3,`
            `"description": "Alto",`
            `"visual_style": "danger",`
            `"created_at": "2025-09-16T20:56:44.000000Z",`
            `"updated_at": "2025-09-16T20:56:44.000000Z"`
        `},`
        `"analysys": {`
            `"id": 1470,`
            `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.",`
            `"created_at": "2025-11-19T21:18:44.000000Z",`
            `"updated_at": "2025-11-19T21:18:44.000000Z"`
        `},`
        `"type": {`
            `"id": 1,`
            `"description": "Brute Force",`
            `"created_at": "2025-09-17T01:11:49.000000Z",`
            `"updated_at": "2025-10-29T03:21:53.000000Z"`
        `}`
    `}`
`]`
***
> ### Obter Informações do Evento

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/event/{id}|Retorna evento filtrando por ID|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/event/1569' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"id": 1569,`
    `"description": "Event Test",`
    `"ip_address": "192.168.0.250",`
    `"event_date_time": "2025-11-19T21:55:20.000000Z",`
    `"created_at": "2025-11-19T21:18:44.000000Z",`
    `"classifications_id": 3,`
    `"analysys_id": 1470,`
    `"types_id": 1,`
    `"protocol": null,`
    `"intrusion_normal": "Intrusion",`
    `"classification": {`
        `"id": 3,`
        `"description": "Alto",`
        `"visual_style": "danger",`
        `"created_at": "2025-09-16T20:56:44.000000Z",`
        `"updated_at": "2025-09-16T20:56:44.000000Z"`
    `},`
    `"analysys": {`
        `"id": 1470,`
        `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.",`
        `"created_at": "2025-11-19T21:18:44.000000Z",`
        `"updated_at": "2025-11-19T21:18:44.000000Z"`
    `},`
    `"type": {`
        `"id": 1,`
        `"description": "Brute Force",`
        `"created_at": "2025-09-17T01:11:49.000000Z",`
        `"updated_at": "2025-10-29T03:21:53.000000Z"`
    `}`
`}`
***
> ### Listar

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/event/get/all|Retorna eventos em paginação|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/event/get/all' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"current_page": 1,`
    `"data": [`
        `{`
            `"id": 1569,`
            `"description": "Event Test",`
            `"ip_address": "192.168.0.250",`
            `"event_date_time": "2025-11-19T21:55:20.000000Z",`
            `"created_at": "2025-11-19T21:18:44.000000Z",`
            `"classifications_id": 3,`
            `"analysys_id": 1470,`
            `"types_id": 1,`
            `"protocol": null,`
            `"intrusion_normal": "Intrusion",`
            `"classification": {`
                `"id": 3,`
                `"description": "Alto",`
                `"visual_style": "danger",`
                `"created_at": "2025-09-16T20:56:44.000000Z",`
                `"updated_at": "2025-09-16T20:56:44.000000Z"`
            `},`
            `"analysys": {`
                `"id": 1470,`
                `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.",`
                `"created_at": "2025-11-19T21:18:44.000000Z",`
                `"updated_at": "2025-11-19T21:18:44.000000Z"`
            `},`
            `"type": {`
                `"id": 1,`
                `"description": "Brute Force",`
                `"created_at": "2025-09-17T01:11:49.000000Z",`
                `"updated_at": "2025-10-29T03:21:53.000000Z"`
            `}`
        `},`
        `{`
            `"id": 1565,`
            `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Dolor sit amet consectetur adipiscing elit quisque faucibus.",`
            `"ip_address": "192.168.0.250",`
            `"event_date_time": "2025-11-18T21:55:20.000000Z",`
            `"created_at": "2025-11-19T21:07:39.000000Z",`
            `"classifications_id": 3,`
            `"analysys_id": 1466,`
            `"types_id": null,`
            `"protocol": null,`
            `"intrusion_normal": "Intrusion",`
            `"classification": {`
                `"id": 3,`
                `"description": "Alto",`
                `"visual_style": "danger",`
                `"created_at": "2025-09-16T20:56:44.000000Z",`
                `"updated_at": "2025-09-16T20:56:44.000000Z"`
            `},`
            `"analysys": {`
                `"id": 1466,`
                `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.\n\nLorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.",`
                `"created_at": "2025-11-19T21:07:39.000000Z",`
                `"updated_at": "2025-11-19T21:07:39.000000Z"`
            `},`
            `"type": null`
        `},`
        `{`
            `"id": 1566,`
            `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Dolor sit amet consectetur adipiscing elit quisque faucibus.",`
            `"ip_address": "192.168.0.250",`
            `"event_date_time": "2025-11-18T21:55:20.000000Z",`
            `"created_at": "2025-11-19T21:07:48.000000Z",`
            `"classifications_id": null,`
            `"analysys_id": 1467,`
            `"types_id": null,`
            `"protocol": null,`
            `"intrusion_normal": "Intrusion",`
            `"classification": null,`
            `"analysys": {`
                `"id": 1467,`
                `"description": "Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.\n\nLorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.",`
                `"created_at": "2025-11-19T21:07:48.000000Z",`
                `"updated_at": "2025-11-19T21:07:48.000000Z"`
            `},`
            `"type": null`
        `}`
    `],`
    `"first_page_url": "http://your_address/api/v1/event/get/all?page=1",`
    `"from": 1,`
    `"last_page": 201,`
    `"last_page_url": "http://your_address/api/v1/event/get/all?page=201",`
    `"links": [`
        `{`
            `"url": null,`
            `"label": "&laquo; Previous",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/event/get/all?page=1",`
            `"label": "1",`
            `"active": true`
        `},`
        `{`
            `"url": "http://your_address/api/v1/event/get/all?page=2",`
            `"label": "2",`
            `"active": false`
        `},`
    `],`
    `"next_page_url": "http://your_address/api/v1/event/get/all?page=2",`
    `"path": "http://your_address/api/v1/event/get/all",`
    `"per_page": 3,`
    `"prev_page_url": null,`
    `"to": 3,`
    `"total": 601`
`}`
***
## Login
> ### Logar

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
> ### Criar

| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/v1/type/|Cria nova tipo de ameaça|
> Parâmetros

|Campo|Tipo|
|-----|-----|
|description|string(65535)|

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/type/' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'description=Credential Stuffing'`

> Retorno esperado

`{`
    `"description": "Credential Stuffing",`
    `"updated_at": "2025-11-19T22:03:31.000000Z",`
    `"created_at": "2025-11-19T22:03:31.000000Z",`
    `"id": 13`
`}`
***
> ### Listar

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/type/|Retorna tipos de ameaças em paginação|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/type/' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"current_page": 1,`
    `"data": [`
        `{`
            `"id": 1,`
            `"description": "Brute Force",`
            `"created_at": "2025-09-17T01:11:49.000000Z",`
            `"updated_at": "2025-10-29T03:21:53.000000Z"`
        `},`
        `{`
            `"id": 2,`
            `"description": "SQL Injection",`
            `"created_at": "2025-09-17T01:25:44.000000Z",`
            `"updated_at": "2025-09-17T01:25:44.000000Z"`
        `},`
        `{`
            `"id": 4,`
            `"description": "Ransonware",`
            `"created_at": "2025-09-17T02:00:19.000000Z",`
            `"updated_at": "2025-09-17T02:00:19.000000Z"`
        `}`
    `],`
    `"first_page_url": "http://your_address/api/v1/type?page=1",`
    `"from": 1,`
    `"last_page": 2,`
    `"last_page_url": "http://your_address/api/v1/type?page=2",`
    `"links": [`
        `{`
            `"url": null,`
            `"label": "&laquo; Previous",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/type?page=1",`
            `"label": "1",`
            `"active": true`
        `},`
        `{`
            `"url": "http://your_address/api/v1/type?page=2",`
            `"label": "2",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/type?page=2",`
            `"label": "Next &raquo;",`
            `"active": false`
        `}`
    `],`
    `"next_page_url": "http://your_address/api/v1/type?page=2",`
    `"path": "http://your_address/api/v1/type",`
    `"per_page": 3,`
    `"prev_page_url": null,`
    `"to": 3,`
    `"total": 6`
`}`
***
> ### Atualizar

| Método | Rota | O que faz? |
|------------|------------|------------|
|PATCH|/api/v1/type/{id}|Atualiza tipo de ameaça filtrando por ID|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|description|string(100)||

> Exemplo de chamada

`curl --location --request PATCH 'http://your_address/api/v1/type/12' \`
`--header 'Authorization: Bearer <token> \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'description=Denial of Service'`

> Retorno esperado

`{`
    `"message": "Registro atualizado com sucesso"`
`}`
***
> ### Deletar

| Método | Rota | O que faz? |
|------------|------------|------------|
|DELETE|/api/v1/type/{id}|Deleta tipo de ameaça filtrando por ID|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location --request DELETE 'http://your_address/api/v1/type/12' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"message": "Registro deletado com sucesso"`
`}`
***

## Usuários
> ### Criar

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
> ### Listar

| Método | Rota | O que faz? |
|------------|------------|------------|
|GET|/api/v1/user/|Retorna usuários em paginação|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/user/' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"current_page": 1,`
    `"data": [`
        `{`
            `"id": 10,`
            `"profiles_id": 1,`
            `"name": "AAA testando",`
            `"email": "aaa@aaa.com",`
            `"updated_pass": 1,`
            `"last_access": "2025-10-31 07:48:24",`
            `"created_at": "2025-09-08T23:03:38.000000Z",`
            `"updated_at": "2025-10-31T10:48:24.000000Z",`
            `"profile": {`
                `"id": 1,`
                `"description": "Administrador",`
                `"created_at": "2025-09-16T04:29:48.000000Z",`
                `"updated_at": "2025-09-16T04:29:48.000000Z"`
            `}`
        `},`
        `{`
            `"id": 24,`
            `"profiles_id": 2,`
            `"name": "aaaaa",`
            `"email": "aaaa@skposapoasosao.com",`
            `"updated_pass": 0,`
            `"last_access": null,`
            `"created_at": "2025-09-17T21:04:12.000000Z",`
            `"updated_at": "2025-11-12T23:56:55.000000Z",`
            `"profile": {`
                `"id": 2,`
                `"description": "Usuário",`
                `"created_at": "2025-09-16T04:29:57.000000Z",`
                `"updated_at": "2025-09-16T04:29:57.000000Z"`
            `}`
        `},`
        `{`
            `"id": 31,`
            `"profiles_id": 2,`
            `"name": "aaatestewwww",`
            `"email": "aateste@aaaa.com",`
            `"updated_pass": 0,`
            `"last_access": null,`
            `"created_at": "2025-11-12T23:55:38.000000Z",`
            `"updated_at": "2025-11-12T23:55:45.000000Z",`
            `"profile": {`
                `"id": 2,`
                `"description": "Usuário",`
                `"created_at": "2025-09-16T04:29:57.000000Z",`
                `"updated_at": "2025-09-16T04:29:57.000000Z"`
            `}`
        `}`
    `],`
    `"first_page_url": "http://your_address/api/v1/user?page=1",`
    `"from": 1,`
    `"last_page": 6,`
    `"last_page_url": "http://your_address/api/v1/user?page=6",`
    `"links": [`
        `{`
            `"url": null,`
            `"label": "&laquo; Previous",`
            `"active": false`
        `},`
        `{`
            `"url": "http://your_address/api/v1/user?page=1",`
            `"label": "1",`
            `"active": true`
        `},`
        `{`
            `"url": "http://your_address/api/v1/user?page=2",`
            `"label": "2",`
            `"active": false`
        `},`
    `],`
    `"next_page_url": "http://your_address/api/v1/user?page=2",`
    `"path": "http://your_address/api/v1/user",`
    `"per_page": 3,`
    `"prev_page_url": null,`
    `"to": 3,`
    `"total": 17`
`}`
***
> ### Atualizar

| Método | Rota | O que faz? |
|------------|------------|------------|
|PATCH|/api/v1/user/{id}|Atualiza usuário filtrando por ID|
> Parâmetros

|Campo|Tipo|Observação|
|-----|-----|-----|
|name|string(100)||
|email|string(64)||
|password|string(60)||
|repeatPassword|string(60)||
|Profiles_id|int|1 - Administrador, 2 Usuário|

> Exemplo de chamada

`curl --location --request PATCH 'http://your_address/api/v1/user/30' \`
`--header 'Authorization: Bearer <token>' \`
`--header 'Content-Type: application/x-www-form-urlencoded' \`
`--data-urlencode 'name=User Teste' \`
`--data-urlencode 'email=teste@aaaa.com' \`
`--data-urlencode 'password=@Pass1234@' \`
`--data-urlencode 'repeatPassword=@Pass1234@' \`
`--data-urlencode 'profiles_id=2'`

> Retorno esperado

`{`
    `"message": "Registro atualizado com sucesso"`
`}`
***
> ### Deletar

| Método | Rota | O que faz? |
|------------|------------|------------|
|DELETE|/api/v1/user/{id}|Deleta usuário filtrando por ID|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location --request DELETE 'http://your_address/api/v1/user/33' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"message": "Registro deletado com sucesso"`
`}`
***
> ### Obter Informações do Usuário

| Método | Rota | O que faz? |
|------------|------------|------------|
|POST|/api/v1/me|Retorna informações do usuário logado|
> Parâmetros

N/A

> Exemplo de chamada

`curl --location 'http://your_address/api/v1/me' \`
`--header 'Authorization: Bearer <token>'`

> Retorno esperado

`{`
    `"id": 1,`
    `"profiles_id": 1,`
    `"name": "Administrador",`
    `"email": "admin@smartdetector.com",`
    `"updated_pass": 1,`
    `"last_access": "2025-11-19 17:25:05",`
    `"created_at": "2025-09-03T23:16:30.000000Z",`
    `"updated_at": "2025-11-19T20:25:05.000000Z"`
`}`
***