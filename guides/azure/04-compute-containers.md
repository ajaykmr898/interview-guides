# Compute, applicazioni e container Azure

**Definizione:** il *compute* Azure è l'insieme dei servizi che eseguono processi applicativi. La scelta dipende da runtime richiesto, controllo dell'infrastruttura, modello di scaling, latenza di avvio e responsabilità operative, non dal solo fatto che l'app sia in un container.

## Indice

- [Scelta del compute Azure](#scelta-del-compute-azure)
- [Container Registry e Container Apps](#container-registry-e-container-apps)
- [Deployment, scaling e trade-off](#deployment-scaling-e-trade-off)

## Scelta del compute Azure

### Virtual Machines e VM Scale Sets

Una **Virtual Machine (VM)** di Azure offre un sistema operativo guest su infrastruttura gestita da Microsoft. Il team controlla sistema operativo, patch, runtime, configurazione di rete e applicazione: è utile per software legacy o esigenze di sistema non disponibili nei servizi gestiti, ma richiede più operazioni e capacità allocata anche senza richieste. Il servizio **Azure Virtual Machine Scale Sets (VMSS)** gestisce un gruppo di VM con configurazione di scaling; può aumentare o ridurre istanze manualmente, per pianificazione o in base a metriche. Il team resta responsabile di immagine, aggiornamenti, health e distribuzione del traffico. Una seconda VM non rende disponibile un database che resta singolo punto di guasto. [VM Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview) · [Responsabilità condivise](01-fundamentals-governance.md#responsabilità-condivise-vm-container-e-servizi-gestiti).

### App Service e Azure Functions

**Azure App Service** ospita applicazioni web e Application Programming Interface (API) da codice o image container senza amministrare il sistema operativo sottostante. Un *App Service plan* determina capacità, tier e scaling delle istanze: per una TodoList web tradizionale è una scelta semplice se runtime e integrazioni richiesti sono supportati. Il piano può avere costo di capacità allocata anche con poco traffico; il team gestisce comunque codice, configurazione, accessi e dati. [App Service](https://learn.microsoft.com/en-us/azure/app-service/overview) · [Hosting plan](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans).

**Azure Functions** esegue funzioni attivate da trigger, per esempio richieste Hypertext Transfer Protocol (HTTP) o messaggi, con scaling dipendente dal piano di hosting. È adatto a operazioni brevi ed event-driven; non impone di dividere un'API in molte funzioni. Nei piani che scalano a zero una nuova invocazione può subire *cold start*, cioè latenza di avvio dopo inattività; Flex Consumption offre istanze *always ready*, Premium mantiene capacità calda e Dedicated usa capacità del proprio App Service plan, con costi diversi. Verificare timeout, networking e supporto runtime nel piano scelto. [Piani e cold start Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale).

### Container Apps vs AKS: controllo e responsabilità

**Azure Container Apps** esegue app e job containerizzati con ingress, revisioni e scaling gestiti. Usa Kubernetes internamente ma non espone direttamente le API del cluster: il team gestisce image, codice, configurazione, identità, dati e regole di scaling, mentre la piattaforma gestisce i nodi sottostanti. **Azure Kubernetes Service (AKS)** gestisce il control plane Kubernetes e offre accesso alle API native; il team configura workload, node pool, upgrade, networking e sicurezza secondo il modello AKS adottato. AKS è appropriato quando servono controller, operator, policy o integrazioni Kubernetes non disponibili in Container Apps; richiede competenze e operazioni maggiori. [Confronto Microsoft](https://learn.microsoft.com/en-us/azure/container-apps/compare-options) · [Responsabilità AKS](https://learn.microsoft.com/en-us/azure/aks/support-policies).

| Workload TodoList | Scelta iniziale plausibile | Motivo e limite |
| --- | --- | --- |
| API web in un runtime supportato | App Service | Hosting web diretto; verificare piano, scaling e costo inattivo. |
| API confezionata come image | Container Apps | Revisioni e scaling senza amministrare un cluster; possibile latenza a zero repliche. |
| Elaborazione di un evento `TodoCompleted` | Functions | Trigger e piano adatti a carico intermittente; verificare cold start e durata. |
| Runtime/sistema operativo vincolato o Kubernetes nativo necessario | VM/VMSS o AKS | Più controllo, patching e onere operativo; scegliere solo per il requisito concreto. |

## Container Registry e Container Apps

### ACR, image digest e managed identity

**Azure Container Registry (ACR)** conserva image in repository privati e le rende disponibili al deployment. Un **tag** è un nome spostabile fra versioni; il **manifest digest** identifica il contenuto dell'image. Per una release riproducibile, pubblicare l'image e riferirsi al digest o a un tag governato come immutabile, così un rollback non scarica silenziosamente un contenuto diverso. Per build, layer e sicurezza dell'image vedere [Docker](../../topics/devops/32-docker.md). [Repository e digest ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-concepts).

Container Apps può usare una **managed identity** system-assigned o user-assigned con permesso di pull sul registry per scaricare l'image senza password amministrativa ACR. Il permesso di pull è distinto dai permessi che il codice usa a runtime per Key Vault o altri servizi: le identità possono coincidere o essere separate secondo least privilege. Controllare scope e propagazione dei ruoli se il deployment non riesce. Una user-assigned identity può essere predisposta prima dell'app quando il primo deployment usa già un'image privata. [Pull ACR con managed identity](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull) · [Identità Azure](02-identity-security.md#identità-system-assigned-e-user-assigned).

### Environment, app, revision e replica

Un **Container Apps environment** è il confine gestito che ospita una o più app/job e definisce rete, destinazione dei log e capacità condivise. Un'**app** definisce il workload e le sue impostazioni; una **revision** è uno snapshot immutabile creato per le modifiche con scope di revisione, per esempio image o regole di scaling. Le modifiche con scope applicativo possono invece influire sulle revisioni esistenti senza crearne una. Una **replica** è un'istanza in esecuzione di una revision: scalare le repliche non cambia la versione distribuita. [Environment](https://learn.microsoft.com/en-us/azure/container-apps/environment) · [Revisioni](https://learn.microsoft.com/en-us/azure/container-apps/revisions).

Separare dev e prod quando richiedono rete, log o capacità indipendenti. Le repliche possono essere create e rimosse: mantenere lo stato persistente della TodoList nel database, non nel filesystem temporaneo di una replica. Per i modelli container generici vedere [Docker](../../topics/devops/32-docker.md) e [Kubernetes](../kubernetes/README.md).

### Ingress, probe e autoscaling

L'**ingress** riceve traffico HTTP(S) e lo inoltra alla porta dell'app. La visibilità `external` o `internal` dell'app va letta insieme all'accessibilità dell'environment: in un environment interno `external` espone l'app verso la Virtual Network (VNet), non verso Internet; `internal` la rende direttamente raggiungibile dalle app dello stesso environment. In un environment pubblico, `external` può esporre un endpoint pubblico se l'accesso pubblico è abilitato. Ingress interno dell'app non equivale a «visibile a tutta la VNet». [Ingress Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview) · [Rete ed edge](03-networking-edge.md#ingress-container-apps-same-origin-e-cors).

| Probe | Domanda | Effetto operativo |
| --- | --- | --- |
| **Startup** | Il processo ha completato l'avvio? | Evita che le altre verifiche giudichino prematuramente un avvio lento. |
| **Readiness** | La replica può ricevere richieste? | Una replica non pronta non deve ricevere traffico nuovo. |
| **Liveness** | Il processo è ancora reattivo? | Un fallimento persistente può causare riavvio della replica. |

Scegliere endpoint e tempi delle probe in base al comportamento reale: una semplice porta aperta non prova che l'API risponda correttamente, ma una liveness dipendente da un database instabile può provocare riavvii inutili. La readiness deve riflettere la capacità di servire richieste; verificare la porta di ingress e la configurazione delle probe. [Probe Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/health-probes).

Lo **scaling orizzontale** crea/rimuove repliche per revision secondo limiti min/max e regole, per esempio concorrenza HTTP o eventi. `minReplicas: 0` può consentire *scale-to-zero* con un trigger capace di riattivare l'app, ma introduce latenza alla prima richiesta; `minReplicas: 1` mantiene una replica e costa anche da inattiva. Regole basate solo su utilizzo della CPU (Central Processing Unit) e della memoria non riattivano da zero: verificare ingress o un trigger esterno. Limiti di CPU/memoria per replica e numero massimo di repliche vanno scelti da carico e quota misurati; aumentare il massimo non garantisce capacità disponibile nella Region. [Scaling Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/scale-app).

## Deployment, scaling e trade-off

### Revisioni, traffic split e rollback

In modalità **single revision** (predefinita) una nuova revision sana riceve il traffico al posto della precedente. La modalità **multiple revisions** mantiene più revision attive e permette uno *traffic split* percentuale: è utile per un canary della nuova API Todo prima di aumentare la quota. Aspettare che la readiness sia positiva e misurare errori e latenza, perché «revision avviata» non significa «richieste riuscite». [Revisioni Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/revisions) · [Traffic split](https://learn.microsoft.com/en-us/azure/container-apps/traffic-splitting).

Un **rollback** rimanda il traffico alla revision precedente disponibile o ridistribuisce l'image nota tramite digest. Ripristina codice/configurazione di quella versione, **non** annulla scritture nel database: mantenere schema e contratto compatibili durante il passaggio, soprattutto se due revision servono traffico insieme. Il rollout può fallire per image pull, probe, secret o migrazioni; verificare i log prima di riprovare.

### VNet integration, log e accessibilità dell'environment

Un environment può usare la rete gestita oppure una **VNet personalizzata** per controllare subnet, Private Link e uscita. L'accessibilità dell'environment (endpoint pubblico o *virtual IP*, VIP, interno) e l'ingress della singola app sono impostazioni distinte. Per un origin pubblico davanti a Front Door, limitare l'accesso diretto dove il servizio lo consente; per Front Door Premium con origin privato servono environment, endpoint e approvazioni compatibili. *User-defined routes* (UDR) e NAT Gateway per egress controllato richiedono un environment *workload profiles*. [Networking Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/networking) · [Percorsi Front Door e Private Link](03-networking-edge.md#origin-privati-premium-e-limiti-di-private-link).

Per il troubleshooting, distinguere **console log** del codice, **system log** di provisioning/revision/image pull e **HTTP log** dell'ingress quando abilitati tramite diagnostic settings. Log Analytics può raccoglierli, ma occorre configurare destinazione, accessi e retention; aggiungere metriche e trace applicativi secondo il requisito. Registrare identificativi di richiesta, non token o connection string. [Log Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring) · [Observability Azure](07-observability-reliability-cost.md).

### Workload profile, zone redundancy e costi

Gli environment **workload profiles** sono il tipo corrente predefinito e supportano profili Consumption e Dedicated; i vecchi environment *Consumption only* sono il modello legacy. Il profilo Consumption adatta le repliche alla domanda e può ridurle a zero quando la regola lo permette; Dedicated riserva istanze di compute e comporta costo della capacità allocata. La scelta dipende da carico, latenza accettabile, requisiti di rete, disponibilità e budget, non dal solo prezzo per richiesta. Verificare anche storage, registry, log, ingress/egress e database nel costo totale. [Environment e profili](https://learn.microsoft.com/en-us/azure/container-apps/environment) · [Billing Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/billing).

La **zone redundancy** può distribuire l'infrastruttura dell'environment fra availability zone di una Region supportata; va scelta alla creazione dell'environment. Non sostituisce repliche applicative sane, resilienza del database o backup. Controllare supporto per Region, SKU/profilo, quota, dimensione subnet e capacità prima del deployment; se l'environment esistente non è zone-redundant, serve pianificare una migrazione a un nuovo environment. [Affidabilità Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/disaster-recovery).

| Soluzione | Controllo e onere operativo | Costo/limite da verificare |
| --- | --- | --- |
| **App Service** | Web/API da codice o container, senza gestione cluster. | Capacità e scaling dell'App Service plan; supporto del runtime. |
| **Container Apps** | Image, revisioni e scaling gestiti; niente API Kubernetes dirette. | Cold start a zero repliche, profilo scelto, rete e log. |
| **AKS** | Kubernetes nativo, node pool e policy personalizzabili. | Capacità dei nodi, aggiornamenti e operazioni del cluster. |

VM o AKS diventano giustificati quando il sistema operativo, il controllo dei nodi o le API Kubernetes sono requisiti espliciti. Per concetti generici di [container](../../topics/devops/32-docker.md) e [orchestrazione](../kubernetes/README.md) usare i capitoli canonici; per l'architettura TodoList su Azure vedere [l'esempio end-to-end](08-todolist-end-to-end.md).
