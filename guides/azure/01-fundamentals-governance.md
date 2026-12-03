# Fondamenti, architettura e governance Azure

**Definizione:** Microsoft Azure è una piattaforma cloud in cui identità, ambiti amministrativi e collocazione geografica determinano chi può gestire una risorsa, dove opera e quali guasti può tollerare. Le scelte architetturali vanno verificate rispetto a requisiti, responsabilità e costi del workload.

## Indice

- [Modello delle risorse Azure](#modello-delle-risorse-azure)
- [Azure Well-Architected e responsabilità](#azure-well-architected-e-responsabilità)
- [Governance e Landing Zones](#governance-e-landing-zones)
- [AWS vs Azure: corrispondenze e differenze](#aws-vs-azure-corrispondenze-e-differenze)

## Modello delle risorse Azure

### Tenant Entra, management group, subscription e resource group

Un **tenant Microsoft Entra ID** è la directory che gestisce identità e applicazioni; è distinto dalla gerarchia di gestione delle risorse. Una **subscription** raccoglie risorse, fatturazione, quote e assegnazioni di accesso ed è associata a un tenant. Un **management group** organizza più subscription per controlli comuni. Un **resource group** raccoglie risorse con ciclo di vita correlato: eliminarlo elimina anche le risorse contenute. Una **risorsa** è un'istanza gestita, per esempio una VM o uno storage account. Le risorse di un gruppo possono trovarsi in Region diverse da quella dei metadati del gruppo. [Gerarchia ARM](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview).

| Ambito | Uso tipico | Limite |
| --- | --- | --- |
| Management group | Policy e accessi comuni a più subscription. | Non ospita direttamente il workload. |
| Subscription | Separazione amministrativa, fatturazione e quote, per esempio prod e dev. | Non sostituisce rete e permessi sui dati. |
| Resource group | Gestione e lifecycle di risorse correlate. | Non è un confine fisico, di rete o di disponibilità. |
| Risorsa | Configurazione e permessi mirati a una singola istanza. | Il data plane può avere regole di accesso proprie. |

Uno **scope** è l'ambito a cui si applica un controllo: *management group → subscription → resource group → risorsa*. Le assegnazioni di ruolo Azure Role-Based Access Control (**RBAC**) e di Azure Policy fatte a un livello superiore si applicano ai discendenti; per le Policy sono possibili esclusioni. Un ruolo assegnato alla subscription concede accesso più ampio dello stesso ruolo assegnato a una risorsa. [Scope RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) · [Scope Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview). Per autorizzazioni di gestione e sui dati vedere [identità e sicurezza Azure](02-identity-security.md).

### Azure Resource Manager, resource provider, tag e lock

**Azure Resource Manager (ARM)** è il piano di controllo (*management plane*) per creare, aggiornare e rimuovere risorse, anche tramite template dichiarativi. Un **resource provider** espone tipi e operazioni di un servizio: `Microsoft.Compute/virtualMachines` identifica il tipo VM. La subscription deve essere registrata per il provider richiesto; portale e deployment ARM/Bicep possono registrarlo automaticamente in molti casi, mentre dipendenze esterne al template possono richiedere registrazione esplicita. Il **data plane** è invece l'endpoint con cui si usano i dati o le funzioni del servizio, per esempio i blob. [Resource provider](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types).

I **tag** sono metadati chiave/valore utili per ownership, inventario e rendicontazione dei costi; da soli non impongono accesso o conformità. Un **resource lock** `CanNotDelete` impedisce la cancellazione ARM ma consente modifiche autorizzate; `ReadOnly` impedisce modifiche e cancellazioni ARM. I lock ereditati dai livelli superiori prevalgono sui permessi dell'utente, ma riguardano il *management plane*: non impediscono di cancellare dati tramite un'API del servizio e non sono backup. Possono inoltre bloccare operazioni indirette necessarie a un servizio: provarli prima di applicarli su larga scala. [Lock Azure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources). Per ARM e Bicep nel workflow di deployment vedere [ecosistema e strumenti](09-ecosystem-tools.md).

### Region, availability zone e confini di fault

Una **Region** è un'area geografica in cui Azure offre servizi e colloca risorse regionali. Una **availability zone (AZ)** è un gruppo separato di uno o più data center entro una Region, con alimentazione, raffreddamento e rete indipendenti. Un **fault domain** è un insieme di componenti che può fallire per una stessa causa: nelle *availability set* delle VM, Azure distribuisce VM fra fault domain di infrastruttura; una AZ è un confine di guasto più ampio. Disporre l'app su più AZ non garantisce continuità se database, ingress o altre dipendenze restano in un solo punto di guasto. [Availability zone](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) · [Availability set e fault domain](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview).

Verificare per ogni servizio e SKU il supporto *zonal* (risorsa in una zona) o *zone-redundant* (servizio distribuito fra zone), la capacità disponibile e il comportamento di failover. Una AZ protegge da alcuni guasti locali, non da un'interruzione regionale né da cancellazione o corruzione dei dati; backup e prove di restore restano necessari. Per rete e routing generici vedere [Networking](../../topics/networking/38-networking-fundamentals-protocols-troubleshooting.md).

## Azure Well-Architected e responsabilità

### Cinque pilastri e trade-off del workload

L'**Azure Well-Architected Framework** è un insieme di principi e domande per valutare la qualità di un workload. Ha **cinque** pilastri; le decisioni fra i pilastri vanno motivate con requisiti e misure, non con una configurazione valida per tutti. [Pilastri ufficiali](https://learn.microsoft.com/en-us/azure/well-architected/pillars).

| Pilastro | Domanda di review | Trade-off concreto |
| --- | --- | --- |
| **Reliability** | Quale guasto interrompe la TodoList e quanto dura il recupero? | Repliche in più AZ riducono alcuni guasti locali, ma aumentano capacità e costo. |
| **Security** | Chi può amministrare la risorsa, leggere i dati e accedere ai Todo? | Scope RBAC stretti, audit e rete privata richiedono gestione aggiuntiva. |
| **Cost Optimization** | Quali risorse costano anche senza richieste? | Scalare verso zero può ridurre il costo inattivo, ma introdurre latenza al riavvio. |
| **Operational Excellence** | Come riconosciamo e annulliamo un deployment difettoso? | Telemetria, automazione e runbook richiedono lavoro iniziale e manutenzione. |
| **Performance Efficiency** | La latenza resta accettabile al carico previsto? | Cache e capacità aggiuntiva migliorano i tempi, ma possono aumentare costo e complessità di invalidazione. |

Per un ambiente di prova, costi e semplicità possono prevalere sulla ridondanza; per un servizio con obiettivi di disponibilità espliciti occorrono misure, failover e test. Le domande aiutano a trovare rischi, non certificano la soluzione. Il [Well-Architected AWS](../aws/01-architecture-well-architected.md#aws-well-architected-framework) usa una tassonomia di **sei** pilastri: non trasferirne il conteggio ad Azure.

### Responsabilità condivise: VM, container e servizi gestiti

Nel **modello di responsabilità condivisa**, Microsoft protegge infrastruttura fisica e componenti della piattaforma che gestisce; il cliente resta responsabile di dati, identità, accessi e configurazioni che controlla. Quanto sistema operativo e runtime restino al cliente dipende dal servizio. [Matrice Microsoft delle responsabilità](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility).

| Scelta | Gestione Microsoft | Responsabilità del team |
| --- | --- | --- |
| **Azure Virtual Machines** (Infrastructure as a Service, IaaS) | Data center, host e virtualizzazione. | Guest OS e patch, runtime, codice, dati, rete e accessi configurati. |
| **Azure Container Apps** (container gestiti) | Infrastruttura di esecuzione e host sottostante. | Image e dipendenze, codice, ingress, identità, dati, scaling e configurazione del workload. |
| **Azure Kubernetes Service (AKS)** | Control plane Kubernetes gestito. | Workload, image, identità, configurazione e manutenzione dei node pool secondo il modello adottato. |
| **Azure SQL Database / Azure Storage** (Platform as a Service, PaaS) | Host, sistema operativo e piattaforma del servizio. | Dati, utenti, autorizzazioni, impostazioni esposte, protezione e recupero dei dati. |

Un servizio gestito non autorizza automaticamente gli utenti dell'applicazione: l'API Todo deve verificare chi può leggere o cambiare ogni Todo. Per container e orchestrazione generici vedere [Docker](../../topics/devops/32-docker.md) e [Kubernetes](../kubernetes/README.md); per la scelta Azure del compute vedere [compute e container](04-compute-containers.md).

## Governance e Landing Zones

### Azure Landing Zones, Azure Policy e guardrail

Una **Azure Landing Zone** è un'architettura ripetibile per organizzare e governare un ambiente Azure con più subscription. La *platform landing zone* fornisce fondazioni condivise, come identità, connettività, sicurezza e monitoraggio; le *workload landing zones* ospitano le risorse dei team entro i guardrail comuni. Non equivale a un singolo resource group o a un'applicazione già distribuita. [Architettura Landing Zone](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/).

**Azure Policy** valuta le proprietà e, secondo l'effetto scelto, può registrare non conformità (`audit`), rifiutare una modifica (`deny`), modificarla o predisporre risorse correlate. Una **iniziativa** raggruppa più definizioni di Policy e può essere assegnata a uno scope. Esempio: un'iniziativa sulla subscription di produzione richiede Region consentite e tag di ownership; l'assegnazione raggiunge i resource group discendenti, salvo esclusioni previste. `audit` segnala, ma non blocca; per effetti di modifica o deployment servono permessi e gestione della remediation. [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview).

| Controllo | Risponde a | Limite |
| --- | --- | --- |
| **Azure RBAC** | Chi può eseguire azioni a uno scope? | Un permesso ARM non equivale automaticamente all'accesso ai dati o ai Todo. |
| **Azure Policy** | Quale stato o azione sulle risorse è consentito o conforme? | Effetto, scope ed esclusioni determinano cosa viene imposto. |
| **Resource lock** | Si possono cancellare o modificare risorse tramite ARM? | Non protegge le operazioni del data plane né sostituisce backup. |

Una gerarchia enterprise è utile quando più team e workload richiedono controlli comuni; aumenta però gestione di eccezioni, ownership e cambiamenti. Per un solo progetto, scegliere la struttura minima che soddisfa accessi, audit e costo, poi estenderla se i requisiti crescono.

### Ambienti, naming e scelta della Region

Separare **dev, staging e prod** in subscription distinte quando servono quote, budget e permessi separati; usare resource group per risorse che condividono davvero lifecycle e proprietario. Un nome leggibile può codificare applicazione, ambiente e Region; i tag `owner`, `environment` e `costCenter` aiutano inventario e spesa, ma vanno applicati in modo coerente e verificati con Policy se obbligatori. Il naming non crea isolamento.

La **Region** si sceglie in base a residenza e trattamento dei dati, latenza degli utenti, disponibilità di servizi/SKU e AZ, requisiti normativi e costo totale. Verificare anche dove transitano log, backup e repliche: la Region del resource group non determina da sola dove risiedono i dati delle sue risorse. Per identità, rete e costi applicativi vedere [sicurezza Azure](02-identity-security.md), [networking ed edge](03-networking-edge.md) e [observability e costi](07-observability-reliability-cost.md).

### Multi-region: requisiti, complessità e costi

Una seconda Region può rispondere a requisiti di continuità dopo un guasto regionale, residenza dei dati o latenza geografica. Prima fissare **Recovery Time Objective (RTO)**, tempo massimo di recupero, e **Recovery Point Objective (RPO)**, perdita temporale di dati tollerata; poi verificare replica, routing, consistenza, failover e restore con prove. Replicare può propagare errori e cancellazioni: replica e backup risolvono problemi diversi. La soluzione comporta capacità, traffico fra Region e operazioni aggiuntive; non introdurla senza requisiti che giustifichino questi costi. Per il modello di backup e ripristino vedere [sicurezza cloud](../../topics/security/41-infrastructure-cloud-security.md#backup-restore-e-resilienza).

## AWS vs Azure: corrispondenze e differenze

Le coppie seguenti indicano **ruoli architetturali simili**, non parità di API, scope o modello di costo. La [guida AWS](../aws/README.md) descrive i servizi nel loro contesto.

### Account, identità, rete, edge e compute

| Esigenza | AWS | Azure | Differenza da ricordare |
| --- | --- | --- | --- |
| Organizzazione | Organizations, account | Management group, subscription, tenant Entra | Il tenant Azure riguarda le identità; subscription e account AWS non sono confini identici. |
| Accessi | IAM e policy | Entra ID, Azure RBAC e Policy | RBAC concede azioni a scope; Policy governa conformità/stato, non concede accessi. |
| Rete | VPC | Virtual Network (VNet) | Confrontare scope, subnet e servizi connettivi specifici, non solo il nome. |
| DNS ed edge | Route 53, CloudFront | Azure DNS, Azure Front Door | Servizi globali con routing, caching e protezioni configurati in modo diverso. |
| Compute | EC2, ECS/Fargate, Lambda | VM, Container Apps/AKS, Functions | Responsabilità, scaling e limiti cambiano per ciascuna scelta. |

### Storage, database, observability e IaC

| Esigenza | AWS | Azure | Differenza da ricordare |
| --- | --- | --- | --- |
| Storage | S3, EBS, EFS | Blob Storage, managed disks, Azure Files | Object, block e file sono categorie simili; accesso e pubblicazione differiscono. |
| Dati | RDS/Aurora, DynamoDB | Azure SQL/PostgreSQL, Cosmos DB | Scegliere per modello dati, query, consistenza e costo; DynamoDB e Cosmos DB non hanno API equivalenti. |
| Osservabilità | CloudWatch, CloudTrail | Azure Monitor, Activity Log | L'Activity Log copre operazioni del control plane; i log applicativi richiedono strumenti e configurazione propri. |
| Infrastructure as Code (IaC) | CloudFormation, CDK; Terraform | ARM/Bicep; Terraform | Artefatti, state, review e integrazione provider richiedono workflow distinti. |

Per decisioni concrete consultare [storage e database](05-storage-databases.md), [observability](07-observability-reliability-cost.md), [strumenti Azure](09-ecosystem-tools.md) e [Terraform](../../topics/devops/34-terraform.md).
