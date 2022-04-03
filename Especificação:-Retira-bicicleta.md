
## Especificação: Retira bicicleta
- Rodrygo Rogerio Vasconcellos || TIA: 42014492

![image](https://user-images.githubusercontent.com/101070201/160305713-588945c1-07d4-4d6e-ba12-511b36ba3a0c.png)
#

| - |  Retira Bicicleta |
| ------------------- | ------------------- |
|  ID |  C 03 |
|  Atores |  Principal: Usuário <br/>Secundarios: Sistema (Bike-R), Empresa Parceira|
|  Descrição|  Processo de alugar a bicicleta pelo usuário |
|  Pré-Condições|  Usuário cadastrado, posto cadastrado |
|  Prós-Condições|  Usuário faz a retirada da bicicleta  |
#

* Fluxo Principal
1. Usuário: Solicita o posto mais próximo posto para o sistema.
2. Sistema: Recebe a solicitação. 
3. Sistema: Recebe dados GPS do Usuário.
4. Sistema: Verifica postos próximos ao Usuário.
5. Sistema: Informa ao Usuário a localização dos postos mais próximos.
6. Usuário: Recebe as informações pelo Sistema.
7. Usuário: Informa tempo de uso.
8. Sistema: Registra tempo estimado.
9. Sistema: Calcula preço estimado.
10. Sistema: Informa preço estimado.
11. Usuário: Recebe custo estimado.
12. Usuário: Anda até o Posto.
13. Usuário: Escanceia QR Code.
14. Usuário: Informa Bicicleta à ser retirada.
15. Sistema: Registra bicicleta.
16. Sistema: cria o formulário de liberação.
17. Sistema: faz requisição da liberação.
18. Empresa Parceira: Registra a liberação.
19. Empresa Parceira: Avalia o formulário dos dados.
20. Empresa Parceira: Libera a bicicleta.
21. Empresa Parceira: Informa liberação.
22. Sistema: Registra hora de liberação.
23. Sistema: Inicia timer.
