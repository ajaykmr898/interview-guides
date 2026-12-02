# Serverless e messaggistica AWS

Su Amazon Web Services (AWS), **serverless** indica servizi che gestiscono la capacità di esecuzione per il cliente; **messaggistica** collega producer e consumer tramite code, notifiche o eventi. Il team resta responsabile di codice, autorizzazioni, limiti, affidabilità e costo del flusso.

## Indice

- [Lambda e API Gateway](#lambda-e-api-gateway)
- [Code, notifiche ed eventi](#code-notifiche-ed-eventi)
- [Affidabilità e workflow](#affidabilità-e-workflow)

## Lambda e API Gateway

### Trigger, concorrenza, timeout e responsabilità del codice

**AWS Lambda** invoca una funzione quando riceve una richiesta o un evento. Il *trigger* determina come arriva il lavoro e chi gestisce gli errori:

| Percorso | Risposta e gestione del lavoro |
| --- | --- |
| API Gateway → Lambda | Invocazione sincrona: il client attende la risposta; timeout o errore sono visibili al chiamante, che decide se ritentare. |
| SNS/EventBridge → Lambda | Invocazione asincrona: l'accettazione dell'evento precede l'esecuzione; Lambda può ritentare e scartare l'evento secondo le impostazioni. |
| SQS/DynamoDB Streams → Lambda | Un *event source mapping* legge record in batch e invoca la funzione; il comportamento di retry segue la sorgente e la configurazione del mapping. |

La **concorrenza** è il numero di invocazioni simultanee: cresce con il carico entro quote e controlli configurati. La *reserved concurrency* riserva capacità e limita il massimo della funzione; la *provisioned concurrency* mantiene ambienti inizializzati per ridurre la latenza di avvio, con costo aggiuntivo. Se la capacità è esaurita si può avere throttling. Un ambiente freddo può aggiungere latenza; non assumere tempi costanti.

Il **timeout** della funzione interrompe l'esecuzione che supera il limite configurato; anche il servizio chiamante può smettere di attendere prima. Scegliere timeout, memoria e concorrenza in base al lavoro e alla capacità dei sistemi a valle. AWS gestisce l'infrastruttura Lambda, mentre il team gestisce handler, dipendenze, runtime supportato, configurazione, segreti, permessi del ruolo di esecuzione, logging e risposta agli errori. Le autorizzazioni per invocare la funzione sono distinte dai permessi che il suo codice usa verso altri servizi; vedi [Identity and Access Management (IAM)](02-iam-security.md).

### API Gateway vs ALB; Lambda vs API su ECS

**Amazon API Gateway** espone endpoint HTTP (Hypertext Transfer Protocol) per API (Application Programming Interface), instrada richieste a Lambda o ad altre integrazioni e può applicare autenticazione/autorizzazione, throttling e log. Per le HTTP API sono disponibili authorizer JWT (*JSON Web Token*), Lambda e IAM; le REST API (*Representational State Transfer*) aggiungono funzionalità come API key, limiti per client, request validation e private API. Un authorizer verifica l'accesso all'API, ma il backend deve comunque autorizzare la risorsa richiesta. Quote, payload e timeout di integrazione possono interrompere una richiesta anche se Lambda potrebbe continuare: verificarli sul tipo di API scelto.

Un **Application Load Balancer (ALB)** distribuisce richieste verso target e fornisce routing e health check; per i concetti di rete vedi [ALB e VPC](03-vpc-networking-edge.md#application-load-balancer-vs-network-load-balancer). API Gateway è adatto quando servono le sue funzioni di gestione API e l'integrazione con invocazioni Lambda; un ALB davanti a un servizio **Amazon Elastic Container Service (ECS)** è naturale per un processo web continuativo. Sono componenti con scopi diversi: la scelta dell'ingresso non determina da sola il modello di compute.

| Criterio | API Gateway + Lambda | ALB + API su ECS |
| --- | --- | --- |
| Carico e latenza | Richieste brevi o variabili; considerare cold start, concorrenza e limiti della catena sincrona. | Processo sempre attivo; capacità dei task e scaling vanno dimensionati, con latenza di avvio meno legata a ogni invocazione. |
| Runtime e controllo | Runtime e durata entro i vincoli Lambda; nessun processo web persistente da operare. | Container e processo web configurabili; deployment, health check e capacità restano da gestire. |
| Costo | Richieste API, invocazioni e durata/capacità Lambda secondo la configurazione. | ALB, capacità task, rete e log anche quando il traffico è basso. |

Per una TodoList con API web continuativa si può preferire ECS/ALB; Lambda/API Gateway è plausibile per richieste sporadiche o elaborazione a eventi. Misurare traffico, picchi, latenza e costo totale: nessuna combinazione è universalmente più economica. Vedi [compute AWS](04-compute-containers.md#ec2-vs-ecsfargate-vs-lambda).

## Code, notifiche ed eventi

### SQS Standard vs FIFO, visibility timeout e dead-letter queue

**Amazon Simple Queue Service (SQS)** conserva messaggi in una coda: il producer li invia, uno dei consumer li legge e li elimina dopo l'elaborazione. Disaccoppia i componenti e assorbe picchi, ma la pubblicazione nella coda conferma solo la presa in carico del messaggio, non l'effetto sul sistema a valle.

| Tipo di coda | Ordine e duplicati | Quando usarlo |
| --- | --- | --- |
| Standard | Consegna almeno una volta; ordine best effort e possibili duplicati. | Throughput elevato quando il consumer tollera riordinamento e retry. |
| FIFO (*First-In, First-Out*) | Ordine per `MessageGroupId` e deduplicazione delle pubblicazioni secondo la finestra/configurazione. | Operazioni in cui l'ordine per entità conta; gruppi distinti permettono parallelismo. |

FIFO non garantisce **exactly-once end-to-end**: un consumer può completare un effetto esterno e fallire prima dell'acknowledgment o essere richiamato dopo un timeout. Serve idempotenza applicativa. Un solo gruppo FIFO serializza quel gruppo e può limitare il throughput.

Il **visibility timeout** nasconde temporaneamente un messaggio ricevuto; non lo elimina. Il consumer deve cancellarlo solo dopo il successo. Se il lavoro dura troppo o il consumer fallisce, il messaggio torna visibile; impostare o estendere il timeout in base alla durata reale. Con un mapping SQS→Lambda, Lambda elimina i messaggi del batch riuscito e il timeout della funzione non deve superare quello di visibilità della coda.

Una **dead-letter queue (DLQ)** raccoglie messaggi che superano il numero di ricezioni consentite dalla *redrive policy*: consente diagnosi e successivo reprocessing, senza correggere automaticamente il problema. Monitorare età dei messaggi, backlog e DLQ; tenere distinta la DLQ di una coda SQS dalla gestione degli errori di invocazioni Lambda asincrone.

### SNS vs EventBridge vs SQS: fan-out, routing e scelta

| Servizio | Modello | Scelta tipica e limite |
| --- | --- | --- |
| SQS | Coda persistente; i consumer fanno polling. | Buffer e lavoro da consumare; una coda distribuisce messaggi fra consumer, non ne crea una copia per ciascuno. |
| Amazon Simple Notification Service (SNS) | Topic publish/subscribe che invia ai subscriber, anche code SQS e funzioni Lambda. | Fan-out immediato verso più destinatari; il topic non è un backlog da cui ogni subscriber legge quando vuole. |
| Amazon EventBridge | Event bus con regole che filtrano il contenuto e instradano eventi verso target. | Routing di eventi da applicazioni, servizi AWS o integrazioni; il bus ordinario non è una coda di lavoro con un consumer che esegue polling. |

Per `TodoCompleted`, il producer può pubblicare un evento su EventBridge; una regola lo invia a una coda SQS e un consumer genera la notifica. Se bastano più destinatari diretti, un topic SNS con una coda per subscriber offre fan-out e buffering indipendente. Le subscription SNS possono filtrare messaggi; EventBridge usa pattern più espressivi. SNS ha topic Standard e FIFO; per preservare l'ordine in un percorso fan-out servono combinazioni compatibili, per esempio topic FIFO e code FIFO. EventBridge non promette ordine globale. Scegliere in base a fan-out, routing, necessità di buffer e semantica di consegna, non in base al solo nome del servizio.

## Affidabilità e workflow

### Retry, idempotenza, duplicati e fallimenti parziali

I **retry** recuperano errori transitori, ma possono ripetere operazioni già riuscite; usare backoff, limiti e una chiave evento stabile per rendere idempotente l'effetto sul database o sul servizio esterno. Un identificatore di deduplicazione FIFO protegge la pubblicazione nella sua finestra, non sostituisce la deduplicazione del consumer. Errori permanenti vanno separati da quelli transitori e inviati a una DLQ o destinazione di errore appropriata, con un processo di correzione e replay.

Con SQS→Lambda, un batch che fallisce ritorna interamente visibile per default, anche se alcuni record erano stati elaborati; le *partial batch responses* permettono di segnalare solo gli item falliti. Il producer può aver ricevuto conferma di `SendMessage` mentre il consumer fallisce minuti dopo: non restituire al client «notifica inviata» se è stata solo accodata. Per le invocazioni asincrone Lambda e la consegna EventBridge ai target, retry, limiti e destinazioni di errore sono configurazioni separate dal visibility timeout SQS.

Osservare insieme errori/throttling e durata Lambda, età e numero dei messaggi SQS, messaggi in DLQ e consegne fallite di SNS/EventBridge; correlare evento e richiesta con un ID senza trattare il solo log del producer come prova dell'esito. Per metriche, log e allarmi vedi [observability AWS](07-observability-reliability-cost.md#segnali-e-diagnosi).

### Step Functions e DynamoDB Streams

**AWS Step Functions** modella un workflow come state machine: stati, condizioni, attese e task coordinano più servizi, con retry e gestione degli errori espliciti. È utile quando il processo attraversa più passi, dura a lungo o richiede visibilità sullo stato; per poche operazioni sincrone nello stesso servizio, la logica applicativa è spesso più semplice. I workflow Standard privilegiano esecuzioni durevoli e tracciabili, gli Express alti tassi di eventi e durata breve; semantica di esecuzione, limiti e modello di costo differiscono. Una state machine aggiunge coupling verso AWS, costi di esecuzione/transizione e necessità di rendere idempotenti gli effetti esterni.

**DynamoDB Streams** registra modifiche agli item di una tabella in un flusso ordinato per item e a retention limitata. Un mapping può attivare Lambda per reagire alle modifiche, per esempio produrre una proiezione o una notifica; il flusso non sostituisce una coda di lavoro durevole, né la gestione dei retry e dell'idempotenza del consumer. Per access pattern e consistenza di DynamoDB vedi [storage e database AWS](05-storage-databases.md#dynamodb-access-pattern-e-consistenza).
