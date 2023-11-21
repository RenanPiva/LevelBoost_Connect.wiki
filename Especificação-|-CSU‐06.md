| | CSU-06 - Satus do serviço & chat |
| ----- | ------- |
| Atores | Cliente, Jogador|
| Sumário | Área onde o cliente e jogador podem interagir.|
| Pré-Condições| Cliente ter realizado o pagamento.|
| Pós-Condições | O histórico da conversa será armazenado para referências futuras, caso necessário. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |


## Fluxo Principal:
1. O cliente realiza pagamento.
2. O cliente inicia o chat com o jogador.
3. O sistema notifica ao jogador sobre a nova conversa.
4. O cliente e jogador trocam mensagens em tempo real para tirar dúvidas.
5. Após conclusão do serviço, o sistema encerra a conversa.

## Fluxo alternativo:
2.1 O cliente não inicia o chat.
2.2 O jogador inicia o chat, prossegue para a etapa 3.
2.2.1 O cliente não responde a mensagem até o fim do serviço, prossegue para a etapa 5.
2.2.2 O jogador não inicia o chat até o fim do serviço, prossegue para a etapa 5.

4.1 O jogador não responde a mensagem até a conclusão do serviço, prossegue para a etapa 5.

## Fluxo de exceção:
2.1 Ninguém inicia o chat até a conclusão de serviço.