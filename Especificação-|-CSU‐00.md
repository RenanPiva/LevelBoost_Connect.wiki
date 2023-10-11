| | CSU-01 - Procura um jogador |
| ----- | ------- |
| Atores | Cliente|
| Sumário | Pode procura um jogador e enviar uma proposta a ele.|
| Pré-Condições| A Levelboost exibe a página de jogadores disponíveis para o cliente enviar uma proposta.|
|Pós-Condições | A Levelboost gera um formulário que será enviado em formato de proposta para o jogador aceitar caso queira.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O cliente acessa o sistema em sua conta.
2. O cliente escolhe o jogo.
3. O cliente escolhe o tipo de serviço dentro do jogo.
4. O sistema apresenta a lista de jogadores disponíveis.
5. O cliente escolhe o jogador desejado.

## Fluxo alternativo:
2.1 O jogo desejado não se encontra no sistema, retorna ao passo 2 do fluxo principal

3.1 O tipo de serviço desejado não se encontra neste jogo, retorna ao passo 3 do fluxo principal

4.1 Não existe nenhum jogador disponível nesta modalidade, retorna ao passo 3 do fluxo principal

## Fluxo de exceção:
4.1 O cliente não escolhe ou envia uma proposta, retornando ao passo 2 do fluxo principal