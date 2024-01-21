In questa pagina verra' spiegato come distribuire un server neo4j (Community Edition) sul portale [Azure](https://portal.azure.com/#home).

## Creare la risorsa
1. Eseguire l'accesso sul portale [Azure](https://portal.azure.com/#home).
2. Individuare nel marketplace la risorsa [neo4j (Community Edition)](https://portal.azure.com/#view/Microsoft_Azure_Marketplace/GalleryItemDetailsBladeNopdl/id/neo4j.neo4j-community)<br>
![image](https://github.com/CappuCitti/neo4j/assets/90761268/6ba4fbe9-7232-4b2e-b4f0-3fac6e007bde)
3. Cliccare su _Crea_ ed avviare la creazione della risorsa inserendo i seguenti parametri<br>![image](https://github.com/CappuCitti/neo4j/assets/90761268/f4dfdf9c-14cf-494f-85c6-9fca9b5d3d36)
> [!TIP]
> Decidere una password molto complicata ma facile da memorizzare, essa tornera' utile per accedere alla dashboard di neo4j
4. Dopo aver inserito tutti i valori richiesti cliccare su _Rivedi e crea_.

## Utilizzo della risorsa
Dopo aver atteso la fine della distribuzione del gruppo sara' disponibile un indirizzo IP pubblico, da utilizzare per collegarsi alla dashboard di neo4j utilizzando la porta `7474`, in seguito.

## Rimozione della risorsa