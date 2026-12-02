# Scrum Master

**Definizione:** lo **Scrum Master** è una delle tre accountability dello Scrum Team. Risponde dell'adozione di Scrum come definito nella [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html) e dell'efficacia del team, aiutando persone e organizzazione a migliorare le proprie pratiche nel framework.

## Indice

- [Accountability e confini](#accountability-e-confini)
- [Coaching, eventi e impedimenti](#coaching-eventi-e-impedimenti)
- [Competenze, collaborazione e crescita](#competenze-collaborazione-e-crescita)
- [TodoList e trade-off da colloquio](#todolist-e-trade-off-da-colloquio)

## Accountability e confini

### Scrum Guide: scopo, responsabilità e autorità

Lo Scrum Master aiuta tutti a comprendere teoria e pratica di Scrum e crea le condizioni per un lavoro efficace. Serve lo Scrum Team e l'organizzazione: supporta **self-management**, **cross-functionality**, Increment di valore conformi alla **Definition of Done**, rimozione degli impedimenti ed eventi produttivi entro i rispettivi timebox. Aiuta anche il Product Owner a gestire efficacemente Product Goal e Product Backlog.

La sua **accountability** riguarda l'efficacia di Scrum, non l'assegnazione delle attività, la valutazione gerarchica dei Developers o il risultato tecnico di ogni modifica. Il team decide internamente chi fa cosa, quando e come; il [Product Owner](../engineering/45-waterfall-agile-scrum.md#product-owner-scrum-master-e-developers) risponde del valore e dell'ordinamento del Product Backlog. Lo Scrum Master può facilitare decisioni, rendere visibili ostacoli ed esercitare influenza senza avere autorità gerarchica. Eventuali poteri organizzativi aggiuntivi vanno esplicitati e non sono prescritti da Scrum.

### Empirismo, valori Scrum ed efficacia del team

L'**empirismo** basa le decisioni sull'esperienza osservata. Lo Scrum Master favorisce **trasparenza** di lavoro e risultati, **ispezione** di progressi e problemi, e **adattamento** tempestivo: se un blocco all'integrazione emerge al Daily Scrum, il team chiarisce l'impatto sullo Sprint Goal e modifica il piano. I cinque valori — **commitment, focus, openness, respect e courage** — guidano queste interazioni; una metrica che induce a nascondere problemi contraddice la trasparenza. Per definizioni complete vedi [teoria Scrum](../engineering/45-waterfall-agile-scrum.md#empirismo-trasparenza-ispezione-adattamento-e-valori).

L'efficacia non equivale a completare ogni item selezionato. Segnali utili sono un Increment utilizzabile, ostacoli affrontati, feedback degli stakeholder incorporato e miglioramenti verificabili nelle modalità di lavoro. Usare misure come tempi di attesa o difetti per apprendere, considerando contesto e possibili incentivi distorti; il solo numero di cerimonie o la velocity non provano efficacia.

### Scrum Master vs Project Manager vs Agile Coach

| Ruolo | Focus tipico | Confine da chiarire |
| --- | --- | --- |
| **Scrum Master** | Accountability Scrum per adozione del framework ed efficacia dello Scrum Team; coaching e facilitazione. | Non dirige i Developers né possiede il Product Backlog. |
| **Project Manager** | Coordinamento di scope, budget, scadenze, dipendenze e reporting di un progetto, secondo l'organizzazione. | Le sue autorità non si trasferiscono automaticamente all'accountability Scrum Master. |
| **Agile Coach** | Supporto all'adozione e al miglioramento di pratiche Agile, spesso su più team o a livello organizzativo. | Non è un'accountability definita dalla Scrum Guide. |

Una persona può avere più incarichi, ma deve chiarire quando agisce come facilitatore e quando esercita un'autorità diversa. Scrum non richiede un Project Manager o un Agile Coach; l'organizzazione può comunque averne bisogno per attività esterne al framework. Il confronto con [Waterfall e Agile](../engineering/45-waterfall-agile-scrum.md#agile-vs-waterfall-agile-non-equivale-a-scrum) riguarda il modo di lavorare, non una gerarchia di job title.

## Coaching, eventi e impedimenti

### Facilitation di eventi, artefatti e impegni

Lo **Sprint** contiene quattro eventi interni: **Sprint Planning**, **Daily Scrum**, **Sprint Review** e **Sprint Retrospective**. Lo Scrum Master assicura che si svolgano, siano positivi e produttivi e rispettino il timebox; non deve moderare ogni evento. Il Daily Scrum è dei Developers, che scelgono struttura e tecnica per ispezionare il progresso verso lo Sprint Goal. Nel Planning l'intero team collabora alla definizione dello Sprint Goal; i Developers selezionano gli item e pianificano il lavoro. Review e Retrospective richiedono rispettivamente adattamento del prodotto e del modo di lavorare. Per scopi e partecipazione vedi [eventi Scrum](../engineering/45-waterfall-agile-scrum.md#sprint-sprint-goal-e-quattro-eventi-interni).

| Artefatto e impegno | Come lo Scrum Master aiuta la trasparenza |
| --- | --- |
| **Product Backlog / Product Goal** | Aiuta Product Owner e stakeholder a rendere chiaro l'obiettivo e gli item; il Product Owner resta accountable per la gestione del backlog. |
| **Sprint Backlog / Sprint Goal** | Favorisce la comprensione dell'obiettivo e la visibilità degli ostacoli; il piano appartiene ai Developers e cambia con ciò che apprendono. |
| **Increment / Definition of Done** | Aiuta il team a concentrarsi su valore e qualità; non dichiara personalmente «Done» un lavoro che non soddisfa la definizione. |

**Backlog refinement** è un'attività continua, non un evento Scrum formale. Board, template e retrospettive strutturate sono strumenti facoltativi: servono quando migliorano comprensione o adattamento, non perché «previsti dalla Guide».

### Coaching di Product Owner, Developers e organizzazione

- **Developers e team:** aiuta a sviluppare self-management e competenze trasversali, a lavorare verso un Increment di valore e a discutere problemi di collaborazione senza assegnare compiti dall'alto.
- **Product Owner:** aiuta a trovare tecniche per Product Goal e Product Backlog efficaci, item comprensibili, pianificazione empirica e collaborazione con stakeholder quando utile.
- **Organizzazione:** forma e consiglia sull'adozione di Scrum, rende visibili barriere tra stakeholder e team e aiuta a cambiarle. Un vincolo imposto da un reparto esterno può richiedere un intervento organizzativo, non solo un accordo nel team.

Il coaching pone domande, offre osservazioni e rende possibile una decisione consapevole; può includere insegnare una pratica o facilitare una conversazione. Non sostituisce le accountability del Product Owner e dei Developers. Le competenze tecniche aiutano a capire un impedimento, ma la scelta di design resta di chi realizza l'Increment.

### Rimozione degli impedimenti e antipattern

Un **impedimento** limita il progresso dello Scrum Team verso lo Sprint Goal: per esempio, il team non può verificare il flusso Angular–API perché manca un ambiente di integrazione. Lo Scrum Master aiuta a renderlo visibile, a trovare chi può agire, a seguire la soluzione e a rimuovere barriere esterne. «Causare la rimozione» non significa risolvere personalmente ogni problema: i Developers possono correggere la configurazione; l'organizzazione può sbloccare accessi o risorse.

Antipattern: trasformare il Daily Scrum in un report allo Scrum Master, prendere note come unico contributo, assegnare task, schermare permanentemente il team da ogni stakeholder o diventare il proprietario di tutti gli impedimenti. Un facilitatore efficace migliora la capacità del team di affrontare problemi, senza diventare un collo di bottiglia. Escalation e intervento diretto sono appropriati quando un blocco supera l'autorità del team o richiede una risposta urgente.

## Competenze, collaborazione e crescita

### Attività, hard e soft skills, strumenti e artefatti

Una giornata può includere osservare il lavoro, preparare una facilitazione mirata, parlare con il Product Owner di item poco chiari, aiutare a risolvere una dipendenza esterna e verificare se un miglioramento deciso in Retrospective ha funzionato. Nel progetto contribuisce a rendere praticabili eventi, feedback e collaborazione con stakeholder; non è il segretario del team.

| Area | Competenze e risultati utili |
| --- | --- |
| **Hard skills e conoscenza del dominio** | Comprendere Scrum Guide, flusso di prodotto, rischi di delivery, test e dipendenze del contesto abbastanza da porre domande pertinenti; non serve essere il massimo esperto di Angular o Node.js. |
| **Soft skills** | Ascolto, facilitazione, coaching, gestione dei conflitti, comunicazione chiara e capacità di intervenire senza togliere autonomia. |
| **Strumenti e pratiche** | Board visibile, dati di flusso, tecniche di facilitazione e brevi esperimenti di miglioramento, scelti in base al problema. |

Artefatti possibili sono una decisione di miglioramento con verifica prevista, un impedimento visibile con prossimo passo e owner, o un accordo di collaborazione con stakeholder. Sono supporti locali, non nuovi artefatti obbligatori di Scrum; non duplicano Product Backlog, Sprint Backlog e Increment.

### Interazioni e progressione Junior–Expert

Lo Scrum Master collabora con [Developers](51-scrum-developers.md), Product Owner, [analisti](47-business-systems-analyst.md), [architetti](48-software-solution-architect.md), [DevOps Engineer](49-devops-engineer.md) e stakeholder. Aiuta a chiarire chi può decidere: priorità di prodotto al Product Owner, piano tecnico ai Developers, rimozione di barriere organizzative a chi ne ha l'autorità. Risponde del miglioramento dell'efficacia Scrum, non del budget o delle performance individuali, salvo un distinto incarico aziendale.

| Esperienza indicativa | Autonomia e impatto |
| --- | --- |
| Junior / in crescita | Con supporto, comprende la Guide, facilita conversazioni circoscritte e distingue impedimenti da semplici attività da completare. |
| Mid | Aiuta un team a ispezionare il proprio lavoro e a risolvere impedimenti ricorrenti, verificando l'effetto dei cambiamenti. |
| Senior | Lavora su dipendenze fra team e stakeholder, adatta il coaching al contesto e rende visibili ostacoli organizzativi. |
| Expert | Sostiene l'adozione e l'apprendimento su più team, sviluppa altri facilitatori e confronta risultati senza imporre rituali uniformi. |

Questi livelli descrivono competenze professionali, **non** categorie previste dalla Scrum Guide.

### Scrum vs handoff Waterfall: limiti del ruolo

In un workflow **Waterfall** requisiti, design, implementazione e test possono passare tra gruppi tramite handoff; chi coordina il progetto può gestire baseline e approvazioni. In **Scrum** lo Scrum Master favorisce collaborazione, feedback e adattamento entro ogni Sprint: non replica un Project Manager di fase. Se un'azienda usa entrambi i modelli, chiarire mandati e vincoli; chiamare «Scrum Master» un responsabile di pianificazione e controllo non rende il workflow Scrum. Per la differenza di ciclo vedi [SDLC](../engineering/46-software-development-lifecycle.md#sdlc-in-waterfall).

Il ruolo non può garantire da solo valore, qualità tecnica o accesso alle risorse. Se l'organizzazione non abilita autonomia, trasparenza e collaborazione, lo Scrum Master può evidenziare il problema e lavorare per cambiarlo, ma non risolverlo con una nuova cerimonia.

## TodoList e trade-off da colloquio

### Facilitare il lavoro sulla TodoList Angular e Node.js

Nel progetto [TodoList Angular](../../guides/angular/14-todolist-end-to-end.md) e [Node.js/Express](../../guides/express/07-todolist-end-to-end.md), il Product Owner propone il valore di «creare e vedere i Todo». Durante lo Sprint Planning lo Scrum Master facilita la discussione perché lo Scrum Team definisca uno **Sprint Goal** chiaro; i Developers selezionano gli item e decidono come integrare interfaccia, API e persistenza. Una decisione concreta di facilitazione è rendere l'integrazione end-to-end verificabile presto, senza imporre un design tecnico.

**Impedimento visibile, artefatto facoltativo:** «L'ambiente condiviso non consente al frontend di raggiungere l'API di test». Il team registra impatto sul Goal, persona che può sbloccare l'accesso, prossimo passo e momento di verifica. Lo Scrum Master coinvolge chi gestisce l'ambiente e segue l'esito; i Developers scelgono e implementano la soluzione tecnica. Il Product Owner valuta l'ordine del Product Backlog; Developers e Product Owner possono rinegoziare lo scope dello Sprint Backlog senza compromettere lo Sprint Goal. Alla Review il team mostra l'Increment utilizzabile; in Retrospective verifica se la dipendenza ambientale è stata eliminata alla radice.

### Temi di colloquio e fraintendimenti

**Temi ricorrenti:** le due accountability dello Scrum Master; empirismo e valori; chi definisce lo Sprint Goal; chi gestisce Product Backlog e Sprint Backlog; Daily Scrum dei Developers; intervento su un impedimento esterno; differenza fra facilitare, decidere e fare il lavoro al posto del team.

**Trade-off:** facilitare poco lascia conflitti o blocchi invisibili; dirigere ogni scelta riduce self-management. Una board e molte metriche aiutano solo se migliorano trasparenza e decisioni; usate come controllo individuale possono nascondere problemi. La Retrospective è utile quando porta a un cambiamento verificabile, non quando produce una lista di azioni senza seguito.
