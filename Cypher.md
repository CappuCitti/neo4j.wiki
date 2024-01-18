# Cypher: Linguaggio di Query per Neo4j
Cypher è un linguaggio di query specificamente progettato per interagire con il database di grafi Neo4j, fornisce un modo dichiarativo ed espressivo per interrogare e manipolare dati all'interno di un grafo.

![image](https://github.com/CappuCitti/neo4j/assets/90761268/54bacee5-bcb6-45b5-8510-ef6a1bee5552)

## Caratteristiche principali:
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