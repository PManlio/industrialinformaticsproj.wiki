## Introduzione
Si vuole realizzare un applicativo web per il monitoraggio di alcuni dati meteo prodotti da un server OPC-UA in esecuzione su cloud Azure. 
Per l'estrazione di questi dati si è deciso di utilizzare API messe a disposizione dal sito openweathermap.org, in particolare si è tenuto conto di:
* Temperatura
* Umidità
* Pressione
* Condizione meteorologica

## Tecnologie utilizzate
* Node.js
* Microsoft Azure
* OPC-UA

## Architettura
![Architettura](https://github.com/PManlio/industrialinformaticsproj/blob/master/png/Architettura.png)

## Descrizione
L'applicativo è costituito da tre macro componenti di cui:
* Server OPC-UA, scritto in node.js in esecuzione su cloud Azure
* Client OPC-UA, scritto anch'esso in node.js, racchiuso in una web application express.js
* Database MongoDB 

### Server-OPCUA
Il compito del server è di produrre feed meteo tramite chiamate API alla piattaforma openweather.org. Tali feed sono gestiti tramite funzioni asincrone per l'estrazione dei valori da passare ai nodeVariable precedentemente definiti. Per ogni città si è deciso di definire un ObjectNode con reference "OrganizedBy" rispetto ad un Object "Cities" e si è costruito per ognuno di questi il proprio set di variabili.
Durante la realizzazione del Server si è posta particolare attenzione sull'instaurazione di una connessione sicura col client, in particolare sono stati definiti i parametri "userManager", per la gestione del login da parte del client tramite username e password, e "certificateManager" per quanto riguarda i certificati di sicurezza. 