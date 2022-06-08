## Especificação: Consulta Postos Próximos 
- Guilherme Crosera Lobo || TIA: 42007178

![Fluxograma Consultar Postos Proximos](https://user-images.githubusercontent.com/74374381/172530628-3aa5a13c-e7ed-4343-97a6-ac25968b325b.png)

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
## Diagrama de Sequencia

Ocorre após o Cliente informar sua Localização ao Sistema
 
![Consultar Postos próximos ](https://user-images.githubusercontent.com/74374381/172554026-d836447a-c1d3-41f9-ba99-d93ef4f71549.png)
