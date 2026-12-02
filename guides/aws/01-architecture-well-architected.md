# Fondamenti AWS e Well-Architected

**Definizione:** AWS (Amazon Web Services) offre risorse e servizi cloud con ambiti geografici e responsabilità operative differenti. Progettare un workload AWS significa scegliere confini di guasto, controlli, capacità e recupero in base ai requisiti; il Well-Architected Framework aiuta a valutare queste scelte lungo sei pilastri.

## Indice

- [Modello AWS e confini](#modello-aws-e-confini)
- [AWS Well-Architected Framework](#aws-well-architected-framework)
- [Decisioni architetturali](#decisioni-architetturali)

## Modello AWS e confini

### Cloud, account, Region, Availability Zone e servizi globali

Un **account AWS** delimita risorse, identità, fatturazione e molte policy; l'accesso fra account richiede autorizzazioni esplicite. Una **Region** è un'area geografica distinta in cui si creano la maggior parte delle risorse. Ogni Region contiene più **Availability Zone (AZ)**: ubicazioni isolate, ciascuna con uno o più data center, collegate da rete a bassa latenza. Separare componenti fra AZ riduce l'impatto di un guasto locale, ma non elimina i guasti applicativi o la dipendenza dalla Region. La [documentazione AWS sulle Region e AZ](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html) distingue anche risorse regionali e zonali.

| Ambito | Esempio | Implicazione di progetto |
| --- | --- | --- |
| Zonale | Un'istanza Amazon Elastic Compute Cloud (EC2) o un volume Amazon Elastic Block Store (EBS) collocato in una AZ. | Una seconda AZ richiede capacità e un percorso di failover, non solo un nome diverso. |
| Regionale | Una rete Amazon Virtual Private Cloud (VPC) o una tabella DynamoDB creata in una Region. | Verificare che ogni servizio e dato necessari siano nella Region scelta; la replica fra Region non è automatica per ogni risorsa. |
| Globale | AWS Identity and Access Management (IAM), Route 53 e CloudFront hanno ambito globale per funzioni o risorse rilevanti. | «Globale» non significa che ogni control plane, endpoint o dipendenza sia senza collocazione geografica. |

Scegliere la Region confrontando latenza degli utenti, residenza dei dati e vincoli normativi, disponibilità dei servizi e costo. Le AZ sono un *failure domain* fisico; l'account è soprattutto un confine amministrativo e di autorizzazione. Per CIDR, routing e DNS generici vedere [Networking](../../topics/networking/38-networking-fundamentals-protocols-troubleshooting.md); la configurazione AWS è nel [capitolo VPC](03-vpc-networking-edge.md).

### Shared Responsibility Model: AWS e cliente per servizio

Nell'**AWS Shared Responsibility Model**, AWS protegge l'infrastruttura **of the cloud** (strutture fisiche, hardware, rete e livelli gestiti del servizio); il cliente protegge ciò che configura e usa **in the cloud**: dati, identità, applicazione, accessi e controlli pertinenti. Il confine varia con il servizio; «managed» non significa che AWS autorizzi gli utenti dell'applicazione o decida quali dati salvare. La [spiegazione ufficiale](https://docs.aws.amazon.com/wellarchitected/latest/framework/sec-shared-responsibility.html) distingue servizi infrastrutturali, di piattaforma e più astratti.

| Scelta | AWS gestisce | Il cliente resta responsabile di |
| --- | --- | --- |
| **EC2** | Data center, host fisico e virtualizzazione. | Sistema operativo guest e patch, applicazione, dati, identità, configurazione di rete e Security Group. |
| **Amazon Elastic Container Service (ECS) su Fargate** | Infrastruttura di esecuzione e manutenzione dell'host delle task. | Image e dipendenze, codice, IAM della task, VPC/route/Security Group, dati e configurazione del workload. |
| **Amazon Relational Database Service (RDS)** | Infrastruttura, sistema operativo ed engine gestiti dal servizio. | Database e dati, configurazioni dell'engine esposte, utenti, permessi, rete e opzioni di backup/recupero scelte. |
| **DynamoDB / Amazon Simple Storage Service (S3)** | Infrastruttura, sistema operativo e piattaforma del servizio. | Dati e classificazione, policy di accesso, cifratura configurabile, retention e uso sicuro degli endpoint. |

Per ECS, la [guida AWS su Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-shared-model.html) separa esplicitamente sicurezza della capacità da image, IAM e rete del cliente. Una policy IAM troppo ampia o un bucket pubblico restano rischi del cliente anche se il servizio sottostante è gestito. Per policy e cifratura AWS vedere [IAM e sicurezza](02-iam-security.md), per controlli cloud generici [sicurezza di infrastruttura](../../topics/security/41-infrastructure-cloud-security.md).

## AWS Well-Architected Framework

L'**AWS Well-Architected Framework** è un insieme di domande e pratiche per valutare un workload, non una certificazione né una promessa di conformità automatica. I sei pilastri si applicano insieme: una decisione va collegata a un requisito osservabile, ai costi e ai rischi che introduce. L'[indice ufficiale Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html) conferma i pilastri e l'uso dei trade-off.

### Operational Excellence, Security e Reliability

| Pilastro | Scopo e domanda da colloquio | Trade-off concreto |
| --- | --- | --- |
| **Operational Excellence** | Operare, osservare e migliorare il workload: come rileviamo un deploy difettoso e torniamo a uno stato funzionante? | Pipeline, runbook e allarmi richiedono lavoro iniziale, ma riducono interventi manuali fragili. |
| **Security** | Proteggere dati, sistemi e accessi: chi può leggere i Todo e chi può modificare la tabella? | Policy più precise, audit e gestione dei segreti aggiungono manutenzione; i controlli necessari non vanno omessi per risparmiare. |
| **Reliability** | Svolgere la funzione attesa e recuperare dai guasti: cosa accade se una AZ o un componente non risponde? | Repliche e failover aumentano capacità e costo; occorre verificare che la dipendenza dati regga il guasto. |

**Reliability** non equivale alla sola disponibilità di un endpoint: una risposta rapida ma errata non soddisfa la funzione attesa. La sicurezza riguarda anche le autorizzazioni nell'applicazione, che non sono sostituite da IAM del workload.

### Performance Efficiency, Cost Optimization e Sustainability

| Pilastro | Scopo e domanda da colloquio | Trade-off concreto |
| --- | --- | --- |
| **Performance Efficiency** | Usare risorse adeguate mentre carico e tecnologia cambiano: quale latenza osserviamo al volume previsto? | Cache e capacità aggiuntiva possono ridurre la latenza, ma aumentare costo e rischio di dati non aggiornati. |
| **Cost Optimization** | Ottenere il valore richiesto evitando spesa inutile: quali componenti restano accesi o trasferiscono dati senza beneficio? | Ridurre capacità fissa o usare autoscaling può risparmiare, ma richiede misure e verifica delle prestazioni al picco. |
| **Sustainability** | Ridurre l'impatto ambientale del workload: quanta capacità o elaborazione è inutilizzata? | Risorse più piccole possono ridurre consumo, ma vanno misurate per non saturare il servizio. |

I pilastri non impongono la stessa architettura a tutti i prodotti. Per esempio, un ambiente di studio può privilegiare costo e semplicità, mentre una TodoList usata da clienti con obiettivi di disponibilità richiede evidenze più forti di monitoraggio e recupero. Non confrontare servizi sul solo prezzo unitario: includere traffico, operazioni e manutenzione nel costo totale.

## Decisioni architetturali

### Requisiti, failure domain, Multi-AZ e servizi gestiti

Partire da **scenari misurabili**, non dal nome di un servizio: per esempio, «con il carico concordato, il 95% delle creazioni di Todo risponde entro 500 ms» e «un guasto di una AZ non interrompe le letture oltre il tempo tollerato». Definire ambiente di prova, carico, finestra di misura e proprietario della verifica; il secondo obiettivo richiede anche dati e rete disponibili, non solo due task applicative. Per qualità e [decisioni architetturali](../../topics/roles/48-software-solution-architect.md#requisiti-architetturali-e-quality-attributes) vedere il capitolo canonico.

Un **failure domain** è l'insieme di risorse che può fallire per una stessa causa: processo, istanza, AZ, Region o dipendenza esterna. **Multi-AZ** distribuisce componenti entro una Region e richiede instradamento verso istanze sane e dati disponibili nelle AZ previste. **Scaling** aggiunge o rimuove capacità per il carico; non è da solo failover né ripristino dei dati. Un load balancer con più target può continuare a servire traffico dopo un guasto di task, ma se il database è un singolo punto di guasto il workload resta indisponibile.

Un servizio **gestito** è utile quando riduce patching e operazioni che il team non vuole mantenere; in cambio espone API, quote, configurazioni e modelli di costo specifici. Verificare sempre quali controlli e backup restano al cliente prima di sceglierlo. Per la scelta del compute vedere [EC2, ECS e Lambda](04-compute-containers.md), per i dati [storage e database](05-storage-databases.md).

### Backup, disaster recovery, multi-account e Multi-Region

**Alta disponibilità**, **backup** e **disaster recovery (DR)** rispondono a rischi diversi. Multi-AZ riduce l'impatto di un guasto locale; un backup con restore provato permette di tornare a un punto precedente dopo cancellazione o corruzione. Una replica può propagare anche una scrittura sbagliata. **RPO (Recovery Point Objective)** indica quanta perdita temporale di dati è tollerata; **RTO (Recovery Time Objective)** quanto tempo può richiedere il recupero. Il piano di DR deve dimostrare entrambi con prove, includendo configurazione e dipendenze, non solo copie dei dati. Per definizioni e prove di restore vedere [backup e resilienza](../../topics/security/41-infrastructure-cloud-security.md#backup-restore-e-resilienza).

Separare **sviluppo, test e produzione** in più account può limitare accessi e impatto di errori amministrativi; comporta però identità, logging, fatturazione e deployment fra account da governare. **AWS Organizations** raggruppa gli account e applica guardrail, per esempio tramite *service control policies* (SCP): le SCP limitano i permessi massimi dei principal negli account membri, **non concedono** accessi IAM. Vedi [IAM e governance](02-iam-security.md#audit-e-governance) e la [documentazione Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html).

**Multi-Region** può servire per requisiti di recupero da guasto regionale, residenza dei dati o latenza geografica che Multi-AZ non soddisfa. Replica, instradamento, consistenza, test di failover e costi crescono: una dipendenza sincrona tra Region può persino ridurre la resilienza. Scegliere la strategia dai requisiti RPO/RTO e provare il failover; non assumere che duplicare risorse in un'altra Region attivi automaticamente la continuità del servizio.
