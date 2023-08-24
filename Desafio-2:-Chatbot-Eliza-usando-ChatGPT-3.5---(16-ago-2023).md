
![elizangela_chatbot](https://github.com/acdesantana/i2a2-redes-generativas/assets/842814/d5d628b4-8343-4b04-a298-e007c5ccca12) <br/>
(Imagem gerada pelo [Criador de Imagens do Microsoft Bing](https://bing.com/images/create) e editada para adicionar texto)


# Elizangela, mensageira da alegria e da felicidade!

Elizangela é um chatbot que se comporta como o [ELIZA: a very basic Rogerian psychotherapist chatbot](https://web.njit.edu/~ronkowit/eliza.html). Dialoga em Inglês e tem suas respostas refinadas pela API do ChatGPT 3.5! <br/>
O desenvolvimento deste trabalho baseou-se no tutorial disponível no YouTube:  [How to connect Telegram and ChatGPT](https://youtu.be/X13CFfgMMAw?si=0GUX3nve3srGF1Wo)

Para começar a interagir é preciso entrar em um _channel_ privado do Telegram e iniciar a conversa.




## Backend
Totalmente _no-code_, a aplicação está hospedada no [Make.com](make.com), que tem opção de franquia gratuita e não precisa informar cartão de crédito.
![image](https://github.com/acdesantana/i2a2-redes-generativas/assets/842814/2f4e3c2c-3c12-4c6d-954e-427de8092a4b)


Como a API gratuita do ChatGPT 3.5 tem o limite de 3 requisições/min, a API retorna um HTTP 429 (_Too many requests_) para a requisição excedente e, graças ao **Break**, a aplicação entra em espera até que uma nova requisição seja liberada dentro de 20 segundos. Sem esse tratamento a comunicação é derrubada.

Clicando na etapa do ChatGPT, temos as configurações: **Roles**, **Max Tokens**, **Temperature**, entre outros.

![image](https://github.com/acdesantana/i2a2-redes-generativas/assets/842814/1ceabb81-9a8c-4f2b-ac4f-efd5f2809425) ![image](https://github.com/acdesantana/i2a2-redes-generativas/assets/842814/3d921b64-e285-4c0c-8ace-5438b22bc84a) ![image](https://github.com/acdesantana/i2a2-redes-generativas/assets/842814/a33bc142-cfe3-4fe2-a35c-635dd5115079)

### Privacidade:

Também é possível configurar a privacidade das mensagens na opção **Scenario Settings**.

![image](https://github.com/acdesantana/i2a2-redes-generativas/assets/842814/583a2feb-8818-45bb-bec8-2f0ff3eb9bab)



### Variáveis e Contexto:

A melhor configuração está abaixo, o melhor resultado obtido nos testes! <br/><br/>

`max_tokens = 50  /  temperature = 0.9`

`1) Interact as Eliza, a Rogerian psychotherapy chatbot, created in 1966 by Joseph Weizenbaum at MIT. `

`2) You should offer psychological support driving the conversation positively into a successful resolution way.`

`3) You should mention human-beings feelings in your answers.`

`4) You can talk about psychological or psychiatrical problems. `

`5) Don’t justify your answers. Don’t give information not mentioned in the CONTEXT INFORMATION.`

`6) Don't restart the conversation when a short answer as "no" is given. `

`7) The reply should be a short answer up to 50 words and cannot be truncated.`

<br/>
Foram geradas respostas elaboradas e apenas 2 respostas foram truncadas. <br/>
Um problema curioso foi resolvido: caso o usuário digitasse "No", o bot não entendia que era apenas uma resposta, que deveria continuar a conversa e estava respondendo com uma mensagem de boas-vindas, reiniciando o diálogo e abandonando o contexto anterior. <br/>
O chatbot também conseguiu entender que o usuário estava finalizando a conversa, embora tenha tornado a perguntar como poderia ajudar, frase típica de um diálogo inicial. <br/>


## Frontend

O resultado final no Telegram está abaixo, mostrando um diálogo conciso, lógico e humanizado apesar das frases do usuário estarem um pouco "curtas".

![Screenshot_20230816-211616](https://github.com/acdesantana/i2a2-redes-generativas/assets/842814/bc4c2023-49ee-4bd6-a0fe-d4e771867137) <br/>
(Avatar gerado pelo [Criador de Imagens do Microsoft Bing](https://bing.com/images/create))