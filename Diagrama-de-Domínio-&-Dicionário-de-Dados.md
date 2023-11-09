![](https://github.com/RenanPiva/LevelBoost_Connect/blob/main/Imagens/Software-Diagrama%20de%20Dom%C3%ADnio%20%26%20Dicion%C3%A1rio%20de%20Dados.drawio.png)

***
## Dicionário 
### Classe Cliente
| Atores | Descrição |
| ----- | ------- |
| Nome | Nome completo do cliente. |
| Dados_pagamento | Dados da forma de pagamento do cliente. |

***
### Classe Jogador
| Atores | Descrição |
| ----- | ------- |
| Nome_Jogador | Nome completo do Jogador. |
| Data_disponivel | Data em que o jogador se encontra disponível para realizar um serviço. |
| ID_Jogo | ID dos jogos em que o jogador realiza os serviços. |

***
### Classe Proposta
| Atores | Descrição |
| ----- | ------- |
| Status | Condição em que se encontra a proposta. |
| ID_proposta | Numero da proposta. |
| Valor | Valor da proposta. |

***
### Classe Pagamento
| Atores | Descrição |
| ----- | ------- |
| ID_Pagamento | Numero do pagamento. |
| Dados_pagamento | Dados da forma de pagamento do cliente. |
| Valor_serviço | Preço do serviço. |

***
### Classe Serviço
| Atores | Descrição |
| ----- | ------- |
| ID_serviço | Numero do serviço. |
| Tipo_serviço | Tipo de serviço escolhido dentro das opções disponíveis. |
| Status | Condição em que se encontra o serviço. |

***
### Classe Feedback
| Atores | Descrição |
| ----- | ------- |
| Nota_serviço | Nota atribuída ao serviço. |
| Nome_Jogador | Nome completo do Jogador. |