# AI-Native Software Engineering — Glossario operativo

> Riferimento per un progetto Angular + Java con Claude Code, agenti, skill, Figma, MCP e engineering loop.

## Indice

- [Concetti fondamentali](#1-concetti-fondamentali)
- [Context Engineering](#2-context-engineering)
- [Prompt, skill, agenti e strumenti](#3-prompt-skill-agenti-e-strumenti)
- [File e convenzioni del repository](#4-file-e-convenzioni-del-repository)
- [MCP — Model Context Protocol](#5-mcp--model-context-protocol)
- [Figma e Design-to-Code](#6-figma-e-design-to-code)
- [Engineering Loop e qualità](#7-engineering-loop-e-qualità)
- [Governance, sicurezza e permessi](#8-governance-sicurezza-e-permessi)
- [Applicazione ad Angular e Java](#9-applicazione-ad-angular-e-java)
- [Evals e metriche](#10-evals-e-metriche)
- [Dieci principi operativi](#11-dieci-principi-operativi)
- [Documentazione di riferimento](#12-documentazione-di-riferimento)

## 1. Concetti fondamentali

| Termine | Definizione |
|---|---|
| **AI-Native Software Engineering** | Progettazione del processo di sviluppo affinché gli agenti AI possano operare con contesto, strumenti, vincoli e verifiche integrati. |
| **LLM (Large Language Model)** | Modello linguistico che interpreta istruzioni, elabora informazioni e genera output. |
| **AI Agent** | Sistema che utilizza un modello, strumenti e un ciclo operativo per perseguire un obiettivo. |
| **Agentic Coding** | Sviluppo software tramite agenti capaci di analizzare, pianificare, modificare codice e verificarne i risultati. |
| **Harness** | Indica l'insieme di componenti software che circondano un modello o un agente AI e ne gestiscono il funzionamento operativo |
| **Agent Harness** | Ambiente operativo che integra modello, strumenti, gestione del contesto, permessi e ciclo di esecuzione. |
| **Harness Engineering** | Progettazione e miglioramento dell'ambiente che rende gli agenti affidabili, controllabili e verificabili. |
| **Inference** | È il processo attraverso cui un modello di intelligenza artificiale utilizza ciò che ha imparato durante l'addestramento (training) per generare una risposta, fare una previsione o prendere una decisione a partire da nuovi dati. |
| **Agent Inference** | È il processo attraverso cui un agente AI utilizza un modello per ragionare, decidere cosa fare, utilizzare strumenti esterni, eseguire azioni e raggiungere un obiettivo, eventualmente attraverso più passaggi. |
| **Inference Engineering** | È la disciplina che si occupa di ottimizzare l'esecuzione dei modelli AI in produzione, migliorando velocità, costi, utilizzo della memoria, scalabilità e qualità delle risposte. |
| **Prompt Engineering** | Progettazione delle istruzioni e degli esempi forniti al modello. |
| **Context Engineering** | Selezione, organizzazione, recupero e aggiornamento delle informazioni disponibili al modello durante il lavoro. |
| **Skill Engineering** | Progettazione, manutenzione e valutazione delle procedure riutilizzabili degli agenti. |
| **Agent Engineering** | Progettazione delle responsabilità, capacità, strumenti e limiti degli agenti. |
| **Agent Orchestration** | Coordinamento di agenti, skill, strumenti, dipendenze e passaggi operativi. |
| **Agentic Workflow** | Processo composto da più passaggi eseguiti o coordinati da agenti. |
| **Intent-Driven Development** | Parte dal problema, dal risultato desiderato e dai vincoli: l'agente aiuta a chiarirli e tradurli in lavoro verificabile, senza decidere regole di prodotto mancanti. |
| **Spec-Driven Development** | Sviluppo guidato da specifiche esplicite e criteri di accettazione verificabili. |
| **Intent vs spec** | L'intento chiarisce perché e quale risultato serve; la specifica definisce comportamenti, limiti e prove di completamento. La seconda si aggiorna se cambia il primo. |
| **Model Routing** | Selezione del modello in funzione di complessità, rischio, costo, latenza e capacità necessarie. |
| **AI Slop** | Contenuto generato dall'intelligenza artificiale di bassa qualità, superficiale, ridondante o privo di reale valore. |
| **AI Code Slop** | Manifestazione specifica dell'AI Slop nel codice sorgente. Codice generato rapidamente senza sufficiente attenzione all'architettura, alla manutenibilità, alla qualità e alle convenzioni progettuali. |
| **Hallucination (Allucinazione)** | Fenomeno per cui un modello AI produce informazioni false, inventate o non supportate dalle fonti disponibili, presentandole come attendibili. |
| **AI Governance** | Insieme di policy, responsabilità e controlli che disciplinano l'utilizzo dell'AI. |

## 2. Context Engineering

| Termine | Definizione |
|---|---|
| **Context Window** | Quantità di token che il modello può gestire nel contesto di una richiesta o sessione, secondo i suoi limiti. |
| **Token** | Unità di elaborazione del modello, generalmente corrispondente a una parola o parte di essa. |
| **Context Budget** | Budget di token riservato alle informazioni necessarie per svolgere un task. |
| **Context Router** | Meccanismo dichiarativo o programmatico che identifica quali istruzioni, skill e risorse caricare per il task. |
| **Context Assembly** | Composizione del contesto pertinente prima o durante l'esecuzione. |
| **Context Reuse** | Riutilizzo di informazioni già raccolte e ancora valide. |
| **Prompt Reuse** | Riutilizzo di template e istruzioni standardizzati. |
| **Prompt Caching** | Riutilizzo computazionale di parti del prompt, quando supportato dal provider; non equivale a memoria persistente. |
| **Context Compaction** | Sintesi o compressione del contesto per ridurne la dimensione, con possibile perdita di dettagli. |
| **Context Pollution** | Accumulo di informazioni inutili, duplicate o fuorvianti. |
| **Context Drift** | Perdita progressiva di allineamento con obiettivi, requisiti o vincoli iniziali. |
| **Context Rot** |
Degradazione della capacità del modello di utilizzare efficacemente il contesto, spesso associata all'aumento della sua lunghezza e complessità. |
| **AI Observability** | Capacità di osservare, tracciare e analizzare il comportamento degli agenti AI attraverso log, metriche, chiamate agli strumenti, costi, errori e risultati. |
| **Grounding** | Ancoraggio delle conclusioni a fonti verificabili, codice, documentazione e risultati degli strumenti. |
| **Progressive Disclosure** | Caricamento iniziale delle informazioni essenziali e successivo approfondimento solo quando necessario. |
| **Just-in-time Context** | Recupero del contesto pertinente nel momento in cui serve. |
| **Single Source of Truth (SSOT)** | Fonte autorevole unica per una determinata informazione. |
| **Persistent Context** | Informazioni conservate tra sessioni tramite file o altri sistemi persistenti. |
| **Knowledge Persistence** | Conservazione strutturata di conoscenze utili e verificabili. |
| **Session Reuse** | Continuazione o ripresa di una sessione operativa precedente. |
| **Project Inventory** | Indice delle risorse esistenti: componenti, servizi, API, pattern, token e percorsi del repository. |
| **Component Reuse** | Riutilizzo di componenti esistenti invece di crearne duplicati. |
| **Skill Reuse** | Applicazione della stessa procedura riutilizzabile a task differenti. |
| **Source of Truth** | Fonte da consultare per verificare un dato: ad esempio codice, contratto API o design approvato. |

**Best practice:** caricare soltanto il contesto pertinente, verificare che sia aggiornato, distinguere fatti e ipotesi e non salvare segreti. L'inventario indicizza il codice, non lo sostituisce.

## 3. Prompt, skill, agenti e strumenti

| Termine | Definizione |
|---|---|
| **Prompt** | Istruzione che descrive obiettivo, requisiti e risultato atteso. |
| **Skill** | Procedura riutilizzabile contenente istruzioni e, se necessario, riferimenti, esempi o script. |
| **Prepackaged Skill** | Skill generica predisposta per una tecnologia o attività, utilizzabile in più progetti. |
| **Project Skill** | Skill adattata alle convenzioni, al dominio e alle risorse di uno specifico progetto. |
| **Subagent** | Agente delegato a una responsabilità circoscritta, eventualmente con contesto e strumenti propri. |
| **Orchestrator Agent** | Agente che pianifica, assegna attività, coordina risultati e gestisce dipendenze. |
| **Tool** | Capacità invocabile dall'agente, come leggere un file, eseguire un test o recuperare un design. |
| **Tool Calling** | Invocazione strutturata di uno strumento da parte del modello. |
| **Tool Schema** | Contratto che descrive gli input e, quando previsti, gli output di uno strumento. |
| **Hook** | Operazione automatica attivata da un evento del ciclo operativo, ad esempio prima di una modifica. |
| **Handoff** | Passaggio di responsabilità, contesto e risultati fra agenti. |
| **Plan Mode** | Modalità di analisi e pianificazione precedente all'implementazione, secondo le capacità del client. |
| **Human in the Loop (HITL)** | Coinvolgimento umano nei punti decisionali o nelle operazioni che richiedono supervisione. |

### Distinzione rapida

- **Prompt:** cosa fare.
- **Skill:** come farlo.
- **Agent:** chi svolge il compito.
- **Tool / MCP:** con quali capacità e risorse.
- **Context Router:** quali informazioni caricare.
- **Guardrail:** entro quali limiti operare.
- **Hook:** cosa eseguire automaticamente al verificarsi di un evento.
- **Engineering Loop:** come verificare e migliorare il risultato.

### Caratteristiche di una buona skill

- **Discoverable:** nome e descrizione indicano chiaramente quando utilizzarla.
- **Focused:** responsabilità precisa e circoscritta.
- **Reusable:** utilizzabile per più task.
- **Composable:** combinabile con altre skill.
- **Testable:** risultato verificabile.
- **Versioned:** mantenuta sotto controllo versione.
- **Grounded:** basata su fonti e codice reali.

## 4. File e convenzioni del repository

| File o directory | Responsabilità |
|---|---|
| `AGENTS.md` | Istruzioni progettuali destinate agli agenti compatibili: workflow, convenzioni, vincoli e verifiche. |
| `CLAUDE.md` | Istruzioni persistenti specifiche di Claude Code; può richiamare le regole comuni. |
| `SKILL.md` | File principale di una skill, normalmente con front matter YAML e istruzioni Markdown. |
| `context-router.md` | Regole di selezione e caricamento del contesto per tipologia di task. |
| `inventory.md` | Inventario delle risorse riutilizzabili del progetto. |
| `architecture.md` | Architettura, pattern e vincoli tecnici. |
| `approval-policy.md` | Operazioni e file per cui è necessaria approvazione umana. |
| `engineering-loop.md` | Fasi operative, verifiche e condizioni di arresto. |
| `model-routing.md` | Criteri di scelta del modello. |
| `.claude/settings.json` | Configurazioni progettuali Claude Code, incluse impostazioni di permessi e hook supportate. |
| `.claude/rules/` | Regole modulari per Claude Code. |
| `.claude/agents/` | Definizioni dei subagent progettuali per Claude Code. |
| `.claude/skills/` | Skill progettuali per Claude Code. |
| `.agents/skills/` | Directory utilizzata da alcuni client per skill condivise; il supporto dipende dallo strumento. |
| `.mcp.json` | Configurazione dei server MCP a livello di progetto nei client che supportano questo formato. |
| `.ai/` | Possibile directory comune per contesto e policy AI-native. |
| `ADR` (Architecture Decision Record) | Documento che registra una decisione architetturale, motivazioni e conseguenze. |
| `llms.txt` | Convenzione proposta per indicizzare documentazione destinata anche ai modelli. |
| `evals/` | Casi di valutazione e risultati attesi per skill, agenti e workflow. |
| `references/` | Documentazione di approfondimento di una skill. |
| `scripts/` | Script di supporto e validazione di una skill. |
| `assets/` | Template e risorse riutilizzabili. |

**Nota:** i nomi `context-router.md`, `inventory.md`, `.ai/` e simili sono convenzioni progettuali, non standard caricati automaticamente da ogni agente. La struttura reale va verificata nel repository e nella configurazione del client.

La **documentazione leggibile dagli agenti** usa titoli e nomi coerenti, percorsi reali, esempi brevi e una fonte canonica per ogni regola. Questo facilita la ricerca di contesto pertinente e riduce istruzioni contraddittorie; `llms.txt` può aiutare a indicizzare le fonti, ma il suo caricamento dipende dal client e non corregge documenti obsoleti.

## 5. MCP — Model Context Protocol

MCP è un protocollo di integrazione tra applicazioni AI e sistemi esterni. Non è un modello, una skill o un agente.

| Termine | Definizione |
|---|---|
| **MCP Host** | Applicazione che ospita le integrazioni MCP e coordina i client. |
| **MCP Client** | Componente del sistema host che comunica con un server MCP. |
| **MCP Server** | Sistema che espone capacità e risorse attraverso il protocollo. |
| **Tools** | Operazioni invocabili, ad esempio recuperare il design di un frame. |
| **Resources** | Dati e informazioni contestuali accessibili tramite il protocollo. |
| **Prompts MCP** | Template di interazione riutilizzabili esposti da un server. |
| **Transport** | Meccanismo di comunicazione tra client e server, ad esempio stdio o Streamable HTTP. |
| **MCP Integration** | Configurazione e utilizzo di uno o più server MCP in un workflow. |

**Esempi:** Figma, repository Git, documentazione, issue tracker e database autorizzati. MCP non implica automaticamente accesso illimitato o permessi di scrittura.

## 6. Figma e Design-to-Code

| Termine | Definizione |
|---|---|
| **Figma MCP** | Integrazione che consente agli agenti di recuperare informazioni di design tramite MCP. |
| **Frame** | Contenitore grafico che organizza elementi di un'interfaccia. |
| **Node ID** | Identificatore di un elemento all'interno di un file Figma. |
| **Design System** | Insieme di componenti, token e regole condivise per garantire coerenza delle interfacce. |
| **Design Token** | Valore semantico riutilizzabile, ad esempio colore, spaziatura o tipografia. |
| **Variables** | Variabili Figma utilizzabili per valori e modalità del design. |
| **Component** | Elemento grafico riutilizzabile. |
| **Variant** | Variante di un componente, ad esempio stato, dimensione o tipologia. |
| **Auto Layout** | Regole di disposizione e ridimensionamento degli elementi. |
| **Component Mapping** | Associazione fra componenti Figma e componenti implementati nel codice. |
| **Code Connect** | Meccanismo Figma per collegare componenti di design e implementazioni reali. |
| **Design-to-Code** | Trasformazione delle specifiche di design in codice applicativo. |
| **Design Context** | Informazioni strutturali, visive e semantiche del design necessarie all'implementazione. |
| **Visual Fidelity** | Fedeltà visiva rispetto al design di riferimento. |
| **Visual Regression** | Rilevamento di modifiche grafiche indesiderate rispetto a una baseline. |
| **Responsive Design** | Adattamento dell'interfaccia a dimensioni e condizioni di visualizzazione differenti. |
| **Accessibility (a11y)** | Accessibilità dell'interfaccia, inclusi tastiera, focus, semantica e contrasto. |

### Tool Figma MCP (esempi)

| Tool | Funzione |
|---|---|
| `get_design_context` | Recupero del contesto del design. |
| `get_screenshot` | Recupero di un riferimento visivo. |
| `get_metadata` | Recupero di informazioni strutturali sui nodi. |
| `get_variable_defs` | Recupero delle definizioni delle variabili. |
| `get_code_connect_map` | Recupero delle associazioni Code Connect. |

La disponibilità e le firme dei tool dipendono da server, versione e autorizzazioni.

**Workflow:** Figma → contesto e screenshot → inventario e mapping → riutilizzo componenti Angular → implementazione → verifica visiva e funzionale.

## 7. Engineering Loop e qualità

| Termine | Definizione |
|---|---|
| **Engineering Loop** | Ciclo iterativo di scoperta, pianificazione, implementazione, verifica, review e correzione. |
| **Discover** | Analisi del task, requisiti, repository e risorse esistenti. |
| **Plan** | Definizione delle modifiche, dipendenze, rischi e verifiche. |
| **Implement** | Realizzazione della modifica nel perimetro concordato. |
| **Verify** | Esecuzione di controlli oggettivi: build, lint, test e verifiche visive. |
| **Review** | Analisi del diff, della correttezza, dell'architettura e dei rischi. |
| **Refine / Fix** | Correzione mirata dei problemi emersi durante la verifica. |
| **Feedback Loop** | Utilizzo dei risultati precedenti per migliorare il lavoro successivo. |
| **Self-correction** | Tentativo dell'agente di correggere errori individuati attraverso feedback e strumenti. |
| **Stop Condition** | Condizione che termina il ciclo: criteri soddisfatti, blocco umano o limite di iterazioni/costo. |
| **Acceptance Criteria** | Condizioni verificabili che una funzionalità deve soddisfare. |
| **BDD (Behavior-Driven Development)** | Collaborazione su esempi di comportamento osservabile prima del codice; aiuta a chiarire regole e casi limite, ma gli scenari non sostituiscono la verifica tecnica. |
| **Gherkin** | Sintassi per scenari BDD: `Given` descrive il contesto, `When` l'azione, `Then` il risultato atteso. Gli scenari diventano test eseguibili solo se collegati a step definition e runner. |
| **Definition of Done (DoD)** | Condizioni condivise per considerare un task completato. |
| **Evidence-based Completion** | Dichiarazione di completamento supportata da evidenze effettive. |
| **Regression Testing** | Verifica che le modifiche non rompano funzionalità preesistenti. |
| **Unit Test** | Test di una singola unità di comportamento. |
| **Integration Test** | Test dell'interazione tra componenti o sistemi. |
| **End-to-End Test (E2E)** | Test di un flusso applicativo completo. |
| **Test Pyramid** | Modello per bilanciare molti test mirati e veloci, test d'integrazione e pochi test end-to-end sui flussi critici; la proporzione dipende dal costo e dall'affidabilità dei test del progetto. |
| **Static Analysis** | Analisi del codice senza eseguirlo. |
| **Idempotency** | Proprietà per cui ripetere una stessa operazione non produce effetti aggiuntivi indesiderati. |
| **Observability** | Capacità di comprendere il comportamento del sistema tramite log, metriche, tracce e risultati. |
| **Evals** | Valutazioni ripetibili delle prestazioni di modelli, agenti, skill o workflow. |
| **BMAD Method** (Breakthrough Method for Agile AI Driven Development) | Framework opzionale di agenti, skill e workflow per ideazione, pianificazione e sviluppo assistiti da AI; moduli e passi dipendono dalla versione installata. Usarlo quando semplifica un processo reale, non come prerequisito generale. |

```mermaid
flowchart TD
  A[Discover] --> B[Context assembly]
  B --> C[Plan]
  C --> D{Approval required?}
  D -->|Yes| E[Human approval]
  D -->|No| F[Implement]
  E -->|Approved| F
  E -->|Denied| K[Stop and report]
  F --> G[Verify]
  G --> H[Review]
  H --> I{Criteria met?}
  I -->|Yes| J[Done with evidence]
  I -->|No| L{Retry allowed?}
  L -->|Yes| M[Targeted fix]
  M --> G
  L -->|No| K
```

Non disabilitare test per ottenere un esito positivo, non ignorare errori e non dichiarare superati controlli mai eseguiti.

**Dall'intento alla verifica:** chiarire obiettivo e vincoli con il responsabile di prodotto, scrivere pochi criteri osservabili (eventualmente in Gherkin), scegliere i livelli di test utili, implementare una modifica piccola e confrontare esiti e diff con la specifica. [Cucumber](https://cucumber.io/docs/gherkin/reference/) documenta Gherkin; la [Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html) è una guida alla scelta dei test, non una quota obbligatoria. Per BMAD consultare il [progetto ufficiale](https://github.com/bmad-code-org/BMAD-METHOD) prima di adottarne i workflow.

Nel BMAD corrente, una modifica piccola può passare direttamente al build; iniziative più ampie aggiungono brief, specifiche e decisioni di design o architettura quando servono. La scelta dei moduli resta legata al progetto e alla versione installata.

```gherkin
Feature: Lista delle attività
  Scenario: Visibilità dei dati
    Given l'utente è autenticato
    When apre la lista delle attività
    Then vede solo le attività autorizzate
```

## 8. Governance, sicurezza e permessi

| Termine | Definizione |
|---|---|
| **Guardrail** | Vincolo progettato per prevenire azioni indesiderate. |
| **Soft Guardrail** | Istruzione comportamentale affidata al modello, non garantita da un controllo tecnico. |
| **Hard Guardrail** | Controllo applicato deterministicamente dall'ambiente, ad esempio un permesso o un blocco CI. |
| **Approval Gate** | Punto operativo che richiede approvazione prima di procedere. |
| **Sandbox** | Ambiente isolato che limita accesso e conseguenze delle operazioni. |
| **Least Privilege** | Concessione dei soli permessi strettamente necessari. |
| **Trust Boundary** | Confine tra sistemi, utenti o dati con differenti livelli di fiducia. |
| **Prompt Injection** | Tentativo di indurre un agente a seguire istruzioni non autorizzate presenti nei dati o negli input. |
| **Tool Poisoning** | Manipolazione di descrizioni, comportamento o output degli strumenti per influenzare indebitamente l'agente. |
| **Data Exfiltration** | Trasferimento non autorizzato di dati verso destinazioni esterne. |
| **Secret Leakage** | Esposizione accidentale o non autorizzata di credenziali, chiavi o token. |
| **CI/CD** | Integrazione continua e consegna o distribuzione continua tramite pipeline automatizzate. |

**Esempio di policy:** lettura del codice e test locali consentiti; conferma per nuove dipendenze, contratti API, migrazioni DB, sicurezza e pipeline; produzione e branch protetti soggetti a controlli dedicati. I file Markdown da soli non costituiscono un controllo di sicurezza.

## 9. Applicazione ad Angular e Java

| Concetto | Indicazione operativa |
|---|---|
| **Project Conventions First** | Verificare versioni, architettura e pattern esistenti prima di applicare regole generiche. |
| **Minimum Sufficient Change** | Apportare la modifica minima necessaria per soddisfare i requisiti. |
| **Type Safety** | Utilizzare tipi espliciti e coerenti, evitando conversioni o tipi permissivi non motivati. |
| **Standalone Components** | Componenti Angular utilizzabili senza dichiarazione in un NgModule; adottarli secondo versione e convenzioni. |
| **Signals** | Primitive reattive Angular per rappresentare e derivare stato. |
| **RxJS** | Libreria per flussi asincroni e reattivi. |
| **Lazy Loading** | Caricamento differito di funzionalità o risorse. |
| **Interceptor** | Meccanismo per intercettare richieste e risposte HTTP, ad esempio per autenticazione o errori. |
| **API Contract** | Specifica condivisa degli endpoint, input, output, errori e comportamento. |
| **DTO (Data Transfer Object)** | Oggetto destinato al trasferimento di dati tra confini applicativi. |
| **Controller** | Componente che gestisce l'interfaccia HTTP, nelle architetture che lo prevedono. |
| **Service** | Componente che incapsula operazioni applicative o logica di business. |
| **Repository** | Astrazione per l'accesso e la gestione dei dati persistenti. |
| **Transaction** | Unità di lavoro con proprietà di consistenza definite dal sistema di persistenza. |
| **Database Migration** | Modifica versionata dello schema o dei dati del database. |
| **Clean / Hexagonal Architecture** | Approcci architetturali che separano dominio e logica applicativa dai dettagli infrastrutturali. |

Per Java, le indicazioni su controller, service e repository si applicano se coerenti con l'architettura effettiva, ad esempio Spring Boot. Non si presume che il progetto utilizzi una versione o un framework specifici.

## 10. Evals e metriche

| Metrica | Significato |
|---|---|
| **Task Success Rate** | Percentuale di task che soddisfano i criteri di successo. |
| **First-pass Success** | Percentuale di task completati correttamente al primo tentativo. |
| **Test Pass Rate** | Percentuale di test superati sul totale considerato. |
| **Human Intervention Rate** | Frequenza dei task che richiedono intervento umano. |
| **Context Efficiency** | Efficienza del contesto utilizzato rispetto al risultato; richiede una definizione misurabile condivisa. |
| **Token Consumption** | Quantità di token consumati. |
| **Cost per Task** | Costo medio per task, secondo il perimetro di costi definito. |
| **Time to Completion** | Tempo necessario per completare un task. |
| **Rework Rate** | Frequenza o quantità di lavoro che deve essere rifatto. |
| **Policy Violation Rate** | Frequenza delle violazioni delle policy definite. |
| **Component Reuse Rate** | Misura del riutilizzo di componenti esistenti rispetto alle opportunità individuate. |
| **Velocity del team** | Quantità di lavoro completato in un periodo secondo la metrica scelta dal team; è un dato storico utile alla pianificazione, non una promessa sul singolo task né una misura della qualità dell'agente. |

**Stima del lavoro dell'agente:** prevedere un intervallo con assunzioni e rischi, includendo esplorazione, implementazione, review, test e possibili correzioni. Confrontare stima ed esito per task simili, registrando anche rework e interventi umani; usare questi dati per migliorare previsioni e workflow, senza confrontare team con scale diverse o premiare output non verificati.

## 11. Dieci principi operativi

1. **Context before code** — Prima il contesto, poi il codice.
2. **Reuse before creation** — Prima riutilizzare, poi creare.
3. **Discover before guessing** — Verificare prima di formulare ipotesi.
4. **Plan before implementation** — Pianificare le modifiche non banali.
5. **Minimum sufficient change** — Realizzare la modifica minima sufficiente.
6. **Tools over hallucinations** — Utilizzare fonti e strumenti invece di inventare informazioni.
7. **Verification over confidence** — Preferire evidenze oggettive alle dichiarazioni del modello.
8. **Hard guardrails over promises** — Applicare controlli reali per i vincoli critici.
9. **Persist knowledge, not noise** — Conservare conoscenza utile, verificata e riutilizzabile.
10. **Evidence before completion** — Dichiarare completato il lavoro soltanto con evidenze adeguate.

## 12. Documentazione di riferimento

- [Claude Code](https://code.claude.com/docs/en/overview)
- [AGENTS.md](https://agents.md/)
- [Agent Skills](https://agentskills.io/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Figma MCP Server](https://developers.figma.com/docs/figma-mcp-server/)
- [Angular — AI](https://angular.dev/ai)

I riferimenti sono punti di approfondimento ripresi dalla guida precedente; le configurazioni e le funzionalità specifiche vanno verificate rispetto alle versioni adottate dal team.

---

**Principio centrale:** non correggere soltanto il codice prodotto dall'AI. Quando l'errore evidenzia un problema ricorrente, migliorare il contesto, le skill, il router, gli strumenti o i controlli del sistema che lo ha prodotto.
