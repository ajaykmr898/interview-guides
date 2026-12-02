# Developers nello Scrum Team

**Definizione:** i **Developers** sono le persone dello Scrum Team impegnate a creare, in ogni Sprint, qualsiasi aspetto di un **Increment** utilizzabile. È un'accountability della [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html), non un sinonimo del job title «Software Developer».

## Indice

- [Accountability e confini](#accountability-e-confini)
- [Sprint, Increment e qualità](#sprint-increment-e-qualità)
- [Competenze, collaborazione e crescita](#competenze-collaborazione-e-crescita)
- [TodoList e trade-off da colloquio](#todolist-e-trade-off-da-colloquio)

## Accountability e confini

### Developers nella Scrum Guide: scopo e responsabilità

I Developers rendono concreto il lavoro necessario al **Product Goal**: costruiscono un piano per lo Sprint (**Sprint Backlog**), incorporano la qualità rispettando la **Definition of Done**, adattano il piano ogni giorno verso lo **Sprint Goal** e si ritengono reciprocamente accountable come professionisti. L'intero Scrum Team è accountable per un Increment di valore; i Developers hanno queste responsabilità specifiche, senza assumere da soli la gestione del prodotto o dell'organizzazione.

La Scrum Guide non assegna task a un capo tecnico. I Developers decidono come trasformare gli item selezionati in Increment di valore e rendono visibili progressi, rischi e lavoro non finito. Possono chiedere competenze e supporto esterni, ma una dipendenza nascosta che impedisce di soddisfare la Definition of Done va affrontata durante lo Sprint, non dichiarata «completata».

### Accountability Scrum vs job title; oltre chi scrive codice

**Developers** può includere competenze di design, test, analisi, sicurezza o operazioni necessarie a creare l'Increment: la parola non limita l'accountability a chi programma. Viceversa, una persona con job title **Software Developer** non è automaticamente un Developer di *quello* Scrum Team. Un Product Owner o Scrum Master partecipa al Daily Scrum come Developer se lavora attivamente a item dello Sprint Backlog; mantiene comunque la propria accountability distinta.

Nel team non ci sono sottoteam o gerarchie Scrum. Titoli aziendali come [Architect](48-software-solution-architect.md) e [DevOps Engineer](49-devops-engineer.md) possono descrivere competenze o incarichi, ma non attribuiscono a una persona l'ownership esclusiva di qualità, design o deployment dell'Increment. Le autorità organizzative aggiuntive vanno chiarite senza confonderle con le tre [accountability Scrum](../engineering/45-waterfall-agile-scrum.md#product-owner-scrum-master-e-developers).

## Sprint, Increment e qualità

### Sprint Goal, Sprint Backlog e Definition of Done

Lo **Sprint Goal** è l'obiettivo unico dello Sprint, concordato nello Sprint Planning dallo Scrum Team e poi assunto come impegno dai Developers. Lo **Sprint Backlog** comprende Goal, item scelti dal Product Backlog e piano per consegnarli; è un piano *dei e per i Developers*, aggiornato quando apprendono qualcosa. Lo **scope** degli item può essere chiarito e rinegoziato con il Product Owner senza mettere a rischio lo Sprint Goal né abbassare la qualità.

La **Definition of Done (DoD)** descrive lo stato qualitativo richiesto per un Increment. I Developers devono rispettarla: un item che non la soddisfa non fa parte dell'Increment e torna al Product Backlog per futura considerazione. Se esiste uno standard organizzativo, è il minimo da seguire; altrimenti lo Scrum Team crea una DoD adatta al prodotto. Per la distinzione tra artefatti e impegni vedi [capitolo Scrum](../engineering/45-waterfall-agile-scrum.md#product-goal-sprint-goal-e-definition-of-done).

| Impegno | Artefatto associato | Confine di responsabilità |
| --- | --- | --- |
| **Product Goal** | Product Backlog | Orienta il prodotto; il Product Owner risponde di valore e gestione del backlog, incluso l'ordine degli item. |
| **Sprint Goal** | Sprint Backlog | Dà flessibilità sul lavoro necessario; i Developers mantengono e adattano il piano. |
| **Definition of Done** | Increment | Rende verificabile «finito»; i Developers la rispettano per ogni item incluso. |

### Increment utilizzabile, adattamento e decisioni

Un **Increment** è un risultato integrato, verificato e utilizzabile che avvicina al Product Goal; possono essercene più di uno nello Sprint. Un item non diventa Increment solo perché il codice è scritto o la task è chiusa. La Sprint Review serve a ispezionare risultati e adattare la direzione, **non** è un gate obbligatorio per il rilascio: un Increment Done può essere consegnato prima. Deployment e release restano decisioni operative e di prodotto distinte dalla qualità dell'Increment; vedi il [ciclo SDLC](../engineering/46-software-development-lifecycle.md#definition-of-done-increment-utilizzabile-deployment-e-release).

I Developers hanno autorità sul **come** tecnico entro vincoli e standard concordati; il Product Owner ordina il Product Backlog e può discutere trade-off di valore. Quando una dipendenza o una stima cambia, i Developers aggiornano il piano e collaborano con il Product Owner sullo scope, preservando il Goal. Solo il Product Owner può cancellare uno Sprint se il suo Goal diventa obsoleto; i Developers non devono far apparire completo lavoro che non supera la DoD.

### Planning, Daily Scrum, Review e Retrospective

| Evento nello Sprint | Contributo dei Developers |
| --- | --- |
| **Sprint Planning** | Con il team definiscono lo Sprint Goal; selezionano gli item fattibili dal Product Backlog e pianificano come produrre un Increment Done. La selezione è un forecast, non una garanzia per ogni item. |
| **Daily Scrum** | Ispezionano il progresso verso lo Sprint Goal e adattano lo Sprint Backlog; scelgono struttura e tecnica dell'evento, che non è un report al manager. Possono adattare il piano anche fuori dal Daily. |
| **Sprint Review** | Condividono risultati con Scrum Team e stakeholder, ascoltano il feedback e discutono cosa cambia per il prodotto. |
| **Sprint Retrospective** | Ispezionano collaborazione, processo, strumenti e qualità; concordano miglioramenti attuabili con il team. |

Il [backlog refinement](../engineering/45-waterfall-agile-scrum.md#backlog-refinement-e-flusso-verso-un-increment-utilizzabile) chiarisce e scompone gli item durante il lavoro, ma non è un quinto evento interno allo Sprint. I Developers che faranno il lavoro sono responsabili del sizing degli item; il Product Owner può influenzarlo chiarendo trade-off.

### Pratiche ingegneristiche, testing e Continuous Integration

Per un Increment Done i Developers possono usare review del codice, test automatici, analisi statica e **Continuous Integration (CI)**, cioè integrare e verificare frequentemente le modifiche. Unit, integration, contract ed end-to-end test coprono rischi diversi; per criteri di scelta vedi [strategie di test](../engineering/44-tdd-bdd-testing-strategies.md#unit-integration-contract-ed-end-to-end-test). Queste pratiche aiutano a trovare difetti presto, ma la Scrum Guide non prescrive un tool, un linguaggio o una pipeline particolare.

La qualità va incorporata nel lavoro dello Sprint. Rimandare integrazione o test a una fase successiva può produrre codice apparentemente finito senza Increment utilizzabile. Anche una pipeline verde non prova da sola valore, sicurezza o comportamento corretto: confrontare i risultati con DoD, criteri del prodotto e feedback degli utenti.

## Competenze, collaborazione e crescita

### Cross-functionality, self-management e lavoro con Product Owner e Scrum Master

Uno Scrum Team **cross-functional** dispone collettivamente delle competenze per creare valore; **self-managing** decide al proprio interno chi fa cosa, quando e come. Non ogni Developer deve saper svolgere ogni attività, ma silos rigidi e dipendenze esterne non gestite riducono la capacità di produrre un Increment. Pairing e condivisione di conoscenze possono aiutare, se risolvono un problema reale.

Con il **Product Owner**, i Developers chiariscono item, valore e trade-off e rinegoziano lo scope dello Sprint Backlog quando necessario; non ordinano il Product Backlog al suo posto. Con lo [Scrum Master](50-scrum-master.md) rendono visibili impedimenti e migliorano il modo di lavorare; lo Scrum Master non assegna task né approva il design. Con [analisti](47-business-systems-analyst.md), architetti e operations verificano requisiti, confini e operabilità secondo il contesto, mantenendo condivisa la responsabilità dell'Increment.

### Attività, hard e soft skills, strumenti e deliverable

Una giornata può includere chiarire un item con il Product Owner, progettare un flusso con il team, implementare e testare, integrare cambiamenti, ispezionare il risultato e aggiornare lo Sprint Backlog. In un progetto i Developers valutano dipendenze, preparano ambienti e feedback di test e collaborano al rilascio quando necessario.

| Area | Competenze e risultati utili |
| --- | --- |
| **Hard skills e dominio** | Competenze necessarie al prodotto: analisi del comportamento, design, implementazione, test, integrazione e conoscenza di utenti e vincoli; la combinazione varia con il lavoro. |
| **Soft skills** | Collaborazione, comunicazione dei rischi, feedback rispettoso, negoziazione dello scope e accountability reciproca. |
| **Strumenti e pratiche** | Repository, test, pipeline, board e osservabilità secondo bisogno; nessuno è un requisito universale della Scrum Guide. |

I deliverable sono lo **Sprint Backlog** aggiornato e gli **Increment** Done; codice, test, documentazione e configurazione sono parti del prodotto quando servono a renderlo utilizzabile. Una board visualizza il piano ma non sostituisce la verifica della DoD. Il valore per l'utente si osserva tramite feedback, non dal solo conteggio di task.

### Waterfall vs Scrum e progressione Junior–Expert

In **Waterfall** gli handoff possono separare analisi, implementazione, test e operazioni, con approvazioni di fase. In **Scrum** il team integra le competenze nel ciclo dello Sprint e verifica un Increment utilizzabile; ciò non elimina vincoli regolatori o responsabilità specialistiche. Una persona può avere lo stesso job title nei due contesti ma un diverso modo di collaborare. Per il confronto del ciclo vedi [SDLC](../engineering/46-software-development-lifecycle.md#sdlc-in-waterfall).

| Esperienza indicativa | Autonomia e impatto professionale |
| --- | --- |
| Junior | Con supporto, rende visibile il proprio lavoro e contribuisce a un item Done e alle verifiche pertinenti. |
| Mid | Porta un flusso end-to-end alla DoD, aggiorna il piano quando apprende e collabora su problemi di integrazione. |
| Senior | Anticipa rischi fra componenti, sostiene qualità e mentoring e negozia trade-off con altri ruoli senza perdere il Goal. |
| Expert | Aiuta più team a ridurre dipendenze e migliorare capacità di delivery, lasciando ai team le decisioni nel loro ambito. |

La progressione descrive competenze e impatto sul lavoro; **Junior/Mid/Senior/Expert non sono livelli o gerarchie definiti da Scrum**.

## TodoList e trade-off da colloquio

### Increment per la TodoList Angular e Node.js

Per la [TodoList Angular](../../guides/angular/14-todolist-end-to-end.md) e [Node.js/Express](../../guides/express/07-todolist-end-to-end.md), lo **Sprint Goal** è «creare un Todo e vederlo nell'elenco». Nel Planning i Developers selezionano gli item necessari e decidono di verificare presto il percorso completo, dal form alla persistenza. Il seguente estratto di **Sprint Backlog** è un esempio di piano aggiornabile, non un formato obbligatorio:

| Item selezionato e piano iniziale | Adattamento durante lo Sprint | Evidenza per l'Increment |
| --- | --- | --- |
| Creare `POST /todos`: validazione del titolo e salvataggio. | Un test rivela che spazi soli passano la validazione: correggere e ripetere il test. | API rifiuta input invalido e restituisce il Todo creato per input valido. |
| Mostrare il nuovo Todo in Angular dopo il salvataggio. | L'ambiente di integrazione non raggiunge l'API: rendere visibile il blocco e lavorare con chi gestisce l'ambiente. | Flusso form → API → elenco verificato insieme al backend. |

Una **DoD esemplificativa** comprende integrazione funzionante, test pertinenti superati, review e comportamento osservabile nell'ambiente concordato. I Developers aggiornano il piano e collaborano con lo Scrum Master sull'impedimento, mentre il Product Owner chiarisce il valore e l'ordine degli item. Se il flusso completo non raggiunge la DoD, l'item incompleto non è parte dell'Increment; il team espone il risultato reale alla Review e adatta il lavoro successivo al feedback. Non serve dividere artificialmente l'Increment in «frontend finito» e «backend da testare».

### Temi di colloquio, qualità e limiti

**Temi ricorrenti:** Developers come accountability e non job title; Sprint Backlog come piano aggiornabile; distinzione fra Product Goal, Sprint Goal e DoD; chi sceglie item e metodo di lavoro; Daily Scrum come ispezione; quando nasce un Increment; negoziazione dello scope con il Product Owner.

**Antipattern e trade-off:** silos di sola UI o solo API possono nascondere integrazione incompleta; congelare il piano impedisce l'adattamento; abbassare la DoD per «chiudere» item nasconde rischio. La selezione degli item è un forecast: scegliere meno lavoro e completarlo bene può dare più feedback di molte task avviate senza un Increment utilizzabile.
