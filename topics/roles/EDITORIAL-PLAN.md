# Piano editoriale — ruoli e responsabilità software

Requisiti dei cinque capitoli. Per stile e validazione seguire [AGENTS.md](../../AGENTS.md).

## Requisiti comuni a ciascun capitolo

**Da coprire in ogni ruolo:**
- **P0 — Mandato:** definizione, scopo, confini di ownership, responsabilità principali, autorità decisionale e accountability; distinguere il ruolo dagli adiacenti e dalle responsabilità condivise.
- **P1 — Lavoro e collaborazione:** conoscenze tecniche e di dominio, hard e soft skills, attività quotidiane e di progetto, strumenti e pratiche, deliverable/documentazione, interazioni con ruoli e stakeholder. Confrontare handoff Waterfall e collaborazione Agile/Scrum dove pertinente; i job title aziendali non sono accountabilities Scrum formali.
- **P2 — Crescita e trade-off:** progressione Junior/Mid/Senior/Expert dove significativa, aspettative crescenti su autonomia e impatto, temi frequenti di colloquio, scelte contestuali e antipattern. Nessun livello di seniority è prescritto dalla Scrum Guide.

**Esempio comune:** usare la stessa TodoList Angular + Node.js dei capitoli [Angular](../../guides/angular/14-todolist-end-to-end.md) ed [Express](../../guides/express/07-todolist-end-to-end.md); mostrare una decisione, attività e artefatto concreti per il ruolo, senza riscrivere codice o il contratto REST.

**Confronto trasversale:** nel solo capitolo [Business Analyst e Systems Analyst](47-business-systems-analyst.md) inserire una tabella concisa che confronti i cinque ruoli per bisogno/requisiti, architettura, delivery/operazioni, efficacia Scrum e Increment/qualità. Chiarire ownership primaria, contributo e decisioni condivise, senza presentare la matrice come organigramma universale.

**Fonti e confini:** per i compiti di business analysis riferirsi a [IIBA/BABOK](https://www.iiba.org/career-resources/a-business-analysis-professionals-foundation-for-success/babok/) e al [Business Analysis Standard](https://www.iiba.org/knowledgehub/the-business-analysis-standard/), senza preparazione alle certificazioni. Per accountabilities, eventi, artefatti e impegni Scrum usare la [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html), distinguendo regole ufficiali da pratiche opzionali. Per la spiegazione completa del [ciclo SDLC](../engineering/46-software-development-lifecycle.md), di [Waterfall, Agile e Scrum](../engineering/45-waterfall-agile-scrum.md), di [architettura](../engineering/15-architecture-devops.md), di [microservizi](../engineering/42-microservices-architecture.md) e delle [strategie di test](../engineering/44-tdd-bdd-testing-strategies.md), rinviare ai capitoli canonici.

## `47-business-systems-analyst.md` — Business Analyst e Systems Analyst

**Da coprire:**
- **P0 — Bisogno e requisiti:** business needs, stakeholder analysis ed elicitation; Business Analyst orientato a valore/processo e Systems Analyst a comportamento, integrazioni e dati del sistema, con confini variabili per organizzazione. Requisiti funzionali vs non funzionali, validazione, priorità, tracciabilità e change management; Product Owner accountable per valore e ordinamento del Product Backlog in Scrum, senza equipararlo al BA.
- **P1 — Tecniche e artefatti:** user stories, acceptance criteria, use case, fondamenti di UML (Unified Modeling Language) e BPMN (Business Process Model and Notation); processi aziendali, integrazioni e data flow. Scegliere la rappresentazione in base al problema, non produrre diagrammi come fine. Includere interviste/workshop, analisi dei sistemi, documentazione, interazioni e competenze secondo i requisiti comuni.
- **P2 — Contesto e crescita:** differenze tra handoff Waterfall e refinement Agile/Scrum, trade-off di dettaglio dei requisiti, ambiguità e cambiamenti; progressione e domande di colloquio. Citare IIBA/BABOK come riferimento della pratica, senza elenchi da esame.

**Esempio TodoList:** mappare bisogno, stakeholder, requisito funzionale e vincolo non funzionale, criterio di accettazione, integrazione Angular–Node.js e cambiamento tardivo. Qui collocare l'unica tabella di confronto dei cinque ruoli.

## `48-software-solution-architect.md` — Software Architect e Solution Architect

**Da coprire:**
- **P0 — Mandato e decisioni:** requisiti architetturali e quality attributes; scalabilità, affidabilità, disponibilità e sicurezza come vincoli con trade-off misurabili. Software Architect per struttura del software, Solution Architect per soluzione end-to-end e integrazioni; distinguere Enterprise Architect e Tech Lead senza confini assoluti.
- **P1 — Scelte e collaborazione:** stili architetturali, integrazioni, data ownership, monolite vs monolite modulare vs microservizi con costi operativi; Architectural Decision Records (ADRs), alternative, conseguenze e governance proporzionata. Collaborazione con analisti, Developers e operations; strumenti, deliverable, hard/soft skills e autorità secondo il contesto.
- **P2 — Evoluzione e crescita:** decisioni reversibili vs difficili da invertire, compromessi fra requisiti non funzionali e delivery, Waterfall vs Agile/Scrum, progressione Junior/Mid/Senior/Expert e temi di colloquio. Link a [microservizi](../engineering/42-microservices-architecture.md) e [sicurezza applicativa](../security/40-application-api-security.md), senza duplicarne i dettagli.

**Esempio TodoList:** valutare soluzione Angular + Node.js con persistenza e contratto; proporre un ADR breve per monolite modulare vs separazione in servizi, includendo qualità, dati, alternative e responsabilità di approvazione.

## `49-devops-engineer.md` — DevOps Engineer

**Da coprire:**
- **P0 — Mandato e delivery:** DevOps come cultura di collaborazione e responsabilità condivisa; ruolo organizzativo DevOps Engineer senza trasferire a un singolo individuo tutta l'operatività. Git, Continuous Integration/Continuous Delivery (CI/CD), test automatici, deployment e rollback; ownership di pipeline, ambienti e feedback con Developers e operations.
- **P1 — Infrastruttura e affidabilità:** Linux, networking, scripting e automazione; Docker, Kubernetes, cloud e Infrastructure as Code (IaC) per il contesto del ruolo. Monitoring, log, metriche, tracing e alerting; affidabilità, incident response, recovery, secrets e sicurezza. Distinguere DevOps Engineer da Site Reliability Engineer (SRE) e Platform Engineer per obiettivi e confini variabili, non per un unico stack.
- **P2 — Pratica e crescita:** routine, hard/soft skills, strumenti, runbook e altri deliverable, authority sui cambiamenti, collaborazione Waterfall vs Agile/Scrum, progressione e trade-off tra automazione, controllo e costo operativo. Rinviare a [Linux](../linux/29-linux-fundamentals.md), [networking](../networking/38-networking-fundamentals-protocols-troubleshooting.md), [Docker](../devops/32-docker.md), [Kubernetes](../../guides/kubernetes/README.md), [pipeline CI/CD](../devops/33-jenkins-circleci.md), [Terraform](../devops/34-terraform.md) e [sicurezza infrastrutturale](../security/41-infrastructure-cloud-security.md).

**Esempio TodoList:** definire pipeline frontend/API, gate di test, deployment, segnali post-release, segreti e scenario di rollback o recupero senza scrivere configurazioni tool-specifiche.

## `50-scrum-master.md` — Scrum Master

**Da coprire:**
- **P0 — Accountability ufficiale:** responsabilità per adozione di Scrum come definito nella Scrum Guide ed efficacia dello Scrum Team; empirismo, trasparenza, ispezione, adattamento e valori. Coaching di self-management/cross-functionality, facilitazione di eventi produttivi e supporto alla rimozione degli impedimenti; nessuna gerarchia sui Developers o ownership del Product Backlog.
- **P1 — Collaborazione e confini:** servizio a Product Owner, Developers e organizzazione; Sprint e quattro eventi interni, artefatti e impegni nel contesto della facilitazione, senza ripetere il [capitolo Scrum](../engineering/45-waterfall-agile-scrum.md). Distinguere Scrum Master da Project Manager e Agile Coach per accountability, autorità e ambito; strumenti, attività e artefatti utili senza rituali aggiunti come obbligo ufficiale.
- **P2 — Antipattern e crescita:** Scrum Master come segretario degli eventi, controllore delle persone o proprietario degli impedimenti; facilitation vs risoluzione diretta, efficacia e segnali di miglioramento, contesto Waterfall vs Scrum, progressione di competenza senza seniority formale Scrum; temi di colloquio e trade-off.

**Esempio TodoList:** facilitare la definizione dello Sprint Goal, rendere visibile un impedimento di integrazione Angular–Node.js e aiutare team/organizzazione a rimuoverlo; distinguere la decisione tecnica dei Developers dalla priorità del Product Owner.

## `51-scrum-developers.md` — Developers nello Scrum Team

**Da coprire:**
- **P0 — Accountability ufficiale:** Developers come persone impegnate a creare qualsiasi aspetto di un Increment utilizzabile, non solo programmatori né automaticamente chi ha job title `Software Developer`. Piano dello Sprint (Sprint Backlog), qualità tramite Definition of Done, adattamento quotidiano verso Sprint Goal e accountability reciproca. Distinguere gli impegni Product Goal, Sprint Goal e DoD senza attribuire ai Developers l'ordinamento del Product Backlog.
- **P1 — Eventi e lavoro:** contributo a Sprint Planning, Daily Scrum, Sprint Review e Sprint Retrospective; cross-functionality, self-management, collaborazione con Product Owner e Scrum Master. Pratiche ingegneristiche, testing e Continuous Integration in quanto utili a un Increment Done, non obblighi prescritti dalla Scrum Guide; strumenti, attività e deliverable con limiti.
- **P2 — Confini e crescita:** autorità sul `come` e negoziazione dello scope con Product Owner senza compromettere lo Sprint Goal; confronto con job title organizzativi e handoff Waterfall, progressione Junior/Mid/Senior/Expert come competenza professionale, non categorie Scrum; antipattern di silos, Sprint Backlog immutabile e qualità rimandata.

**Esempio TodoList:** selezionare un flusso Angular–Node.js per lo Sprint Goal, pianificare integrazione e test, aggiornare Sprint Backlog, produrre un Increment utilizzabile conforme alla DoD e adattare il lavoro dopo feedback.
