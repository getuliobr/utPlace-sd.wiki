
Todas as mensagens cliente servidor são em formato JSON.

## Websocket
1. Receber uma modificação de pixel

	Toda vez que um usuário modificar um pixel, todos os usuários são notificados por uma mensagem no websocket, com a seguinte estrutura

	```py
	{
		"x": int,
		"y": int,
		"color": string
	}
	```

	Sendo *x* e *y* as coordenadas de cada pixel no quadro, e a color a cor desejada em hexadecimal.

## REST
1. Colocar/Modificar um pixel:
	### *Request*
	>É enviado uma requisição POST na rota */tile* com a seguinte estrutura:
	```py
	{
		"x": int,
		"y": int,
		"color": string
	}
	```
	Sendo *x* e *y* as coordenadas de cada pixel no quadro, e a *color* a cor desejada em hexadecimal.
	### *Response*
  	O formato de resposta generico é o seguinte
	
	```py
	{
		"success": boolean,
		"tile": {
            "x": int,
            "y": int,
            "color": string
	    }
	}
	```
  	Caso o usuário consiga modificar um pixel o campo *__success__* vai ser *True*, caso constrario *False*, neste caso o campo error vai explicar o que esta de errado.
	
	Se o erro for devido ao usuário não ter esperado o tempo necessário para colocar o pixel o cooldown vai retornar o tempo restante, em caso de sucesso o campo cooldown também vai vir preenchido com o tempo de espera.

2. Pegar o estado atual do quadro
     ### *Request*
	>É enviado uma requisição GET na rota */place*.

    ### *Response*
    >É retornado uma imagem com o estado atual do quadro como json.
    ```py
		{
            "place": [
                { "x": integer, "y": integer, "color": hexadecimal},
                { "x": integer, "y": integer, "color": hexadecimal},
                { "x": integer, "y": integer, "color": hexadecimal},
                ...
            ]
        }
    ```


3. Pegar tempo de espera do usuário
    ### *Request*
	>É enviado uma requisição GET na rota */timeStampUser*.
	### *Responde*
	>É retornado o tempo de espera do usuário em segundos.
	```py
		{
            "ip": string,
            "waitingForSeconds": integer
        }
	```