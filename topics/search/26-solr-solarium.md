# Apache Solr e Solarium

Apache Solr è un motore di ricerca e analisi basato su Apache Lucene: indicizza documenti per eseguire query full-text, filtri e aggregazioni. Solarium è una libreria client per PHP (PHP: Hypertext Preprocessor) che costruisce richieste a Solr e ne legge le risposte; schema, ranking e visibilità dei documenti restano responsabilità di Solr.

## Indice

- [Solr: architettura e indicizzazione](#solr-architettura-e-indicizzazione)
- [Solr: ricerca e rilevanza](#solr-ricerca-e-rilevanza)
- [Solr: distribuzione e prestazioni](#solr-distribuzione-e-prestazioni)
- [Solarium: client PHP](#solarium-client-php)

## Solr: architettura e indicizzazione

### Collezioni, documenti e indice invertito

Un *documento* Solr contiene campi, per esempio `id`, `title` e `category`. L'indice invertito associa termini ai documenti che li contengono: una ricerca trova i candidati senza scansionare ogni documento. L'*indicizzazione* trasforma i documenti nell'indice; la *query* lo consulta. Un core è un indice gestito da un'istanza standalone; in SolrCloud una *collection* è l'indice logico distribuito in shard e replica.

Solr è spesso una proiezione ricostruibile di dati autorevoli: una modifica applicativa può essere confermata nel database prima di apparire nella ricerca. Questo modello consente ricerca testuale e faceting, ma richiede sincronizzazione, recupero degli errori e possibilità di reindex. Per vincoli e transazioni della fonte autorevole vedere [MySQL](../databases/17-mysql.md#transazioni-e-concorrenza) o [MongoDB](../databases/18-mongodb.md#atomicità-e-consistenza).

### Schema, field type e analyzer

Lo *schema* definisce campi, tipi e proprietà di indicizzazione. `uniqueKey` identifica il documento per sostituzione e cancellazione per ID; i campi dinamici applicano un tipo a nomi che seguono un pattern, ma conviene dichiarare esplicitamente i campi centrali. Queste proprietà rispondono a domande diverse:

| Proprietà | Effetto principale | Scelta tipica |
| --- | --- | --- |
| `indexed` | Consente di trovare documenti tramite il campo. | Testo o identificatori ricercabili. |
| `stored` | Conserva il valore originale per restituirlo nei risultati. | Titolo o descrizione mostrati all'utente. |
| `docValues` | Conserva valori in struttura orientata per documento. | Sort, facet e aggregazioni; non sostituisce l'indice invertito per il full-text. |

Frammento per un configset che definisce i field type `string` e `text_general`:

```xml
<field name="id" type="string" indexed="true" stored="true" required="true"/>
<field name="title" type="text_general" indexed="true" stored="true"/>
<field name="category" type="string" indexed="true" stored="true" docValues="true"/>
<uniqueKey>id</uniqueKey>
```

Un *analyzer* produce token tramite tokenizer e filtri. All'indicizzazione può separare parole, normalizzare maiuscole, applicare stemming o sinonimi; alla query trasforma il testo cercato. Le due catene possono differire, ma devono produrre termini compatibili: altrimenti aumentano falsi negativi o match inattesi. Per valori esatti e facet usare un campo non analizzato; per full-text un campo testuale analizzato. Cambiare tipo o analisi non rielabora automaticamente i documenti già indicizzati: pianificare reindex e verificare la nuova ricerca prima del cambio.

### Update, commit e visibilità

Le richieste di update aggiungono o sostituiscono documenti con lo stesso `uniqueKey` e possono cancellare per ID o query. Una risposta positiva all'update non implica che la ricerca veda subito la modifica: la visibilità dipende dal commit e dai searcher. Le richieste batch riducono overhead, ma non vanno confuse con una transazione del database.

| Operazione | Visibilità | Durabilità e costo |
| --- | --- | --- |
| Soft commit | Rende cercabili le modifiche aprendo un nuovo searcher. | Non esegue `fsync`; è meno costoso di un hard commit, ma non gratuito. |
| Hard commit | Scrive i segmenti su storage stabile; può anche aprire un searcher secondo configurazione. | Esegue `fsync` e chiude il transaction log corrente; più costoso. |

Configurare una frequenza coerente con freschezza richiesta, volume di update e recupero dopo crash; un commit esplicito per documento penalizza throughput e cache. Il transaction log può aiutare il recupero fra hard commit, secondo configurazione. Un cambio di schema/analisi può richiedere reindex anche se gli update normali continuano a funzionare.

## Solr: ricerca e rilevanza

### Query parser, sintassi e filtri

`q` esprime la ricerca principale; `fq` restringe i documenti ammessi senza contribuire allo score ed è riutilizzabile dalla filter cache. Il parser Standard (`lucene`) interpreta campi (`title:solr`), operatori booleani, frasi (`"ricerca testuale"`), intervalli e caratteri speciali; un input utente non escapato può cambiare significato o causare errore di sintassi. eDisMax (Extended DisMax) è orientato alle ricerche testuali degli utenti e consente di scegliere i campi con `qf`, ma non sostituisce validazione, escaping e una allowlist per i campi selezionabili.

```bash
curl --get 'http://localhost:8983/solr/catalog/select' \
  --data-urlencode 'defType=edismax' \
  --data-urlencode 'q=solr' \
  --data-urlencode 'qf=title' \
  --data-urlencode 'fq=category:books' \
  --data-urlencode 'fl=id,title,score' \
  --data-urlencode 'rows=10'
```

L'esempio assume una collection/core `catalog` con i campi dello schema sopra: cerca `solr` nel titolo, filtra la categoria e restituisce al massimo dieci documenti con i campi richiesti. `start` e `rows` controllano l'offset e la dimensione della pagina; `sort` può ordinare per score o campo. La codifica dell'URL (Uniform Resource Locator) tramite `curl` non è escaping della sintassi del query parser. Per il contratto HTTP (Hypertext Transfer Protocol) di un'API (Application Programming Interface) applicativa vedere [API RESTful](../api/16-restful-apis.md#rappresentazioni-errori-e-collezioni).

### Full-text, scoring e boosting

Nel full-text il matching dipende dai token prodotti dagli analyzer, non da una semplice uguaglianza fra stringhe. I documenti corrispondenti ricevono uno *score* relativo alla query; la Similarity predefinita per field type senza configurazione specifica usa BM25 (Best Matching 25), che considera fra l'altro frequenza dei termini e lunghezza del campo. Uno score non è una probabilità né è confrontabile come valore assoluto tra query diverse.

I *boost* modificano il peso di campi o clausole, per esempio privilegiando il titolo; `fq` elimina candidati ma non aggiunge punteggio. Il ranking va valutato su query e giudizi rilevanti per il dominio: stemming, sinonimi e boost possono migliorare il recall ma ridurre la precisione. `debug=results` espone l'*explain* dello score per diagnosticare casi inattesi, con costo e volume di risposta maggiori.

### Faceting e aggregazioni

Una *facet* raggruppa i documenti del risultato in bucket con conteggi: per termini (`category`) o intervalli numerici/temporali (`price`, date). Serve a navigare i risultati, non a ordinare i documenti per rilevanza. Il dominio predefinito delle facet usa i documenti che soddisfano query e filtri; escludere intenzionalmente un filtro dal dominio è una scelta applicativa da verificare nei conteggi.

La JSON Facet API esprime facet annidate e metriche in una struttura JSON (JavaScript Object Notation). È utile per aggregazioni più articolate, ma bucket ad alta cardinalità e nesting aumentano lavoro e memoria; scegliere campi e limiti secondo l'interfaccia di ricerca, non restituire tutte le categorie senza necessità.

## Solr: distribuzione e prestazioni

### SolrCloud, shard e replica

SolrCloud distribuisce una *collection* in shard: ogni shard contiene una parte dei documenti e ha una o più replica, fra cui un leader. Il routing invia l'update allo shard corretto; le ricerche distribuite combinano risultati da più shard. Apache ZooKeeper coordina stato del cluster, configurazioni ed elezioni. Lo sharding aumenta capacità; le replica aumentano disponibilità e capacità di lettura, con costo di sincronizzazione.

Il failover richiede replica idonee e tempo di recupero; una query può fallire se uno shard è indisponibile o restituire risultati parziali solo se configurata per tollerarlo. Il lag può mostrare dati meno aggiornati. Una replica non è un backup. NRT (Near Real Time) indicizza localmente ed è eleggibile come leader; TLOG (Transaction Log) mantiene il log ed è eleggibile dopo recupero; PULL serve letture ma non può diventare leader. La scelta incide su freschezza, throughput e disponibilità: non applicare una stessa garanzia a tutti i tipi di replica.

### Cache, paginazione e osservabilità

- **Profilare prima di ottimizzare:** misurare latenza end-to-end, tempi Solr, query lente, hit/miss delle cache, memoria, dimensione dell'indice, tempi di update e commit. Analyzer costosi, campi inutili e facet ad alta cardinalità aumentano uso del processore e spazio; `docValues` aiutano sort/facet su campi adatti ma occupano storage.
- **Filtri e batch:** riusare `fq` stabili può sfruttare la filter cache; filtri unici o commit molto frequenti possono ridurne il beneficio. Inviare update in batch ragionevoli e impostare soft/hard commit in base alla freschezza richiesta, evitando sia commit per documento sia richieste enormi.
- **Paginazione profonda:** con `start`/`rows`, Solr deve ordinare anche i risultati precedenti alla pagina richiesta. `cursorMark` evita l'offset crescente e restituisce `nextCursorMark`, ma richiede un `sort` deterministico che includa `uniqueKey`; gli update concorrenti possono comunque cambiare il percorso dei risultati. Per l'osservabilità generale vedere [Architettura e DevOps](../engineering/15-architecture-devops.md#observability).

## Solarium: client PHP

### Configurazione del client e endpoint

`Solarium\Client` crea query e delega il trasporto HTTP a un *adapter*. La configurazione indica endpoint, core o collection, host, porta e schema; un dispatcher di eventi compatibile con PSR-14 (PHP Standards Recommendation 14) è un argomento del costruttore nelle versioni correnti. Il vecchio `new Client($config)` appartiene alle versioni precedenti a Solarium 6: verificare la versione installata prima di copiare snippet.

Con autoload Composer, Solarium, estensione cURL e Symfony EventDispatcher disponibili (vedere [Composer e autoloading](../php/21-php-runtime-ecosystem.md#composer-e-autoloading)):

```php
<?php
$config = ['endpoint' => ['local' => [
    'scheme' => 'http', 'host' => '127.0.0.1',
    'port' => 8983, 'path' => '/', 'core' => 'catalog',
]]];
$adapter = new Solarium\Core\Client\Adapter\Curl();
$adapter->setTimeout(5);
$dispatcher = new Symfony\Component\EventDispatcher\EventDispatcher();
$client = new Solarium\Client($adapter, $dispatcher, $config);
```

L'endpoint `core` è per l'esempio standalone; in SolrCloud configurare `collection` e una strategia di endpoint/failover adatta al deployment. Impostare timeout nell'adapter, usare TLS e credenziali da configurazione sicura quando necessario; non esporre Solr direttamente al pubblico. La prima definizione di endpoint è quella predefinita, ma può essere selezionata esplicitamente per una richiesta.

### Select query, filtri e risultati

`createSelect()` costruisce una select query; `setQuery()` imposta l'espressione Solr, `createFilterQuery()` aggiunge un filtro nominato e `select()` esegue la chiamata e restituisce un result set iterabile. I documenti restituiti sono di norma oggetti di lettura; `getNumFound()` è il totale dei match, non la dimensione della pagina.

```php
<?php
$query = $client->createSelect();
$query->setQuery('title:solr');
$query->createFilterQuery('category')->setQuery('category:books');
$query->setRows(10);
$query->setFields(['id', 'title', 'score']);
$result = $client->select($query);
echo $result->getNumFound();
```

L'esempio usa campi e valori controllati, già presenti nello schema. Per input utente, distinguere escaping della sintassi Solr dall'encoding HTTP e permettere solo campi/filtri previsti dall'applicazione; `setQuery()` non rende sicura un'espressione costruita concatenando testo arbitrario. La chiamata è sincrona: timeout, errori di rete e risposte Solr non valide vanno gestiti dal chiamante.

### Update query, documenti e commit

`createUpdate()` prepara comandi di add e delete; `createDocument()` costruisce un documento con campi coerenti con lo schema e `addDocuments()` lo inserisce nella richiesta. `update()` invia la richiesta e restituisce un risultato con stato e tempo di query, oppure solleva un'eccezione in caso di errore. Uno stato di successo (`getStatus() === 0`) indica che Solr ha accettato l'update, non che la ricerca lo veda già.

```php
<?php
$update = $client->createUpdate();
$document = $update->createDocument();
$document->id = 'p-42';
$document->title = 'Manuale Solr';
$document->category = 'books';
$update->addDocuments([$document]);
$result = $client->update($update);
```

Per cancellare un documento usare `addDeleteById('p-42')` in una update query; `addDeleteQuery()` accetta invece una query e richiede più cautela. `addCommit()` aggiunge un commit esplicito alla richiesta, ma in genere conviene gestire la frequenza lato Solr e non inviare un commit per ogni documento. Operazioni multiple in un update possono essere eseguite parzialmente se una fallisce: il result del client non crea una transazione con il database.

### Integrazione applicativa ed errori

Tenere Solarium dietro un servizio di ricerca che mappa entità e campi dell'indice; la fonte autorevole rimane nel database. Dopo una scrittura alla fonte, sincronizzare l'indice con retry controllati e riconciliazione/reindex quando necessario: tra commit del database e visibilità Solr esiste una finestra di inconsistenza. Non duplicare qui la [gestione delle transazioni](../databases/17-mysql.md#transazioni-e-concorrenza) o l'architettura PHP generale.

Gestire `Solarium\Exception\HttpException` per problemi di comunicazione e le altre eccezioni della libreria secondo il caso; loggare l'operazione senza includere credenziali o query sensibili. Stabilire timeout e comportamento dell'applicazione se Solr non risponde. Gli aggiornamenti parziali di Solr (`set`, `inc`) hanno vincoli di schema: i campi necessari alla ricostruzione devono essere `stored` o avere `docValues`, con attenzione ai `copyField`; un *in-place update* è ancora più restrittivo. Verificare questi vincoli prima di usare update parziali come alternativa al reindex del documento.
