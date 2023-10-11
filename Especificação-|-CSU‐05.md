| | CSU-05 - Propostas |
| ----- | ------- |
| Atores | Jogador |
| Sumário | Área que o jogador pode aceitar ou recusar uma proposta de um cliente. |
| Pré-Condições| A Levelboost exibe a página de propostas disponíveis para o jogador. |
| Pós-Condições | A Levelboost gera um formulário que será enviado para o cliente avisando que a proposta foi aceita ou recusada. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O jogador acessa a pagina de propostas recebidas.
2. O jogador escolhe a proposta que deseja averiguar.
3. O jogador escolhe se irá aceitar a proposta.

## Fluxo alternativo:
3.1 O jogador recusou a proposta, retorna a etapa 2 fluxo principal.

## Fluxo de exceção:
2.1 O jogador não recebeu nenhuma proposta, retorna a etapa 1 do fluxo principal

3.1 O jogador já aceitou uma proposta, retorna a etapa 2 fluxo principal
