## Especificação: Pagamento
- Fernando Bastos Arbache || TIA: 31806211

![image](https://user-images.githubusercontent.com/74515000/160302975-c691cef4-2f18-4ec5-a88f-b0489500c4c9.png)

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

* Fluxo Secundário | Caso o pagamento não processe
1. Sistema: Congela a conta
2. Sistema: Informa cliente do congelamento da conta