| | CSU-05 - Propostas |
| ----- | ------- |
| Atores | Jogador |
| Sumário | Jogador aceita uma proposta. |
| Pré-Condições| O jogador recebeu uma proposta. |
| Pós-Condições | O cliente recebe uma notificação sobre a resposta do jogador. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O jogador analisa as propostas recebidas.
2. O jogador aceitou a proposta.

## Fluxo alternativo:
3.1 O jogador recusou a proposta, retorna a etapa 1 fluxo principal

## Fluxo de exceção:
1.1 O jogador não recebeu nenhuma proposta, fim do fluxo.

2.1 O jogador já tem um serviço em andamento, retorna a etapa 1 do fluxo principal