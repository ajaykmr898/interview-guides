# Software Development Life Cycle (SDLC)

**Definizione:** il *Software Development Life Cycle* (SDLC) è il ciclo di decisioni e attività con cui un bisogno di business diventa un prodotto software, viene esercito, evoluto e infine ritirato. Le sue fasi descrivono **che cosa** va governato, non impongono da sole un ordine rigido: Waterfall e Agile le organizzano diversamente.

## Indice

- [SDLC: scopo e governance](#sdlc-scopo-e-governance)
- [Fasi: dal bisogno al ritiro](#fasi-dal-bisogno-al-ritiro)
- [SDLC in Waterfall](#sdlc-in-waterfall)
- [SDLC in Agile e Scrum](#sdlc-in-agile-e-scrum)
- [Ruoli, qualità e gestione operativa](#ruoli-qualità-e-gestione-operativa)
- [TodoList Angular e Node.js: ciclo di vita a confronto](#todolist-angular-e-nodejs-ciclo-di-vita-a-confronto)

## SDLC: scopo e governance

### Definizione, scopo e benefici

Lo SDLC collega obiettivi, responsabilità e criteri di qualità lungo l'intera vita del prodotto. Rende espliciti costi, rischi, dipendenze e decisioni di passaggio; aiuta a scoprire presto problemi e a mantenere il software dopo il primo rilascio. Non finisce al deployment: valore e rischi si misurano anche durante esercizio, manutenzione e dismissione.

### Requisiti funzionali e non funzionali

| Tipo | Domanda | Esempio TodoList |
| --- | --- | --- |
| **Funzionale** | Che comportamento deve offrire il sistema? | L'utente crea un Todo e lo segna come completato. |
| **Non funzionale** | Con quali proprietà o vincoli deve funzionare? | Il servizio deve restare accessibile al carico previsto, proteggere i dati e permettere il ripristino. |

Un requisito utile è verificabile: chiarire destinatario, condizione e criterio di accettazione. Vincoli di sicurezza, prestazioni, accessibilità e operatività influenzano design e test quanto le funzionalità.

### Documentazione, tracciabilità, quality gates e change management

La **tracciabilità** collega bisogno → requisito → decisione di design → implementazione → evidenza di test e rilascio. Serve a valutare impatti e copertura quando cambia una richiesta; documentare decisioni e contratti essenziali, aggiornandoli insieme al prodotto, evita documenti formalmente completi ma inutilizzabili.

Un **quality gate** è un criterio esplicito per proseguire o promuovere una versione, per esempio accettazione dei requisiti, test critici superati e rischio residuo approvato. Deve essere proporzionato al rischio: un test passato non dimostra l'assenza di difetti. Il **change management** registra proposta, impatto su costo/tempi/qualità, decisione e aggiornamenti a backlog o baseline; la modalità cambia fra Waterfall e Agile.

## Fasi: dal bisogno al ritiro

### Pianificazione, fattibilità e rischi

Si chiariscono obiettivo di business, benefici attesi, vincoli, stakeholder, budget e alternative, incluso il non costruire il prodotto. La **fattibilità** valuta tecnologia, competenze, tempi, costi e vincoli operativi o normativi. I rischi più importanti richiedono probabilità, impatto, responsabile e risposta; una prova limitata può ridurre un'incertezza prima di impegnare l'intero progetto.

### Raccolta e analisi dei requisiti; design e architettura

La **raccolta** dei requisiti usa conversazioni, osservazione e feedback degli utenti; l'**analisi** risolve ambiguità, conflitti, priorità e criteri di accettazione. Il design traduce i requisiti in confini del sistema, dati, interfacce e scelte architetturali, confrontando i trade-off con i requisiti non funzionali. Architettura e design vengono rivisti quando emergono nuove informazioni; per i principi tecnici vedi [Architettura e DevOps](15-architecture-devops.md).

### Implementazione, integrazione, testing, verifica e validazione

L'**implementazione** realizza le capacità previste; l'**integrazione** verifica che componenti e servizi collaborino con contratti compatibili. Il **testing** produce evidenze a livelli appropriati: la **verifica** chiede «il prodotto rispetta specifiche e vincoli?», la **validazione** «risolve il bisogno degli utenti?». Una suite tecnica può superare la verifica e fallire la validazione se il requisito iniziale era sbagliato. La scelta dei livelli e dei test double è nelle [strategie di test](44-tdd-bdd-testing-strategies.md).

### Deployment, release, esercizio e monitoraggio

Il **deployment** distribuisce artefatti e configurazione in un ambiente; la **release** rende una capacità disponibile agli utenti o ai destinatari previsti. Possono avvenire in momenti diversi. Prima e dopo il rilascio servono migrazioni compatibili, verifica dello stato del servizio, piano di recupero e comunicazione agli interessati. In esercizio, metriche, log, alert e feedback rilevano regressioni e bisogni nuovi; vedi [pipeline e rilascio](15-architecture-devops.md#pipeline-e-rilascio) e [observability](15-architecture-devops.md#observability).

### Manutenzione, evoluzione, migrazione e ritiro

La **manutenzione** mantiene affidabile e utile il prodotto correggendo difetti, adattandolo a cambiamenti esterni e migliorandolo. L'**evoluzione** aggiunge capacità o cambia il modello; la **migrazione** sposta dati, utenti o dipendenze verso una nuova versione o piattaforma con verifiche di compatibilità e recupero. Il **ritiro** conclude il servizio: occorre gestire dipendenze, esportazione o conservazione dei dati, comunicazioni e spegnimento controllato. Per backup e risposta agli incidenti vedi [sicurezza di infrastruttura e cloud](../security/41-infrastructure-cloud-security.md#hardening-e-risposta).

## SDLC in Waterfall

### Sequenza, handoff, baseline e change control

In un workflow **Waterfall** le fasi vengono pianificate soprattutto in sequenza: requisiti approvati passano al design, poi a implementazione, test e rilascio. Ogni *handoff* porta documenti, decisioni e criteri di accettazione al gruppo successivo. Una **baseline** fissa la versione dei requisiti usata per pianificare; non vieta modifiche, ma il **change control** ne valuta impatto e approvazione prima di aggiornare piano e artefatti. Per il modello e i suoi limiti vedi [Waterfall, Agile e Scrum](45-waterfall-agile-scrum.md#sdlc-e-waterfall).

### Tempi di test e rilascio; punti di forza e limiti

Il test di sistema e l'accettazione formale sono spesso concentrati dopo l'implementazione, prima di un rilascio coordinato; test di componenti e prototipi possono comunque iniziare prima. Baseline e gate facilitano tracciabilità e controllo in contesti con requisiti relativamente stabili o approvazioni formali. Il limite è il feedback tardivo su integrazione e valore d'uso: una scoperta nella fase di test può richiedere modifiche a requisiti, design e piano di rilascio.

## SDLC in Agile e Scrum

### Backlog refinement e pianificazione adattiva

In un ciclo **Agile** le fasi SDLC si ripetono in parti piccole, anziché essere esaurite una volta. In Scrum il Product Owner mantiene un Product Backlog ordinato; il **refinement** chiarisce e scompone gli item man mano che si apprende. Nello Sprint Planning lo Scrum Team definisce lo Sprint Goal e i Developers selezionano gli item e pianificano come raggiungerlo. Il forecast si aggiorna con evidenze e feedback, senza abbassare la qualità. Ruoli ed eventi sono trattati nel [capitolo Scrum](45-waterfall-agile-scrum.md#scrum-eventi-e-artefatti).

### Analisi, design, implementazione e test in ogni incremento

Per una capacità piccola il team chiarisce il requisito, sceglie un design sufficiente, implementa, integra e testa entro il ciclo, poi osserva l'uso e adatta il backlog. Un'**iterazione** è il periodo in cui si apprende e si rivede il piano; un **incremento** è il risultato concreto e utilizzabile aggiunto al prodotto. Iterare senza completare capacità utilizzabili produce apprendimento limitato; accumulare codice non integrato non crea un Increment Scrum.

### Definition of Done, Increment utilizzabile, deployment e release

La **Definition of Done (DoD)** rende esplicito quando un item soddisfa i requisiti di qualità del prodotto; solo il lavoro conforme fa parte di un Increment. La [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html) consente di consegnare un Increment anche prima della Sprint Review, che non è un gate di rilascio. Il feedback su risultati utilizzabili può quindi arrivare durante e dopo lo Sprint.

| Termine | Significato nello SDLC |
| --- | --- |
| Iterazione | Ciclo di lavoro, ispezione e adattamento. |
| Incremento | Capacità integrata e utilizzabile che amplia il prodotto. |
| Deployment | Distribuzione tecnica di una versione in un ambiente. |
| Release | Disponibilità della capacità a utenti o destinatari previsti. |

La **Continuous Integration (CI)** integra e verifica spesso le modifiche; la **Continuous Delivery (CD)** mantiene un artefatto pronto per un rilascio controllato. *Continuous Deployment* automatizza anche il deployment dopo i controlli, ma non obbliga ad attivare immediatamente ogni funzione per tutti gli utenti. Distinguere le due accezioni di CD e decidere quando rilasciare in base al rischio; dettagli operativi in [Architettura e DevOps](15-architecture-devops.md#pipeline-e-rilascio) e [pipeline CI/CD](../devops/33-jenkins-circleci.md#pipeline-e-fasi).

## Ruoli, qualità e gestione operativa

### Ruoli, responsabilità e deliverable lungo il ciclo

I titoli professionali non corrispondono rigidamente alle fasi: persone e competenze possono sovrapporsi. **Business Analyst** chiarisce bisogno e requisiti; **Architect** valuta design e vincoli; **Developer** realizza e integra; **QA (Quality Assurance)** sostiene criteri e prove di qualità; **DevOps Engineer** automatizza delivery e operazioni. In Scrum **Product Owner** risponde del valore e dell'ordinamento del backlog, **Scrum Master** dell'efficacia di Scrum: nessuno dei due sostituisce le responsabilità tecniche del team. La mappa applicata alla TodoList è sotto.

Per confini e attività dei ruoli vedi [Business Analyst e Systems Analyst](../roles/47-business-systems-analyst.md), [Software Architect e Solution Architect](../roles/48-software-solution-architect.md), [DevOps Engineer](../roles/49-devops-engineer.md), [Scrum Master](../roles/50-scrum-master.md) e [Developers nello Scrum Team](../roles/51-scrum-developers.md).

### Quality assurance vs quality control; CI/CD, DevOps e DevSecOps

**Quality assurance (QA)** riguarda processi che prevengono difetti, per esempio criteri di accettazione, review e pratiche di test; **quality control (QC)** valuta il prodotto tramite test, ispezioni e misure. Servono entrambi: un processo curato non prova da solo che una release sia corretta.

**DevOps** unisce responsabilità di sviluppo e operazioni con feedback dall'esercizio; **DevSecOps** inserisce analisi dei rischi e controlli di sicurezza lungo il ciclo, dalla progettazione al monitoraggio. CI/CD automatizza verifiche e passaggi ripetibili; nessuna pipeline sostituisce l'accettazione del rischio residuo. Per controlli specifici vedi [sicurezza applicativa](../security/40-application-api-security.md#controlli-e-sviluppo-sicuro) e [sicurezza di infrastruttura](../security/41-infrastructure-cloud-security.md#hardening-e-risposta).

### Manutenzione, incidenti, debito tecnico e fine vita

| Tipo di manutenzione | Scopo |
| --- | --- |
| Correttiva | Risolvere difetti emersi in esercizio. |
| Adattiva | Mantenere il funzionamento quando cambiano ambiente, dipendenze o regole esterne. |
| Perfettiva | Migliorare capacità o prestazioni richieste dagli utenti. |
| Preventiva | Ridurre il rischio di guasti futuri, per esempio aggiornando componenti o semplificando codice fragile. |

Monitoraggio e incidenti producono segnali per diagnosi, ripristino e nuove priorità; gli incidenti critici richiedono anche comunicazione e analisi successiva. Il **debito tecnico** è il costo futuro di scelte che rendono più difficili modifiche e manutenzione: va reso visibile e gestito in base al rischio, non trattato come quantità astratta. Un piano di **end-of-life** stabilisce sostituzione, supporto finale, migrazione e trattamento dei dati prima di spegnere il servizio.

## TodoList Angular e Node.js: ciclo di vita a confronto

### Tabella fase per fase: input, attività, output e stakeholder

Esempio unico: una TodoList con frontend [Angular](../../guides/angular/14-todolist-end-to-end.md) e servizio [Node.js/Express](../../guides/express/07-todolist-end-to-end.md). La tabella mostra **input → attività → deliverable e criterio di passaggio**; i gate sono decisioni esemplificative, non obblighi universali.

| Fase | Input e attività | Output / criterio di passaggio | Stakeholder principali |
| --- | --- | --- | --- |
| Pianificazione e fattibilità | Bisogno di organizzare attività; stimare benefici, costi, vincoli e rischi. | Obiettivo, opzioni e decisione motivata di avviare o meno il prodotto. | Sponsor, utenti, Product Owner, team tecnico. |
| Requisiti | Bisogni degli utenti; chiarire creazione, elenco, modifica e completamento dei Todo, più sicurezza e affidabilità. | Requisiti e criteri di accettazione prioritizzati, comprensibili agli interessati. | Utenti, Business Analyst, Product Owner, QA. |
| Design e architettura | Requisiti e vincoli; definire interfaccia, contratto del servizio, dati e gestione degli errori. | Decisioni di design e contratti riesaminati rispetto ai rischi principali. | Architect, Developers, QA, operazioni. |
| Implementazione e integrazione | Design e criteri; costruire frontend e servizio, integrarli con persistenza. | Capacità integrate, sottoposte a review e pronte alla verifica. | Developers, Architect. |
| Test, verifica e validazione | Versione integrata e criteri; verificare comportamento, errori e qualità, poi far provare il flusso agli utenti. | Evidenze dei test, difetti noti e accettazione del bisogno o decisione di correggere. | QA, Developers, utenti, Product Owner. |
| Deployment e release | Artefatto verificato, configurazione e piano di recupero; distribuire e abilitare l'uso. | Versione funzionante, verifica post-deploy e decisione di rilascio tracciata. | DevOps Engineer, Developers, Product Owner. |
| Esercizio e monitoraggio | Versione in uso; osservare errori, disponibilità e feedback. | Indicatori, incidenti triagiati e nuove priorità. | Operazioni, supporto, utenti, Product Owner. |
| Manutenzione ed evoluzione | Incidenti, feedback e cambiamenti esterni; correggere, adattare e migliorare. | Versioni verificate, documentazione aggiornata e rischio residuo noto. | Developers, QA, operazioni, Product Owner. |
| Migrazione e ritiro | Decisione di sostituire il servizio; migrare o esportare dati, informare utenti, chiudere dipendenze. | Continuità o uscita concordata, dati conservati/eliminati secondo policy e servizio disattivato. | Sponsor, utenti, operazioni, sicurezza. |

Nella pratica alcune attività procedono in parallelo e le evidenze possono essere aggiornate più volte, soprattutto nei cicli iterativi.

### Delivery Waterfall e controllo dei cambiamenti

Il team approva una baseline con funzioni e vincoli della TodoList, passa il contratto ai progettisti, realizza frontend e servizio, poi esegue test di sistema e accettazione prima della release. Se durante i test emerge l'esigenza di confermare la cancellazione, il responsabile valuta impatto su interfaccia, criteri di accettazione, test e data di rilascio; approva la modifica e aggiorna gli artefatti. La baseline rende visibile il cambiamento, ma il feedback arriva quando parte del lavoro è già stata svolta.

### Incrementi Agile/Scrum e feedback

**Product Goal:** consentire agli utenti di gestire le proprie attività in modo affidabile. Dopo il refinement, il Product Owner ordina gli item; nel primo Sprint lo **Sprint Goal** è «creare e vedere i Todo». I Developers selezionano gli item, chiariscono criteri, progettano il minimo necessario, implementano e testano il flusso completo. Un item diventa parte dell'**Increment** solo se rispetta la DoD concordata, per esempio integrazione verificata, test pertinenti superati e comportamento osservabile.

L'Increment può essere distribuito in staging per ulteriori verifiche senza essere ancora rilasciato agli utenti; può anche essere rilasciato prima della Review se pronto. Alla Sprint Review il feedback fa riordinare gli item «completare» e «modificare» per il ciclo seguente. Se un item non raggiunge la DoD, resta fuori dall'Increment e torna al backlog per futura considerazione.

### Mappa ruoli–attività–deliverable e trade-off dei workflow

| Ruolo | Attività lungo il ciclo | Deliverable o decisione esemplificativa |
| --- | --- | --- |
| Business Analyst | Raccoglie bisogni e chiarisce scenari e vincoli con gli stakeholder. | Requisiti verificabili e ambiguità risolte. |
| Architect | Valuta confini, dati, integrazione e requisiti non funzionali. | Decisioni di design e rischi architetturali documentati. |
| Developer | Implementa, integra, testa e corregge il prodotto. | Incremento funzionante, modifiche revisionate e evidenze tecniche. |
| QA | Aiuta a prevenire difetti e verifica i risultati contro criteri e rischi. | Strategia di verifica, esiti dei test e difetti riproducibili. |
| DevOps Engineer | Automatizza delivery e osserva il servizio in esercizio. | Pipeline, configurazione di rilascio, segnali e procedure di recupero. |
| Product Owner | Ordina il backlog per massimizzare il valore e decide priorità di prodotto. | Product Goal, Product Backlog e decisioni sul rilascio con gli stakeholder. |
| Scrum Master | Favorisce l'efficacia di Scrum e l'eliminazione degli impedimenti. | Miglioramenti del processo e impedimenti resi visibili o risolti. |

La mappa descrive responsabilità possibili, non sette posizioni obbligatorie: in un piccolo team alcune attività sono condivise, mentre in un contesto regolato possono servire approvazioni separate.

| Workflow | Vantaggio nel ciclo | Costo o limite |
| --- | --- | --- |
| Waterfall | Baseline e handoff espliciti quando servono approvazioni formali. | Cambiamenti tardivi richiedono più rilavorazione. |
| Agile/Scrum | Feedback frequente su Increment utilizzabili e pianificazione adattiva. | Richiede disponibilità degli stakeholder e qualità continua. |
| Ibrido | Combina gate formali con consegne incrementali dove i vincoli lo permettono. | Più coordinamento; chiarire quali decisioni restano ai gate e quali al team. |

In una migrazione complessa, mantenere temporaneamente compatibili vecchie e nuove versioni, spostare i dati per passi verificabili e predisporre recupero prima di disattivare la precedente. Per l'**audit** conservare decisioni, versioni e prove richieste dal contesto; la retention e l'eliminazione dei dati vanno concordate con i responsabili, non dedotte dal solo spegnimento dell'applicazione.
