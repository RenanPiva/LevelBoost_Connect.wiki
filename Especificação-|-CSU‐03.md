| | CSU-03 - Avalia o serviço realizado |
| ----- | ------- |
| Atores | Cliente |
| Sumário | Área que o cliente realiza a avaliação do serviço realizado pelo jogador. |
| Preliminares| A Levelboost exibe a página de avaliações para o cliente. |
| Pós-condição | A Levelboost gera uma notificação que será enviado para o jogador avisando a nota que ele recebeu do cliente. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |


## Fluxo Principal:
1. O cliente abre a pagina onde pode conversar com o jogador.
2. O cliente recebe uma notificação que o serviço foi concluído.
3. O cliente pode avaliar o serviço que o jogador prestou.
4. O cliente volta para a pagina para escolher um novo serviço.

## Fluxo alternativo:
2.1 O dia desejado não está disponível, retorna ao passo 2 do fluxo principal

3.1 Não existe a forma de pagamento desejada, retorna ao passo 3 do fluxo principal

## Fluxo de exceção:
2.1 O jogador não concluiu ainda o serviço, retorna ao passo 1 do fluxo principal.