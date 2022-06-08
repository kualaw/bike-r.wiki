
## Especificação: Retira bicicleta
- Rodrygo Rogerio Vasconcellos || TIA: 42014492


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
1. Usuário: Solicita o posto mais próximo posto para o sistema e envia seus dados GPS.
2. Sistema: Recebe a solicitação.
3. Sistema: Busca os postos mais próximos do usuário. 
4. Sistema: Informa ao Usuário a localização dos postos mais próximos baseados em suas distâncias por GPS.
5. Usuário: Recebe as informações pelo Sistema.
6. Usuário: Informa tempo de uso.
7. Sistema: Registra tempo estimado.
8. Sistema: Calcula preço estimado.
9. Sistema: Informa preço estimado.
10. Usuário: Recebe custo estimado.
11. Usuário: Escanceia QR Code.
12. Usuário: Informa Bicicleta à ser retirada.
13. Sistema: Registra bicicleta.
14. Sistema: cria o formulário de liberação.
15. Sistema: faz requisição da liberação.
16. Sistema: Registra hora de liberação.
17. Sistema: Libera Bicicleta.
>----------------------------------------
### Diagrama de Sequência
![image](https://user-images.githubusercontent.com/74515000/172516949-80091f6f-99e2-4542-874f-4262bf83dfbc.png)
