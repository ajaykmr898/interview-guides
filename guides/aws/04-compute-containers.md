# Compute e container AWS

Su Amazon Web Services (AWS), il **compute** è la capacità su cui eseguire applicazioni: istanze virtuali, container orchestrati o funzioni invocate da eventi. La scelta dipende da durata e forma del carico, controllo richiesto sull'ambiente, responsabilità operative, disponibilità e costo; per immagini e isolamento dei container vedere [Docker](../../topics/devops/32-docker.md).

## Indice

- [EC2 e capacità](#ec2-e-capacità)
- [Container gestiti](#container-gestiti)
- [Scelta del compute](#scelta-del-compute)

## EC2 e capacità

### Istanze, Amazon Machine Image e ciclo di vita

**Amazon Elastic Compute Cloud (EC2)** fornisce istanze virtuali con capacità della **CPU (Central Processing Unit)**, memoria, rete e storage selezionate dal cliente. Offre controllo su sistema operativo e processi, ma lascia al team patch, configurazione, runtime e applicazione secondo il [modello di responsabilità condivisa](01-architecture-well-architected.md#modello-aws-e-confini).

Un'**Amazon Machine Image (AMI)** è l'immagine di partenza, con software necessario all'avvio e mappatura dei volumi; il tipo di istanza determina la capacità hardware. Un'AMI non è un backup continuo dei dati modificati dopo l'avvio. Il ciclo comune è `pending → running → stopping → stopped → pending → running`, oppure `running → shutting-down → terminated`: un'istanza terminata non si riavvia. Lo stop è disponibile per istanze supportate, in particolare con volume root Amazon Elastic Block Store (EBS); dati su *instance store* non sopravvivono allo stop. Anche quando il compute è fermo possono restare costi per volumi e altre risorse. [AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) e [stati EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html).

Usare EC2 quando servono controllo dell'host, software o dipendenze speciali, o un profilo di capacità che il team è pronto a gestire. Progettare istanze sostituibili: configurazione riproducibile, dati persistenti fuori dal disco effimero e processi che si arrestano correttamente. Per la scelta dello storage vedere [S3, EBS ed EFS](05-storage-databases.md).

### Auto Scaling, health check e opzioni di acquisto

Un **Auto Scaling group (ASG)** mantiene un numero desiderato di istanze EC2 entro limiti configurati; con policy di scaling può cambiare capacità secondo metriche e domanda. I controlli EC2 rilevano problemi dell'istanza; se abilitati, i controlli di Elastic Load Balancing possono segnalare anche target non sani e l'ASG sostituisce le istanze giudicate unhealthy. Il load balancer instrada verso target sani, ma **non sostituisce da solo** un'istanza né prova che tutte le operazioni applicative funzionino. Definire un health check rappresentativo, grace period e capacità in più Availability Zone (AZ). [Health check Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-health-checks.html).

| Modello | Quando ha senso | Limite |
| --- | --- | --- |
| **On-Demand** | Carico variabile o uso senza impegno di spesa di lungo periodo. | Pagamento d'uso senza sconto da commitment; il modello non garantisce da solo la disponibilità di capacità. |
| **Spot** | Job interrompibili, stateless o con checkpoint e retry, per esempio batch. | Capacità revocabile: non garantirla come unica base di un servizio che non tollera interruzioni. |
| **Savings Plans** | Uso di compute prevedibile che giustifica un impegno di spesa. | Scontano consumo idoneo; l'impegno resta anche se il carico cala. Non sono un meccanismo di disponibilità. |

Le famiglie **general purpose**, **compute optimized** e **memory optimized** cambiano il rapporto fra CPU, memoria e altre risorse: misurare il workload prima del rightsizing. Spot e On-Demand descrivono l'acquisto della capacità; la famiglia descrive l'hardware. [Tipi di istanza](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-type-specifications.html), [interruzioni Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html), [Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/).

## Container gestiti

### ECS task, service ed Elastic Container Registry

**Amazon Elastic Container Service (ECS)** orchestra container su capacità Fargate o EC2. Una **task definition** versionata descrive image, container, CPU/memoria, porte, log e ruoli; un **task** è un'esecuzione di quella definizione. Un **service** mantiene il *desired count*, sostituisce task non sani secondo la configurazione e può integrarli in un target group. I task isolati sono utili per un job finito; un service serve a mantenere attiva un'API (Application Programming Interface). Lo scaling del service in base al carico richiede policy e metriche: Fargate elimina la gestione dei nodi, non il dimensionamento dell'applicazione. [Task definition](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html) e [deployment ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html).

**Amazon Elastic Container Registry (ECR)** conserva e distribuisce image di container, con repository privati controllati da permessi AWS Identity and Access Management (IAM). Un flusso essenziale è `build → push in ECR → nuova task definition → aggiornamento service → health check`. Per un rilascio riproducibile riferirsi al digest dell'image, non affidarsi solo a un tag modificabile; nei task Fargate separare **task execution role**, usata da ECS per operazioni come pull e log, e **task role**, usata dal codice applicativo verso servizi AWS. ECR conserva l'artefatto, non esegue container. [ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) e [ruolo di esecuzione](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html).

### ECS vs EKS; Fargate vs capacità EC2

**Amazon Elastic Kubernetes Service (EKS)** è il servizio Kubernetes di AWS. In modalità standard AWS gestisce il *control plane*; la capacità dei workload può essere su nodi EC2 gestiti dal cliente, su Fargate o tramite modalità più gestite come EKS Auto Mode. EKS mantiene API e modello operativo Kubernetes, ma networking, upgrade dei workload, policy e add-on richiedono competenze e governance. Per Pod, scheduling e servizi vedere la [guida Kubernetes](../kubernetes/README.md).

| Decisione | Preferire quando | Responsabilità o limite principale |
| --- | --- | --- |
| **ECS** | Il team vuole orchestrazione AWS nativa per container senza adottare le API Kubernetes. | Task definition, deployment, rete, IAM e osservabilità restano da configurare. |
| **EKS** | Servono API Kubernetes, strumenti dell'ecosistema o coerenza con altri cluster. | Più componenti e complessità operativa; gestione dei nodi dipendente dalla modalità scelta. |
| **Fargate** | Si vuole eseguire task ECS o Pod EKS senza amministrare i nodi EC2. | Vincoli di risorse e integrazione da verificare; costo e dimensionamento per unità di workload. |
| **Capacità EC2** | Servono controllo sui nodi, tipi di istanza particolari o consolidamento di molti workload. | Patching, capacità residua, scaling e disponibilità dei nodi sono responsabilità operative maggiori. |

**ECS/EKS sono orchestratori; Fargate/EC2 sono modelli di capacità.** Fargate può eseguire task ECS e Pod EKS, ma le opzioni e i limiti non sono identici: per esempio EKS su Fargate non supporta DaemonSet e container privilegiati. ECS dispone anche di *Managed Instances*, che spostano ad AWS parte della gestione EC2; ciò non rende EC2 autogestito e Fargate equivalenti. [Scelta dei container AWS](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-container-service.html), [Fargate su ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [Fargate su EKS](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html).

## Scelta del compute

### EC2 vs ECS/Fargate vs Lambda

**AWS Lambda** esegue codice in risposta a invocazioni o eventi, senza che il team gestisca direttamente il ciclo di vita ordinario dei server. Il team resta responsabile di codice, dipendenze, configurazione, permessi, timeout, concorrenza e failure degli eventi. È adatta a lavoro delimitato o variabile; una API può usarla con API Gateway, ma deve rispettare limiti di esecuzione e latenza del percorso. Per trigger, retry e messaggistica vedere [serverless AWS](06-serverless-messaging.md).

| Scelta | Caso in cui partire | Trade-off da verificare |
| --- | --- | --- |
| **EC2** | Richiesta di controllo dell'host o runtime specializzato e team capace di operare le istanze. | Patching, capacity planning, rollout e sostituzione delle istanze virtuali. |
| **ECS + Fargate** | API containerizzata continuativa con deployment e scaling dei task, senza gestione dei nodi. | CPU/memoria prenotate, networking, avvio dei task e costo rispetto al carico reale. |
| **Lambda** | Elaborazione a eventi o richieste brevi/variabili con gestione minima dell'infrastruttura di esecuzione. | Timeout, concorrenza, cold start e integrazione con servizi invocanti; il costo dipende dal pattern d'uso. |

Esempio TodoList: una API Express o PHP con processo web sempre attivo può usare ECS/Fargate dietro un Application Load Balancer; un'elaborazione sporadica a evento può usare Lambda. EC2 resta appropriato se sono necessari controlli host non disponibili nel modello scelto. Nessuna opzione è universalmente più economica o più scalabile: confrontare traffico, picchi, durata, memoria, carico inattivo e costo operativo. [Guida AWS alla scelta del compute](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-compute-service.html).

### Deployment, scaling, portabilità e costo operativo

Per un **rolling deployment** ECS, una nuova revisione di task definition avvia task sostitutivi secondo le soglie di salute e capacità configurate; la disponibilità richiede spazio per avviare i nuovi task e un health check che rifletta l'applicazione. Separare image, configurazione e segreti, distribuire i task in più AZ e verificare la risposta reale prima del rollback o del completamento del rilascio. Se la nuova versione richiede migrazioni dati incompatibili, tornare alla vecchia image potrebbe non bastare. [Rolling deployment ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html); [rete e target](03-vpc-networking-edge.md#application-load-balancer-vs-network-load-balancer).

La **portabilità** del formato image non garantisce portabilità operativa: task definition ECS, policy IAM, logging e bilanciamento sono integrazioni AWS; EKS usa API Kubernetes ma dipende comunque da configurazione e servizi cloud. Il costo totale include capacità inutilizzata, image e registry, load balancer, rete/egress, log e lavoro del team. Per stima e monitoraggio vedere [costi AWS](07-observability-reliability-cost.md#costi-e-ottimizzazione).

Per **batch** finiti e parallelizzabili, AWS Batch può pianificare job su capacità ECS, EKS o Fargate; non serve introdurlo per una semplice API sempre attiva. Le istanze Spot possono ridurre il costo dei job che tollerano interruzioni, mentre On-Demand o capacità diversificata coprono requisiti più rigidi. Scegliere famiglia di istanze e impegni Savings Plans solo dopo misure del carico, senza assumere prezzi o quote statiche. [AWS Batch nella guida compute](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-compute-service.html).
