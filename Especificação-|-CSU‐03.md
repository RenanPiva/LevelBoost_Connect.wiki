| | CSU-03 - Realiza pagamento |
| ----- | ------- |
| Atores | Cliente|
| Sumário | Área que o cliente realiza o pagamento para o jogador.|
| Pré-Condições| A Levelboost exibe a página de métodos de pagamentos disponíveis para o cliente.|
| Pós-Condições | A Levelboost gera um formulário que será enviado  para o jogador avisando que o pagamento foi realizado.|
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |


## Fluxo Principal:
1. O cliente acessa a pagina em que a proposta foi aceita.
2. O cliente escolhe o dia que deseja que o serviço seja realizado.
3. O cliente escolhe a forma de pagamento.
4. O cliente realiza o pagamento.
5. O sistema apresenta um chat para conversar com o jogador.

## Fluxo alternativo:
2.1 O dia desejado não está disponível, retorna ao passo 2 do fluxo principal

3.1 Não existe a forma de pagamento desejada, retorna ao passo 3 do fluxo principal

## Fluxo de exceção:
4.1 O pagamento não é aceito, retorna ao passo 3 do fluxo principal.