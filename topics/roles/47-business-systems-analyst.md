# Business Analyst e Systems Analyst

**Definizione:** il **Business Analyst (BA)** chiarisce bisogni, obiettivi e cambiamenti che possono creare valore; il **Systems Analyst (SA)** approfondisce come sistemi, dati e integrazioni debbano soddisfarli. Sono specializzazioni frequenti della business analysis, non due ruoli con confini universali: la stessa persona può svolgere entrambe le attività.

## Indice

- [Mandato e confini](#mandato-e-confini)
- [Requisiti e analisi dei sistemi](#requisiti-e-analisi-dei-sistemi)
- [Lavoro quotidiano, competenze e collaborazione](#lavoro-quotidiano-competenze-e-collaborazione)
- [TodoList, confronto dei ruoli e colloquio](#todolist-confronto-dei-ruoli-e-colloquio)

## Mandato e confini

### Scopo, responsabilità e decisioni: Business Analyst vs Systems Analyst

| Aspetto | Business Analyst | Systems Analyst |
| --- | --- | --- |
| Domanda prevalente | Quale problema di business risolviamo e per chi? | Quali comportamenti e scambi di dati servono fra i sistemi? |
| Ownership tipica | Analisi di bisogni, processi, stakeholder e requisiti; evidenzia valore e alternative. | Analisi funzionale del sistema, interfacce, regole, dati e vincoli d'integrazione. |
| Decisioni | Propone priorità e opzioni con evidenze; l'approvazione dipende dalla governance. | Propone specifiche e trade-off di soluzione; design e implementazione si concordano con Architect e Developers. |

Entrambi rendono le decisioni **verificabili** e mantengono coerenza tra bisogno, soluzione e risultati. Non rispondono da soli di budget, architettura, qualità del codice o esercizio. Il [Business Analysis Standard dell'International Institute of Business Analysis (IIBA)](https://www.iiba.org/knowledgehub/the-business-analysis-standard/) descrive attività come elicitation, analisi, gestione dei requisiti e valutazione della soluzione; queste attività possono essere distribuite fra più job title. Il suo [Business Analysis Body of Knowledge (BABOK)](https://www.iiba.org/career-resources/a-business-analysis-professionals-foundation-for-success/babok/) è un riferimento della pratica, non un organigramma.

### Business Analyst, Systems Analyst e Product Owner

Il **Product Owner (PO)** è una *accountability* formale di Scrum: massimizza il valore del prodotto e risponde dell'ordinamento e della trasparenza del Product Backlog, anche quando delega analisi o scrittura degli item. BA e SA sono job title organizzativi, non accountabilities previste dalla Scrum Guide. Un BA può supportare il PO con evidenze e chiarimenti; non ne eredita automaticamente l'autorità sulle priorità. Una persona può ricoprire più funzioni se capacità e contesto lo consentono, mantenendo chiare le decisioni.

Per ruoli, artefatti ed eventi ufficiali vedi [Scrum](../engineering/45-waterfall-agile-scrum.md#scrum-teoria-e-team) e la [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html).

## Requisiti e analisi dei sistemi

### Bisogni di business, stakeholder, elicitation e priorità

Si parte dal **bisogno** e da un risultato misurabile, non da una lista di funzionalità. L'analisi degli **stakeholder** identifica utenti, sponsor, supporto, sicurezza e altri soggetti che influenzano il cambiamento o ne subiscono gli effetti; serve a raccogliere punti di vista e conflitti, non a presumere che tutti abbiano lo stesso potere decisionale.

L'**elicitation** ottiene e chiarisce informazioni tramite interviste, workshop, osservazione, analisi di documenti o prototipi. Il BA conferma con gli interlocutori ciò che ha capito e distingue fatti, ipotesi e richieste ancora da validare. Per proporre una priorità valuta valore, rischio, urgenza, dipendenze e costo; in Scrum il PO ordina il Product Backlog.

### Requisiti funzionali e non funzionali; user stories e criteri di accettazione

| Tipo | Significato | Esempio |
| --- | --- | --- |
| Requisito funzionale | Capacità o comportamento che la soluzione deve offrire. | Creare un Todo con titolo valido e mostrarlo nell'elenco. |
| Requisito non funzionale | Qualità o vincolo della soluzione, con soglia e contesto verificabili. | Il salvataggio risponde entro un obiettivo di latenza concordato al carico previsto. |

Una **user story** esprime una necessità dal punto di vista dell'utente per favorire la conversazione; i **criteri di accettazione** precisano casi osservabili, inclusi errori e limiti. Nessuno dei due sostituisce automaticamente requisiti di sicurezza, dati o integrazione. Se il rischio lo richiede, aggiungere scenari e vincoli più dettagliati. Per il ciclo completo dei requisiti vedi il [ciclo di vita del software](../engineering/46-software-development-lifecycle.md#sdlc-scopo-e-governance).

### Use case, UML, BPMN, processi, integrazioni e flussi di dati

- **Use case:** descrive un obiettivo di un attore, il flusso principale e le alternative; utile quando eccezioni e interazioni sono troppo complesse per una sola user story.
- **[UML (Unified Modeling Language)](https://www.omg.org/uml/):** notazione per rappresentare aspetti di un sistema; un diagramma di casi d'uso mostra attori e obiettivi, uno di sequenza l'ordine degli scambi. Non prova da solo il comportamento implementato.
- **[BPMN (Business Process Model and Notation)](https://www.omg.org/bpmn/):** notazione per processi aziendali con attività, decisioni e partecipanti; utile per chiarire handoff e responsabilità di processo, non per dettagliare ogni chiamata software.
- **Flusso di dati e integrazioni:** indicare origine, destinazione, significato, trasformazioni, errori e proprietario dei dati. Il SA chiarisce il contratto con Architect e Developers, senza decidere da solo lo stile architetturale.

Scegliere il modello più piccolo che elimina un'ambiguità: processo BPMN per il workflow, sequenza UML per interazioni, tabella per regole o campi. Un diagramma senza decisione o verifica associata aggiunge manutenzione documentale.

### Validazione, tracciabilità e change management

**Verificare** un requisito significa controllare che sia chiaro, coerente e testabile; **validarlo** significa confermare con gli stakeholder che descriva il bisogno e il valore atteso. La **tracciabilità** collega bisogno → requisito → design → test → risultato, anche con una semplice matrice o link fra item. Permette di individuare copertura mancante e impatto di un cambiamento.

Nel **change management** si registra la richiesta, si valutano benefici, costi, rischi, dipendenze e artefatti da aggiornare, poi il decisore competente approva, rinvia o rifiuta. Il BA/SA prepara l'analisi e mantiene la versione concordata; non assume che una propria proposta equivalga all'approvazione. Dopo il rilascio, feedback e misure della soluzione possono smentire un'ipotesi iniziale e richiedere nuova analisi.

## Lavoro quotidiano, competenze e collaborazione

### Attività, hard e soft skills, strumenti e artefatti

Una giornata può alternare colloqui con utenti, chiarimento di item con il team, analisi di un errore di processo, revisione di criteri di accettazione e verifica del risultato consegnato. In un progetto il BA/SA prepara workshop, osserva i flussi esistenti, documenta le decisioni e segue modifiche e dipendenze fino alla validazione.

| Competenza | Applicazione pratica |
| --- | --- |
| **Hard skills** | Modellare processi e dati, leggere contratti tra sistemi, distinguere requisiti e design, definire criteri verificabili, analizzare impatti e metriche. |
| **Soft skills** | Ascolto, facilitazione, scrittura chiara, negoziazione di conflitti e capacità di esplicitare incertezza senza promettere soluzioni premature. |
| **Conoscenza di dominio** | Comprendere regole, utenti, vincoli e indicatori del contesto; chiedere agli esperti quando una regola è incerta. |

Strumenti tipici: issue tracker per item e dipendenze, documenti condivisi per decisioni, diagrammi o tabelle per processi e dati, prototipi per ottenere feedback. Gli artefatti utili sono mappa degli stakeholder, stato attuale/futuro del processo, requisiti e criteri, use case, flussi di integrazione, matrice di tracciabilità e analisi d'impatto. La forma dipende dal rischio e dai destinatari, non dal tool.

### Interazioni, accountability e progressione Junior–Expert

Il BA/SA lavora con utenti e sponsor per chiarire il valore, con Product Owner per priorità e backlog, con [Architect](48-software-solution-architect.md) e [Developers](51-scrum-developers.md) per fattibilità e contratti, con chi cura la Quality Assurance (QA) per copertura e con [DevOps Engineer](49-devops-engineer.md) per vincoli operativi. Può proporre un requisito o una soluzione, ma la decisione su priorità, architettura e rilascio segue le responsabilità concordate; rendere esplicito **chi decide** evita approvazioni implicite.

| Livello indicativo | Autonomia e impatto attesi |
| --- | --- |
| Junior | Chiarisce scenari circoscritti con supporto, registra decisioni e riconosce ambiguità. |
| Mid | Conduce elicitation, modella un flusso completo e negozia criteri con più interlocutori. |
| Senior | Gestisce requisiti conflittuali e cambiamenti fra sistemi, propone opzioni con rischi e dati. |
| Expert | Imposta pratiche e confini di analisi fra team, guida decisioni ad alto impatto e verifica il valore ottenuto. |

Questi livelli descrivono capacità professionali possibili, non titoli o poteri definiti da IIBA o Scrum.

### Handoff Waterfall e collaborazione Agile/Scrum

In **Waterfall** il BA/SA può consegnare una baseline di requisiti e specifiche ai progettisti; per cambiarla servono analisi d'impatto e approvazioni previste dalla governance. Il rischio è scoprire tardi che un requisito formalmente approvato non risolve il bisogno. In **Agile/Scrum** l'analisi continua con refinement, criteri condivisi e feedback sugli Increment; documentazione e tracciabilità restano utili, ma vengono aggiornate insieme al prodotto. Il BA non diventa Product Owner per il solo fatto di scrivere user stories. Per il confronto dei workflow vedi [Waterfall, Agile e Scrum](../engineering/45-waterfall-agile-scrum.md).

## TodoList, confronto dei ruoli e colloquio

### Bisogno e requisiti della TodoList Angular e Node.js

**Bisogno:** aiutare un piccolo team a non perdere attività aperte. Il BA consulta utenti, sponsor e supporto; il SA verifica con gli sviluppatori il passaggio dal form [Angular](../../guides/angular/14-todolist-end-to-end.md) al servizio [Node.js/Express](../../guides/express/07-todolist-end-to-end.md), alla persistenza e alla risposta di errore.

- **Requisito funzionale:** creare un Todo con titolo non vuoto e mostrarlo nell'elenco; il titolo viene ripulito dagli spazi ai bordi e `completed` parte da `false`.
- **Vincolo non funzionale esemplificativo:** con 50 utenti concorrenti in un ambiente rappresentativo, almeno il 95% delle richieste di creazione deve ricevere risposta dal servizio entro 500 ms durante una prova di carico concordata. È un obiettivo ipotetico, da negoziare e misurare.
- **Criterio di accettazione:** dato un titolo valido, dopo il salvataggio l'utente vede il nuovo Todo non completato; un titolo composto solo da spazi viene rifiutato con un messaggio comprensibile. Il contratto e i codici di risposta sono nel [capitolo Express](../../guides/express/07-todolist-end-to-end.md#modello-e-contratto-rest).
- **Cambiamento tardivo:** se viene richiesta una data di scadenza, il BA chiarisce valore e priorità con il Product Owner; il SA mappa impatti su form, modello dati, contratto, migrazione e test. In Waterfall si rivede la baseline; in Scrum il PO valuta l'ordine del backlog. L'analisi non implica che la funzionalità sia stata approvata.

### Matrice delle responsabilità fra i cinque ruoli

La tabella indica il **contributo prevalente**, non esclusività o organigramma. Il Product Owner conserva l'accountability Scrum per valore e ordinamento del Product Backlog; i Developers per l'Increment utilizzabile.

| Ruolo | Bisogno e requisiti | Architettura | Delivery e operazioni | Efficacia Scrum | Increment e qualità |
| --- | --- | --- | --- | --- | --- |
| BA / SA | Analisi e validazione del bisogno | Vincoli, flussi e integrazioni | Requisiti operativi | Chiarisce item con il PO | Criteri di accettazione |
| Software / Solution Architect | Analizza quality attributes | Scelte e trade-off architetturali | Design per operabilità | Supporto alle decisioni tecniche | Vincoli di qualità |
| DevOps Engineer | Raccoglie vincoli di esercizio | Feedback su infrastruttura | Automazione, monitoraggio e recupero | Aiuta su impedimenti tecnici | Gate e segnali post-release |
| Scrum Master | Favorisce trasparenza | Nessuna ownership tecnica prescritta | Supporta rimozione impedimenti | Accountability per efficacia Scrum | Facilita miglioramento del processo |
| Developers Scrum | Chiariscono item e fattibilità | Design implementativo condiviso | Collaborano a delivery ed esercizio | Adattano il proprio piano | Accountability per Increment e Definition of Done |

### Domande di colloquio e trade-off

**Temi ricorrenti:** distinguere bisogno, requisito e design; spiegare come verificare e validare un requisito; scegliere user story, use case o diagramma; gestire richieste in conflitto, dipendenze e cambiamenti; chiarire chi ordina il backlog in Scrum.

**Trade-off pratici:** una specifica dettagliata riduce ambiguità nei confini critici ma costa da mantenere; una story breve accelera il feedback ma può lasciare impliciti errori e vincoli. Tracciare tutto senza selezione crea rumore, mentre omettere legami fra requisiti e test rende difficile l'analisi d'impatto. Il BA/SA sceglie il livello di dettaglio in base a rischio, complessità e interlocutori, e verifica con dati e utenti dopo la consegna.
