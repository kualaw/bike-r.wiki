# Caso de uso
## Atores dos casos de uso
A. Usuário: Pessoa na qual aluga a bicicleta.
B. Empresa Parceira: São empresas que anunciam seus postos de bicicletas no aplicativos, para que os usuários aluguem as bicicletas.
C. Bike-R: Intermediário entre os usuários e as empresas parceiras, e gerencia os componentes envolvidos nas transações.
D. Banco: Entidade responsável pelos pagamentos.

## Dicionário de dados utilizados pelo sistema
1. Cadastro do usuário: Nome do usuário, CPF, informações bancárias.
2. Cadastro de empresa: Nome da empresa, CNPJ, informações bancárias, localizações dos seus postos, tipo de bicicletas, taxa de uso das bicicletas, acesso ao sistema da empresa parceira.
3. Localização do usuário: Geolocalização do usuário por GPS.
4. Localização dos Postos: Disponibilidade de postos próximos ao usuário.
5. Quantidade de bicicletas: Disponibilidade de bicicletas no posto. 
6. Requisição para Liberação da bicicleta: requisição para a empresa parceira da bicicleta.
7. Resultado da Requisição de liberação da bicicleta: por código QR.
8. Timer do aluguel: Começa com uma taxa fixa, 
9. Requisição bancária: Pedido para o banco do usuário.
10. Resultado da requisição bancária: Aprovação ou não do crédito para aluguel da bicicleta.


# Caso de uso principal 
##
![image](https://user-images.githubusercontent.com/101070201/158861201-61377eef-999f-40da-ae0a-bd1d5f531855.png)

# Caso de uso débito negado
## 
![image](https://user-images.githubusercontent.com/101070201/158861284-8d83bbe9-4dda-4326-8b8d-366221918569.png)

# Caso de uso excede tempo estimado
## 
![image](https://user-images.githubusercontent.com/101070201/158861331-d72d1c42-39c0-4f3c-b884-24470b4a5ebe.png)

# Caso de uso principal Empresa parceira
## 
![image](https://user-images.githubusercontent.com/101070201/158861458-5d76741c-c289-4097-ad6d-beb9efe88c22.png)
