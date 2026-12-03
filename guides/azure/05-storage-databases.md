# Storage e database Azure

I servizi di storage e database Azure conservano dati con modelli di accesso diversi: oggetti, file, blocchi, relazioni o documenti. La scelta dipende soprattutto da query, consistenza, isolamento, recupero e costo operativo.

## Indice

- [Storage Azure](#storage-azure)
- [Scelta del database](#scelta-del-database)
- [Cosmos DB: API e access pattern](#cosmos-db-api-e-access-pattern)
- [Sicurezza, consistenza e recovery](#sicurezza-consistenza-e-recovery)

## Storage Azure

### Blob Storage vs Azure Files vs managed disks

| Servizio | Modello e accesso | Scelta tipica e limite |
| --- | --- | --- |
| **Azure Blob Storage** | Object storage: blob in container, letti tramite API HTTP e SDK; i dati persistono indipendentemente dal processo applicativo. | Asset, backup e file non montati come filesystem ordinario. |
| **Azure Files** | File share gestite montabili tramite SMB o NFS, oltre all'accesso API. | Applicazioni che richiedono directory condivise e semantica di file; protocollo e opzioni di rete vanno scelti per il workload. |
| **Azure managed disks** | Volumi a blocchi gestiti, collegati alle Virtual Machines (VM). | Disco di sistema o dati di una VM; non sostituisce una share multi-client o un object store. |

Persistenza non significa recuperabilità: ridondanza, snapshot e backup risolvono problemi diversi. Per container stateless, mettere file durevoli fuori dal filesystem effimero dell'istanza. [Storage Azure](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction), [managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview).

### Static website, accesso anonimo e Static Web Apps

Abilitare lo **static website** di Blob Storage crea il container `$web` e un endpoint che serve HTML, CSS e JavaScript con **lettura anonima**. L'endpoint statico non offre autenticazione/autorizzazione né configurazione diretta degli header; eventuali regole di rete non trasformano la lettura in autenticazione dell'utente. Non trattarlo come una origin privata protetta automaticamente dall'edge. [Limiti dello static website](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website).

**Azure Static Web Apps** è un'alternativa quando servono integrazione del deployment, routing, header e autenticazione gestita; il modello operativo e il costo vanno valutati separatamente. Una Single Page Application (SPA) pubblicata in `$web` richiede inoltre un fallback delle route client, configurato all'edge o tramite la pagina di errore, senza intercettare indiscriminatamente errori delle API. [Static Web Apps](https://learn.microsoft.com/en-us/azure/static-web-apps/overview).

## Scelta del database

### Azure SQL e Database for PostgreSQL/MySQL

**Azure SQL Database** è un database relazionale gestito basato sul motore SQL Server. **Azure Database for PostgreSQL** e **Azure Database for MySQL**, nelle offerte Flexible Server, gestiscono i rispettivi motori: la scelta dipende da SQL, driver, estensioni, competenze e compatibilità richieste, non solo dal marchio cloud. Il provider gestisce infrastruttura e manutenzione del servizio; schema, query, accessi e prove di restore restano responsabilità del team. [Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview), [PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/overview), [MySQL](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/overview).

### Relazionale vs Cosmos DB per documenti

| Requisito | Relazionale gestito | Azure Cosmos DB documentale |
| --- | --- | --- |
| Modello e query | Tabelle, join, vincoli e SQL; adatto a relazioni e report con query variabili. | Documenti e access pattern progettati attorno a chiave di partizione e indici; join e transazioni non sono equivalenti a quelli relazionali. |
| Transazioni | Semantica del motore SQL scelto, utile per invarianti tra entità. | Verificare i limiti dell'API: per MongoDB RU le transazioni multi-documento sono limitate a una singola collection non sharded. |
| Scala e costo | Compute, storage e tier/repliche del servizio. | Request Unit (RU), throughput, storage, indici e regioni; una query cross-partition può costare più di un accesso mirato. |

Per la TodoList della guida si usa **Cosmos DB for MongoDB (RU)** per condividere il protocollo MongoDB fra Node.js e PHP. Se servono join e vincoli transazionali ampi, preferire un relazionale; se contano distribuzione e accessi per chiave su documenti, valutare Cosmos con misure reali. Per il modello MongoDB generale, vedere [MongoDB](../../topics/databases/18-mongodb.md). [Funzionalità MongoDB RU](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/feature-support-50).

## Cosmos DB: API e access pattern

### Cosmos DB for NoSQL vs Cosmos DB for MongoDB RU

| | Cosmos DB for NoSQL | Cosmos DB for MongoDB (RU) |
| --- | --- | --- |
| Interfaccia | API/SDK Azure Cosmos DB e query SQL-like. | Protocollo e driver MongoDB; query, operatori e risultati nel modello MongoDB. |
| Accesso | Opzioni di autenticazione specifiche del data plane NoSQL. | Nel percorso qui descritto, connection string MongoDB autenticata e Transport Layer Security (TLS); il managed identity che legge Key Vault non autentica automaticamente il driver al database. |
| Compatibilità | Non è un server MongoDB. | Compatibilità MongoDB **parziale e dipendente dalla versione dell'account**: verificare comandi, operatori e opzioni supportati prima di migrare o scrivere esempi. |

Non trasferire `ETag`, SDK o codici di errore NoSQL nel codice del driver MongoDB. [Versione 5.0 e funzionalità supportate](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/feature-support-50), [connessione MongoDB RU](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/connect-account).

### Azure DocumentDB e compatibilità MongoDB

**Azure DocumentDB (with MongoDB compatibility)** è l'offerta precedentemente chiamata *vCore-based Azure Cosmos DB for MongoDB*. Usa cluster vCore dedicati: non è il servizio **Cosmos DB for MongoDB basato su RU** usato qui. Può essere una scelta per requisiti di compatibilità e profilo di capacità diversi, dopo verifica delle funzioni richieste e del costo. Il nome non indica né il vecchio Azure DocumentDB del 2014–2017 né Amazon DocumentDB. [Distinzione ufficiale](https://learn.microsoft.com/en-us/azure/documentdb/overview).

### Documenti, shard key, query, indici e paginazione

Nel contratto REST condiviso, un Todo può essere salvato come `{ _id: string, ownerId: string, title: string, completed: boolean, version: number }`; l'API espone `_id` come `id`. `ownerId` deriva dall'identità autorizzata dal backend, non da un campo client fidato. In una collection sharded, `ownerId` come **shard/partition key** rende mirata la lista di un utente; anche ricerca per ID, update e delete devono includere `ownerId` nel filtro. L'unicità automatica di `_id` è **per shard key**, quindi usare ID globalmente unici generati dall'app o trattare `(ownerId, _id)` come identità effettiva. Un utente con carico sproporzionato può creare una hot partition: misurare distribuzione e RU prima di confermare la chiave.

CRUD: `insertOne` crea il documento dopo validazione; `find` lista per `ownerId`, `findOne` recupera per `ownerId` e `_id`; `updateOne` e `deleteOne` usano gli stessi filtri e il risultato distingue record mancante/conflitto. La paginazione passa dal **cursor del driver MongoDB**: `sort` con ordine deterministico e `limit`, oppure `skip` per dataset piccoli; un filtro su `_id` per pagina successiva evita offset profondi, purché l'ordinamento sia coerente. Per la lista, verificare con `explain` e metriche se gli indici su filtro e sort evitano scansioni; nelle versioni MongoDB RU 3.6+ `_id` e shard key sono indicizzati automaticamente, gli altri campi no. Ogni indice aumenta costo di storage e scrittura. [Indexing MongoDB RU](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/mongodb-indexing), [diagnostica query](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/troubleshoot-query-performance).

```javascript
db.todos.find({ ownerId: "u1" }).sort({ _id: 1 }).limit(20)
db.todos.findOne({ ownerId: "u1", _id: "todo-1" })
```

### Consistenza, concorrenza, RU e throttling

La **consistency** dell'account Cosmos DB determina le garanzie di lettura; nel protocollo MongoDB `writeConcern` e `readConcern` sono mappati alle opzioni Cosmos, quindi non assumere identica semantica di un cluster MongoDB nativo. Verificare il livello configurato quando un client deve rileggere subito una modifica, specie tra regioni. [Mappatura della consistency](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/consistency-mapping).

Per evitare lost update, usare una **conditional write** con `version` nel filtro e `$inc` atomico sulla versione; `matchedCount === 0` segnala che il documento manca o è cambiato e richiede una nuova lettura. Il filtro include sempre shard key e `_id`. Anche `deleteOne` può includere `version` se la cancellazione deve rispettare la versione vista dal client. Non si usa l'`ETag` dell'SDK NoSQL. I comandi `update`/`delete` e gli operatori `$set`/`$inc` sono nella [matrice delle funzioni MongoDB RU 5.0](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/feature-support-50); controllare la versione dell'account prima di adottarli.

```javascript
const result = db.todos.updateOne(
  { ownerId: "u1", _id: "todo-1", version: 3 },
  { $set: { completed: true }, $inc: { version: 1 } }
)
if (result.matchedCount === 0) throw new Error("Todo assente o modificato")
```

Una **Request Unit (RU)** misura il costo relativo di un'operazione; il throughput in **RU/s** è la capacità disponibile. Dimensione dei documenti, indici, query cross-partition e scritture influenzano il consumo. Se la capacità è superata, il protocollo MongoDB può restituire `16500 TooManyRequests` oppure applicare server-side retry se abilitato, aumentando la latenza: usare retry limitati con backoff e misurare throughput, latenze e hot partition. Distinguere `16500` dal `429` delle chiamate HTTP NoSQL. [RU](https://learn.microsoft.com/en-us/azure/cosmos-db/request-units/), [rate limiting MongoDB](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/prevent-rate-limiting-errors).

## Sicurezza, consistenza e recovery

### Connection string, Key Vault, Private Endpoint e DNS

Il driver MongoDB si connette con una **connection string autenticata e TLS**. Custodirla in **Azure Key Vault**, non nel repository, nell'immagine o nei log; il managed identity del workload può leggere il secret da Key Vault, mentre la stringa fornisce separatamente le credenziali del **data plane MongoDB RU**. Ruotare le chiavi usando le credenziali alternative quando disponibili, aggiornare i secret e riavviare/aggiornare le istanze che mantengono pool di connessioni; provare il cambio prima di revocare la chiave precedente. [Connessione](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/connect-account), [identità e segreti](02-identity-security.md#acr-database-e-confini-delle-credenziali).

Un **Private Endpoint** porta il traffico verso Cosmos DB su un indirizzo privato della Virtual Network (VNet); l'account deve accettare la connessione e il client deve risolvere il nome del servizio tramite **Private DNS** associato alla VNet. Private Endpoint senza DNS corretto, o DNS privato senza routing, non basta. Verificare risoluzione e TLS dall'ambiente applicativo prima di disabilitare l'accesso pubblico. [Private Link per Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-configure-private-endpoints).

### Backup vs replica, restore e costi del throughput

**Replica/zone** mantengono disponibilità davanti a guasti di infrastruttura; replicano anche cancellazioni e aggiornamenti errati. **Backup e restore** servono a recuperare dati o stato precedente. Cosmos DB offre backup periodico e modalità continua con point-in-time restore: modalità, retention e procedura di ripristino determinano gli obiettivi **RPO** (perdita dati massima accettata) e **RTO** (tempo massimo di ripristino). Definirli, simulare un restore e controllare chi può eseguirlo. [Backup Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/online-backup-and-restore).

Stimare separatamente throughput provisioned o autoscale, storage dei documenti e indici, regioni/repliche, backup e rete; la spesa reale dipende dal carico misurato e dalle opzioni abilitate. Ridurre scansioni e indici inutili prima di aumentare RU/s; se il workload richiede join o transazioni relazionali, riconsiderare SQL. Se richiede API NoSQL o maggiore compatibilità MongoDB, confrontare rispettivamente Cosmos DB for NoSQL e Azure DocumentDB senza presumere portabilità immediata.
