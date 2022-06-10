## Especificação: Devolve Bicicleta - Usuário
- Nicolas Alteia Telles || TIA: 42010225

![image](https://user-images.githubusercontent.com/101070201/173125004-9f112bcc-b582-47e2-98c2-55455eff6d7f.png)

| - |  Retira Bicicleta |
| ------------------- | ------------------- |
|  ID |  C 02 |
|  Atores |  Principal: Sistema |
|  Descrição|  Processo da devolução da bicicleta |
|  Pré-Condições|  Usuário cadastrado, bicicleta retirada do posto |
|  Prós-Condições|  Usuário retorna a bicicleta  |
#

* Fluxo Principal
1. Cliente: Solicita Devolução
2. Sistema: verifica a devolução
3. Sistema: Para o timer
4. Sistema: Solicita o pagamento (caso de uso Pagamento)

* Fluxo Secundário | Timer Excedeu e não devolveu a bicicleta
1. Sistema: Verifica o timer
2. Sistema: Solicita o pagamento do tempo decorrido
3. Sistema: Reseta o timer para prazo 1 hora
4. Sistema: Retorna para o Ponto 1 (caso principal)



