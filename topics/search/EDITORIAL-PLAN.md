# Piano editoriale — Ricerca

Requisiti del capitolo di questa directory. Seguire le regole comuni in [AGENTS.md](../../AGENTS.md). Tutte le voci **Da coprire** sono obbligatorie; P0/P1/P2 determinano la profondità, non l'esclusione.

## Ambito e confini

- Trattare Apache Solr come motore di ricerca basato su Lucene e Solarium come sua libreria client PHP, distinguendo comportamento del server da API e versioni della libreria. Verificare i dettagli nella [guida ufficiale Solr](https://solr.apache.org/guide/solr/latest/) e nella [documentazione Solarium](https://solarium.readthedocs.io/en/stable/).
- Per linguaggio, Composer e autoloading rinviare a [PHP Runtime ed ecosistema](../php/21-php-runtime-ecosystem.md#composer-e-autoloading); per modelli autorevoli, transazioni e indici di database a [MySQL](../databases/17-mysql.md) o [MongoDB](../databases/18-mongodb.md); per semantica REST e contratti HTTP a [API RESTful](../api/16-restful-apis.md). Qui spiegare solo le differenze necessarie per integrare un indice di ricerca.
- Evitare cataloghi di query parser, filtri di analisi e parametri di configurazione. Non presentare Solr come fonte autorevole per ogni dato né attribuire a Solarium responsabilità di schema, ranking o commit del server.

## `26-solr-solarium.md` — Apache Solr e Solarium

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Modello Solr e indicizzazione:** definire motore full-text, indice invertito, documenti/campi e relazione fra core standalone e collection SolrCloud; distinguere indicizzazione da ricerca e database autorevole. Descrivere add/update/delete, `uniqueKey`, visibilità delle modifiche, soft commit vs hard commit e costo di commit troppo frequenti.
- **P0 — Schema e analisi:** field type, proprietà `indexed`, `stored` e `docValues`, campi dinamici solo nel loro ruolo essenziale; analyzer di indicizzazione e query, tokenizer e filtri (case folding, stemming o sinonimi), effetti su matching e necessità di reindex quando cambiano semantica di schema/analisi. Distinguere ricerca full-text da filtro esatto.
- **P0 — Query e sintassi:** query principale `q`, filtri `fq`, campi, operatori, frasi, escaping dell'input e paginazione/ordinamento di base; confrontare parser Standard/Lucene ed eDisMax per input controllato e testo dell'utente, senza duplicare la semantica REST generale.
- **P1 — Faceting e rilevanza:** facet per termini e intervalli, JSON Facet API come opzione per aggregazioni/nesting, relazione fra facet e insieme filtrato; score, BM25 e boost, differenza tra filtro e contributo al ranking. Spiegare casi d'uso e limiti di costo, senza promettere ranking universale.
- **P1 — SolrCloud:** collection, shard, replica, leader, routing e coordinamento con ZooKeeper; distribuzione di indicizzazione/query, disponibilità e limiti durante guasti o replica lag. Distinguere sharding, replica e semplice core standalone.
- **P1 — Prestazioni e operatività:** costo di analyzer, dimensione dell'indice, `docValues`, cache delle filter query, batch indexing e strategia di commit; misurare latenza, query lente, memoria e tempi di indicizzazione. Trattare paginazione profonda e `cursorMark` come trade-off rispetto a `start`/`rows`, evitando tuning numerico non verificato.
- **P0 — Solarium client PHP:** configurazione di client/endpoint, adapter e parametri di connessione; creazione ed esecuzione di select query, filtri e lettura dei risultati; update query con documenti, add/delete ed esecuzione, distinguendo commit Solr da metodo del client. Verificare firme e compatibilità della versione Solarium usata prima di scrivere snippet.
- **P1 — Integrazione PHP:** isolare Solarium al confine applicativo, mappare documenti ai campi dello schema, gestire timeout/errori, credenziali e sincronizzazione dell'indice con la fonte autorevole. Evitare di duplicare Composer, dependency injection e test generali.
- **P2 — Casi specialistici e limiti:** aggiornamenti parziali e loro vincoli di schema, explain/debug del ranking, facet annidate o tipi di replica SolrCloud solo quando chiariscono un trade-off; collegarli ai concetti base senza procedure operative estese.

**Confronti/snippet per il completamento:** Solr vs Solarium, indice di ricerca vs database autorevole, `indexed` vs `stored` vs `docValues`, analyzer di indicizzazione vs query, `q` vs `fq`, Standard vs eDisMax, soft vs hard commit, facet vs score, shard vs replica. Esempi brevi di schema/query Solr e di configurazione, select e update Solarium; evitare commit per ogni documento e verificare le API nella versione scelta.

## Ambito e confini — Elasticsearch

- Trattare Elasticsearch come motore di ricerca distribuito basato su Lucene; verificare i dettagli nella [documentazione ufficiale Elasticsearch](https://www.elastic.co/docs/reference/elasticsearch/). Per indice invertito, analyzer e scoring condivisi con Solr, fornire il contesto necessario e rinviare a [Solr: architettura e indicizzazione](26-solr-solarium.md#solr-architettura-e-indicizzazione) o [Solr: ricerca e rilevanza](26-solr-solarium.md#solr-ricerca-e-rilevanza).
- Distinguere indice Elasticsearch da core/collection Solr, Query DSL da `q`/`fq` e refresh Elasticsearch dai commit Solr. Concentrarsi su mapping, query, scritture e operatività specifici di Elasticsearch; non duplicare modelli di database e semantica REST già collegati sopra.
- Evitare cataloghi di query, field type e parametri di tuning. Distinguere la visibilità delle modifiche in ricerca dalla loro durabilità e l'indice di ricerca dalla fonte autorevole dei dati.

## `27-elasticsearch.md` — Elasticsearch

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Modello e analisi:** documenti JSON, `_id`, indici e campi; indice invertito come base della ricerca testuale. Mapping esplicito e dinamico, `text` vs `keyword`, analyzer di indicizzazione e ricerca (tokenizer e filtri), effetto sul matching e necessità di reindex quando cambiano mapping o analisi incompatibili.
- **P0 — Query e rilevanza:** Query DSL JSON; `match` full-text vs `term` per valori esatti, composizione `bool` (`must`, `should`, `filter`, `must_not`); query context vs filter context, `_score`, BM25 e boost nel solo ruolo essenziale. Spiegare perché analisi del campo e scelta della query determinano i risultati.
- **P0 — Scritture e visibilità:** index, update e delete per documento; Bulk API per batch e verifica degli errori per singola operazione. Refresh e ricerca near-real-time, costo del refresh forzato e distinzione da flush/durabilità; non equiparare refresh a soft/hard commit Solr.
- **P1 — Risultati:** aggregazioni per bucket e metriche, relazione con query/filtri e costo delle cardinalità elevate; sort per campi appropriati e differenza rispetto a `_score`. Paginazione `from`/`size` e limite della paginazione profonda; `search_after` con point in time quando serve una vista coerente.
- **P1 — Cluster:** nodo, cluster, shard primario e replica, allocazione e routing essenziali, ruoli dei nodi e disponibilità durante guasti; distinguere capacità di lettura, scalabilità e ridondanza. Non trasferire al cluster Elasticsearch i concetti di SolrCloud/ZooKeeper.
- **P1 — Prestazioni e monitoraggio:** trade-off fra numero/dimensione degli shard, analyzer, refresh, Bulk API e costo delle query/aggregazioni; osservare salute del cluster, shard non assegnati, latenza di ricerca/indicizzazione, memoria e query lente. Evitare soglie numeriche universali.
- **P2 — Evoluzione e diagnosi:** alias e reindex per cambi di mapping, controllo della concorrenza degli update, strumenti di explain/profile e snapshot nel solo ruolo operativo essenziale; collegarli ai limiti e ai trade-off già spiegati.

**Confronti/snippet per il completamento:** Elasticsearch vs Solr solo dove la terminologia può confondere; `text` vs `keyword`, `match` vs `term`, `must` vs `filter`, refresh vs flush, shard primario vs replica, `from`/`size` vs `search_after`. Esempi JSON brevi di mapping, `bool` query, aggregazione e Bulk API; evitare una guida completa alle API.
