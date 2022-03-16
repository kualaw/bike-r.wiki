# 1) Analise o cenário de negócio do tema de projeto escolhido pelo seu grupo

> Aluguel de bicicletas, através de um aplicativo que o usuário se cadastra, ele vai até um dos postos espalhados pela cidade e aluga sua bicicleta.


# 2) Definir as fronteiras do negócio a ser modelado.

> As Bicicletas e os postos serão adquiridos através parcerias com terceiros(governo ou empresas).

> O lucro das empresas parceiras será por meio de patrocínio(nome da marca na Bicicleta) ou uma porcentagem dos lucros.  

> Os clientes acessarão as Bicicletas por meio de um aplicativo(gratuito), no qual se registrarão e cadastrarão um cartão para efetuar o pagamento. O pagamento será baseado no tempo de uso (horas/minutos) + uma taxa base onde o usuário irá definir o tempo de uso antes de retirar a bicicleta, extensões de tempo serão possíveis após o pagamento das horas já usadas.

> Para alugar a Bicicleta o cliente acessará o aplicativo, no qual o informará qual o posto mais próximo para o aluguel da Bicicleta. No posto o cliente solicitará o serviço pelo aplicativo indicando em qual posto ele se encontra, com isso um sinal será enviado para a maquina que liberará a Bicicleta. Cada Bicicleta possui uma identificação(numero), logo após ele solicitar a Bicicleta ele será informado do número da sua Bicicleta, e assim que retirar do posto será cobrado a taxa inicial e iniciará a contagem do tempo.

> Para a devolução o cliente abre o aplicativo, verifica o posto mais próximo, chegando lá ele acopla a bicicleta em uma das estações disponíveis. Após isso a maquina manda um sinal para o servidor informando que a mesma foi devolvida, e o cliente recebe a confirmação da devolução e o valor a ser pago.   

> Haverão câmeras nos Postos e rastreadores GPS nas bicicletas como um sistema de segurança. Em caso de roubo e/ou danificação das bicicletas, o caso será encaminhado á empresa responsável as bicicletas.    
        

# 3) Liste as atividades de negócio.

- Cliente 

> Se cadastra no aplicativo, informando seus dados pessoais e financeiros.

> Consulta seu histórico de uso / pagamentos.    

> Solicita o aluguel da Bicicleta e as estações na sua área. 

> Faz o uso da Bicicleta. 

> Devolução da Bicicleta.

 
- Empresas parceiras / Governo

> Fornecem as Bicicletas e os postos de retirada.

> Fornecem funcionários para efetuar a manutenção dos postos / bicicletas.    

> Consulta informações relevantes do negócio, como números de usuários, quantidade e tempo de aluguel...


- Bike-r

> Fornece o aplicativo que gerencia as ações de aluguel das Bicicletas.  

> Administra o Financeiro.      

# 4) Identifique as informações de entrada e saída de cada atividade de negócio

- Entrada

> O cliente se cadastra.

> O cliente solicita o aluguel da Bicicleta.

> O cliente requisita a devolução da Bicicleta. 

> O cliente Devolve a bicicleta.

> O cliente realiza o pagamento.

- Saída

> O aplicativo libera a bicicleta.

> O aplicativo retorna um posto próximo disponível.

> O aplicativo informa o valor a ser pago. 


# |Cadastro do cliente
- Cliente é cadastrado no aplicativo

![image](https://user-images.githubusercontent.com/101070201/157515173-111c6d1e-81af-4bb8-ba39-145b16d1a694.png)

# |Aluguel da Bicicleta - Uso do aplicativo
- Cliente aluga a bicicleta 

![image](https://user-images.githubusercontent.com/101070201/157522173-8aa7afcd-8767-4ecd-8ac2-ef04d4c18531.png)

