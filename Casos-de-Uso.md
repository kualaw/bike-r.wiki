# Caso de uso
## Atores dos casos de uso
*  Usuário: Pessoa na qual aluga a bicicleta.
* Empresa Parceira: São empresas que anunciam seus postos de bicicletas no aplicativos, para que os usuários aluguem as bicicletas.
* Bike-R: Intermediário entre os usuários e as empresas parceiras, e gerencia os componentes envolvidos nas transações.
* Banco: Entidade responsável pelos pagamentos.

## Dicionário de dados utilizados pelo sistema
1. Cadastro do usuário: Nome do usuário, CPF, informações bancárias.
2. Cadastro de empresa: Nome da empresa, CNPJ, informações bancárias, localizações dos seus postos, tipo de bicicletas, taxa de uso das bicicletas, acesso ao sistema da empresa parceira.
3. Localização do usuário: Geolocalização do usuário por GPS.
4. Localização dos Postos: Disponibilidade de postos próximos ao usuário.
5. Quantidade de bicicletas: Disponibilidade de bicicletas no posto. 
6. Usuário Informa Tempo estimado de uso: Usuário informa tempo estimado para uso da sua bicicleta.
7. Requisição para Liberação da bicicleta: requisição para a empresa parceira da bicicleta, por código QR.
8. Resultado da Requisição de liberação da bicicleta: Aval do requerimento, e liberação da bicicleta.
9. Timer do aluguel: A partir da liberação da bicicleta (ação 8), começa com uma taxa fixa.
10. Devolução da bicicleta: Usuário devolve a bicicleta no posto, e o timer finaliza, confirmação da devolução com a localização da bicicleta para a empresa parceira. 
11. Requisição bancária: Pedido para o banco do usuário.
12. Resultado da requisição bancária: Aprovação ou não do crédito para aluguel da bicicleta.


# Caso de uso principal 
* A) Usuário ->Cadastra: Usuário coloca suas informações no sistema (ação 1).
* B) Usuário ->Informa Localização: Usuário diz onde se encontra através do GPS (ação 2).
* C) Usuário -> Informa tempo de Uso estimado: Usuário informa quanto tempo estimado ele pretende alugar a bicicleta (ação 6)
* D) Usuário -> Escanear bicicleta Código QR: Usuário retira a bicicleta através do código QR recebido (ação 7)
* E) Empresas Parceiras -> Empresa envia a confirmação da liberação (ação 8)
* F) Bike-R ->Começa timer: Começa o timer, para calculo do preço do uso (ação 9)
* G) Usuário -> Devolve a bicicleta: Usuário retorna a bicicleta ao posto próximo (ação 10)
* H) Bike-R -> Para timer: Bike-R para o timer assim que a devolução é feita (ação 10).
* I) Banco -> Débito aprovado: Usuário efetua o pagamento (ação 11,12).

![image](https://user-images.githubusercontent.com/101070201/158861201-61377eef-999f-40da-ae0a-bd1d5f531855.png)

# Caso de uso débito negado
> Caso de uso principal até item H.
* A) Banco -> Débito Negado: Envia mensagem de débito negado para o sistema.
* B) Bike-r -> Débito Negado: envia mensagem de débito negado para usuário.
* C) Bike-r -> Valor devido registrado: Armazena o valor da conta (valor do tempo de uso).
* D) Bike-r -> Conta Trava até Divida ser paga: Congelamento da conta até o pagamento ser feito.

![image](https://user-images.githubusercontent.com/101070201/158861284-8d83bbe9-4dda-4326-8b8d-366221918569.png)

# Caso de uso excede tempo estimado
* Caso de uso principal até item F.
* A) Bike-r -> Timer excede Tempo de uso estimado: sistema detecta que o tempo passou do estimado pelo usuário.
* B) Bike-r -> Requerimento de débito: O sistema faz a requisição para o banco com o valor de uso do tempo estimado pelo usuário.
* C) Banco -> Debito Aprovado: Banco faz o débito do pagamento.
* D) Bike-r -> Timer contando até uma hora: faz o requerimento de uma hora de uso para o banco.
* E) Bike-r -> Retorno ao fluxo principal (caso G do caso de uso principal) no caso de devolução, e caso não haja a devolução o banco debita outro pagamento de uma hora (retorno ao caso B, deste caso de uso).

![image](https://user-images.githubusercontent.com/101070201/158861331-d72d1c42-39c0-4f3c-b884-24470b4a5ebe.png)

# Caso de uso principal Empresa parceira
* A) Empresa Parceira -> Cadastra dados da empresa: Empresa se cadastra (Ação 2).
* B) Bike-r -> Requerimento de validação de Conta: Sistema manda para o banco um requerimento (Ação 11). 
* C) Empresa Parceira -> Informar Locais de Postos: Informa a localização dos seus postos (Ação 4). 
* D) Bike-r -> Validar Locais de Postos: Valida se existem os postos e sua qualidade.
* E) Empresa Parceira -> informar Taxas de Uso: Informa o preço do aluguel das bicicletas e informações fincaneiras.
![image](https://user-images.githubusercontent.com/101070201/158861458-5d76741c-c289-4097-ad6d-beb9efe88c22.png)
