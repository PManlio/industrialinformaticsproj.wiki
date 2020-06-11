## Introduzione
Si vuole realizzare un applicativo OPC-UA per il monitoraggio di un sistema di pannelli fotovoltaici. Compito dell’applicativo sarà quello di estrarre informazioni utili al monitoraggio dell’impianto, riportando dati relativi allo stato del meteo attuale e altri parametri interni.
Per il monitoraggio dello stato ambientale si è deciso di utilizzare API messe a disposizione dal sito openweathermap.org, in particolare si è tenuto conto di:
*	Temperatura
*	Umidità
*	Condizione meteorologica
L’impianto è simulato tramite un singolo PLC Siemens.

## Tecnologie utilizzate
*	Node.js
*	Microsoft Azure
*	OPC-UA
*	Siemens TIA Portal (implementazioni future)
*	PLC Siemens (implementazioni future)

## Architettura
![Architettura](https://github.com/PManlio/industrialinformaticsproj/blob/master/png/Architettura.png)