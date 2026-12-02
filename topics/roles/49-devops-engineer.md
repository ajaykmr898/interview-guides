# DevOps Engineer

**Definizione:** DevOps è un insieme di pratiche e una cultura in cui sviluppo e operazioni collaborano sulla delivery e sull'esercizio del software. Il **DevOps Engineer** è un job title aziendale: di solito facilita automazione, ambienti e feedback operativo, ma non assume da solo tutta la responsabilità del servizio.

## Indice

- [Mandato e confini](#mandato-e-confini)
- [Delivery e infrastruttura](#delivery-e-infrastruttura)
- [Operatività, competenze e collaborazione](#operatività-competenze-e-collaborazione)
- [TodoList e trade-off da colloquio](#todolist-e-trade-off-da-colloquio)

## Mandato e confini

### Cultura DevOps, responsabilità condivise e decisioni

L'obiettivo è ridurre il tempo fra modifica e feedback mantenendo il servizio affidabile: Developers, operations e sicurezza condividono informazioni, controlli e risposta ai guasti. Il ruolo può curare la piattaforma di delivery, ma chi sviluppa resta coinvolto in test, diagnosi e correzione del proprio software. Per il contesto del [ciclo di vita](../engineering/46-software-development-lifecycle.md#quality-assurance-vs-quality-control-cicd-devops-e-devsecops) e delle pratiche [DevOps](../engineering/15-architecture-devops.md#pipeline-e-rilascio) vedi i capitoli canonici.

L'**ownership** va esplicitata: chi modifica la pipeline, chi approva un deployment, chi risponde agli alert e chi può fermare un rilascio. Il DevOps Engineer può proporre standard e avere autorità su ambienti o pipeline entro policy concordate; Product Owner e stakeholder decidono valore e tempi di rilascio, mentre Developers e operations contribuiscono alla valutazione del rischio. Un gate automatico applica una regola, non sostituisce una decisione sulla sicurezza residua.

### DevOps Engineer vs SRE vs Platform Engineer

| Focus frequente | Responsabilità tipica | Limite da chiarire |
| --- | --- | --- |
| **DevOps Engineer** | Migliora flusso di delivery, automazione e collaborazione fra sviluppo ed esercizio. | Quali pipeline, ambienti e servizi può cambiare? |
| **Site Reliability Engineer (SRE)** | Applica ingegneria all'affidabilità del servizio, con obiettivi e feedback operativo. | Quali servizi, obiettivi e turni di risposta sono assegnati? |
| **Platform Engineer** | Offre capacità riusabili e self-service come prodotto per i team interni. | Chi usa la piattaforma e chi ne mantiene contratti e supporto? |

I confini possono sovrapporsi e i titoli non garantiscono uno stack. Per SRE, **SLI** (*Service Level Indicator*) misura un comportamento del servizio e **SLO** (*Service Level Objective*) ne definisce l'obiettivo; un *error budget* aiuta a discutere il compromesso tra affidabilità e velocità dei cambiamenti, senza imporre automaticamente una policy di blocco. Per Platform Engineering, la [CNCF](https://tag-app-delivery.cncf.io/wgs/platforms/glossary/) descrive la piattaforma come capacità, documentazione e strumenti per gli utenti interni; la [guida SRE di Google](https://sre.google/workbook/error-budget-policy/) illustra l'uso degli error budget. Sono modelli di lavoro, non definizioni universali dei job title.

## Delivery e infrastruttura

### Git, CI/CD, test automatici e deployment

**Git** rende tracciabili modifiche e review; una pipeline di **Continuous Integration (CI)** integra spesso il codice e verifica build, analisi e test automatici. **Continuous Delivery (CD)** mantiene un artefatto pronto a un rilascio controllato; **Continuous Deployment** automatizza anche il deployment dopo i gate. Il ruolo concorda con i Developers quali controlli bloccano la promozione, quali evidenze conservare e come ottenere feedback rapido: test lenti o instabili possono rendere il gate poco utile. Per fasi e strumenti vedi [pipeline CI/CD](../devops/33-jenkins-circleci.md#trigger-build-test-artefatti-e-deploy) e [strategie di test](../engineering/44-tdd-bdd-testing-strategies.md).

Il deployment deve identificare versione, configurazione, migrazioni e verifica post-rilascio. Un **rollback** può ripristinare il codice precedente o interrompere un rollout; non annulla automaticamente scritture, effetti esterni o migrazioni di schema. Preparare cambiamenti compatibili fra versioni e provare il recupero prima di servirsene durante un incidente. Il DevOps Engineer automatizza il percorso e rende visibili i rischi; la decisione di procedere e il supporto operativo seguono le responsabilità concordate.

### Linux, networking, scripting e automazione

Conoscere [Linux](../linux/29-linux-fundamentals.md), processi, permessi, servizi e log permette di diagnosticare l'ambiente; [networking](../networking/38-networking-fundamentals-protocols-troubleshooting.md) serve a distinguere guasti di DNS, routing, connessione e applicazione. Lo **scripting** automatizza attività ripetitive, con input controllati, error handling e output leggibile; non ogni attività richiede una nuova piattaforma. Prima di automatizzare un intervento rischioso, definirne precondizioni, idempotenza quando applicabile, verifica e percorso di recupero. Per sintassi e comandi vedi [Bash](../linux/30-bash-commands-scripting.md).

### Docker, Kubernetes, cloud e Infrastructure as Code

I [container Docker](../devops/32-docker.md) rendono distribuibile un artefatto con dipendenze dichiarate; [Kubernetes](../../guides/kubernetes/README.md) può orchestrare rollout, risorse e recupero dei workload quando la complessità lo giustifica. Il **cloud** offre risorse e servizi gestiti, ma richiede scelte su accessi, rete, costi e responsabilità condivisa. **Infrastructure as Code (IaC)** descrive infrastruttura in file versionati e sottoposti a review; [Terraform](../devops/34-terraform.md) ne è un esempio, mentre [Ansible](../devops/35-ansible.md) è utile per configurazione e automazione. Il ruolo sceglie in base a vincoli e capacità del team, non alla presenza di un tool nel curriculum.

La stessa pipeline non garantisce ambienti equivalenti: configurazione, dati, permessi e risorse reali possono differire. Conservare piani e artefatti tracciabili, verificare gli effetti dopo l'applicazione e limitare i privilegi di pipeline e workload.

## Operatività, competenze e collaborazione

### Monitoring, log, metriche, tracing e alerting

Il **monitoring** controlla segnali attesi e soglie; l'**observability** aiuta a investigare stati non previsti tramite **log** di eventi, **metriche** aggregate e **tracing** del percorso di una richiesta. Nessun segnale, da solo, spiega ogni guasto. Correlare versione e orario del rilascio agli errori evita di attribuire ogni anomalia all'ultima modifica; per pipeline di raccolta e dashboard vedi [Elastic Stack](../observability/28-elastic-stack-observability.md), senza legare il ruolo a quel prodotto.

Un **alert** deve descrivere un sintomo o rischio significativo, avere un destinatario e indicare la prima verifica; soglie troppo sensibili producono rumore, troppo permissive ritardano la risposta. Per la TodoList sono utili disponibilità di `GET /todos`, tasso di errori delle richieste, latenza e stato della connessione al database. Log e trace non devono contenere credenziali o dati personali non necessari.

### Affidabilità, incidenti, recovery, secrets e sicurezza

L'**incident response** coordina rilevazione, triage, contenimento, comunicazione, recupero e apprendimento; un runbook indica controlli e contatti, ma non sostituisce il giudizio durante un guasto. Assegnare on-call, escalation e responsabilità di comunicazione in anticipo. Per perdita di dati servono backup e restore provati: **RPO** (*Recovery Point Objective*) è la perdita temporale massima tollerata, **RTO** (*Recovery Time Objective*) il tempo massimo di ripristino. Un rollback applicativo non sostituisce il restore del database. Vedi [sicurezza di infrastruttura](../security/41-infrastructure-cloud-security.md#backup-restore-e-resilienza) per i controlli di recupero.

**Secrets** come token e credenziali vanno distribuiti tramite un gestore dedicato, con permessi minimi, rotazione e revoca; non in repository, image o log. Il DevOps Engineer collabora con sicurezza per accessi, hardening, vulnerabilità e audit, e con Developers per evitare che la pipeline pubblichi artefatti non verificati. La sicurezza è una responsabilità condivisa lungo il percorso, non un gate finale sufficiente da solo.

### Attività, hard e soft skills, strumenti e deliverable

Una giornata può includere review di una pipeline, diagnosi di un alert, supporto a un deployment, verifica del tempo di feedback dei test e aggiornamento di un runbook. Nel progetto può progettare ambienti e permessi, provare un ripristino o rimuovere un passaggio manuale fragile.

| Area | Competenze e risultati attesi |
| --- | --- |
| **Hard skills** | Git, scripting, sistemi e rete, test e build, deployment, IaC, observability, gestione degli accessi e diagnosi dei guasti. |
| **Dominio** | Capire flussi utente, dati critici, vincoli di rilascio e conseguenze di un'interruzione; coinvolgere chi conosce le regole del prodotto. |
| **Soft skills** | Collaborazione sotto pressione, comunicazione di rischio e stato, documentazione chiara, ascolto dei team e facilitazione di un post-incident review senza colpe. |

Strumenti tipici sono repository, CI, registry, gestore dei secrets, console cloud e dashboard: il criterio è il problema risolto, non il numero di prodotti usati. Deliverable utili: pipeline versionata, definizione di ambienti e accessi, checklist di rilascio, dashboard e alert con owner, runbook e resoconto di incidente con azioni verificabili.

### Interazioni, Waterfall vs Agile/Scrum e progressione Junior–Expert

Con [Developers](51-scrum-developers.md) definisce build, test e diagnosi; con [Architect](48-software-solution-architect.md) discute deployment e resilienza; con sicurezza controlla identità e rischio; con operations concorda on-call e recupero. In **Waterfall** gli handoff possono concentrare collaudo e operazioni verso la fine: occorre rendere visibili presto i vincoli di esercizio. In **Agile/Scrum** delivery e segnali operativi alimentano ogni Increment; «DevOps Engineer» resta un job title, non un'accountability della [Scrum Guide](https://scrumguides.org/scrum-guide.html).

| Livello indicativo | Autonomia e impatto |
| --- | --- |
| Junior | Aggiorna pipeline e runbook circoscritti con review; riconosce quando escalare un problema di produzione. |
| Mid | Gestisce un percorso di delivery e gli alert di un servizio con il team, prova procedure di recovery. |
| Senior | Coordina cambiamenti fra servizi e team, riduce rischi operativi ricorrenti e guida la risposta tecnica agli incidenti. |
| Expert | Disegna capacità e governance riusabili, misura l'impatto su delivery e affidabilità e sviluppa autonomia negli altri team. |

Sono aspettative professionali contestuali, non livelli prescritti da DevOps o Scrum.

## TodoList e trade-off da colloquio

### Delivery e operazioni della TodoList Angular e Node.js

La TodoList [Angular](../../guides/angular/14-todolist-end-to-end.md) consuma l'API [Node.js/Express](../../guides/express/07-todolist-end-to-end.md), che persiste i Todo. Un artefatto concreto del ruolo è la **checklist di pipeline e rilascio** concordata con Developers e operations:

| Passo | Gate o evidenza | Responsabilità condivisa |
| --- | --- | --- |
| Modifica | Commit e review del codice, della configurazione e delle migrazioni. | Developers verificano comportamento; DevOps Engineer verifica il percorso di delivery. |
| CI | Installazione riproducibile, test Angular e API, test del contratto e build degli artefatti. | Team definisce test significativi; un fallimento blocca la promozione. |
| Promozione | Stessa versione degli artefatti fra ambienti; credenziali fornite dal secret manager. | Operations e sicurezza verificano accessi e configurazione. |
| Deployment | Distribuzione graduale se supportata; verifica di health e del flusso `GET /todos`. | Owner del rilascio decide il via libera secondo la policy. |
| Dopo il rilascio | Confronto di errori, latenza e disponibilità con la baseline; alert assegnati. | Developers e operations indagano i segnali insieme. |
| Guasto | Fermare il rollout o tornare al codice precedente; valutare compatibilità dello schema e integrità dei Todo. | Incident lead coordina; database restore solo secondo procedura provata. |

Il runbook associato indica chi chiamare, dove leggere dashboard e log, come identificare la versione distribuita e quali verifiche eseguire dopo rollback o restore. Se la migrazione dati non è reversibile, ripristinare soltanto il codice precedente può peggiorare il guasto: pianificare prima compatibilità e recupero.

### Temi di colloquio, ownership e limiti

**Temi ricorrenti:** differenza fra CI, Continuous Delivery e Continuous Deployment; scelta dei gate; diagnosi dopo un rilascio; rollback applicativo vs recupero dei dati; confini fra DevOps Engineer, SRE e Platform Engineer; ownership di pipeline, alert e incidenti.

**Trade-off e antipattern:** automatizzare tutto senza una via di recupero aumenta il *blast radius*; molti gate lenti riducono la frequenza di feedback; un solo «DevOps» che riceve ogni ticket ricrea un silo. L'obiettivo è rendere il percorso ripetibile e osservabile, con responsabilità esplicite e costo operativo proporzionato.
