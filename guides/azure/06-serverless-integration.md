# Serverless e integrazione applicativa Azure

L'integrazione applicativa Azure combina funzioni attivate da richieste o eventi, gateway per le API e servizi di messaggistica. Separare il percorso sincrono dell'utente dal lavoro asincrono aiuta a scegliere latenza, garanzie di consegna e responsabilità operative adeguate.

## Indice

- [Functions e gestione delle API](#functions-e-gestione-delle-api)
- [Messaggistica ed eventi](#messaggistica-ed-eventi)
- [Affidabilità e orchestrazione](#affidabilità-e-orchestrazione)

## Functions e gestione delle API

### Azure Functions: trigger, hosting e limiti

**Azure Functions** esegue codice in risposta a un evento, senza gestire direttamente server o istanze. Ogni funzione ha esattamente un **trigger** (per esempio HTTP, timer, Service Bus o Event Grid); i **binding** opzionali passano dati in ingresso o scrivono output tramite estensioni, ma non eliminano la necessità di gestire errori e autorizzazioni. Una funzione HTTP risponde alla richiesta; una funzione attivata da messaggi elabora il lavoro dopo la consegna. [Trigger e binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings).

| Hosting | Quando sceglierlo | Limite da valutare |
| --- | --- | --- |
| **Flex Consumption** | Carico intermittente e scaling guidato dagli eventi, con fatturazione legata all'uso e alle eventuali istanze *always ready*. | Cold start possibile, concorrenza e durata dell'esecuzione dipendono dal piano e dalla configurazione. |
| **Premium** | Latenza più prevedibile e istanze pre-riscaldate per carichi sensibili al cold start. | Capacità minima e costo anche senza richieste. |
| **Dedicated (App Service plan)** | Capacità già riservata o uso continuativo. | Scaling e costo sono legati al piano, non alla sola esecuzione. |

Il vecchio piano **Consumption** resta distinto da Flex Consumption: controllare sistema operativo, supporto e limiti prima di sceglierlo per un nuovo progetto. Un handler lungo o che aspetta un servizio esterno occupa risorse e può superare timeout o limiti del trigger; spostare lavoro prolungato su messaggi o workflow. Node.js/TypeScript ha un modello Functions supportato; PHP non è un linguaggio nativo Functions e richiederebbe un *custom handler*, perciò l'API PHP della TodoList resta più lineare su Container Apps. [Piani e limiti](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale), [linguaggi](https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages), [custom handler](https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers).

### API Management vs Front Door

**Azure API Management (APIM)** pubblica API tramite un gateway con policy di autenticazione del chiamante, rate limit, routing, versioning e trasformazione di richieste/risposte; può esporre Functions, Container Apps o altri backend. Validare un token al gateway non sostituisce l'autorizzazione sul singolo Todo nel backend. Le policy APIM sono diverse da Azure Policy per la governance delle risorse. [APIM e policy](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts).

**Azure Front Door** è l'edge HTTP(S) globale per routing verso origin, caching e Web Application Firewall (WAF); non è un catalogo o gateway di policy API equivalente ad APIM. Possono stare nello stesso percorso se servono entrambi, ma ogni hop aggiunge configurazione, latenza e costo. Per origin pubblici o privati, vedere [Networking ed edge](03-networking-edge.md#front-door-standardpremium-origin-e-waf).

### Functions/API Management vs Container Apps

| Scelta | Adatta a | Trade-off |
| --- | --- | --- |
| **Functions + APIM** | Endpoint o handler guidati da eventi con policy API condivise, versioni e controllo dei client. | Cold start e limiti del piano Functions; APIM ha costo e deployment propri. Non è obbligatorio per una singola Function. |
| **API su Container Apps + Front Door** | Runtime e container controllati dal team, API continuativa e frontend distribuito dall'edge. | Probe, revisioni, capacità minima/autoscaling e costo delle istanze da gestire. Front Door non sostituisce le policy APIM. |

Per la TodoList Node.js e PHP condividono il disegno su Container Apps; scegliere Functions per operazioni indipendenti e naturalmente event-driven, non per spezzare artificialmente ogni route REST. Confrontare frequenza e picchi delle richieste, latenza ammessa, runtime, connettività privata e costo **totale** dei servizi, misurando i piani nella Region scelta. [Compute Azure](04-compute-containers.md#scelta-del-compute-azure).

## Messaggistica ed eventi

### Service Bus: queue, topic e subscription

**Azure Service Bus** è un broker di messaggi durevoli per lavoro asincrono. Una **queue** affida ciascuna consegna a un consumer alla volta, ma può riconsegnare; un **topic** copia il messaggio nelle **subscription** applicabili, così consumer diversi possono elaborarlo indipendentemente. Il producer riceve conferma dell'accettazione dal broker, non del completamento del lavoro. Filtri di subscription permettono di selezionare i messaggi; le **session** servono quando è richiesto ordine di elaborazione per una chiave, senza promettere ordine globale fra consumer. [Queue, topic e subscription](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions), [session](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions).

### Event Grid: routing di eventi

**Azure Event Grid** instrada eventi pubblicati da risorse Azure o applicazioni verso handler come webhook e Functions; subscription e filtri selezionano quali notifiche consegnare. È adatto a reagire a un fatto, non a modellare una coda di comandi con elaborazione ordinata. La consegna può essere ripetuta e l'ordine non è garantito; configurare retry e dead-letter dove disponibili, sapendo che alcuni errori causano la mancata riconsegna. [Event Grid](https://learn.microsoft.com/en-us/azure/event-grid/overview), [delivery e retry](https://learn.microsoft.com/en-us/azure/event-grid/delivery-and-retry).

### Event Hubs: streaming ad alto throughput

**Azure Event Hubs** acquisisce stream di eventi ad alto volume, per esempio telemetria o clickstream. I producer scrivono su **partition**; **consumer group** distinti leggono lo stesso stream indipendentemente e mantengono la propria posizione tramite checkpoint. L'ordine vale **all'interno della singola partition**, non su tutto l'hub. Retention e replay sono diversi dal settlement di un messaggio Service Bus: il consumer deve gestire checkpoint, errori e eventuali eventi non processabili. [Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about), [ordering](https://learn.microsoft.com/en-us/azure/reliability/reliability-event-hubs).

### Scelta del servizio per fan-out, ordering e carico

| Bisogno | Servizio | Fan-out, ordine e limite principale |
| --- | --- | --- |
| Eseguire un comando in background, per esempio inviare una notifica | **Service Bus queue** | Consumer concorrenti; session per ordine per chiave, con retry e dead-letter queue (DLQ). |
| Distribuire `TodoCompleted` a notifiche e audit | **Service Bus topic + subscription** | Copia per subscriber; ogni subscription conserva stato e DLQ propri. |
| Reagire a eventi di risorse o notifiche applicative | **Event Grid** | Routing filtrato verso più handler; nessuna garanzia d'ordine, retry con limiti. |
| Analizzare telemetria continua ad alto throughput | **Event Hubs** | Più consumer group indipendenti; ordine per partition e replay entro retention. |

Nessun servizio garantisce **exactly-once end-to-end** tra database, broker ed effetto esterno. Il fan-out non elimina la necessità di idempotenza del consumer.

## Affidabilità e orchestrazione

### Retry, dead-letter, idempotenza e osservabilità

In **Service Bus Peek-Lock**, il consumer riceve un messaggio bloccato e lo completa (*Complete*) solo dopo l'effetto riuscito; su errore può rilasciarlo (*Abandon*) o spostarlo nella **dead-letter queue (DLQ)**. Un lock scaduto o una conferma fallita può causare riconsegna anche se l'effetto è già avvenuto; *Receive-and-Delete* evita il settlement ma può perdere lavoro dopo la ricezione. La DLQ conserva messaggi non elaborabili per diagnosi e intervento, non li corregge da sola. [Lock e settlement](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement), [DLQ](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dead-letter-queues).

Per `TodoCompleted`, pubblicare solo dopo la persistenza della transizione e includere un `eventId` stabile. Un consumer registra l'ID elaborato in storage durevole e rende idempotente anche la chiamata al provider di notifiche, se supportato. Una conferma di invio al broker significa **messaggio accettato**, non notifica consegnata. Se la scrittura del Todo riesce e la pubblicazione fallisce, serve una strategia per il dual write, per esempio l'**outbox** descritta nei [pattern di microservizi](../../topics/engineering/42-microservices-architecture.md#database-per-servizio-e-consistenza-eventuale).

Applicare retry limitati con backoff solo a guasti transitori; distinguere errori permanenti, duplicati e timeout con esito incerto. Osservare conteggio di messaggi attivi/DLQ, età del backlog, errori di delivery, ritardi del consumer e correlation ID senza registrare token o payload sensibili. Per Event Hubs monitorare anche checkpoint e lag; per Event Grid le consegne fallite e l'eventuale destinazione dead-letter. La [diagnostica Azure](07-observability-reliability-cost.md) collega questi segnali ai log dell'API.

### Durable Functions e Logic Apps quando servono

**Durable Functions** aggiunge a Functions orchestrazioni con stato, checkpoint, retry e recovery: utile per sequenze lunghe, attese e compensazioni espresse in codice. L'orchestrator può essere rieseguito dal runtime, quindi gli effetti esterni vanno nelle activity e il codice dell'orchestrazione deve essere replay-safe. **Azure Logic Apps** definisce workflow di integrazione con connettori e azioni dichiarative, utile quando prevalgono sistemi esterni e processi configurabili. Entrambi aggiungono stato, dipendenze, costo di esecuzione e coupling ai rispettivi workflow; per una sola notifica Todo dopo un evento basta in genere un consumer idempotente. [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview), [Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-overview).
