# Software Architect e Solution Architect

**Definizione:** il **Software Architect** guida le scelte strutturali del software e i relativi trade-off; il **Solution Architect** coordina la soluzione end-to-end fra applicazioni, dati, integrazioni e vincoli organizzativi. Sono job title con confini variabili: l'architettura è una responsabilità condivisa con chi realizza e opera il sistema.

## Indice

- [Mandato e confini](#mandato-e-confini)
- [Decisioni architetturali](#decisioni-architetturali)
- [Lavoro quotidiano, competenze e collaborazione](#lavoro-quotidiano-competenze-e-collaborazione)
- [TodoList e trade-off da colloquio](#todolist-e-trade-off-da-colloquio)

## Mandato e confini

### Scopo, ownership e autorità delle decisioni

L'architetto traduce obiettivi e vincoli in **decisioni verificabili** su confini, interfacce, dati e qualità. Mantiene coerenza tra requisiti e implementazione, esplicita alternative e rischi, e riesamina le scelte quando cambiano contesto o misure. Non decide da solo valore del prodotto, priorità del backlog o dettagli di ogni componente.

L'**autorità** dipende dalla governance: può proporre, facilitare o approvare decisioni architetturali entro un ambito concordato; sponsor, sicurezza, operations e team possono avere approvazioni distinte. L'accountability utile è rendere motivazioni, conseguenze e responsabili delle decisioni visibili, non imporre una tecnologia preferita. Per il ciclo di vita delle decisioni vedi il [capitolo SDLC (Software Development Life Cycle)](../engineering/46-software-development-lifecycle.md#sdlc-scopo-e-governance).

### Software Architect, Solution Architect, Enterprise Architect e Tech Lead

| Titolo | Focus tipico | Confine da chiarire |
| --- | --- | --- |
| Software Architect | Struttura, interfacce, dati e qualità di una o più applicazioni. | Quali componenti e team ricadono nell'ambito? |
| Solution Architect | Soluzione completa per un bisogno: applicazioni, integrazioni, dati e vincoli di delivery. | Chi approva le scelte trasversali e il costo complessivo? |
| Enterprise Architect | Capacità e standard dell'organizzazione, portafoglio applicativo e direzione di lungo periodo. | Quali vincoli sono vincolanti per la soluzione specifica? |
| Tech Lead | Guida tecnica vicina al team e all'implementazione quotidiana. | Quali scelte può prendere il team senza escalation? |

Una persona può coprire più focus, soprattutto in un'organizzazione piccola; i titoli non definiscono una gerarchia universale. Distinguere il perimetro di **decisione**, quello di **consulenza** e chi implementa evita che l'architettura diventi un handoff senza ownership.

## Decisioni architetturali

### Requisiti architetturali e quality attributes

I **requisiti architetturali** sono vincoli o proprietà che influenzano le scelte strutturali: carico, integrazioni, dati, sicurezza, operabilità, tempi e budget. I **quality attributes** descrivono come il sistema deve comportarsi sotto condizioni specifiche; un aggettivo come «scalabile» non basta. Specificare stimolo, ambiente, risposta e misura rende la scelta discutibile e verificabile. Il [Software Engineering Institute](https://www.sei.cmu.edu/library/reasoning-about-software-quality-attributes/) usa scenari per ragionare su proprietà come performance, availability, reliability e security.

**Esempio:** «Con 50 utenti concorrenti, il 95% delle richieste di creazione Todo riceve risposta entro 500 ms nell'ambiente rappresentativo concordato» è un obiettivo ipotetico misurabile. La misura va validata con i responsabili del prodotto e testata nel contesto corretto; non è una promessa ottenuta scegliendo un pattern.

### Scalabilità, affidabilità, disponibilità e sicurezza

| Attributo | Domanda architetturale | Trade-off tipico |
| --- | --- | --- |
| **Scalabilità** | Il sistema regge un aumento misurato del carico aggiungendo risorse o cambiando struttura? | Repliche e partizionamento aumentano costo e coordinamento. |
| **Affidabilità** | Produce risultati corretti nel tempo e gestisce i guasti previsti senza perdere dati? | Ridondanza e retry richiedono gestione di duplicati e consistenza. |
| **Disponibilità** | Per quale quota del periodo concordato il servizio resta utilizzabile? | Ridurre il downtime richiede operazioni, failover e costi aggiuntivi. |
| **Sicurezza** | Chi può accedere a quali dati e azioni, e come si limita l'impatto di una violazione? | Controlli più forti aggiungono complessità e talvolta latenza. |

Un servizio può essere disponibile ma restituire risultati errati: disponibilità e affidabilità non sono sinonimi. L'architetto collega ogni attributo a soglie, failure mode e verifiche; per controlli applicativi vedi [sicurezza](../security/40-application-api-security.md), per test e feedback vedi [strategie di test](../engineering/44-tdd-bdd-testing-strategies.md).

### Stili, integrazioni e ownership dei dati; monolite e microservizi

Lo **stile architetturale** definisce confini e comunicazione fra parti, non un elenco di librerie. Un monolite può partire con pochi confini; un **monolite modulare** rende espliciti contratti e ownership mantenendo un deployment comune; i **microservizi** aggiungono autonomia di rilascio, ma anche rete, fallimenti parziali e dati distribuiti. La scelta dipende da team, vincoli e capacità operative, non dal numero di funzionalità. Vedi il [confronto completo](../engineering/42-microservices-architecture.md#monolite-monolite-modulare-e-microservizi).

Per ogni integrazione l'architetto chiarisce proprietario del dato, contratto, compatibilità, latenza e comportamento in errore. Comunicazione sincrona o asincrona sono alternative con costi diversi; un servizio non dovrebbe scrivere nelle tabelle possedute da un altro. **Data ownership** non implica un server database fisico per servizio. Per modelli e confini di dominio vedi [Domain-Driven Design (DDD)](../engineering/43-domain-driven-design.md#bounded-context-e-microservizi), per contratti ed eventi vedi [microservizi](../engineering/42-microservices-architecture.md#comunicazione-e-dati).

### Architectural Decision Records, governance e trade-off

Un **Architectural Decision Record (ADR)** conserva contesto, opzioni considerate, decisione, stato e conseguenze di una scelta significativa. Serve a capire *perché* un sistema ha certi confini e quando rivederli; non sostituisce test o documentazione dei contratti. Un ADR breve e aggiornato può essere più utile di un diagramma non mantenuto. Il [formato originale di Michael Nygard](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) include contesto, decisione, stato e conseguenze, anche negative.

La **governance** chiarisce chi propone, chi viene consultato e chi approva; può richiedere review di sicurezza o operations quando il rischio lo giustifica. Documentare esplicitamente un trade-off: migliorare disponibilità con repliche, per esempio, aumenta costo e può complicare la consistenza. Preferire esperimenti e decisioni reversibili quando le ipotesi sono incerte; migrazioni di dati e contratti pubblici sono più difficili da annullare.

## Lavoro quotidiano, competenze e collaborazione

### Attività, hard e soft skills, strumenti e deliverable

Una giornata può includere chiarimento dei requisiti con analisti, review di una modifica al contratto, confronto di alternative con il team, lettura di metriche di esercizio e aggiornamento di un ADR. Il lavoro non termina al disegno iniziale: feedback da test, incidenti e utenti può invalidare un'ipotesi.

| Area | Competenze e pratiche utili |
| --- | --- |
| **Hard skills** | Modellare componenti e dati, leggere contratti applicativi, ragionare su carico e failure mode, sicurezza, deployment e costi di migrazione. |
| **Conoscenza di dominio** | Comprendere regole, utenti, vincoli organizzativi e priorità; riconoscere dove serve un esperto del business. |
| **Soft skills** | Ascolto, facilitazione di decisioni, scrittura chiara, negoziazione di trade-off e capacità di cambiare idea con nuove evidenze. |

Strumenti: diagrammi semplici per confini e flussi, ADR versionati con il progetto, issue tracker per rischi, contract test e misure di carico o disponibilità per validare ipotesi. Deliverable tipici: scenari di qualità, viste architetturali essenziali, ownership di dati/contratti, ADR e piano per una migrazione rischiosa. La documentazione deve avere un proprietario e una ragione di aggiornamento.

### Analisti, Developers e operations; decisioni e accountability

Con [BA e Systems Analyst](47-business-systems-analyst.md) l'architetto verifica bisogno, vincoli e flussi; con [Developers](51-scrum-developers.md) confronta implementabilità e debito tecnico; con [DevOps Engineer](49-devops-engineer.md) e operations valuta operabilità, ambienti, monitoraggio e recupero. Sicurezza e Product Owner portano rispettivamente controlli e valore del prodotto. Le decisioni sul *come* tecnico vanno prese vicino a chi implementa, salvo vincoli trasversali esplicitati; l'architetto è accountable per la coerenza delle scelte nel proprio ambito, non per ogni commit o incidente.

### Waterfall vs Agile/Scrum e progressione Junior–Expert

In **Waterfall** possono esserci baseline di design e approvazioni prima dell'implementazione: utili per tracciabilità, ma con rischio di scoprire tardi vincoli reali. In **Agile/Scrum** gli scenari di qualità e gli ADR evolvono con gli Increment; le decisioni necessarie non vengono rinviate, quelle ipotetiche restano reversibili. Scrum non definisce l'accountability «Architect»: il team resta responsabile dell'Increment e il [Product Owner](../engineering/45-waterfall-agile-scrum.md#product-owner-scrum-master-e-developers) del valore.

| Livello indicativo | Autonomia e impatto |
| --- | --- |
| Junior / in crescita verso il ruolo | Analizza un confine circoscritto con supporto, rende esplicite assunzioni e verifica i diagrammi con chi implementa. |
| Mid | Propone alternative per un'applicazione, misura quality attributes e documenta conseguenze. |
| Senior | Coordina decisioni tra team e sistemi, gestisce migrazioni e conflitti fra qualità, costo e tempi. |
| Expert | Imposta principi e governance proporzionati per più prodotti, rende evolvibile il portafoglio e sviluppa capacità architetturali nei team. |

I livelli sono una progressione professionale possibile, non titoli o autorità standardizzati.

## TodoList e trade-off da colloquio

### Decisioni architetturali per Angular e Node.js

Per la TodoList, il client [Angular](../../guides/angular/14-todolist-end-to-end.md) consuma il contratto del backend [Node.js/Express](../../guides/express/07-todolist-end-to-end.md). L'architetto chiede al [Business Analyst](47-business-systems-analyst.md) e al Product Owner quali carichi e vincoli contano, ai Developers quali confini sono sostenibili, a operations come verificare errori e recupero. Una scelta motivata può essere:

| ADR breve | Decisione proposta |
| --- | --- |
| **Contesto** | Un solo team sviluppa la TodoList; il contratto Todo è semplice, carico e frequenza di rilascio dei moduli non richiedono autonomia. |
| **Alternative** | Backend Node.js modulare con un deployment; oppure Todo e funzioni future separate in servizi autonomi. |
| **Decisione** | Mantenere il backend come monolite modulare, con confini per dominio e ownership esplicita dei dati; Angular resta un client separato. |
| **Conseguenze** | Meno infrastruttura e transazioni locali più semplici; un rilascio backend condiviso. Separare servizi in seguito richiederà contratti, migrazione e capacità operative. |
| **Stato e approvazione** | Proposta da discutere con Developers, Product Owner, sicurezza e operations secondo la governance del progetto; diventa accettata solo dopo la decisione concordata. |

Non aggiungere un User Service o un broker solo per rendere l'esempio «microservizi». Se team, ownership o scala cambiano, riesaminare l'ADR con evidenze e un piano di migrazione.

### Temi di colloquio, alternative e limiti

**Temi ricorrenti:** passare da un bisogno a scenari di qualità misurabili; distinguere reliability e availability; scegliere confini e ownership dei dati; spiegare un ADR e chi decide; valutare monolite modulare e microservizi in presenza di fallimenti parziali.

**Trade-off pratici:** più componenti separati possono aumentare autonomia ma richiedono osservabilità e contratti compatibili; maggiore ridondanza può ridurre downtime ma non corregge dati sbagliati. Un'architettura «futura» non verificata consuma tempo oggi: documentare l'ipotesi e il segnale che giustificherà una revisione.
