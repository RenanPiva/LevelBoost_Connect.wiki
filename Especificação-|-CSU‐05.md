| | CSU-05 Verifica a agenda de serviços aceitos |
| ----- | ------- |
| Atores | Jogador |
| Sumário | Área que o jogador pode verificar os seus dias disponíveis e os dias que precisa trabalhar. |
| Pré-Condições| A Levelboost exibe um calendário para o jogador se orientar para próximos serviços. |
| Pós-Condições | A Levelboost marca na tela do jogador o dias que ele esta ocupado com algum serviço e os dias que esta livre. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |

## Fluxo Principal:
1. O jogador abre a pagina do calendário.
2. O jogador analisa os dias onde possui um serviço ativo.
3. Após conclusão do serviço o calendário fica livre

## Fluxo alternativo:
2.1 O jogador não possui um serviço ativo mostrando o calendário vazio.

## Fluxo de exceção:
3.1 O jogador não concluiu ainda o serviço, retorna ao passo 2 do fluxo principal.
