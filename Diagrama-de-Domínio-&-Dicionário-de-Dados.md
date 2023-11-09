![](https://github.com/RenanPiva/LevelBoost_Connect/blob/main/Imagens/Software-Diagrama%20de%20Dom%C3%ADnio%20%26%20Dicion%C3%A1rio%20de%20Dados.drawio.png)

***
## Dicionário 
### Classe Cliente
| Atores | Descrição |
| ----- | ------- |
| Nome | Nome completo do cliente. |

***
### Classe Jogador
| Atores | Descrição |
| ----- | ------- |
| Nome_Jogador | Nome completo do Jogador. |
| Data_disponivel | Data em que o jogador se encontra disponível para realizar um serviço. |
| Jogo | Jogos em que o jogador realiza os serviços. |
| Nota_Jogador | Nota do jogador. |
| Aceita proposta | O jogador tem a opção de aceitar ou recusar uma proposta que lhe foi enviada. |

***
### Classe Proposta
| Atores | Descrição |
| ----- | ------- |
| Status | Condição em que se encontra a proposta. |
| Numero_proposta | Numero de identificação da proposta. |
| Valor | Valor da proposta. |
| data | Data da proposta. |
| Tipo_serviço | Tipo do serviço escolhido na proposta. |

***
### Classe Pagamento
| Atores | Descrição |
| ----- | ------- |
| Numero_Pagamento | Numero de indentificação do pagamento. |
| Dados_pagamento | Dados da forma de pagamento do cliente. |
| Valor_serviço | Preço do serviço. |
| Data | Data do pagamento. |
| Status_serviço | Situação do serviço, caso seja finalizada pagamento é realizado. |


***
### Classe Serviço
| Atores | Descrição |
| ----- | ------- |
| Numero_serviço | Numero de identificação do serviço. |
| Tipo_serviço | Tipo de serviço escolhido dentro das opções disponíveis. |
| Status | Condição em que se encontra o serviço. |
| Valor_serviço | Valor que foi atribuído ao serviço. |
| data | Data do serviço. |

***
### Classe Feedback
| Atores | Descrição |
| ----- | ------- |
| Nota_serviço | Nota atribuída ao serviço. |
| Nome_Jogador | Nome completo do Jogador. |
| Numero_serviço | Numero de identificação do serviço. |