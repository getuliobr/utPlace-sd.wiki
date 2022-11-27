
# Diagrama

![](https://github.com/getuliobr/utPlace-sd/blob/main/util/utPlace.jpg)

## Funcionamento
### GET /place
O usuário faz a requisição HTTP com a rota **/place** que vai para o servidor *REST*, esse que busca o mapa como *json* no redis e envia de volta para o usuário.

### SET /tile
O usuário faz a requisição HTTP com a rota **/tile** que vai para o servidor *REST*, esse que cria ou atualiza a posição do pixel, e atualiza o tempo de espera do usuário para a próxima requisição com sucesso, assim insere essa criação/atualização na replica de banco de dados do *MongoDB* e no *Redis*. E após isso transmite a mensagem ***tile={"x":integer, "y": integer, "color": hexadecimal}*** para todos os usuários conectados no *Websocket*.

### GET /timeStampUser
O usuário faz a requisição HTTP com a rota **/timeStampUser** que vai para o servidor *REST*, esse que busca na replica de banco de dados do *MongoDB* e retorna o tempo de espera para o usuário colocar seu próximo pixel no mapa.
