## Introduzione
Si vuole realizzare un applicativo web per il monitoraggio di alcuni dati meteo prodotti da un server OPC-UA in esecuzione su cloud Azure. 
Per l'estrazione di questi dati si è deciso di utilizzare API messe a disposizione dal sito openweathermap.org, in particolare si è tenuto conto di:
*	Temperatura
*	Umidità
*       Pressione
*	Condizione meteorologica

## Tecnologie utilizzate
*	Node.js
*	Microsoft Azure
*	OPC-UA

## Architettura
![Architettura](https://github.com/PManlio/industrialinformaticsproj/blob/master/png/Architettura.png)

## Descrizione
L'applicativo è costituito da tre macro componenti di cui:
* Server OPC-UA, scritto in node.js in esecuzione su cloud Azure
* Client OPC-UA, scritto anch'esso in node.js 
* Database MongoDB 

### Server-OPCUA