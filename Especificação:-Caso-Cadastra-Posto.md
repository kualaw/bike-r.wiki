## Especificação: Consulta Postos Próximos 
- Guilherme Crosera Lobo || TIA: 42007178

![image](https://user-images.githubusercontent.com/74515000/160302959-7c410697-8c67-4a4a-af22-21eead423667.png)
#

| - |  Consulta Postos Próximos  |
| ------------------- | ------------------- |
|  ID |  C 01 |
|  Atores |  Principal: Cliente <br/>Secundario: Sistema (Bike-R)|
|  Descrição|  Informa os Postos próximos ao Cliente |
|  Pré-Condições|  Cliente deve estar cadastrado |
|  Prós-Condições|  nenhuma |
#

* Fluxo Principal
1. Cliente: Solicita a visualização dos Postos próximos.  
2. Sistema: Recebe solicitação, pede para utilizar a localização do dispositivo(GPS). 
3. Cliente: Permite o uso da localização do dispositivo(GPS).
4. Sistema: Recebe a Localização do Cliente.
5. Sistema: Mostra todos os Postos próximos ao Cliente.

* Fluxo Alternativo: Cliente não permite o uso da localização do dispositivo(GPS) (Começa do ponto 3 do fluxo principal)
1. Sistema: Fornece ao Cliente duas alternativas, uma barra de pesquisa para informar a localização e um mapa para escolher manualmente.
2. Cliente: Escolhe uma das alternativas, Informa sua localização.
3. Sistema: Recebe a Localização do Cliente.
4. Sistema: Mostra todos os Postos próximos ao Cliente.


***


## Diagrama de Sequência

![Captura de Tela 2022-06-07 às 21 54 01](https://user-images.githubusercontent.com/9025599/172508469-0b840ccc-59e3-44bc-b532-d020c8270763.png)
Sequencia

