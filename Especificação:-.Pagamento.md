## Especificação: Pagamento
- Fernando Bastos Arbache || TIA: 31806211

![image](https://user-images.githubusercontent.com/101070201/160305844-de2e9361-3c81-4205-899d-c94a59c5fcc5.png)

| - |  Pagamento |
| ------------------- | ------------------- |
|  ID |  C 04 |
|  Atores |  Principal: Banco <br/>Secundário: Sistema|
|  Descrição|  Processo de realização do pagamento |
|  Pré-Condições|  Bicicleta devolvida ou<br/> tempo estimado excedido |
|  Prós-Condições|  Sistema efetua pagamento  |
#

* Fluxo Principal
1. Sistema: Calcula o custo
2. Sistema: envia o formulário com os dados de pagamento
3. Banco: Recebe os dados do formulário
4. Banco: processa o pagamento 
5. Banco: Envia o resultado do pagamento
6. Sistema: Recebe o estado do pagamento
7. Sistema: Congela a conta caso não aprovado
8. Sistema: Informa o cliente do congelamento

* Fluxo Secundário | Caso o pagamento não processe (Sai do ponto 6 do fluxo principal)
1. Sistema: Congela a conta
2. Sistema: Informa cliente do congelamento da conta


***

## Diagrama de Sequencia
![Captura de Tela 2022-06-07 às 21 47 34](https://user-images.githubusercontent.com/9025599/172508275-ade48472-3af5-497e-88f1-3772790ba790.png)

