| | CSU-03 - Realiza pagamento |
| ----- | ------- |
| Atores | Cliente|
| Sumário | Área que o cliente realiza o pagamento para o jogador.|
| Pré-Condições| A Levelboost exibe a página de métodos de pagamentos disponíveis para o cliente.|
| Pós-Condições | A Levelboost gera um formulário que será enviado  para o jogador avisando que o pagamento foi realizado.|
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |


## Fluxo Principal:
1. O cliente solicita a pagina em que a proposta foi aceita.
2. O cliente escolhe a forma de pagamento.
3. O Cliente fornece os detalhes do método de pagamento (cartão de crédito, PayPal, etc).
3. O cliente realiza o pagamento.
4. O Cliente solicita um chat para conversar com o jogador.

## Fluxo alternativo:
3.1 Se os detalhes do método de pagamento fornecidos forem inválidos ou não puderem ser verificados, retorna ao passo 2 do fluxo principal.

## Fluxo de exceção:
2.1 O cliente não encontra a forma de pagamento desejada, retorna ao passo 1 do fluxo principal.

3.2 Se houver uma falha no processamento do pagamento devido a problemas técnicos, falta de saldo ou outras questões, retorna ao passo 2 do fluxo principal.
