# Queue, eventi e cache Laravel

Le queue accodano lavoro per un worker, gli eventi notificano fatti applicativi, lo scheduler avvia attività a tempo e la cache conserva dati riutilizzabili. Sono meccanismi distinti: configurazione e processi attivi determinano quando gli effetti avvengono davvero.

## Indice

- [Job e worker](#job-e-worker)
- [Eventi e listener](#eventi-e-listener)
- [Scheduler e cache](#scheduler-e-cache)
- [Integrazioni e consistenza](#integrazioni-e-consistenza)

## Job e worker

### Dispatch, driver e queue:work

Un **job** incapsula un'operazione nel metodo `handle()`; una classe che implementa `ShouldQueue` viene accodata con `SendReceipt::dispatch($order->id)` (supponendo il job già definito). La chiamata restituisce un `PendingDispatch`, non il risultato di `handle()`: l'accettazione nella queue non prova l'esecuzione né la riuscita del job. Passare identificatori o dati minimi evita payload grandi e permette al worker di ricaricare lo stato corrente.

| Connessione | Esecuzione e uso | Limite |
| --- | --- | --- |
| `sync` | Esegue il job nel processo chiamante; utile in sviluppo o quando serve completamento immediato. | Aumenta la latenza della richiesta; un'eccezione si propaga al chiamante. |
| `database`, `redis`, Amazon SQS (Simple Queue Service) | Conservano il job per un worker separato; adatti al lavoro asincrono. | Richiedono backend configurato e worker attivi; disponibilità e ordine dipendono dal backend. |

`php artisan queue:work` avvia un processo persistente che consuma la connessione e queue configurate; un process manager lo mantiene in esecuzione. Il worker non ricarica automaticamente il codice dopo un deploy: vedere [riavvio e osservabilità](07-testing-deployment.md#log-health-check-e-riavvio-dei-worker). `dispatchSync()` forza invece l'esecuzione nello stesso processo, indipendentemente dalla connessione predefinita.

### Retry, fallimenti e idempotenza

Se `handle()` lancia un'eccezione, il worker può ritentare secondo tentativi e backoff configurati; esauriti i tentativi, registra il job fallito se il relativo storage è configurato. `queue:failed` li elenca e `queue:retry` li rimette in coda; un job sincrono fallito propaga subito l'eccezione e non entra nei failed jobs. Il timeout del worker deve essere minore del `retry_after` della connessione (per SQS conta il visibility timeout), altrimenti due worker possono eseguire lo stesso job.

Un job **idempotente** tollera la ripetizione senza duplicare l'effetto: usare, per esempio, una chiave univoca o una transizione di stato verificata nel database prima di inviare un pagamento o una notifica. Retry, timeout e crash non danno una garanzia generale di esecuzione esattamente una volta; anche i job unici o i lock riducono sovrapposizioni, ma non sostituiscono l'idempotenza dell'effetto esterno.

## Eventi e listener

### Dispatch e listener sincroni o queued

Un **evento** rappresenta un fatto già avvenuto, per esempio `OrderPlaced::dispatch($order->id)`. Laravel risolve i listener registrati; un listener normale esegue nel flusso del dispatch, mentre uno che implementa `ShouldQueue` viene trasformato in lavoro di queue e richiede un worker. La riuscita del dispatch non dimostra che un listener queued abbia completato il proprio side effect.

Usare listener sincroni per reazioni rapide che devono terminare nel flusso corrente; usare quelli queued per attività lente, come invio di email o chiamate HTTP (HyperText Transfer Protocol). L'eccezione di un listener sincrono può interrompere il chiamante; un listener queued fallisce e viene ritentato secondo le regole della queue. La scoperta o registrazione dei listener deve essere presente nell'applicazione, altrimenti l'evento non produce l'effetto atteso.

### Eventi vs job

| Meccanismo | Significato | Quando preferirlo |
| --- | --- | --- |
| Evento + listener | Comunica un fatto a zero o più reazioni, con accoppiamento tra produttore e destinatari ridotto. | Effetti aggiuntivi indipendenti, per esempio metriche o notifiche. |
| Job | Richiede un'operazione esplicita, spesso asincrona, con retry e stato di fallimento. | Lavoro necessario e identificabile, per esempio generare un report. |

Se il risultato di una reazione è indispensabile per confermare l'operazione, renderla una chiamata esplicita nel flusso applicativo: nasconderla dietro un evento rende difficili errori e transazioni. Gli [eventi di Eloquent](03-eloquent-database.md#query-builder-scope-e-scritture) descrivono invece il lifecycle del Model e possono non scattare nelle scritture bulk.

## Scheduler e cache

### Attività pianificate e overlap

Lo **scheduler** definisce attività periodiche, di solito in `routes/console.php`; un cron o servizio equivalente deve lanciare `php artisan schedule:run` ogni minuto. Lo scheduler valuta quali attività sono dovute; `Schedule::job(...)` accoda un job, ma la sua esecuzione richiede comunque un queue worker. Per un comando Artisan già definito:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('reports:build')
    ->daily()
    ->withoutOverlapping();
```

`withoutOverlapping()` usa un lock di cache per evitare che la stessa attività riparta mentre è ancora in corso; `onOneServer()` evita che più nodi la avviino nello stesso intervallo e richiede uno store condiviso che supporti il lock. Lock scaduti o backend non condivisi possono invalidare questa protezione. Monitorare esito e mancata esecuzione: per i comandi si può usare `onFailure()`, ma se cron non parte nessun hook applicativo viene eseguito.

### Store, TTL, invalidazione e lock

Uno **store di cache** è il backend configurato in `config/cache.php`, per esempio database o Redis; uno store locale non è condiviso fra nodi. Il TTL (Time To Live) limita la durata del valore, non garantisce che resti aggiornato. `Cache::remember($key, 300, fn () => ...)` restituisce il valore esistente o calcola e memorizza quello mancante per 300 secondi; `Cache::forget($key)` invalida una chiave dopo la scrittura autorevole.

```php
$report = Cache::remember("report:$id", 300, fn () => Report::findOrFail($id));
// Dopo il commit dell'aggiornamento del report:
Cache::forget("report:$id");
```

La cache può perdere dati o restituire valori obsoleti: database o servizio autorevole restano la fonte della verità. `Cache::lock($key, $seconds)` offre un lock atomico sui driver supportati; usare la forma con callback per rilasciarlo automaticamente, e uno store centrale condiviso quando serve coordinare più processi. Un lock scaduto non garantisce da solo l'unicità permanente di un effetto.

## Integrazioni e consistenza

### Dispatch dopo commit e side effect

Un worker può leggere il database prima del commit della transazione che ha creato il dato. `SendReceipt::dispatch($order->id)->afterCommit()` rinvia l'accodamento al commit delle transazioni aperte e lo annulla se avviene rollback; l'opzione di connessione `after_commit` applica il comportamento anche a listener queued, mail, notifiche e broadcast. Non confondere questo con una transazione distribuita: dopo il commit può ancora fallire l'invio alla queue o il side effect esterno.

Per effetti esterni con retry, scegliere una chiave di deduplica stabile e registrare l'esito in modo atomico dove possibile. Quando è necessario garantire che una modifica al database produca un messaggio anche dopo un crash, una tabella outbox nella stessa transazione più un publisher separato copre il divario tra commit e queue; non è una garanzia automatica delle queue Laravel. Per le [transazioni Eloquent](03-eloquent-database.md#transazioni-errori-e-concorrenza) valgono anche i retry della closure dopo deadlock: evitare side effect non idempotenti al suo interno.

### Mail, notifiche, filesystem e broadcasting

Laravel include API per **mail** (messaggi email tramite mailer configurato), **notifications** (messaggi a destinatari su canali come mail o database) e **filesystem** (`Storage`, con disk locale o remoto). Mail e notifiche possono essere queued; una scrittura su filesystem non diventa automaticamente un job e non partecipa alla transazione del database.

Il **broadcasting** pubblica eventi verso client in tempo reale tramite un broadcaster configurato e canali autorizzati; l'API Laravel è integrata, mentre server o servizi come Reverb richiedono installazione e configurazione separate. Scegliere driver, servizi e pacchetti in base a affidabilità, latenza e costi: vedere [ecosistema Laravel](09-ecosystem-libraries.md#dati-asincronia-e-osservabilità).
