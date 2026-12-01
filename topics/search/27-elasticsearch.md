# Elasticsearch

Elasticsearch è un motore distribuito di ricerca e analisi basato su Apache Lucene: indicizza documenti JSON (JavaScript Object Notation) per ricerca full-text, filtri e aggregazioni. L'indice di ricerca può essere una proiezione dei dati applicativi; sincronizzazione e recupero degli errori restano responsabilità dell'applicazione.

## Indice

- [Modello, mapping e analisi](#modello-mapping-e-analisi)
- [Query e risultati](#query-e-risultati)
- [Scritture e visibilità](#scritture-e-visibilità)
- [Cluster e operatività](#cluster-e-operatività)

## Modello, mapping e analisi

### Documenti, indici e indice invertito

Un *documento* è un oggetto JSON con campi; `_id` lo identifica univocamente **all'interno dell'indice**. L'indice è lo spazio logico in cui i documenti vengono mappati, indicizzati e interrogati. Di norma `_source` rende disponibile il contenuto originale per recupero e reindex, mentre le strutture di ricerca servono a trovare i documenti: non sono la stessa cosa.

L'*indice invertito* associa termini ai documenti che li contengono, evitando una scansione completa per ogni ricerca testuale. È un principio condiviso con [Solr](26-solr-solarium.md#solr-architettura-e-indicizzazione); in Elasticsearch l'indice logico è suddiviso in shard, mentre in Solr la terminologia distingue core e collection. Se la fonte autorevole è un database, scrittura sul database e aggiornamento dell'indice non formano automaticamente una transazione unica (vedere [MySQL](../databases/17-mysql.md#transazioni-e-concorrenza)).

### Mapping, field type e analyzer

Il *mapping* definisce tipi e comportamento dei campi. Un mapping esplicito rende prevedibili ricerca, sort e aggregazioni; quello dinamico deduce i tipi dai documenti in arrivo, ma un valore iniziale inatteso può fissare un tipo inadatto e molti campi dinamici possono appesantire il cluster.

| Campo | Comportamento | Uso tipico |
| --- | --- | --- |
| `text` | Testo analizzato in token. | Ricerca full-text. |
| `keyword` | Valore non suddiviso in parole; può avere un `normalizer`. | Identificatori, filtri esatti, sort e aggregazioni. |

Per sort e aggregazioni su `keyword` o campi numerici sono normalmente usati i *doc values*, una struttura orientata per documento; non sostituiscono l'indice invertito. Un campo può avere più rappresentazioni (*multi-fields*), per esempio `title` come `text` e `title.keyword` come `keyword`.

Esempio per la Console Elastic: l'indice `catalog` ha un titolo cercabile e una categoria esatta.

```http
PUT /catalog
{
  "mappings": { "properties": {
    "title": { "type": "text" },
    "category": { "type": "keyword" }
  }}
}
```

Un *analyzer* applica tokenizer e filtri ai campi `text`: può separare parole, normalizzare maiuscole e applicare stemming o sinonimi. L'analyzer usato alla ricerca deve produrre termini compatibili con quelli indicizzati; una scelta diversa cambia matching, precisione e richiamo. `keyword` non usa questa tokenizzazione. Per il funzionamento generale degli analyzer vedere [Solr: schema e analisi](26-solr-solarium.md#schema-field-type-e-analyzer).

Si possono aggiungere campi al mapping, ma i documenti già indicizzati non acquisiscono automaticamente i valori dei nuovi multi-fields. Cambiare il tipo o l'analyzer di un campo esistente in modo incompatibile richiede in genere un nuovo indice e un *reindex*; la sola modifica del mapping non rielabora i token preesistenti.

## Query e risultati

### Query DSL: match, term e bool

La Query DSL (Domain Specific Language) è la struttura JSON delle query Elasticsearch. `match` analizza l'input e cerca token in un campo `text`; `term` cerca un termine esatto già presente nell'indice, quindi è adatto a `keyword` e altri valori strutturati, ma di norma non al testo analizzato. Diversamente dai parametri `q`/`fq` di Solr, qui query e filtri sono clausole JSON componibili.

`bool` combina clausole:

| Clausola | Effetto |
| --- | --- |
| `must` | Richiede il match e contribuisce allo score. |
| `should` | Favorisce i match; è opzionale se sono presenti `must` o `filter`, salvo `minimum_should_match`. |
| `filter` | Richiede il match senza contribuire allo score. |
| `must_not` | Esclude il match senza contribuire allo score. |

La query cerca parole nel titolo e richiede una categoria esatta:

```http
GET /catalog/_search
{
  "query": { "bool": {
    "must": [{ "match": { "title": "ricerca testuale" } }],
    "filter": [{ "term": { "category": "books" } }]
  }},
  "size": 10
}
```

`_search` restituisce hit con metadati come `_id` e `_score` e, di norma, `_source`, oltre a informazioni su tempo, shard e totale dei match. La scelta `match`/`term` dipende dal mapping: una `term` sul `text` «Ricerca Testuale» potrebbe non trovare il valore originale perché l'analyzer ha indicizzato token diversi.

### Filtri, score e rilevanza

Nel *query context* una clausola misura quanto un documento corrisponde alla richiesta; nel *filter context* decide solo se includerlo. Per esempio `must` con `match` influenza `_score`, mentre `filter` con `term` restringe il risultato senza alterarne il ranking e può beneficiare di cache secondo il caso. Usare filtri per vincoli esatti e query valutate per rilevanza per il testo.

Per la ricerca lessicale la Similarity predefinita è BM25 (Best Matching 25): considera fra l'altro frequenza dei termini e lunghezza del campo. `_score` è un valore relativo alla query, non una probabilità né una misura assoluta confrontabile tra ricerche diverse. Un *boost* può aumentare il peso di un campo o di una clausola, ma va valutato su query rappresentative; analyzer e boost possono migliorare alcuni risultati e peggiorarne altri. I principi generali del ranking sono anche nel [capitolo Solr](26-solr-solarium.md#solr-ricerca-e-rilevanza).

### Aggregazioni, ordinamento e paginazione

Le *aggregazioni* calcolano risultati riassuntivi sui documenti ammessi dalla query: quelle a *bucket* raggruppano (per esempio `terms` o intervalli temporali), quelle metriche calcolano valori come media o somma. Sono utili per facet e statistiche, ma bucket numerosi o campi ad alta cardinalità aumentano memoria e lavoro; una `post_filter` può filtrare gli hit senza restringere le aggregazioni.

Questo esempio restituisce conteggi per categoria dei documenti il cui titolo corrisponde a «ricerca»; `size: 0` omette gli hit, non le aggregazioni:

```http
GET /catalog/_search
{
  "size": 0,
  "query": { "match": { "title": "ricerca" } },
  "aggs": { "categorie": { "terms": { "field": "category" } } }
}
```

Il risultato contiene `aggregations.categorie.buckets` con chiave e `doc_count`; i bucket non sono documenti ordinati per rilevanza. `sort` può ordinare gli hit per `_score` o per campi adatti, tipicamente `keyword`, date o numeri: un ordinamento per campo non preserva implicitamente quello per score. Evitare sort diretto su `text`.

`from`/`size` sono semplici per pagine vicine, ma una pagina profonda richiede memoria e lavoro sui risultati precedenti di ogni shard. `search_after` usa i valori di sort dell'ultimo hit della pagina precedente con query e sort stabili; un *point in time* (PIT) mantiene una vista coerente mentre l'indice cambia. Serve un ordinamento deterministico e il PIT va chiuso dopo l'uso; non è navigazione casuale a un offset arbitrario.

## Scritture e visibilità

### Index, update, delete e bulk

`PUT /catalog/_doc/p-42` indicizza o sostituisce il documento con quell'ID; `POST /catalog/_update/p-42` applica un aggiornamento parziale e `DELETE /catalog/_doc/p-42` lo cancella. Una risposta di scrittura indica l'esito dell'operazione, non l'immediata visibilità nella ricerca. Errori di mapping, permessi, indisponibilità e conflitti devono essere gestiti; l'update parziale non modifica in-place i segmenti Lucene, ma reindicizza il documento risultante.

La Bulk API invia più azioni in NDJSON (Newline Delimited JSON). In Console Elastic:

```http
POST /catalog/_bulk
{"index":{"_id":"p-42"}}
{"title":"Ricerca testuale","category":"books"}
{"update":{"_id":"p-42"}}
{"doc":{"category":"manuals"}}
```

Ogni azione ha una riga di metadati; `index` e `update` richiedono la riga successiva con il documento o `doc`, `delete` no. Il corpo reale deve terminare con newline. La risposta contiene `errors` e `items` con esito per operazione: anche se la richiesta HTTP riesce, alcune azioni possono fallire. Usare batch di dimensione misurata sul carico e ritentare solo gli elementi falliti in modo idempotente.

### Refresh e ricerca near-real-time

La ricerca è *near-real-time* (NRT): una scrittura accettata diventa cercabile dopo un *refresh*, che apre nuovi segmenti alla ricerca. Il refresh non è una garanzia di durabilità; questa dipende anche dal transaction log e dalla sua configurazione. Il *flush* esegue un commit Lucene e avvia una nuova generazione del transaction log, ma non è lo strumento per rendere subito visibili i documenti.

| Operazione | Scopo | Costo o limite |
| --- | --- | --- |
| `refresh` | Rende cercabili le modifiche già indicizzate. | Forzarlo spesso crea segmenti piccoli e penalizza scrittura e ricerca. |
| `flush` | Crea un punto di commit Lucene e limita il log da riprodurre. | Non sostituisce il refresh per la visibilità. |

Se il flusso richiede una ricerca subito dopo la scrittura, `refresh=wait_for` attende un refresh utile senza forzarlo di norma; `refresh=true` lo forza e può costare di più. Il refresh Elasticsearch non va equiparato ai soft/hard commit Solr: i meccanismi di visibilità e durabilità sono distinti nelle due piattaforme.

## Cluster e operatività

### Shard, replica e ruoli dei nodi

Un *cluster* riunisce nodi che condividono stato e indici. Ogni shard primario è un indice Lucene con una parte dei documenti; il routing assegna le scritture al primario pertinente. Le replica sono copie degli shard primari su altri nodi: aumentano disponibilità e capacità di lettura, ma consumano spazio e risorse di sincronizzazione. Una replica non è un backup.

I nodi possono avere ruoli come `data` (ospita shard), `master` (eleggibile a gestire lo stato del cluster) e `ingest` (esegue pipeline); ogni nodo può coordinare una richiesta e fondere i risultati degli shard. Elasticsearch alloca e rialloca gli shard quando cambia la disponibilità dei nodi; un primario indisponibile senza copia utilizzabile rende i suoi dati non disponibili. SolrCloud usa invece collection/core e il coordinamento descritto nel [capitolo Solr](26-solr-solarium.md#solr-distribuzione-e-prestazioni): non trasferire nomi e meccanismi di failover da un prodotto all'altro.

### Prestazioni, monitoraggio e trade-off

- **Shard e replica:** troppi shard piccoli consumano risorse per metadati e coordinamento; shard troppo grandi rallentano recupero e riallocazione. Dimensionare su volume, latenza e tempi di recovery misurati; aumentare le replica aiuta le letture e la resilienza, ma costa storage e lavoro di scrittura.
- **Indicizzazione e query:** batch Bulk, mapping mirati e refresh non forzati aiutano il throughput; analyzer complessi, sort e aggregazioni ad alta cardinalità aumentano il costo della ricerca. Misurare prima di cambiare impostazioni o aggiungere cache.
- **Osservabilità:** seguire salute del cluster, shard non assegnati, spazio su disco, memoria heap, latenza e throughput di ricerca/indicizzazione, errori e richieste lente. I log delle query lente e il profiling aiutano la diagnosi, ma non sostituiscono la latenza vista dal client. Per l'osservabilità generale vedere [Architettura e DevOps](../engineering/15-architecture-devops.md#observability).

Per evolvere il mapping, creare un indice di destinazione con lo schema voluto, copiare i documenti con `_reindex` e spostare un *alias* usato dall'applicazione; `_reindex` non copia automaticamente mapping e impostazioni. Gestire le scritture concorrenti durante il passaggio, altrimenti alcuni aggiornamenti possono mancare. Se più scrittori modificano lo stesso documento, `if_seq_no` e `if_primary_term` rendono condizionale la modifica e un conflitto va gestito dal chiamante.

Per un ranking inatteso `_explain` mostra come si forma lo score; `profile` misura componenti della query, ma aggiunge overhead e non include tutta la latenza di rete/coordinamento. Infine gli *snapshot* sono il meccanismo di backup e ripristino del cluster: replica e copia dei file dei nodi non lo sostituiscono.
