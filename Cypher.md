# QL per Neo4j
Cypher è un linguaggio di query grafico dichiarativo utilizzato dagli sviluppatori di tutto il mondo. Progettato e sviluppato da Neo4j, fornisce query espressive ed efficienti per interrogare e manipolare dati dei grafi e le sue proprietà.

![image](https://github.com/CappuCitti/neo4j/assets/90761268/d8c3ec99-91a5-4c52-b18d-b839b241d5cf)

- ### 🧠 Facile da imparare
Un'istruzione Cypher è abbastanza compatta. Mostra i riferimenti tra i nodi come modelli visivi, facili da comprendere.

- ### 👀 Visivo e logico
Abbina modelli di nodi e relazioni nel grafico utilizzando la sintassi ASCII-Art. Questi modelli si associano direttamente al modello di dominio disegnato nei diagrammi o sulle lavagne.

- ### 🔐 Sicuro, affidabile e ricco di dati
Cypher è adatto per lo sviluppo di applicazioni e l'analisi dei dati. Riduce le chiamate ripetute al database ed esprime le esigenze di dati specifiche del caso d'uso in query singole e compatte.

## Join non complesse
Ottimizzato per i grafici che comprende e sfrutta le connessioni dei dati. Seguendo le connessioni in qualsiasi direzione rivela relazioni e cluster precedentemente sconosciuti. **Le query Cypher sono molto più facili da scrivere rispetto alle JOIN di massa in SQL**.
```cypher
MATCH (p:Product)-[:CATEGORY]->(l:ProductCategory)-[:PARENT*0..]->(:ProductCategory {name:"Dairy Products"})
RETURN p.name
```
```sql
SELECT p.ProductName
FROM Product AS p
JOIN ProductCategory pc ON (p.CategoryID = pc.CategoryID AND pc.CategoryName = "Dairy Products")

JOIN ProductCategory pc1 ON (p.CategoryID = pc1.CategoryID)
JOIN ProductCategory pc2 ON (pc1.ParentID = pc2.CategoryID AND pc2.CategoryName = "Dairy Products")

JOIN ProductCategory pc3 ON (p.CategoryID = pc3.CategoryID)
JOIN ProductCategory pc4 ON (pc3.ParentID = pc4.CategoryID)
JOIN ProductCategory pc5 ON (pc4.ParentID = pc5.CategoryID AND pc5.CategoryName = "Dairy Products");
```


### 1. Struttura del Grafo
Basandosi su nodi e relazioni le query sono formulate in modo da rispecchiare la struttura del grafo, rendendo più naturale e intuitiva l'interrogazione dei dati.
```cypher
// Restituisci tutti i nodi film nel grafo
MATCH (m:Movie)
RETURN m;
```
```cypher
// Trova film del genere 'Azione' usciti dopo il 2000
MATCH (film:Movie {released: 2000})
RETURN film;
```

### 2. Linguaggio ichiarativo
Il che significa che l'utente descrive cosa vuole ottenere senza specificare come farlo. Questo approccio consente query più concise ed espressive.

### 3. _Pattern Matching_
Permette di specificare modelli di grafo desiderati. I pattern possono includere nodi, relazioni e percorsi, consentendo di individuare strutture complesse all'interno del grafo.

### 4. Filtri e Condizioni
Le query supportano filtri e condizioni che consentono di raffinare i risultati delle query in base a criteri specifici. Ciò include la possibilità di utilizzare clausole WHERE per specificare condizioni di filtro.
```cypher
// Trova attori che hanno recitato in almeno 3 film
MATCH (actor:Person)-[:ACTED_IN]->(film:Movie)
WITH actor, count(film) AS moviesCount
WHERE moviesCount >= 3
RETURN actor.name, moviesCount;
```

### 5. Manipolazione dei Dati
Oltre all'interrogazione dei dati, Cypher supporta anche operazioni di creazione, aggiornamento e eliminazione di nodi e relazioni nel grafo.