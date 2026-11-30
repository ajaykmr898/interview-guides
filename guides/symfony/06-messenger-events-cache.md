# Messenger, eventi e cache Symfony

Messenger instrada messaggi verso handler immediati o transport asincroni; EventDispatcher notifica listener nello stesso processo; Cache conserva valori ricalcolabili per ridurre lavoro ripetuto. Sono componenti e integrazioni opzionali, con garanzie diverse: la consegna di un messaggio e la lettura di un valore in cache non sostituiscono la transazione sui dati. Il riferimento è Symfony 8.2.

## Indice

- [Messenger e worker](#messenger-e-worker)
- [EventDispatcher e consistenza](#eventdispatcher-e-consistenza)
- [Cache e integrazioni](#cache-e-integrazioni)

## Messenger e worker

### Message, handler, bus e transport

Un **message** è un oggetto PHP che descrive il lavoro; un **handler** ne implementa l'esecuzione, per esempio con `#[AsMessageHandler]` e `__invoke()`. Il `MessageBusInterface::dispatch($message)` restituisce un `Envelope` con messaggio e *stamp* (metadati di invio/gestione), non direttamente il risultato dell'handler; dopo un handling sincrono, il risultato è consultabile tramite `HandledStamp`. Senza routing verso un transport, il bus esegue l'handler **sincronamente** e un errore può tornare al chiamante. Se il message è instradato a un transport, `dispatch()` ne tenta l'invio e il lavoro avviene più tardi in un worker: l'`Envelope` non prova che sia stato completato.

```yaml
# config/packages/messenger.yaml; MESSENGER_TRANSPORT_DSN punta a un backend disponibile
framework:
    messenger:
        transports:
            async: '%env(MESSENGER_TRANSPORT_DSN)%'
        routing:
            'App\Message\SendReceipt': async
```

`$bus->dispatch(new SendReceipt($orderId))` invia il message `SendReceipt` a `async`; `php bin/console messenger:consume async` avvia il consumer che lo riceve e chiama l'handler. Il transport può usare Doctrine, Redis o un broker esterno: **DSN (Data Source Name)**, dipendenze e infrastruttura vanno configurati; il bus non crea da solo una coda. Supervisionare i worker e riavviarli al deploy, perché sono processi persistenti ([runtime PHP](../../topics/php/21-php-runtime-ecosystem.md#worker-processi-long-running-preload-e-jit)).

### Retry, failure transport e idempotenza

Se un handler asincrono fallisce, Messenger può riprovare secondo la strategia del transport (per default tre retry ritardati); dopo l'esaurimento usa il **failure transport** se configurato, altrimenti scarta il message. `messenger:failed:show` permette di ispezionare i fallimenti e `messenger:failed:retry` di riprocessarli. Monitorare backlog ed errori: un worker fermo lascia messaggi in attesa. Il transport `sync://` invece rilancia l'errore senza retry/failure transport per default; in Symfony 8.2 tali opzioni sono configurabili esplicitamente.

Il retry o la riconsegna possono ripetere un side effect: un handler deve essere **idempotente** rispetto a un identificatore stabile, per esempio con un vincolo univoco o un registro delle operazioni già elaborate. Una mail, un pagamento o una chiamata esterna non diventano «exactly once» solo perché il message ha un ID. Trasporti differenti possono avere conferme, ordine e limiti diversi; verificare il backend scelto prima di promettere una garanzia di consegna.

## EventDispatcher e consistenza

### Listener e subscriber sincroni

EventDispatcher pubblica un oggetto **event** e chiama i listener registrati durante `dispatch($event)`, che restituisce lo stesso event dopo l'esecuzione. Un **listener** è un callable per un evento; un **subscriber** dichiara con `getSubscribedEvents()` quali eventi e metodi gestisce. La priorità maggiore viene eseguita prima; negli event che lo supportano, `stopPropagation()` impedisce le chiamate successive. Un'eccezione interrompe il flusso e risale al chiamante, salvo gestione esplicita.

| EventDispatcher | Messenger |
| --- | --- |
| Listener eseguiti subito, nello stesso flusso; utile per estensioni locali e [eventi del Kernel](01-bootstrap-container-configuration.md#request-response-ed-eventi-del-kernel). | Handler immediato oppure job accodato tramite transport; utile per lavoro differito, retry e worker. |
| `dispatch()` restituisce l'event modificabile dai listener. | `dispatch()` restituisce un `Envelope`; con transport asincrono l'handler non ha ancora finito. |

Non nascondere in un listener sincrono un'operazione lenta o necessaria alla consistenza del comando senza renderne evidente il fallimento. Se un listener pubblica un message su Messenger, l'invio avviene nel listener; l'eventuale esecuzione asincrona resta separata.

### Transazioni, side effect e deduplica

Salvare una entity e inviare un message a un broker sono due operazioni distinte: il rollback del database non annulla un invio già riuscito, mentre un broker indisponibile può lasciare dati salvati senza message. `DispatchAfterCurrentBusStamp` rinvia un altro message fino al termine dell'handling corrente, ma **non** rende atomico il commit del database con il broker.

Quando quella atomicità serve, una **transactional outbox** registra il message nella stessa transazione delle modifiche e un relay lo inoltra dopo il commit. Symfony 8.2 offre l'opzione `outbox` del transport: richiede il transport Doctrine sulla **stessa connessione** e l'invio mentre la transazione è aperta; servono worker sia per il relay sia per la destinazione. Per il [confine della transazione Doctrine](03-doctrine-database.md#transazioni-batch-e-profiling) vedi il capitolo dati.

La deduplica al consumo resta distinta: l'`inbox` opzionale di Messenger 8.2 richiede ID tramite `identity_stamps` e `doctrine_transaction`, registra i message nella stessa transazione Doctrine e può saltare riconsegne già concluse. Protegge le scritture in quella transazione, non mail o chiamate HTTP esterne; per queste occorre idempotenza o un'ulteriore outbox. L'ordine dei message e la consegna «exactly once» non sono impliciti. Verificare ritardi, fallimenti e duplicati con test sul transport effettivo.

## Cache e integrazioni

### Pool, adapter, TTL e lock

Un **pool** è uno spazio di chiavi e policy di cache; l'**adapter** determina dove sono salvati i valori. `cache.app` è il pool applicativo (filesystem per default), mentre `cache.system` contiene metadati rigenerabili dal codice: non usarlo per dati di business mutabili. Un adapter locale non condivide gli aggiornamenti tra server; Redis o altro backend condiviso serve quando più istanze devono vedere la stessa cache.

Con `CacheInterface::get($key, $callback)` un hit restituisce il valore salvato; su miss il callback lo calcola, imposta il **TTL (Time To Live)** con `expiresAfter()` e restituisce il valore. La cache può scadere o essere persa: il database resta la fonte autorevole. Per esempio, con `$cache` iniettata e un repository che produce un array:

```php
$summary = $cache->get('order_summary_'.$id, function (ItemInterface $item) use ($repo, $id): array {
    $item->expiresAfter(300);
    return $repo->summaryFor($id);
});
```

`ItemInterface` è `Symfony\Contracts\Cache\ItemInterface`. Invalidare con `delete($key)` quando cambia il dato, oppure usare una chiave versionata/tag per insiemi di voci; il TTL limita il tempo di obsolescenza, non garantisce freschezza immediata. `get()` può restituire il valore calcolato anche se il backend non riesce a salvarlo: il successivo accesso ricalcolerà. Symfony attenua gli *stampede* con scadenza anticipata, ma per una sezione critica concorrente usare il componente Lock con uno store condiviso e rilascio affidabile. Un lock non sostituisce vincoli e transazioni del database.

### Scheduler, Mailer, Notifier e Mercure

| Integrazione opzionale | Ruolo e limite |
| --- | --- |
| **Scheduler** | Genera message ricorrenti secondo un calendario; richiede un worker `messenger:consume scheduler_<nome>`. Per task lunghi, ridistribuire a un transport separato per non ritardare le scadenze successive. |
| **Mailer / Notifier** | Mailer invia email; Notifier sceglie canali come email, SMS o chat. Possono usare Messenger per differire l'invio, ma richiedono transport/provider configurati e gestione dei fallimenti. |
| **Mercure** | Pubblica aggiornamenti ai client via **SSE (Server-Sent Events)** usando un hub separato che mantiene le connessioni; non è una coda di job. Richiede autorizzazione per canali privati e infrastruttura dedicata. |

Per scegliere bundle, backend e servizi esterni vedere [l'ecosistema Symfony](09-ecosystem-libraries.md#dati-asincronia-e-realtime). Nessuna di queste integrazioni appartiene automaticamente a un progetto Symfony minimo.
