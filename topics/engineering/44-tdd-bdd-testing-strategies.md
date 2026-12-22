# TDD, BDD e strategie di testing

Le **strategie di testing** scelgono quali comportamenti verificare, a quale confine e con quale costo di esecuzione e manutenzione. **TDD (Test-Driven Development)** e **BDD (Behavior-Driven Development)** guidano lo sviluppo; unit, integration, contract ed end-to-end descrivono invece l'ampiezza dei controlli. Un framework di test è uno strumento, non una metodologia.

## Indice

- [TDD e BDD](#tdd-e-bdd)
- [Livelli e test double](#livelli-e-test-double)
- [Strategia e mantenibilità](#strategia-e-mantenibilità)
- [Esempio TypeScript](#esempio-typescript)

## TDD e BDD

### Red–Green–Refactor e test-first vs test-after

Nel **TDD** si sceglie un comportamento piccolo e si ripete il ciclo **Red–Green–Refactor**: scrivere un test che fallisce per la ragione attesa; aggiungere il minimo codice che lo fa passare; migliorare codice e test mantenendo il comportamento verificato. Il fallimento iniziale controlla che il test osservi davvero la modifica. Refactor non significa aggiungere nuove regole: se cambia il comportamento, serve un altro test rosso. Vedi la [descrizione di TDD](https://martinfowler.com/bliki/TestDrivenDevelopment.html).

**Test-first** aiuta a chiarire l'interfaccia e dà feedback immediato sulle regole. **Test-after** verifica comportamento già implementato ed è utile nel codice legacy o dopo un bug; rischia però di assecondare l'implementazione invece del requisito. Nessuno dei due garantisce assenza di difetti: la qualità dipende da casi, confini, asserzioni e test di integrazione. Su una modifica rischiosa di codice esistente si può prima fissare il comportamento osservato con test di caratterizzazione, poi cambiare il codice.

**Arrange–Act–Assert (AAA)** organizza un singolo test in preparazione di dati e dipendenze, esecuzione dell'azione e verifica del risultato osservabile. Aiuta a rendere chiaro quale comportamento fallisce; non impone TDD né un livello di test e non sostituisce i criteri di accettazione.

### BDD, Given–When–Then e ATDD

Il **BDD** usa collaborazione fra business, sviluppo e test per scoprire esempi concreti del comportamento atteso, formularli in linguaggio condiviso e verificarli. **Given–When–Then** separa contesto, azione e risultato: «dato un Todo incompleto, quando lo completo, allora risulta completato e viene emesso un solo evento». La sintassi può diventare una specifica eseguibile, ma scrivere quelle tre parole senza discutere esempi e ambiguità non è BDD. Vedi la [guida Cucumber](https://cucumber.io/docs/bdd/).

**ATDD (Acceptance Test-Driven Development)** fa concordare a cliente, sviluppatori e tester criteri e test di accettazione **prima** dell'implementazione, dal punto di vista dell'utente. Si sovrappone spesso al BDD, ma mette l'accento sul guidare la consegna con criteri di accettazione condivisi; BDD include anche scoperta e linguaggio del dominio. Un test di accettazione può essere manuale o automatizzato e non deve necessariamente attraversare tutta la UI. Per l'[Ubiquitous Language](43-domain-driven-design.md#scopo-dominio-e-ubiquitous-language) vedi DDD.

### Metodologie, livelli e tool

| Categoria | Esempi | Domanda a cui risponde | Equivoco da evitare |
| --- | --- | --- | --- |
| **Metodo di sviluppo** | TDD, BDD, ATDD | Come si scopre e implementa il comportamento? | Non definisce da solo quali componenti girano nel test. |
| **Livello/confine** | Unit, integration, contract, end-to-end | Quale parte reale del sistema e quali interazioni si verificano? | Non dipende dal nome del file o dalla presenza di mock. |
| **Tool** | `node:test`, Cucumber, runner e assertion library | Con cosa si eseguono e si riportano i controlli? | Installare un tool non implica adottare TDD o BDD. |

Lo stesso team può usare TDD per una regola di dominio, BDD per chiarire un flusso e test a livelli diversi con più tool. I metodi orientano **quando e perché** si scrive il test; il livello determina **che cosa è realmente attraversato**.

## Livelli e test double

### Unit, integration, contract ed end-to-end test

| Livello | Confine osservato | Fiducia e limite |
| --- | --- | --- |
| **Unit** | Una piccola unità di comportamento, con dipendenze controllate. | Feedback rapido sulle regole; non prova database, rete o wiring reale. |
| **Integration** | Collaborazione reale fra componenti o con un confine come database/broker. | Scopre errori di query, mapping e configurazione; setup e cleanup costano di più. |
| **Contract** | Richieste/risposte o messaggi condivisi fra consumer e provider. | Rileva incompatibilità di formato e semantica pattuita; non prova l'intero workflow. |
| **End-to-end (E2E)** | Percorso utente attraverso applicazione e dipendenze necessarie. | Verifica l'assemblaggio, ma è lento e più sensibile ad ambiente e dati. |

Il livello è definito dal **confine verificato**: un test di API (Application Programming Interface) con database reale è di integrazione anche se usa uno stub per un servizio esterno; un test che usa un mock non diventa automaticamente unit. Un contract test lato consumer verifica aspettative, lato provider verifica che l'implementazione le soddisfi; entrambi devono riferirsi allo stesso contratto/versione. Gli E2E non sostituiscono test mirati dei casi limite. Per contratto HTTP (Hypertext Transfer Protocol) e [status degli errori](../api/16-restful-apis.md#rappresentazioni-errori-e-collezioni) vedi il capitolo API.

### Mock, stub, spy e fake

Un **test double** sostituisce una dipendenza del sistema sotto test per controllarne comportamento o osservazione. Il vocabolario descrive il ruolo nel test, benché alcune librerie chiamino ogni double «mock»:

| Double | Cosa fa | Quando serve | Rischio |
| --- | --- | --- | --- |
| **Stub** | Restituisce risposte predisposte. | Simulare `404` o timeout del servizio utenti. | Può nascondere incompatibilità con il provider reale. |
| **Spy** | Registra invocazioni e argomenti, eventualmente fornendo risposte. | Verificare che un evento sia inviato una volta. | Asserzioni su ogni chiamata rendono fragile il refactor. |
| **Mock** | È configurato con aspettative di interazione da soddisfare. | Controllare un protocollo fra componenti quando l'interazione è il contratto. | Può bloccare cambi interni senza guadagno di fiducia. |
| **Fake** | Implementa un comportamento funzionante ma semplificato, per esempio storage in memoria. | Testare più operazioni senza infrastruttura reale. | Può divergere da transazioni, vincoli e concorrenza del database vero. |

Preferire verifiche sul risultato osservabile; usare aspettative di interazione dove la chiamata **è** il risultato, come l'invio di un messaggio. Un fake del repository non elimina il bisogno di un test con database reale. Le definizioni seguono il [vocabolario dei test double](https://martinfowler.com/bliki/TestDouble.html).

### Test pyramid e trade-off

La **test pyramid** è un'euristica: molti controlli piccoli e rapidi sulle regole, alcuni test di integrazione/contratto ai confini e pochi E2E sui percorsi critici. Non prescrive percentuali né che un test unit sia sempre più utile; un test di integrazione stretto può dare più fiducia di molti mock. Salendo di ampiezza crescono in genere tempo, setup e possibilità di failure ambientali, ma aumenta anche ciò che il test attraversa realmente.

Scegliere il mix in base al rischio: validazione del titolo a livello unit, query/outbox con persistenza reale, contratto Todo fra Angular/Backend for Frontend (BFF) e service, flusso completo di completamento in pochi E2E. Evitare di ripetere tutte le varianti a ogni livello; un livello superiore deve aggiungere una garanzia che quello inferiore non dà. La [test pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) non sostituisce review, osservabilità o test esplorativi.

## Strategia e mantenibilità

### Logica di dominio e confini dei microservizi

Nel dominio TodoList, test unitari esercitano `Todo.complete()` e il Value Object `TodoTitle`: prima transizione `false → true`, nessun secondo `TodoCompleted`, titolo trim-mato e rifiuto del vuoto. Un test di integrazione con database reale verifica che stato e outbox siano salvati nella **stessa transazione** e che un rollback non pubblichi eventi. Il fake in memoria non verifica questi vincoli. Per [Aggregate e domain event](43-domain-driven-design.md#aggregate-aggregate-root-e-invarianti) vedi DDD.

Fra BFF, Todo Service e Notification Service, test di contratto verificano `GET /todos`, `POST /todos`, `PATCH /todos/{id}`, `DELETE /todos/{id}`, `201`/`204`, `400` per input invalido, `404` per identificativo sconosciuto e lo schema/versione di `TodoCompleted`. Verificare anche la reazione a timeout, duplicati e servizio notifiche indisponibile: la persistenza del Todo deve riuscire se la notifica è asincrona e affidata all'outbox. Pochi E2E coprono il percorso Angular → BFF → Todo Service → broker, ma non devono provare ogni combinazione di campi. Per [fallimenti parziali e idempotenza](42-microservices-architecture.md#rest-todocompleted-e-gestione-degli-errori) vedi il capitolo microservizi.

### Antipattern e test affidabili

- **Dettagli interni:** test che controllano metodi privati, ordine delle chiamate o struttura del DOM (Document Object Model) senza motivo si rompono con refactor che conservano il comportamento; assert su output, effetti o contratti pubblici.
- **Mock eccessivi:** riprodurre nel test la stessa logica del service può far passare test e codice con lo stesso errore; aggiungere un confine reale dove il rischio lo richiede.
- **Dati condivisi e flakiness:** orologio, rete, ordine dei test e fixture globali mutabili producono risultati intermittenti; isolare dati, controllare tempo e identificativi e ripulire risorse dopo ogni test.
- **Asserzioni deboli e suite lente:** «non lancia eccezioni» non prova il risultato; asserire stato e errori rilevanti e mantenere pochi E2E che aggiungano fiducia distinta.

Nomi che descrivono il comportamento, input minimi e failure diagnosticabili rendono la suite mantenibile. Un test flaky non va ignorato o ritentato indefinitamente: individuarne causa e confine, altrimenti il segnale di regressione perde valore. Per categorie generali e [quality gates](15-architecture-devops.md#qualità-e-tradeoff) vedi Engineering.

## Esempio TypeScript

### Ciclo TDD su una regola TodoList

Regola: il titolo del Todo è trim-mato e non può essere vuoto. **Red:** scrivere prima i test; lo stub di `todo-title.ts` restituisce l'input invariato, quindi entrambi falliscono per la ragione attesa. L'esempio assume una toolchain TypeScript per Node.js in modalità ESM (ECMAScript Modules): l'import `.js` punta all'output compilato. Usa runner e asserzioni standard, senza introdurre librerie di test.

```ts
// todo-title.test.ts
import assert from 'node:assert/strict';
import test from 'node:test';
import { normalizeTitle } from './todo-title.js';
test('rimuove gli spazi esterni', () => {
  assert.equal(normalizeTitle('  Studiare  '), 'Studiare');
});
test('rifiuta un titolo vuoto dopo trim', () => {
  assert.throws(() => normalizeTitle('   '), /Titolo vuoto/);
});
```

```ts
// todo-title.ts — stub iniziale
export function normalizeTitle(raw: string): string { return raw; }
```

**Green:** implementare solo le due regole richieste; `normalizeTitle()` restituisce una stringa oppure lancia sincronicamente un errore per il titolo vuoto. L'implementazione soddisfa entrambe le asserzioni:

```ts
export function normalizeTitle(raw: string): string {
  if (!raw.trim()) throw new Error('Titolo vuoto');
  return raw.trim();
}
```

**Refactor:** eliminare il doppio `trim()` senza cambiare input, output o errore; rieseguire la stessa suite dopo il cambio:

```ts
export function normalizeTitle(raw: string): string {
  const title = raw.trim();
  if (!title) throw new Error('Titolo vuoto');
  return title;
}
```

Il ciclo mostra la **sequenza di lavoro**, non un framework obbligatorio. Un test ulteriore sarebbe necessario prima di aggiungere nuove regole, per esempio un limite di lunghezza. `assert.throws()` verifica un'eccezione sincrona; per una Promise rifiutata si usa `await assert.rejects()`, non lo stesso controllo. Vedi le API ufficiali [`node:test`](https://nodejs.org/api/test.html) e [`node:assert/strict`](https://nodejs.org/api/assert.html).
