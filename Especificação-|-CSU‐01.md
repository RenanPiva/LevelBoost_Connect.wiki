| | CSU-01 - Procurar um jogador |
| ----- | ------- |
| Atores | Cliente|
| Sumário | Pode procurar um jogador e enviar uma proposta a ele.|
| Pré-Condições| A Levelboost exibe a página de jogadores disponíveis para o cliente enviar uma proposta.|
|Pós-Condições | A Levelboost gera um formulário que será enviado em formato de proposta para o jogador aceitar caso queira.|
|Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
|Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O cliente solicita a lista de jogos disponíveis.
2. O cliente solicita a lista de serviço do jogo escolhido.
3. O Cliente solicita a lista de jogadores do jogo e serviço escolhido.
4. O cliente escolhe um jogador que queira visualizar mais informações.

## Fluxo alternativo:
2.1 O tipo de serviço desejado não se encontra neste jogo, retorna ao passo 1 do fluxo principal.

3.1 Não existe nenhum jogador disponível nesta modalidade, retorna ao passo 2 do fluxo principal.