# Storage e database AWS

Amazon Web Services (AWS) offre storage gestito per oggetti, blocchi e file, oltre a database relazionali e non relazionali. La scelta dipende dalle operazioni sui dati, dai requisiti di disponibilità e recupero e dal costo del carico reale.

## Indice

- [Storage AWS](#storage-aws)
- [Database gestiti](#database-gestiti)
- [Dati, recovery e alternative](#dati-recovery-e-alternative)

## Storage AWS

### S3 vs EBS vs EFS: oggetti, blocchi e file

| Servizio | Modello e accesso | Persistenza e disponibilità | Quando sceglierlo |
| --- | --- | --- | --- |
| Amazon Simple Storage Service (S3) | Oggetti in bucket, letti e scritti tramite API; nessun filesystem montato direttamente. | Oggetti indipendenti dal compute; le storage class hanno disponibilità e tempi di recupero diversi. | Asset statici, upload, export e backup. |
| Amazon Elastic Block Store (EBS) | Volume a blocchi collegato a un'istanza Amazon Elastic Compute Cloud (EC2), normalmente usato come disco. | Volume legato a una Availability Zone (AZ); può sopravvivere all'istanza secondo la configurazione di eliminazione. Snapshot ripristinabili anche in un'altra AZ. | Disco di sistema o dati di un'applicazione che richiede accesso a blocchi. |
| Amazon Elastic File System (EFS) | Filesystem condiviso tramite Network File System (NFS). | La modalità Regional distribuisce i dati tra AZ; la modalità One Zone li conserva in una sola AZ. | File condivisi da più istanze o container che richiedono semantica da filesystem. |

**Scelta:** S3 è adatto a oggetti interi e accesso via API, EBS a un volume per workload in una AZ, EFS a file condivisi. Durability (probabilità di conservare i dati) e availability (possibilità di accedervi in un dato momento) sono proprietà diverse; configurazione, classe e modalità incidono su entrambe. S3, EBS ed EFS conservano dati, ma non offrono da soli indici, query, transazioni e vincoli di un motore di database.

### S3 bucket policy, storage class e lifecycle

- **Bucket policy:** policy basata sulle risorse che specifica principal, azioni, risorse e condizioni. Un'autorizzazione di Identity and Access Management (IAM) da sola può non bastare se una bucket policy nega l'accesso; applicare least privilege e mantenere Block Public Access salvo necessità esplicita. Per gli oggetti, la risorsa della policy usa l'Amazon Resource Name (ARN) degli oggetti, distinto da quello del bucket. Vedi [IAM e sicurezza AWS](02-iam-security.md).
- **Storage class:** Standard per accessi frequenti; classi Infrequent Access e di archivio per pattern diversi. Valutare prezzo dello storage, costi e latenza di recupero, durata minima di conservazione e resilienza richiesta: la classe più economica per GB può costare di più sul workload complessivo.
- **Lifecycle:** regole che spostano oggetti tra classi o li eliminano dopo un periodo, anche considerando le versioni. Il versioning può recuperare versioni precedenti o cancellazioni accidentali, ma aumenta lo storage e non sostituisce un backup indipendente.

## Database gestiti

### RDS e Aurora: relazionale, Multi-AZ e read replica

Amazon Relational Database Service (RDS) gestisce provisioning, patching e backup di motori relazionali; Amazon Aurora è un motore relazionale gestito compatibile con MySQL o PostgreSQL, con storage distribuito e istanze writer/reader. Entrambi sono adatti a Structured Query Language (SQL), join e vincoli relazionali; per il modello dati vedi [MySQL](../../topics/databases/17-mysql.md).

| Meccanismo | Scopo | Cosa non garantisce |
| --- | --- | --- |
| RDS Multi-AZ DB instance | Standby sincrona in un'altra AZ e failover per disponibilità. | La standby di questa configurazione non serve query di lettura. |
| RDS Multi-AZ DB cluster | Un writer e due standby leggibili in AZ diverse, con failover e capacità di lettura. | Non sostituisce backup o gestione degli errori applicativi. |
| Read replica RDS | Scalare le letture tramite replica asincrona. | Può avere lag; non fornisce il failover automatico di Multi-AZ. |
| Aurora reader | Scalare le letture sullo storage condiviso del cluster; può essere promosso automaticamente se il writer fallisce. | Può avere lag e non sostituisce un backup. |
| Backup / snapshot | Ripristinare dati o uno stato precedente, secondo retention e servizio. | Non serve traffico live e richiede tempo per il restore. |

Aurora separa il cluster storage dalle istanze di calcolo e offre un writer endpoint e reader endpoint; distinguere quindi replica dei dati, capacità di lettura e recupero da errori logici. Multi-AZ protegge da alcuni guasti infrastrutturali, ma replica anche modifiche o cancellazioni errate: serve una strategia di backup.

### DynamoDB: access pattern e consistenza

Amazon DynamoDB è un database gestito key-value e document. Le query si progettano a partire dagli **access pattern**: una `Query` richiede la partition key e può usare condizioni sulla sort key; un indice secondario abilita altri percorsi di accesso. `Scan` legge la tabella e non è il percorso ordinario per elencare dati applicativi. Una partition key con traffico concentrato può creare una hot partition e throttling.

Per una TodoList multiutente, `userId` come partition key e `todoId` come sort key permettono di elencare i todo dell'utente con `Query` e accedere a un todo per chiave. L'identità deve provenire da una sessione verificata, non da un `userId` arbitrario del client. Con una sola lista condivisa la stessa chiave può concentrare il carico; progettare chiavi e indici in base a volume e query effettivi.

Le letture sono **eventually consistent** per default. Le letture fortemente consistenti sono disponibili su tabella e local secondary index (LSI), mentre una global secondary index (GSI) offre letture eventualmente consistenti. Le global tables hanno modalità di consistenza multi-Region distinte: non assumere che una lettura forte locale risolva automaticamente ogni requisito tra Region. DynamoDB supporta conditional write e transazioni ACID (atomicità, consistenza, isolamento e durabilità) tra più item; queste capacità vanno usate dove l'invariante applicativa lo richiede, tenendo conto di costo e limiti.

### RDS/Aurora vs DynamoDB: scelta e limiti

| Criterio | RDS / Aurora | DynamoDB |
| --- | --- | --- |
| Query e modello | Schema relazionale, SQL, join e query flessibili. | Chiavi e indici progettati per access pattern noti; niente join SQL tra tabelle. |
| Transazioni | Transazioni SQL e vincoli relazionali familiari. | Transazioni multi-item disponibili, ma modellazione e limiti diversi dal relazionale. |
| Scaling | Dimensionare compute/storage; reader per letture, con gestione di connessioni e capacità. | Capacità on-demand o provisioned, scaling gestito; chiavi sbilanciate e accessi inefficienti restano problemi applicativi. |
| Operatività e costo | Patching e backup gestiti, ma istanze, storage e repliche incidono sul costo anche con poco traffico. | Nessun server da gestire; costo legato a capacità o richieste, storage, indici e funzionalità abilitate. |

Scegliere RDS/Aurora se servono relazioni, join o query evolutive; DynamoDB se accessi per chiave e indici sono ben definiti e il carico richiede un modello distribuito gestito. Per la TodoList, il relazionale rende semplici query trasversali e vincoli, mentre DynamoDB funziona bene se la lista per utente è il percorso dominante. Valutare latenza, consistenza, limiti di transazione e costo con il workload atteso, non con una preferenza generale per SQL o NoSQL.

## Dati, recovery e alternative

### Backup, restore, replica, RPO e RTO

**Recovery Point Objective (RPO)** è l'intervallo massimo di perdita di dati accettabile; **Recovery Time Objective (RTO)** è il tempo massimo per riprendere il servizio. Sono obiettivi da misurare con prove di restore, non proprietà garantite dalla sola attivazione di una feature.

- **RDS/Aurora:** backup automatici e snapshot permettono il ripristino; il point-in-time restore (PITR), entro la retention configurata, crea una nuova risorsa da riconnettere e verificare. Multi-AZ e read replica rispondono a esigenze diverse dal ripristino di un dato cancellato per errore.
- **DynamoDB:** PITR va abilitato; ripristina una tabella indipendente entro la finestra disponibile. Le global tables replicano tra Region, ma una replica propaga anche modifiche indesiderate: pianificare backup separati.
- **Storage:** snapshot EBS, versioning/replication S3 e backup EFS proteggono scenari differenti. Uno snapshot ha un punto di recupero; una replica migliora disponibilità o località, ma non offre automaticamente isolamento da cancellazioni o corruzione. AWS Backup può centralizzare policy di protezione per i servizi supportati.

Durante una prova verificare integrità, permessi, applicazione dei cambiamenti successivi e tempo necessario a riattivare il traffico. Recovery tra AZ e tra Region hanno costi e complessità diversi.

### ElastiCache, cache e migrazione

Amazon ElastiCache offre cache gestite compatibili con Valkey, Redis OSS e Memcached. Può ridurre la latenza e le letture sul database per dati ricostruibili, ma invalidazione, scadenza, disponibilità e costo della cache vanno progettati: in genere il database rimane la fonte autorevole. Per modelli e strutture dati vedi [Redis](../../topics/databases/25-redis.md).

AWS Database Migration Service (DMS) aiuta a migrare o replicare dati tra sorgenti e destinazioni supportate: non sostituisce la verifica di schema, compatibilità, consistenza e cutover. Per analisi su dati in S3, Amazon Athena può eseguire query senza trasformare S3 in un database transazionale; va scelto per l'analisi, non come backend delle richieste CRUD.
