# Metodologie di sviluppo: Waterfall, Agile e Scrum

**Definizione:** le metodologie di sviluppo organizzano come un team pianifica, realizza, verifica e adatta un prodotto software. Waterfall privilegia fasi sequenziali; Agile esprime valori e principi; Scrum è un framework empirico per affrontare problemi complessi.

## Indice

- [SDLC e Waterfall](#sdlc-e-waterfall)
- [Agile: valori e principi](#agile-valori-e-principi)
- [Scrum: teoria e team](#scrum-teoria-e-team)
- [Scrum: eventi e artefatti](#scrum-eventi-e-artefatti)
- [Scrum pratico e Kanban](#scrum-pratico-e-kanban)
- [Altri approcci](#altri-approcci)
- [TodoList Angular e Node.js: confronto dei workflow](#todolist-angular-e-nodejs-confronto-dei-workflow)

## SDLC e Waterfall

### Fasi sequenziali: requisiti, design, implementazione, test, deployment e manutenzione

Il *Software Development Life Cycle* (SDLC) descrive il ciclo dalla richiesta alla manutenzione. Nel modello Waterfall le fasi procedono principalmente in sequenza:

| Fase | Risultato e criterio di passaggio |
| --- | --- |
| Requisiti | Bisogni e vincoli documentati, approvati dagli stakeholder. |
| Design | Architettura e specifiche coerenti con i requisiti. |
| Implementazione | Software costruito secondo il design. |
| Test | Difetti rilevati e requisiti verificati prima del rilascio. |
| Deployment | Versione distribuita e verificata nell'ambiente previsto. |
| Manutenzione | Correzioni e modifiche gestite dopo il rilascio. |

Documentazione e criteri di passaggio (*gate*) rendono verificabile ciò che è stato deciso; la sequenza non impedisce di tornare a una fase precedente, ma richiede di rivalutare gli artefatti successivi.

### Vantaggi, limiti, cambiamenti e rischi

- **Utile quando:** requisiti e vincoli sono relativamente stabili, servono approvazioni formali o una tracciabilità documentale forte.
- **Vantaggio:** milestone e responsabilità di fase facilitano pianificazione e controllo. **Limite:** il feedback sul software utilizzabile arriva spesso tardi; un errore nei requisiti può propagarsi.
- **Cambiamenti e rischi:** una richiesta tardiva passa per analisi d'impatto, revisione di design, test e piano di rilascio. Sono possibili prototipi e verifiche anticipate per ridurre incertezza, anche se non eliminano il costo di modifica.

## Agile: valori e principi

### Quattro valori e dodici principi del Manifesto Agile

Il [Manifesto Agile](https://agilemanifesto.org/) attribuisce più valore a persone e interazioni che a processi e strumenti; software funzionante che a documentazione esaustiva; collaborazione con il cliente che a negoziazione contrattuale; risposta al cambiamento che al solo rispetto del piano. Gli elementi a destra conservano valore: non sono vietati.

I [dodici principi](https://agilemanifesto.org/principles.html), sintetizzati senza riprodurne il testo, richiedono:

1. Soddisfare il cliente con consegne di valore precoci e continue.
2. Accogliere cambiamenti dei requisiti, anche tardivi.
3. Consegnare spesso software funzionante.
4. Far collaborare quotidianamente business e sviluppatori.
5. Sostenere persone motivate con ambiente, supporto e fiducia.
6. Favorire la conversazione diretta per comunicare efficacemente.
7. Misurare il progresso soprattutto con software funzionante.
8. Mantenere un ritmo di lavoro sostenibile.
9. Curare continuamente eccellenza tecnica e buon design.
10. Cercare la semplicità, evitando lavoro superfluo.
11. Lasciare emergere soluzioni da team che si organizzano autonomamente.
12. Riflettere periodicamente e correggere il modo di lavorare.

### Sviluppo iterativo e incrementale, collaborazione e feedback

**Iterativo** significa rivedere una soluzione alla luce di ciò che si apprende; **incrementale** significa aggiungere capacità utilizzabili al prodotto. Consegne frequenti permettono di raccogliere feedback del cliente e adattare le priorità. La qualità tecnica e un ritmo sostenibile evitano che ogni cambiamento aumenti il costo dei successivi.

### Agile vs Waterfall; Agile non equivale a Scrum

| Aspetto | Waterfall | Approccio Agile |
| --- | --- | --- |
| Pianificazione | Fasi e approvazioni definite in anticipo | Piano rivisto in base a risultati e feedback |
| Feedback | Spesso concentrato nelle fasi finali | Raccolto durante consegne frequenti |
| Cambiamenti | Gestiti con analisi d'impatto e revisione del piano | Accolti e riordinati in base al valore |
| Trade-off | Più tracciabilità iniziale, rischio di scoprire tardi errori di prodotto | Più adattabilità, richiede collaborazione continua e disciplina tecnica |

Agile è un insieme di valori e principi, **non** una singola procedura: Scrum è un framework compatibile con essi. Un progetto può adottare altre pratiche Agile; documentazione e pianificazione restano utili quando servono.

## Scrum: teoria e team

### Empirismo, trasparenza, ispezione, adattamento e valori

Secondo la [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html), Scrum è un framework leggero per generare valore in problemi complessi. L'**empirismo** usa risultati osservati per decidere: **trasparenza** rende visibili lavoro e stato, **ispezione** rileva scostamenti, **adattamento** modifica piano o processo. Cicli iterativi e incrementali limitano il rischio di puntare a lungo su ipotesi non verificate.

I cinque valori sono **commitment** (impegno verso obiettivi e colleghi), **focus** (attenzione allo Sprint), **openness** (apertura su lavoro e problemi), **respect** (rispetto delle competenze reciproche) e **courage** (coraggio di affrontare problemi e decisioni difficili).

### Product Owner, Scrum Master e Developers

Lo Scrum Team è cross-functional (riunisce le competenze necessarie a creare valore) e self-managing (decide internamente chi fa cosa, quando e come); non ha gerarchie o sottoteam interni. Le tre *accountability* sono distinte:

| Ruolo | Responsabilità |
| --- | --- |
| Product Owner | Massimizza il valore del prodotto; definisce il Product Goal e risponde di contenuto, chiarezza e ordinamento del Product Backlog, anche quando delega attività. |
| Scrum Master | Favorisce comprensione e applicazione di Scrum, efficacia del team e rimozione degli impedimenti; non è il capo gerarchico dei Developers. |
| Developers | Creano un Increment utilizzabile a ogni Sprint, pianificano e adattano lo Sprint Backlog e rispettano la Definition of Done. |

L'intero Scrum Team risponde della creazione di un Increment di valore; le accountability non assegnano il lavoro dall'alto.

## Scrum: eventi e artefatti

### Sprint, Sprint Goal e quattro eventi interni

Lo **Sprint** è un evento di durata fissa, al massimo un mese, che contiene tutto il lavoro e gli altri quattro eventi. Lo **Sprint Goal** è l'obiettivo unico dello Sprint: dà direzione senza fissare in modo immutabile ogni item.

| Evento | Scopo e partecipazione |
| --- | --- |
| Sprint Planning | L'intero Scrum Team definisce perché lo Sprint è utile (Goal), cosa selezionare dal Product Backlog e come produrre l'Increment; i Developers scelgono gli item e pianificano il lavoro. |
| Daily Scrum | I Developers ispezionano ogni giorno il progresso verso lo Sprint Goal e adattano il piano; Product Owner o Scrum Master partecipano come Developers se lavorano su item dello Sprint Backlog. |
| Sprint Review | Scrum Team e stakeholder chiave esaminano risultati e contesto, poi adattano la direzione e, se serve, il Product Backlog. |
| Sprint Retrospective | Lo Scrum Team esamina persone, interazioni, processi, strumenti e qualità per pianificare miglioramenti. |

### Product Backlog, Sprint Backlog e Increment

| Artefatto | Contenuto | Impegno associato |
| --- | --- | --- |
| Product Backlog | Elenco emergente e ordinato di ciò che serve a migliorare il prodotto; fonte del lavoro dello Scrum Team. | Product Goal |
| Sprint Backlog | Sprint Goal, item selezionati e piano dei Developers per realizzarli; si aggiorna durante lo Sprint. | Sprint Goal |
| Increment | Risultato concreto, integrato e verificato che avvicina al Product Goal; deve essere utilizzabile. | Definition of Done |

Possono nascere più Increment nello stesso Sprint. Un Increment conforme alla Definition of Done può essere consegnato prima della Sprint Review: la Review non è un gate di rilascio.

### Product Goal, Sprint Goal e Definition of Done

- **Product Goal:** stato futuro del prodotto e obiettivo di lungo periodo nel Product Backlog; orienta gli item successivi.
- **Sprint Goal:** singolo obiettivo dello Sprint, definito nel Planning e inserito nello Sprint Backlog; consente flessibilità su come raggiungerlo.
- **Definition of Done (DoD):** descrizione condivisa dello stato qualitativo richiesto per un Increment. Un item non conforme non è parte dell'Increment e torna al Product Backlog per futura considerazione. La DoD rende trasparente cosa significa «completato».

### Backlog refinement e flusso verso un Increment utilizzabile

Il **backlog refinement** scompone e chiarisce continuamente gli item del Product Backlog (per esempio dettagli, ordine e dimensione); è un'attività, **non** uno dei cinque eventi formali di Scrum.

Flusso: un'esigenza entra nel Product Backlog → il Product Owner la ordina rispetto al Product Goal → nel Planning i Developers selezionano gli item e pianificano verso lo Sprint Goal → durante lo Sprint adattano lo Sprint Backlog → gli item che rispettano la DoD formano un Increment utilizzabile → nella Review risultati e feedback possono modificare il Product Backlog.

### Fraintendimenti e antipattern Scrum

| Fraintendimento | Correzione |
| --- | --- |
| Daily Scrum come status report al manager | Serve ai Developers per ispezionare il progresso verso lo Sprint Goal e adattare il piano. |
| Review come approvazione al rilascio | È ispezione collaborativa; un Increment Done può essere rilasciato prima. |
| Sprint Backlog congelato | I Developers lo aggiornano durante lo Sprint; lo scope si può rinegoziare con il Product Owner senza compromettere lo Sprint Goal. |
| Tutti gli item selezionati devono finire | La selezione è un forecast, non una garanzia; gli item incompleti non diventano Increment. |
| Velocity come misura di rendimento individuale | È, quando usata, un dato storico del team per il forecast; usarla come target personale incentiva stime distorte. |

## Scrum pratico e Kanban

### User stories, acceptance criteria e forecast dello Sprint

Una **user story** descrive un bisogno dal punto di vista dell'utente; gli **acceptance criteria** chiariscono i comportamenti osservabili che lo soddisfano. Sono pratiche utili per discutere gli item, ma Scrum non impone quel formato. Nel Planning i Developers selezionano ciò che ritengono fattibile usando conoscenza del lavoro, prestazioni passate, capacità disponibile e DoD: il risultato è un **forecast**, non una promessa di completare ogni item.

### Story points, capacità e velocity: pratiche facoltative

La **stima** supporta la scelta degli item; gli **story points** esprimono una dimensione relativa, non ore. La **capacità** considera il tempo e le persone disponibili; la **velocity** indica quanto lavoro stimato il team ha completato in Sprint precedenti. Sono aiuti al forecast con incertezza, non misure precise né confronti affidabili tra team. Story points e velocity **non sono elementi obbligatori** della Scrum Guide; i Developers restano responsabili della dimensione degli item quando serve.

### Ordinamento del backlog e priorità che cambiano

Il Product Owner ordina il Product Backlog considerando valore, rischi e nuove informazioni. Durante lo Sprint i Developers possono chiarire o rinegoziare con il Product Owner lo scope dello Sprint Backlog, purché lo Sprint Goal resti perseguibile e la qualità non diminuisca. Una nuova priorità per il prodotto non interrompe automaticamente lo Sprint: solo il Product Owner può cancellarlo se il suo Goal è diventato obsoleto.

### Scrum vs Kanban: workflow, WIP, lead time e cycle time

Kanban è una strategia per ottimizzare il flusso di valore: secondo la [Kanban Guide (2025)](https://kanbanguides.org/the-kanban-guide/) richiede di definire e visualizzare il workflow, gestire attivamente gli item e migliorare il flusso. Il workflow rende espliciti inizio/fine, stati, politiche di passaggio e controllo del *work in progress* (WIP, lavoro iniziato e non finito). Limitare il WIP aiuta a non avviare più lavoro di quanto il sistema riesca a completare. Una board, da sola, non basta.

| Aspetto | Scrum | Kanban |
| --- | --- | --- |
| Cadenza e pianificazione | Sprint a durata fissa, Goal e Planning | Flusso continuo; selezione di nuovo lavoro quando c'è capacità, con politiche esplicite |
| Gestione del lavoro | Ispezione degli artefatti rispetto agli obiettivi | Controllo del WIP e dei blocchi per migliorare il flusso |
| Misura | Increment e progresso verso Product/Sprint Goal | WIP, throughput, età degli item e cycle time per guidare miglioramenti |

**Lead time**: tempo dalla richiesta del cliente alla consegna; **cycle time**: tempo da quando l'item entra nello stato «iniziato» a quando è «finito». Dichiarare esattamente i confini di misura: la Kanban Guide include il cycle time tra le metriche minime, mentre il lead time può aggiungere la vista sull'attesa prima dell'avvio. Kanban può integrare Scrum, se restano rispettati gli elementi essenziali di entrambi.

## Altri approcci

### Extreme Programming e Lean Software Development

**Extreme Programming (XP)** enfatizza feedback rapido e pratiche tecniche come pair programming, test-first e integrazione continua: utile quando i requisiti cambiano spesso, ma richiede disciplina e collaborazione. Per il ciclo di test, vedi le [strategie di test](44-tdd-bdd-testing-strategies.md).

**Lean Software Development** cerca valore per l'utente, riduce sprechi come attese e lavoro non necessario e migliora il flusso. Ottimizzare solo l'utilizzo delle persone può invece aumentare code e tempi di consegna.

### Approcci ibridi e trade-off

Un team può combinare pianificazione formale, consegne iterative e pratiche Kanban o XP per vincoli diversi. Questo può mantenere tracciabilità e feedback frequente, ma introduce costi di coordinamento e responsabilità poco chiare se le regole non sono esplicite. Un ibrido che omette elementi essenziali della Scrum Guide va descritto come **approccio ispirato a Scrum**, non come Scrum ufficiale.

## TodoList Angular e Node.js: confronto dei workflow

### Waterfall: sequenza delle fasi

Per la stessa TodoList [Angular](../../guides/angular/14-todolist-end-to-end.md) + [Express](../../guides/express/07-todolist-end-to-end.md), il team documenta prima requisiti (creare, leggere, modificare e cancellare Todo), poi design dell'interfaccia utente e del servizio, implementazione, test, deployment e manutenzione. Se dopo il design emerge la necessità di una conferma prima della cancellazione, aggiorna requisiti e design, rivede test e tempi: la modifica è possibile, con un costo di rilavorazione.

### Scrum: Product Goal, backlog, Sprint e Increment

**Product Goal:** consentire agli utenti di gestire le proprie attività con un'applicazione affidabile. Il Product Owner ordina il **Product Backlog**: creare e visualizzare Todo prima; completare, modificare e cancellare poi. Nel Planning il team definisce lo **Sprint Goal** «l'utente può creare e vedere le attività»; i Developers selezionano gli item e ne fanno un **forecast**. Al termine producono un **Increment utilizzabile** che rispetta la DoD condivisa (per esempio integrazione verificata, test pertinenti superati e comportamento documentato). Gli altri item restano nel Product Backlog. Per la struttura dell'applicazione, vedi anche [microservizi](42-microservices-architecture.md), senza assumere che la TodoList richieda più servizi.

### Review, Retrospective e adattamento

Alla **Sprint Review** gli stakeholder provano l'Increment e chiedono di rendere più evidente lo stato «completato»; il Product Owner valuta e riordina il backlog. Nella **Sprint Retrospective** il team rileva che i criteri di accettazione erano ambigui e decide di chiarirli prima di selezionare item simili. Il feedback sul prodotto e quello sul processo hanno scopi diversi.

| Workflow | Quando si verifica il risultato | Come entra il cambiamento |
| --- | --- | --- |
| Waterfall | Principalmente nella fase di test dopo implementazione | Analisi d'impatto e revisione degli artefatti approvati |
| Scrum | A ogni Increment utilizzabile e nella Review | Adattamento del backlog e del lavoro, rispettando lo Sprint Goal corrente |
