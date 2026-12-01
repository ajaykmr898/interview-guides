# Redis

Redis è un server di strutture dati prevalentemente in memoria: associa chiavi a valori tipizzati ed esegue operazioni direttamente su string, hash, collezioni e stream. È adatto a cache e dati che richiedono bassa latenza, ma memoria, persistenza e replica vanno dimensionate secondo il costo di perdita dei dati.

## Indice

- [Modello e strutture dati](#modello-e-strutture-dati)
- [Cache, scadenza e memoria](#cache-scadenza-e-memoria)
- [Durabilità, concorrenza e messaggi](#durabilità-concorrenza-e-messaggi)
- [Replica e disponibilità](#replica-e-disponibilità)

## Modello e strutture dati

### Keyspace, comandi e atomicità

Il *keyspace* è l'insieme delle chiavi presenti in un database Redis. Una chiave identifica un valore di un tipo Redis; `TYPE` ne restituisce il tipo, mentre `GET` legge solo string e restituisce null se la chiave manca (un tipo diverso produce errore). I nomi delle chiavi sono byte string: convenzioni come `session:42` aiutano a raggrupparle, ma non creano uno schema.

- Un singolo comando è atomico rispetto agli altri comandi: `INCR` aggiorna un contatore senza il ciclo client `GET` + `SET`. Una sequenza di comandi separati non lo è; per condizioni su più operazioni vedere [MULTI/EXEC e WATCH](#multiexec-watch-e-pipelining).
- La latenza dipende anche da rete, dimensione dei valori e costo del comando. Operazioni che visitano molti elementi o bloccano in attesa di dati possono pesare sul server; evitare `KEYS` nel percorso delle richieste e usare `SCAN` per iterare gradualmente, senza trattarlo come snapshot consistente.
- Redis mantiene i dati principalmente in RAM (Random Access Memory); persistenza su disco e replica aggiungono protezione configurabile, ma non garantiscono da sole assenza di perdita dei dati o consistenza forte. Per le transazioni SQL (Structured Query Language) vedere [MySQL](17-mysql.md#transazioni-e-concorrenza).

### String, hash, list, set, sorted set e stream

| Tipo | Proprietà e operazioni rappresentative | Quando usarlo / limite |
| --- | --- | --- |
| String | Sequenza di byte; `SET`/`GET`, `INCR` per valori numerici. | Cache di un valore o contatori; `INCR` fallisce se il contenuto non è un intero valido. |
| Hash | Campi e valori string associati a una chiave; `HSET`/`HGET`. | Record piccoli aggiornati per campo; `EXPIRE` sulla chiave fa scadere l'intero hash. |
| List | Sequenza ordinata per inserimento; `LPUSH`/`RPOP` o letture bloccanti. | Coda semplice; non offre da sola ID, replay e ack di uno stream. |
| Set | Membri unici senza ordine; `SADD`/`SISMEMBER` e operazioni insiemistiche. | Deduplicazione e appartenenza; non usarlo per una classifica ordinata. |
| Sorted set | Membri unici ordinati per score; `ZADD`/`ZRANGE`. | Leaderboard e ranking; score uguali sono ordinati per membro, non per tempo d'inserimento. |
| Stream | Voci ordinate con identificativo (ID) e coppie campo/valore; `XADD`/`XREAD`. | Eventi e lavoro recuperabile; retention, ack e persistenza richiedono gestione esplicita. |

La scelta segue accessi e invarianti: un set elimina duplicati ma non conserva l'ordine; uno sorted set aggiunge ranking e costo di aggiornamento dello score. Una list consuma elementi, uno stream conserva voci leggibili da più consumer finché non vengono eliminate o troncate. Altri tipi e moduli esistono, ma non cambiano queste distinzioni di base.

## Cache, scadenza e memoria

### Cache-aside, invalidazione e TTL

Nel pattern *cache-aside*, l'applicazione legge la cache; su miss legge la fonte autorevole e salva il risultato con una scadenza. Dopo una scrittura alla fonte, invalida o aggiorna la chiave. Il Time To Live (TTL) limita quanto a lungo una voce resta riutilizzabile, ma non elimina da solo una finestra di dato *stale*: scritture concorrenti possono ripopolare la cache con un valore vecchio. Se molte richieste trovano lo stesso miss (*cache stampede*), usare coalescing per chiave o TTL con jitter quando il carico lo giustifica.

```redis
SET cache:product:42 "prezzo:19" EX 60
GET cache:product:42
TTL cache:product:42
EXPIRE cache:product:42 30
```

`SET ... EX 60` salva la string e imposta 60 secondi di scadenza in un solo comando; restituisce `OK` se riesce. `GET` restituisce il valore oppure null dopo scadenza/miss. `TTL` restituisce i secondi residui, `-1` senza scadenza e `-2` se la chiave non esiste; `EXPIRE` restituisce `1` se ha impostato la scadenza, `0` se la chiave manca. Un `SET` che sovrascrive una chiave elimina il TTL precedente, salvo uso esplicito di `KEEPTTL` o di una nuova scadenza.

**Best practice:** usare la fonte autorevole per dati che non possono andare persi; per sessioni o dati derivati definire comunque TTL, invalidazione e comportamento dell'applicazione quando Redis è indisponibile.

### maxmemory ed eviction

La scadenza rimuove logicamente una chiave quando termina il TTL; l'*eviction* espelle chiavi ancora valide quando la memoria raggiunge il limite `maxmemory`. Sono eventi diversi: una cache può perdere una voce prima del TTL. La policy `maxmemory-policy` decide quali chiavi sacrificare oppure se rifiutare le scritture che richiedono memoria.

| Policy | Comportamento | Trade-off |
| --- | --- | --- |
| `noeviction` | Non espelle chiavi; scritture che richiedono memoria possono restituire errore OOM (Out Of Memory). | Evita perdita anticipata, richiede capacità e gestione dell'errore. |
| `allkeys-lru` / `allkeys-lfu` | Sceglie fra tutte le chiavi per uso recente / frequenza stimata. | Utile per cache; anche chiavi senza TTL possono essere espulse. |
| `volatile-lru` / `volatile-lfu` | Sceglie solo chiavi con scadenza. | Preserva le altre chiavi finché c'è spazio; senza candidate si comporta come `noeviction`. |

LRU (Least Recently Used) e LFU (Least Frequently Used) sono approssimazioni basate su campionamento, non ordinamenti perfetti. Scegliere la policy secondo il ruolo dell'istanza; mescolare cache espellibile e dati che devono restare disponibili rende più difficile impostare un limite sicuro. Monitorare evictions e memoria prima di cambiare policy.

## Durabilità, concorrenza e messaggi

### RDB e AOF

| Meccanismo | Come funziona | Costo e perdita possibile |
| --- | --- | --- |
| RDB (Redis Database) | Salva snapshot del dataset a punti nel tempo. | File compatto e ripristino semplice; un crash può perdere le scritture successive all'ultimo snapshot. |
| AOF (Append Only File) | Registra le operazioni di scrittura per ricostruire il dataset al riavvio. | Riduce la finestra di perdita secondo la policy di `fsync`; log e rewrite consumano I/O (input/output) e risorse. |

Con AOF, `appendfsync always` sincronizza più spesso con maggior costo; `everysec` bilancia costo e rischio di perdere circa l'ultimo secondo; `no` affida la sincronizzazione al sistema operativo. RDB e AOF possono convivere oppure essere disattivati per cache ricostruibili. Snapshot e rewrite possono richiedere `fork` e memoria aggiuntiva: misurare latenza, spazio e tempi di ripristino sul carico reale. Una replica copia anche cancellazioni o errori logici: servono backup separati e restore provato quando i dati contano.

### MULTI/EXEC, WATCH e pipelining

`MULTI` apre una transazione e accoda comandi (`QUEUED`); `EXEC` li esegue in sequenza senza interleaving di altri client e restituisce una risposta per comando. `DISCARD` svuota la coda prima di `EXEC`. Un errore in fase di accodamento fa abortire `EXEC`; un errore durante l'esecuzione appare nella risposta corrispondente, mentre gli altri comandi proseguono: non c'è rollback degli effetti già applicati.

`WATCH` controlla ottimisticamente chiavi lette prima di `MULTI`: se una cambia prima di `EXEC`, `EXEC` restituisce null e non esegue la coda. Il client deve rileggere, ricalcolare e ritentare con un limite; se rinuncia, usa `UNWATCH` prima di `MULTI` o `DISCARD` dopo aver aperto la transazione.

```redis
WATCH quota:42
GET quota:42
MULTI
SET quota:42 9
EXEC
```

Qui il client invia `SET ... 9` solo se ha letto `10` e vuole decrementare di uno; altrimenti sceglie un altro valore o interrompe con `UNWATCH`. Se un altro client modifica `quota:42` dopo `WATCH`, `EXEC` restituisce null: un risultato di `GET` non va riutilizzato nel retry. Per un decremento senza condizione aggiuntiva basta il comando atomico `DECR`.

Il *pipelining* invia più comandi senza attendere ogni risposta, riducendo i round trip; restituisce comunque risposte separate e non rende atomica la sequenza. Uno script lato server o un comando atomico può essere più adatto per un'invariante semplice, ma una transazione Redis non offre le stesse garanzie di rollback e durabilità di una [transazione MySQL](17-mysql.md#transazioni-e-concorrenza).

### Pub/Sub e Streams

| Modello | Consegna e recupero | Caso adatto |
| --- | --- | --- |
| Pub/Sub | `PUBLISH` invia ai subscriber attualmente connessi; consegna *at-most-once*, senza replay o ack. | Notifica effimera a più listener. |
| Streams | `XADD` aggiunge una voce con ID; i consumer possono rileggere voci ancora presenti. I consumer group distribuiscono il lavoro e tracciano voci consegnate ma non confermate. | Eventi o job da recuperare dopo una disconnessione. |

Per Pub/Sub, un subscriber offline perde il messaggio; `PUBLISH` restituisce il numero di subscriber raggiunti (in Cluster, solo quelli sul nodo locale), non una conferma di elaborazione. Con Streams, `XREADGROUP ... >` legge nuove voci del gruppo e `XACK` rimuove l'ID dalla Pending Entries List (PEL) dopo l'elaborazione. Un crash prima dell'ack lascia la voce pending: occorre una strategia di recupero/riassegnazione e handler idempotenti, perché il lavoro può essere ripetuto. Il log richiede limiti di retention; trimming, eviction o persistenza insufficiente possono comunque far perdere voci.

```redis
XGROUP CREATE jobs workers $ MKSTREAM
XADD jobs 1-0 kind email
XREADGROUP GROUP workers worker-1 COUNT 1 STREAMS jobs >
XACK jobs workers 1-0
```

Su una chiave e un gruppo nuovi, `XGROUP CREATE` crea il gruppo, `XADD` restituisce l'ID `1-0`, `XREADGROUP` legge quella voce e `XACK` restituisce `1` se la conferma. In produzione, usare l'ID restituito da `XADD`/`XREADGROUP` e confermare solo dopo l'elaborazione riuscita; `XACK` non elimina la voce dallo stream.

## Replica e disponibilità

### Replica asincrona e Sentinel

La replica Redis copia i dati dal primary ai replica in modo normalmente asincrono. Offre copie e capacità di lettura, ma il lag può mostrare dati stale; un failover può perdere scritture già confermate dal primary ma non arrivate al replica promosso. `WAIT` può ridurre questa finestra aspettando conferme di replica, senza rendere la topologia fortemente consistente o garantire la persistenza su disco.

Redis Sentinel monitora primary e replica, coordina la promozione di un replica e aiuta i client a scoprire il nuovo primary; richiede più processi Sentinel per tollerare guasti del monitoraggio. Gestisce alta disponibilità di una topologia senza sharding, non aumenta la capacità distribuendo le chiavi. Il client deve saper riconnettersi e gestire errori o timeout durante il failover.

### Redis Cluster e failover

Redis Cluster distribuisce le chiavi fra primary tramite 16.384 *hash slot*; replica e failover operano per gli slot dei nodi. Un client compatibile segue il routing e i reindirizzamenti. Le operazioni multi-key e le transazioni richiedono normalmente chiavi nello stesso slot; gli *hash tag* `{...}` permettono di collocare chiavi correlate insieme, ma possono creare hotspot.

| Soluzione | Risolve | Limite principale |
| --- | --- | --- |
| Replica + Sentinel | Promozione automatica senza partizionamento. | Un unico primary per le scritture; replica asincrona. |
| Redis Cluster | Sharding e failover dei nodi. | Vincoli multi-key, routing del client e possibili perdite durante failover. |

Sharding aumenta la capacità distribuendo le chiavi, mentre replica conserva copie; nessuno dei due implica consistenza forte. Una partizione di rete, uno slot senza replica disponibile o uno shard sbilanciato può ridurre disponibilità o capacità: valutare hotspot, perdita tollerabile e comportamento del client prima di scegliere la topologia.

### Sicurezza, osservabilità e casi d'uso

- **Sicurezza:** non esporre Redis alla rete pubblica; limitare gli accessi di rete, usare autenticazione e Access Control Lists (ACL) con privilegi minimi, proteggere credenziali e abilitare Transport Layer Security (TLS) quando serve cifrare il traffico. L'autorizzazione applicativa resta responsabilità dell'applicazione.
- **Osservabilità:** seguire memoria usata rispetto a `maxmemory`, hit/miss della cache, evictions, latenza e comandi costosi, stato di RDB/AOF, lag dei replica e pending degli stream. Dimensionare memoria e connessioni e provare backup, restore e failover rispetto a obiettivi di perdita e interruzione; per il monitoraggio generale vedere [Architettura e DevOps](../engineering/15-architecture-devops.md#observability).
- **Scelta del modello:** cache condivisa e sessioni con TTL richiedono una strategia per miss e indisponibilità; contatori e rate limiting beneficiano di operazioni atomiche con finestra di scadenza; leaderboard usano sorted set; notifiche effimere usano Pub/Sub, lavoro recuperabile Streams. Per dati autorevoli con vincoli e transazioni articolate, valutare [MySQL](17-mysql.md) o, per documenti, [MongoDB](18-mongodb.md#atomicità-e-consistenza), lasciando a Redis il ruolo che le sue garanzie supportano.
