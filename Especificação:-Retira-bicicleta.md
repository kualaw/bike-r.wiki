
## Especificação: Retira bicicleta
- Rodrygo Rogerio Vasconcellos || TIA: 42014492

![image](https://user-images.githubusercontent.com/74515000/160302962-b5db0a1f-813d-4c41-9428-a63d6a298e30.png)
#

| - |  Retira Bicicleta |
| ------------------- | ------------------- |
|  ID |  C 03 |
|  Atores |  Principal: Sistema |
|  Descrição|  Processo da devolução da bicicleta |
|  Pré-Condições|  Usuário cadastrado, bicicleta retirada do posto |
|  Prós-Condições|  Usuário retorna a bicicleta  |
#

* Fluxo Principal
1. Sistema: verifica a devolução
2. Sistema: Para o timer
3. Sistema: Solicita o pagamento (caso de uso Pagamento)

*Fluxo Secundário | Timer Excedeu
1. Sistema: Verifica o timer
2. Sistema: Solicita o pagamento do tempo decorrido
3. Sistema: Reseta o timer para prazo 1 hora
4. Sistema: Retorna para o Ponto 1



