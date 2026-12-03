# Observability, affidabilità e costi Azure

L'**observability** ricostruisce il comportamento di un sistema dai suoi segnali; l'**affidabilità** misura se continua a soddisfare gli obiettivi anche durante guasti e cambiamenti. Su Azure servono telemetria applicativa e di piattaforma, procedure di recovery provate e controllo della spesa effettiva.

## Indice

- [Telemetria e audit](#telemetria-e-audit)
- [Affidabilità operativa](#affidabilità-operativa)
- [Costi e ottimizzazione](#costi-e-ottimizzazione)

## Telemetria e audit

### Azure Monitor, Application Insights e Log Analytics

**Azure Monitor** raccoglie e analizza segnali di risorse e applicazioni: le **metriche** sono serie temporali adatte a soglie e trend, i **log** registrano eventi con dettagli interrogabili e i **trace distribuiti** collegano i passaggi di una richiesta tra servizi. Metriche di error rate e latenza indicano *dove* intervenire; log e trace aiutano a capire *perché*. Una telemetria non raccolta o campionata può lasciare lacune nella diagnosi. [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview).

**Application Insights** osserva richieste, dipendenze, eccezioni e performance dell'API (Application Programming Interface) se l'applicazione è strumentata; i trace distribuiti mostrano, per esempio, il percorso Front Door → API Todo → Cosmos DB, senza attribuire automaticamente all'edge span applicativi. **Log Analytics** interroga con Kusto Query Language (KQL) i dati presenti in un workspace; l'esistenza del workspace non implica che ogni risorsa vi invii log. [Trace in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/app/traces-overview), [Log Analytics](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview).

### Diagnostic settings, alert, dashboard e correlazione

Le metriche di piattaforma e l'**Activity Log** sono raccolti automaticamente; i **resource log** richiedono *diagnostic settings* per selezionare categorie e destinazioni, per esempio Log Analytics, Storage o Event Hubs. Configurarli sulle risorse interessate, verificare che arrivino dati e definire retention e accessi: ingestione e conservazione hanno un costo. Log dell'app e instrumentation Application Insights hanno configurazioni proprie. [Diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/diagnostic-settings).

Un **dashboard/workbook** mostra indicatori condivisi, per esempio richieste, errori, latenza e stato delle revisioni. Una **alert rule** valuta metrica o query di log e usa un *action group* per notificare o attivare una risposta; scegliere soglie legate all'impatto utente, distinguere avviso e incidente e provare il canale di notifica. [Alert Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview).

Per una `POST /todos`, propagare o associare un **trace/request ID** dall'API alle dipendenze e ai log. Front Door espone una *tracking reference* in `X-Azure-Ref` e negli access log e Web Application Firewall (WAF) log: conservarla accanto all'ID applicativo permette il confronto tra edge e backend, senza presumere che tutti i servizi creino lo stesso trace automaticamente. Non registrare connection string, token, header `Authorization` o dati personali non necessari. [Monitor Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-monitor-metrics).

### Activity Log vs access log e log applicativi

| Segnale | Che cosa prova | Che cosa non prova |
| --- | --- | --- |
| **Azure Activity Log** | Operazioni sul **control plane** della subscription, come modifiche o deployment delle risorse. | Non descrive ogni richiesta HTTP (Hypertext Transfer Protocol) né ogni lettura/scrittura di un Todo. |
| **Front Door access/WAF log** | Richiesta all'edge, risposta, azione WAF e stato dell'origin, se le categorie sono abilitate. | Non spiega da solo la logica interna dell'API. |
| **Container Apps system/console/HTTP log** | Provisioning, revisioni, output dell'app e traffico ingress; la disponibilità dipende dalle opzioni di logging. | Non sostituisce trace applicativi e controlli sul database. |
| **Application Insights e log applicativi** | Errori, dipendenze e durata delle operazioni se strumentati. | Non sostituiscono l'audit dei cambiamenti alle risorse Azure. |

L'Activity Log non è un audit del **data plane** Cosmos DB o dei permessi applicativi sui Todo. Abilitare le categorie necessarie per [Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-logs) e scegliere la [destinazione dei log Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/log-options) prima che servano in un incidente. [Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log).

## Affidabilità operativa

### Probe, incidenti, scaling e rollback

Le **startup probe** danno tempo all'app di inizializzarsi; le **readiness probe** stabiliscono se una replica può ricevere traffico; le **liveness probe** rilevano un processo bloccato da riavviare. Controllare endpoint, porta, soglie e dipendenze: una probe troppo severa può generare restart e `503` anche quando il codice è recuperabile. Affiancare alert su errore e latenza osservati dagli utenti, perché una probe verde non garantisce la correttezza di `POST /todos`. [Probe Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/health-probes).

Durante un incidente: quantificare impatto e prima comparsa, confrontare alert, trace, log e ultima revisione, contenere il guasto, verificare il recupero e registrare cause e azioni. L'**autoscaling** assorbe parte del carico, ma può non riparare un database throttled, un secret errato o l'origin irraggiungibile. Le **revisioni Container Apps** consentono di spostare il traffico o riattivare una versione precedente; il rollback del codice non annulla modifiche ai dati. Usare cambi di schema compatibili con vecchia e nuova versione durante il rilascio, poi verificare il percorso utente. [Revisioni Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/revisions).

### Availability zone, backup, restore e RPO/RTO

| Misura | Guasto mitigato | Limite |
| --- | --- | --- |
| **Availability zone** | Guasto di una zona nella stessa Region, se il servizio e la configurazione lo supportano. | Non protegge da perdita dell'intera Region o cancellazione logica. |
| **Replica/failover multi-region** | Indisponibilità regionale secondo le opzioni del servizio. | Replica anche modifiche errate; richiede routing, consistenza e prove di failover. |
| **Backup e restore** | Cancellazioni, corruzioni e bisogno di tornare a uno stato precedente. | Dipende da modalità, retention, permessi e tempo effettivo di ripristino. |

**RPO (Recovery Point Objective)** è la perdita di dati massima accettabile; **RTO (Recovery Time Objective)** è il tempo massimo accettabile di indisponibilità. Partire da questi obiettivi per scegliere ridondanza e backup, poi **provare** il restore della TodoList e misurare tempi e perdita effettivi. Cosmos DB offre backup periodico e continuo con point-in-time restore secondo la modalità scelta: la replica non sostituisce il backup. [Obiettivi di affidabilità](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics), [backup Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/online-backup-and-restore).

### Diagnosi di Front Door, Container Apps e Cosmos DB

Seguire la richiesta dall'edge all'origin e al database, confrontando timestamp, tracking reference, ID applicativo e revisione. Cercare prima il livello che **non** ha ricevuto la richiesta; un errore in un servizio non dimostra che la causa sia in quel servizio. Verificare Domain Name System (DNS) e Transport Layer Security (TLS) nel punto in cui il traffico fallisce.

| Sintomo | Primo controllo | Diagnosi successiva |
| --- | --- | --- |
| DNS o certificato TLS errato | Record/delega, custom domain e stato del certificato Front Door. | Hostname, Server Name Indication (SNI) e certificato della connessione all'origin. |
| `403`/`404` sul frontend statico | Access/WAF log, route e path verso `$web`; endpoint statico anonimo, mai autenticazione utente implicita. | Regole di rete Storage, maiuscole nel nome file e fallback della Single Page Application (SPA). |
| `502`/`503` all'edge | Health probe, stato dell'origin e access log Front Door. | Ingress e revisioni Container Apps, porta, readiness e timeout. |
| API non avviata o non pronta | Log **system** e **console**, startup/readiness/liveness probe. | Image/digest, variabili, secret, limiti di risorse e traffico verso revisione corretta. |
| Pull da Azure Container Registry (ACR) fallito | Log di provisioning, identità dell'app e permesso di pull sul registry. | Rete ACR, riferimento all'image e digest esistente. |
| Cosmos DB non raggiungibile o lento | Connection string/TLS, credenziali MongoDB RU, Private Endpoint e **Private DNS** dal workload. | Errori `16500` di throttling MongoDB RU, Request Unit (RU), query/indici, hot partition e retry. |
| Latenza alta senza errori | Trace di API e dipendenze, tempi edge/origin e revisioni. | Cold start/repliche minime, RU, rete, egress e saturazione; confrontare con il costo. |

Per il percorso di rete vedere [Networking Azure](03-networking-edge.md); per `16500` e access pattern vedere [Cosmos DB for MongoDB RU](05-storage-databases.md#consistenza-concorrenza-ru-e-throttling). [Diagnostica Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshooting), [rate limiting MongoDB RU](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/prevent-rate-limiting-errors).

## Costi e ottimizzazione

### Cost Management, budgets, tag e Pricing Calculator

**Azure Cost Management / Cost Analysis** mostra la spesa attribuita a scope, servizi e periodi; i **tag** aiutano a ripartirla per ambiente o owner quando applicati ai record di costo, ma non garantiscono copertura completa o immediata. Il **Pricing Calculator** stima una configurazione e un volume ipotetico prima del deploy; prezzi negoziati, traffico e configurazione reale possono cambiare il totale. Confrontare periodicamente stima e spesa effettiva, identificando scostamenti per servizio. [Cost Analysis](https://learn.microsoft.com/en-us/azure/cost-management/quick-acm-cost-analysis), [Pricing Calculator](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/pricing-calculator).

Un **budget** notifica al superamento delle soglie di costo reale o previsto, ma **non ferma le risorse né blocca la spesa**. Assegnare un responsabile alla review, fissare soglie e destinatari, e includere eventuali ritardi dei dati di fatturazione nelle decisioni. Una tag strategy coerente aiuta, ma va verificato quali costi rimangono senza tag. [Budget Azure](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets).

### Front Door, compute, rete, Cosmos RU e log: driver di costo

| Componente TodoList | Driver da stimare e misurare |
| --- | --- |
| **Front Door + WAF** | Tier, richieste, traffico e funzionalità WAF/Private Link scelte. |
| **Blob Storage static website + ACR** | Asset e trasferimenti, storage delle image e uso del registry. |
| **Container Apps** | Central Processing Unit (CPU)/memoria, repliche minime e scaling, workload profile e tempo attivo. |
| **Rete** | Egress, Network Address Translation (NAT) Gateway, Private Endpoint/Private Link e traffico tra componenti. |
| **Cosmos DB for MongoDB RU** | Throughput provisioned/autoscale, storage e indici, regioni, backup e query cross-partition. |
| **Azure Monitor** | Volume di ingestion, retention dei log, tracing e alert configurati. |

Il costo **totale** comprende anche risorse inattive ma provisioned e l'operatività del team. Nella TodoList, più log migliorano la diagnosi ma aumentano ingestion/retention; un throughput Cosmos troppo basso risparmia capacità ma può aggiungere throttling e latenza. Nessuna stima statica sostituisce metriche e Cost Analysis del workload reale. [Costo dei log](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs).

### Rightsizing, autoscaling e retention

**Rightsizing** significa adeguare tier, CPU/memoria, repliche e RU/s ai picchi e ai livelli di servizio misurati; **autoscaling** varia capacità entro limiti configurati, ma può aumentare spesa o lasciare cold start. **Retention** limita i dati conservati e il costo dei log: ridurla troppo può cancellare prove necessarie per incidenti e audit. Rivedere query, indici e volume di telemetria prima di tagliare capacità diagnostica o aumentare throughput.

Valutare **reservation/savings plan** solo su una quota prevedibile di uso eleggibile, dopo rightsizing: la reservation richiede un carico stabile, il savings plan tollera più variazioni dei servizi eleggibili, ma un impegno inutilizzato non produce risparmio. Confrontare costo, performance e affidabilità nelle stesse finestre di carico; documentare il compromesso prima di cambiare replica minima, backup o retention. Per i principi generali, vedere [Observability](../../topics/engineering/15-architecture-devops.md#observability). [Commitment Azure](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation).
