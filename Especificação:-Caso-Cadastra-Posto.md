## Especificação: Caso Cadastra Posto
- Guilherme Crosera Lobo || TIA: 42007178

![image](https://user-images.githubusercontent.com/74515000/160302959-7c410697-8c67-4a4a-af22-21eead423667.png)
#

| - |  Cadastra Posto  |
| ------------------- | ------------------- |
|  ID |  C 01 |
|  Atores |  Principal: Empresa Parceira <br/>Secundario: Sistema (Bike-R)|
|  Descrição|  Cadastra os postos no sistema |
|  Pré-Condições|  Empresa parceira deve estar cadastrada |
|  Prós-Condições|  Empresa terá um novo posto cadastrado |
#

* Fluxo Principal
1. Empresa Parceira: Solicita o cadastro de seu posto para o sistema.
2. Sistema: Recebe solicitação, pede os dados pertinentes do posto para a empresa parceira. 
3. Empresa Parceira: Informa os dados do posto.
4. Sistema: Verifica a existência do Posto.
5. Sistema: Efetua o cadastro do posto se ele não existir.

* Fluxo Alternativo: Posto não existe (Começa do ponto 4 do fluxo principal)
1. Sistema: Requer os dados do posto.
2. Empresa Parceira: Informa novamente os dados.
3. Sistema: Volta ao ponto 4 do fluxo principal.



