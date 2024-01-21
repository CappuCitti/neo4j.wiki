In questa pagina verrà spiegato come distribuire un server neo4j (Community Edition) sul portale [Azure](https://portal.azure.com/#home).

## Creare la risorsa
1. Eseguire l'accesso sul portale [Azure](https://portal.azure.com/#home).
2. Individuare nel marketplace la risorsa [neo4j (Community Edition)](https://portal.azure.com/#view/Microsoft_Azure_Marketplace/GalleryItemDetailsBladeNopdl/id/neo4j.neo4j-community)<br>
![image](https://github.com/CappuCitti/neo4j/assets/90761268/6ba4fbe9-7232-4b2e-b4f0-3fac6e007bde)
3. Cliccare su _Crea_ ed avviare la creazione della risorsa inserendo i seguenti parametri<br>![image](https://github.com/CappuCitti/neo4j/assets/90761268/f4dfdf9c-14cf-494f-85c6-9fca9b5d3d36)
> [!TIP]
> Decidere una password molto complicata ma facile da memorizzare, essa tornerà utile per accedere alla dashboard di neo4j
4. Dopo aver inserito tutti i valori richiesti cliccare su _Rivedi e crea_.

## Utilizzare la risorsa
### Dashboard Azure
Dopo aver atteso la fine della distribuzione del gruppo sarà disponibile l'indirizzo IP pubblico della macchina virtuale da utilizzare per collegarsi alla dashboard di neo4j utilizzando la porta `7474` (esempio `127.0.0.1:7474/browser`)<br>
![image](https://github.com/CappuCitti/neo4j/assets/90761268/9952a0f9-4bbc-4268-b7ff-328ad24ea31a)<br>
![image](https://github.com/CappuCitti/neo4j/assets/90761268/7f0ee861-2938-4a13-9938-975ce28740f9)

### Dashboard neo4j
Dopo aver trovato l'indirizzo IP pubblico della macchina virtuale ed essersi connessi alla porta della dashboard di neo4j sarà necessario autenticarsi inserendo le credenziali impostate in precedenza<br>
![image](https://github.com/CappuCitti/neo4j/assets/90761268/33fb8109-8746-4e87-bc72-a6935d085260)

## Rimuovere la risorsa
Sulla home del portale [Azure](https://portal.azure.com/#home) sara' disponibile la voce _Gruppo di risorse_, cliccare sull'elemento e selezionare il gruppo **neo4j**, infine cliccare sul bottone _Elimina gruppo di risorse_ ed attendere.