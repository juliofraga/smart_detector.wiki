No cenário anterior, o frontend fazia requisição para o backend verificar se existem novos eventos adicionados a cada 10 segundos. O backend recebia a requisição e respondia para o frontend e caso existisse um novo evento, ele retornava esse evento para o frontend, que por sua vez exibia esse novo evento no painel. Porém esse approach pode causar alguns problemas, como por exemplo, problemas de processamento e memória, sobrecarregar o banco de dados, consumo de rede e latência no carregamento das informações. Então foi verificado que havia uma oportunidade de otimização com a implementação de um WebSocket, onde o backend manteria uma conexão aberta com o frontend e se o banco de dados é atualizado, o backend envia mensagem para o frontend, fazendo uma atualização em tempo real e diminuindo o número de requisições.

<img width="882" height="440" alt="image" src="https://github.com/user-attachments/assets/1259fbd5-b091-4153-97ad-e5786a80d64b" />


Após a implementação do WebSocket, o processo ficou da seguinte maneira: assim que um evento de anomalia é inserido no sistema, a controller EventController processa essa nova informação e envia para o backend o novo dado inserido, que por sua vez recebe essa informação e atualiza os dados em tela.

<img width="882" height="440" alt="image" src="https://github.com/user-attachments/assets/bd6be6f3-36d8-4622-8495-9239fc5bebc2" />


Também foi implementado um Rate Limit para a rota responsável por salvar os dados enviados pelo IDS no banco de dados (api/v1/event/). Por padrão, o Laravel permite no máximo 60 requisições por segundo para cada rota e isso pode ser um limitador. Conforme a imagem a seguir, foram enviados 173 requisições em menos de 1 minuto, 113 delas falharam, apontando o erro “Too Many Requests”:

<img width="1491" height="597" alt="image" src="https://github.com/user-attachments/assets/20e6c5a2-ab72-427b-bd85-0edf328e612b" />

A rota api/v1/event foi alterada para permitir receber até 1000 requisições por minuto Após isso foi feito outro teste, onde foram enviados 287 requisições em 1 minuto e todas foram processadas sem nenhum erro.

<img width="1486" height="742" alt="image" src="https://github.com/user-attachments/assets/db83fcae-0e73-4bfe-8c64-41fb652b9062" />

Mais informações sobre as otimizações podem ser encontradas no [Documento de Visão](https://docs.google.com/document/d/1P7r6BGtwZaRl5AAXQsSczsxB3UWC3Qzr/edit?usp=drive_link&ouid=108593861321601844373&rtpof=true&sd=true)