# Observability, affidabilità e costi AWS

Su Amazon Web Services (AWS), **observability** collega metriche, log e trace al comportamento di un workload; **affidabilità** e **controllo dei costi** richiedono segnali, procedure di recupero e misure della spesa effettiva. Un servizio gestito non elimina queste responsabilità del team.

## Indice

- [Segnali e diagnosi](#segnali-e-diagnosi)
- [Affidabilità operativa](#affidabilità-operativa)
- [Costi e ottimizzazione](#costi-e-ottimizzazione)

## Segnali e diagnosi

### CloudWatch: metriche, log, dashboard e alarm

**Amazon CloudWatch** raccoglie metriche dei servizi AWS e metriche applicative pubblicate dal team; **CloudWatch Logs** conserva eventi in log group e log stream. Una metrica è una serie temporale adatta a soglie e trend; un log descrive un evento con contesto. Un contatore `5xx` indica il sintomo, mentre il log della richiesta può aiutare a trovare la causa. Per le differenze generali tra i segnali vedi [Observability](../../topics/engineering/15-architecture-devops.md#observability).

| Strumento | Uso operativo | Limite da ricordare |
| --- | --- | --- |
| Metriche | Misurare errori, latenza, saturazione e domanda nel tempo, incluse metriche custom. | Una metrica aggregata non spiega da sola quale richiesta è fallita. |
| CloudWatch Logs | Cercare errori e contesto nei log inviati da applicazioni e servizi. | Senza una retention scelta, i log group possono conservare i dati indefinitamente, con costo crescente. |
| Dashboard | Mostrare insieme metriche e stati degli alarm per una vista del servizio. | Non invia da sola un avviso né sostituisce una procedura di risposta. |
| Alarm | Valutare una metrica o espressione su periodi definiti e notificare o attivare un'azione al cambio di stato. | Soglie e dati mancanti vanno configurati; un alarm rumoroso o privo di destinatario serve poco. |

Per la TodoList, osservare errori e latenza dell'Application Load Balancer (ALB), target non sani, errori del servizio applicativo e throttling del database. Collegare ogni alarm a un owner e a una prima azione: un picco di `5xx` richiede verifica di target e log, mentre code in crescita richiedono controllo dei consumer e dell'età dei messaggi. Non usare il solo utilizzo della CPU (Central Processing Unit) come indicatore di esperienza utente. Limitare cardinalità delle metriche custom, dati sensibili nei log e retention in base a diagnosi, privacy e costo.

### Tracing con X-Ray; CloudTrail per audit

Un **trace distribuito** segue una richiesta attraverso componenti e servizi, con span che mostrano durata ed errori dei passaggi. **AWS X-Ray** permette di esaminare trace e dipendenze; l'applicazione deve propagare il contesto e strumentare il percorso, altrimenti il trace resta incompleto. Per nuova strumentazione AWS raccomanda **OpenTelemetry (OTel)**, esportabile verso X-Ray/CloudWatch; i Software Development Kit (SDK) e il daemon X-Ray sono in *maintenance mode* dal 25 febbraio 2026, quindi non sono la scelta predefinita per nuovo codice. [Migrazione AWS verso OpenTelemetry](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html).

**AWS CloudTrail** registra attività delle API (Application Programming Interface) AWS: chi ha chiamato un'operazione, quando e su quale risorsa, secondo il tipo di evento configurato. La *Event history* mostra i management event recenti; per conservazione continuativa o data event occorrono un trail o un event data store configurati. CloudTrail aiuta a indagare una modifica a una policy o a un database, ma non è l'access log HTTP (Hypertext Transfer Protocol) della TodoList e non sostituisce il trace di una richiesta applicativa. Per l'audit e le autorizzazioni vedi [Identity and Access Management (IAM)](02-iam-security.md#cloudtrail-config-guardduty-e-security-hub).

## Affidabilità operativa

### Health check, incident response e rollback

Un **health check** rileva se un target può ricevere traffico; deve distinguere un processo avviato da una funzione applicativa davvero pronta, senza rendere ogni dipendenza transitoria motivo per rimuovere tutti i target. L'ALB può smettere di instradare verso target unhealthy e il service Amazon Elastic Container Service (ECS) può sostituire task secondo la configurazione; questi meccanismi non correggono una regressione logica o dati errati. Vedi [compute e deployment AWS](04-compute-containers.md#deployment-scaling-portabilità-e-costo-operativo).

Per un incidente: rilevare l'impatto con metriche e alarm, assegnare un responsabile, correlare deploy e log, mitigare il traffico o la release difettosa, poi verificare il recupero e registrare la causa. Un rollback di image o funzione ripristina il codice precedente, ma può fallire se una migrazione ha reso lo schema incompatibile; preferire modifiche dati compatibili tra versioni e provare il ritorno alla release precedente. Un allarme deve indicare sintomo, gravità, owner e runbook, non solo un numero fuori soglia. Per pipeline e release generiche vedi [Continuous Integration/Continuous Delivery (CI/CD)](../../topics/engineering/15-architecture-devops.md#pipeline-e-rilascio).

### AWS Backup, restore, RPO/RTO e Multi-AZ vs Multi-Region

**AWS Backup** centralizza piani, retention e monitoraggio dei backup per risorse supportate; le funzionalità disponibili, inclusa la copia cross-Region, dipendono dal servizio protetto. Un *recovery point* è una copia ripristinabile, non una conferma che l'applicazione tornerà operativa. Configurare backup e permessi, eseguire restore periodici in ambiente isolato e verificare integrità, collegamenti applicativi e tempo per riaprire il traffico. AWS Backup offre anche restore testing automatizzato, da integrare con verifiche applicative. Per le differenze tra snapshot, replica e restore dei dati vedi [storage e database AWS](05-storage-databases.md#backup-restore-replica-rpo-e-rto).

**Recovery Point Objective (RPO)** è la massima perdita temporale di dati tollerata; **Recovery Time Objective (RTO)** è il tempo massimo per riprendere il servizio. In una prova, misurare l'RPO tra l'ultimo dato recuperabile e il guasto, e l'RTO dal guasto alla ripresa verificata, includendo DNS (Domain Name System), permessi, configurazione e dipendenze. La frequenza dei backup da sola non dimostra l'RTO.

| Strategia | Riduce soprattutto | Limite |
| --- | --- | --- |
| Multi-AZ | Impatto di un guasto locale entro una Region, se compute e dati supportano il failover. | Non ripristina un dato cancellato o una configurazione errata. |
| Backup e restore | Perdita/corruzione dei dati entro la retention disponibile. | Richiede tempo e una procedura di riattivazione provata. |
| Multi-Region | Impatto di un guasto regionale, se replica, routing e failover sono progettati e testati. | Aggiunge costi, latenza e problemi di consistenza; duplicare risorse non attiva da solo il failover. |

Scegliere la strategia dai requisiti RPO/RTO e dal *failure domain*, non dalla sola presenza di copie. Per i confini AWS e i trade-off architetturali vedi [Well-Architected](01-architecture-well-architected.md#backup-disaster-recovery-multi-account-e-multi-region).

## Costi e ottimizzazione

### Billing, Cost Explorer, Budgets, tag e Pricing Calculator

| Strumento | Decisione che supporta | Limite |
| --- | --- | --- |
| **AWS Billing** | Consultare addebiti correnti stimati e fatture dei periodi chiusi. | Il periodo aperto non è ancora una fattura definitiva. |
| **Cost Explorer** | Analizzare spesa e utilizzo storici per servizio, account o tag e costruire forecast. | Il forecast usa dati precedenti e può differire dalla spesa finale. |
| **AWS Budgets** | Definire soglie su costo/uso e notifiche su spesa effettiva o prevista. | I dati di billing e gli alert possono arrivare in ritardo: non sono un blocco immediato della spesa. |
| **Cost allocation tag** | Attribuire spesa a workload, ambiente o team. | I tag utente vanno applicati e attivati per comparire nei report di costo. |
| **AWS Pricing Calculator** | Stimare una configurazione prima del deploy, con ipotesi su uso e prezzi. | Stima solo ciò che è stato modellato; non misura il consumo reale. |

Per la TodoList, assegnare un owner del budget e tag coerenti a risorse attribuibili; confrontare mensilmente stima, Cost Explorer e Billing, analizzando gli scostamenti. Budget e forecast supportano una decisione, mentre la responsabilità di spegnere risorse inutilizzate, correggere configurazioni e valutare il costo complessivo resta al team. Non fissare prezzi o quote statiche: variano con Region, modalità di acquisto e uso.

### Data transfer, NAT, log, rightsizing e commitment pricing

Il **costo totale del workload** include capacità compute, storage e richieste database, data transfer, rete e osservabilità. Un Network Address Translation (NAT) Gateway comporta costo per tempo di disponibilità e dati elaborati; traffico tra Availability Zone (AZ), verso Internet o altri servizi può avere voci distinte. Log molto verbosi e retention illimitata aumentano ingestione, storage e query. Stimare anche load balancer, backup e funzionalità di sicurezza: ottimizzare una singola istanza può spostare il costo altrove. Per endpoint e percorsi di rete vedi [Virtual Private Cloud (VPC) AWS](03-vpc-networking-edge.md#internet-gateway-nat-gateway-e-vpc-endpoint).

- **Rightsizing:** misurare utilizzo, picchi e latenza prima di ridurre CPU, memoria o storage; risparmiare capacità a scapito dell'affidabilità può aumentare errori e lavoro operativo.
- **Autoscaling:** adeguare il numero di task/istanze alla domanda con soglie e tempi di reazione; non elimina costi minimi né sostituisce capacity planning e health check.
- **Commitment pricing:** Savings Plans o altri impegni possono ridurre il costo di consumo idoneo e prevedibile; impegnarsi su capacità sbagliata lascia spesa inutilizzata. Vedi [opzioni compute](04-compute-containers.md#auto-scaling-health-check-e-opzioni-di-acquisto).
- **Retention e Sustainability:** conservare log e backup per il tempo richiesto, ridurre risorse inattive e misurare l'effetto sul carico. Minore spesa o minori risorse possono aiutare la sostenibilità, ma vanno bilanciati con performance, resilienza e obblighi di conservazione; vedi il [pilastro Sustainability](01-architecture-well-architected.md#performance-efficiency-cost-optimization-e-sustainability).
