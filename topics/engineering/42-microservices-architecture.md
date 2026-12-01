# Architettura a microservizi

Un'**architettura a microservizi** divide un sistema in servizi con responsabilità di business e dati propri, distribuibili indipendentemente. Questa autonomia aggiunge comunicazione remota, consistenza distribuita e lavoro operativo: il confine utile dipende dal dominio e dai team, non dal numero di endpoint.

## Indice

- [Scelta architetturale e confini](#scelta-architetturale-e-confini)
- [Comunicazione e dati](#comunicazione-e-dati)
- [Resilienza e operatività](#resilienza-e-operatività)
- [TodoList Angular ed Express](#todolist-angular-ed-express)

## Scelta architetturale e confini

### Monolite, monolite modulare e microservizi

| Modello | Confini e rilascio | Vantaggio | Costo o limite |
| --- | --- | --- | --- |
| **Monolite** | Un'applicazione e un deployment; i moduli possono essere poco separati. | Chiamate e transazioni locali, operazioni più semplici. | Cambi e deploy possono coinvolgere l'intera applicazione. |
| **Monolite modulare** | Moduli con API (Application Programming Interface) interne e ownership chiare, ma rilascio comune. | Confini di dominio senza rete fra moduli. | Richiede disciplina per evitare dipendenze e accessi incrociati. |
| **Microservizi** | Processi e rilasci autonomi con contratti di rete. | Team e scalabilità dei singoli servizi possono evolvere separatamente. | Latenza, failure parziali, dati distribuiti e maggiore costo operativo. |

Un servizio piccolo non è necessariamente autonomo: se ogni modifica richiede il rilascio coordinato di molti servizi, il sistema si comporta come un monolite distribuito. Per principi di modularità e dipendenze vedi [Engineering](15-architecture-devops.md#principi-e-dipendenze).

### Business capability, ownership e deploy indipendente

Una **business capability** è un'attività che l'organizzazione deve saper svolgere, per esempio gestire Todo o utenti. Può suggerire un confine di servizio quando regole, dati e responsabilità di team cambiano in modo relativamente indipendente; non impone un microservizio per ogni entità. Ogni servizio espone un contratto e possiede le proprie regole e scritture. Il deploy indipendente richiede compatibilità temporanea dei contratti e delle migrazioni: un producer e un consumer possono eseguire versioni diverse durante il rilascio.

**Database per servizio** significa ownership esclusiva dello schema/delle tabelle e accesso attraverso API o eventi del proprietario, non necessariamente server o motori fisici distinti. Leggere direttamente le tabelle di un altro servizio aggira le sue invarianti e crea accoppiamento alle migrazioni. Se servono viste aggregate, usare composizione di API o copie locali aggiornate da eventi, accettando latenza e gestione della consistenza.

### Antipattern e criteri di scelta

- **Distributed monolith:** deploy separati sulla carta, ma release, schema o transazioni restano strettamente coordinati; il costo della distribuzione non produce autonomia.
- **Chatty calls:** molte chiamate sincrone per una singola pagina aumentano latenza e probabilità di fallimento; ridurre gli attraversamenti di rete o comporre una vista al confine.
- **Gateway sovraccarico e servizi troppo piccoli:** spostano regole di business fuori dal proprietario e moltiplicano contratti e operazioni.

Un **monolite modulare** è spesso preferibile quando un team piccolo lavora su un dominio ancora instabile, i flussi condividono transazioni e il costo di operare più servizi supera il beneficio del deploy separato. Separare un servizio quando confine, ownership e bisogno di autonomia sono verificabili.

## Comunicazione e dati

### API Gateway e Backend for Frontend

Un **API Gateway** è il punto d'ingresso per routing, limiti, terminazione del traffico e altri controlli trasversali. Un **Backend for Frontend (BFF)** prepara un contratto adatto a uno specifico client, per esempio aggregando i dati Todo e profilo richiesti dalla stessa schermata e gestendo una sessione browser. Un BFF può stare sul gateway o dietro di esso; non è obbligatorio per un solo client che usa già un'API adatta. Entrambi aggiungono un hop, disponibilità da gestire e possibile punto di accoppiamento: validare l'identità al confine, ma lasciare le regole su Todo al Todo Service.

### REST sincrono, messaggi ed eventi

Una chiamata **REST (Representational State Transfer) sincrona** su HTTP (Hypertext Transfer Protocol) attende risposta nel percorso dell'utente: è adatta a leggere o modificare un Todo quando il client deve sapere subito l'esito, ma dipende da latenza e disponibilità del servizio chiamato. Un **messaggio asincrono** viene consegnato tramite broker o coda; il producer può terminare la richiesta senza attendere il consumer, al prezzo di ritardo, duplicati possibili e osservabilità più difficile. Non ogni messaggio è un evento: un comando chiede a un destinatario di agire, un **integration event** comunica un fatto già avvenuto.

`TodoCompleted` comunica la transizione persistita a `completed: true`; non è la chiamata `PATCH /todos/{id}` che l'ha causata. Un **domain event** può rappresentare lo stesso fatto *dentro* il modello del Todo Service, ma l'evento di integrazione è un contratto esterno versionato, con `eventId` e dati minimi. Non promettere consegna o elaborazione **exactly-once**: broker e relay possono riconsegnare. Per metodi e [idempotenza HTTP](../api/16-restful-apis.md#metodi-safety-e-idempotenza) vedere il capitolo API.

### Database per servizio e consistenza eventuale

Il Todo Service è l'unico a modificare i Todo; lo User Service gestisce utenti e preferenze. La transazione locale può aggiornare il Todo e registrare un evento in una **outbox** nello stesso database. Un relay pubblica gli eventi in seguito verso una coda durevole: se il broker è indisponibile, il Todo resta aggiornato e la pubblicazione può riprendere. La notifica arriva **eventualmente**, non nella stessa transazione dell'API. Il relay può pubblicare due volte dopo un crash fra invio e conferma; il consumer deve riconoscere `eventId` e rendere idempotente anche l'effetto esterno, quando possibile. La [transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) risolve il dual write fra database e broker, ma aggiunge relay, backlog e monitoraggio.

### Idempotenza e Saga

Una **operazione idempotente** produce lo stesso effetto osservabile anche se ripetuta. Impostare `completed: true` più volte non deve generare più `TodoCompleted` per la stessa transizione; un consumer deve deduplicare per `eventId` con stato durevole e usare una chiave idempotente verso il provider di notifiche, se supportata. Un semplice «ho già visto l'evento?» in memoria non resiste ai restart; deduplicare il messaggio senza proteggere l'invio esterno può comunque produrre doppie notifiche dopo un crash.

Una **Saga** coordina un workflow che attraversa più transazioni locali e prevede passi di compensazione per fallimenti successivi; non offre una transazione atomica globale e alcune azioni non sono perfettamente reversibili. Serve, per esempio, se la creazione di un ordine richiede riserva e pagamento in servizi diversi. Il completamento del Todo con notifica eventuale non richiede una Saga: il fatto Todo resta valido anche quando la notifica è in ritardo. Vedi il [pattern Saga](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga).

## Resilienza e operatività

### Service discovery, timeout, retry e circuit breaker

La **service discovery** risolve il nome logico di un servizio in indirizzi di istanze registrate, tramite DNS (Domain Name System) o registry; la selezione delle istanze sane dipende dalla piattaforma. Evitare indirizzi fissati nel client. Ogni chiamata remota ha un **timeout** e un budget complessivo: senza limite una dipendenza lenta può occupare risorse del chiamante. I **retry** sono limitati, con backoff e spesso jitter, solo per errori transitori e operazioni sicure da ripetere; non ripetere un `POST` ambiguo senza una strategia di idempotenza. Più livelli che ritentano moltiplicano il carico.

Un **circuit breaker** smette temporaneamente di inviare richieste dopo fallimenti ripetuti e prova in seguito il recupero; non rende disponibile un servizio guasto. Per funzionalità non essenziali, una risposta degradata può essere preferibile al blocco dell'intera schermata. Timeout, breaker e retry devono distinguere guasti transitori da errori `400`/`404`, che un retry non ripara. Vedi le [raccomandazioni sui guasti transitori](https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults).

### Autenticazione, autorizzazione e observability

Il BFF può verificare la sessione e propagare al Todo Service un'identità verificabile; il servizio proprietario deve comunque autorizzare l'azione **sul singolo Todo**, senza fidarsi di un `userId` arbitrario del browser. Proteggere anche la comunicazione interna fra servizi secondo il contesto. Per token e [autorizzazione per oggetto](../security/40-application-api-security.md#rischi-specifici-delle-api-e-autorizzazione-sugli-oggetti) vedere il capitolo sicurezza.

**Logging correlato** collega gli eventi della stessa richiesta tramite trace/correlation ID, senza registrare token o dati sensibili. **Metriche** come latenza, errori, profondità della coda e ritardo dell'outbox mostrano il comportamento aggregato; il **distributed tracing** ricostruisce i passaggi tra BFF, servizi e broker propagando il contesto anche negli eventi. Un trace mancante nel consumer non prova che l'evento non sia stato consegnato: correlare ID dell'evento, log e stato del broker.

### Docker, Kubernetes e strategie di test

**Docker** distribuisce processi isolati in image; **Kubernetes** può gestirne scheduling e riconciliazione. Sono opzioni operative, non prerequisiti dei microservizi, e non definiscono i confini di business. Per [Docker](../devops/32-docker.md) e [deployment Kubernetes](../../guides/kubernetes/06-delivery-operations-troubleshooting.md) usare i capitoli dedicati.

Testare le regole Todo in unità, repository/outbox con database e transazione reali, contratti fra BFF e servizi e formato dell'evento fra producer/consumer. Pochi test **end-to-end** attraversano UI, servizi e broker per verificare il flusso critico e i fallimenti parziali; sono più costosi e lenti. I **contract test** riducono incompatibilità durante rilasci indipendenti, ma non dimostrano che l'intero workflow funzioni in produzione. Per livelli e trade-off dei test vedi [qualità e test](15-architecture-devops.md#qualità-e-tradeoff).

## TodoList Angular ed Express

### Componenti, servizi e ownership dei dati

Esempio unico: l'interfaccia utente (UI) Angular mostra i Todo e il nome utente; un BFF Node.js serve la vista browser e gestisce la sessione. **Todo Service** possiede `Todo { id: string, title: string, completed: boolean }` e `ownerId` interno; **User Service** possiede profilo e preferenze, con database non accessibile dagli altri. **Notification Service** consuma `TodoCompleted` e, se necessario, chiede allo User Service i recapiti: non legge il suo database. In un'app senza aggregazione/sessione browser specifica, Angular potrebbe chiamare direttamente l'API Todo attraverso un gateway più semplice. Vedi gli esempi completi [Angular TodoList](../../guides/angular/14-todolist-end-to-end.md) ed [Express TodoList](../../guides/express/07-todolist-end-to-end.md).

### Diagramma e flusso UI–persistenza

```mermaid
flowchart LR
  UI[Angular UI] --> BFF[Node.js BFF]
  BFF -->|REST Todo| Todo[Todo Service]
  BFF -->|REST profilo| User[User Service]
  Todo --> DB[(Todo DB + outbox)]
  User --> UDB[(User DB)]
  DB --> Relay[Outbox relay]
  Relay --> Broker[[Broker]]
  Broker -->|TodoCompleted| Notify[Notification Service]
  Notify -->|REST recapiti| User
```

**Flusso di completamento:** 1) il componente invia `PATCH /todos/{id}` al BFF; 2) il BFF verifica la sessione e inoltra la richiesta e l'identità attendibile al Todo Service; 3) router e controller traducono HTTP, il service verifica la regola, il repository controlla ownership e persiste Todo + outbox in una transazione; 4) il controller restituisce il Todo aggiornato e Angular aggiorna la vista; 5) il relay pubblica `TodoCompleted` e Notification Service tenta la notifica. La chiamata REST è sincrona fino alla persistenza, mentre la notifica è asincrona. Il BFF legge il profilo dallo User Service per la vista, non per autorizzare la modifica.

### REST, TodoCompleted e gestione degli errori

| Operazione Todo Service | Input | Risposta |
| --- | --- | --- |
| `GET /todos` | Identità verificata | `200 Todo[]` dei Todo autorizzati |
| `POST /todos` | `{ title }` | `201 Todo`, con `completed: false` |
| `PATCH /todos/{id}` | `{ title?, completed? }`, almeno un campo | `200 Todo` aggiornato |
| `DELETE /todos/{id}` | Identità verificata e ID | `204` senza corpo |

Il Todo Service rimuove gli spazi esterni e richiede `title` non vuoto, accetta solo un booleano per `completed` e verifica i campi consentiti; il client valida per feedback, non come controllo di fiducia. Input invalido dà `400`, ID assente o non divulgabile `404`, mancata autenticazione/autorizzazione `401`/`403` secondo la policy, guasti inattesi `5xx` senza dettagli interni. Il BFF deve preservare il significato degli errori. La semantica completa è nel [contratto REST](../api/16-restful-apis.md#contratto-http-delle-risorse).

Se Notification Service è indisponibile **dopo il commit**, `PATCH` risponde comunque con il Todo persistito: la notifica resta in coda, il relay/consumer ritenta e l'utente può vedere uno stato di notifica in ritardo. Se User Service è indisponibile solo per il nome in pagina, il BFF può mostrare i Todo senza profilo; se manca la verifica dell'identità, deve negare l'accesso. Se fallisce la transazione Todo + outbox, la modifica non è confermata e si restituisce `5xx`. Un timeout dopo il commit può invece lasciare il client senza risposta pur avendo salvato il Todo: rileggere lo stato prima di ritentare una mutazione ambigua. Monitorare backlog e messaggi non elaborabili; i retry hanno costo e richiedono idempotenza.

### Esempi TypeScript e trade-off

Estratto Angular: `provideHttpClient()` è già configurato; il service concentra l'accesso HTTP e il componente aggiorna lo stato solo dopo la risposta. `HttpClient` restituisce un `Observable<Todo>`: la richiesta parte alla subscription, può emettere un errore e completa dopo la risposta. Il tipo generico non valida il JSON (JavaScript Object Notation) a runtime.

```ts
// todos-api.service.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
export interface Todo { id: string; title: string; completed: boolean }
@Injectable({ providedIn: 'root' })
export class TodosApi {
  private readonly http = inject(HttpClient);
  list() { return this.http.get<Todo[]>('/todos'); }
  complete(id: string) {
    return this.http.patch<Todo>(`/todos/${encodeURIComponent(id)}`, { completed: true });
  }
}
```

```ts
// todos-page.component.ts
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { TodosApi, type Todo } from './todos-api.service';
@Component({ selector: 'app-todos', standalone: true, template: `
  @if (error()) { <p role="alert">{{ error() }}</p> }
  @for (todo of todos(); track todo.id) {
    <button (click)="complete(todo.id)">{{ todo.title }}</button>
  }` })
export class TodosPage {
  private readonly api = inject(TodosApi);
  private readonly destroyRef = inject(DestroyRef);
  readonly todos = signal<Todo[]>([]);
  readonly error = signal('');
  constructor() { this.api.list().pipe(takeUntilDestroyed(this.destroyRef)).subscribe({
    next: xs => this.todos.set(xs), error: () => this.error.set('Lettura fallita'),
  }); }
  complete(id: string) { this.api.complete(id).pipe(takeUntilDestroyed(this.destroyRef)).subscribe({
    next: updated => this.todos.update(xs => xs.map(x => x.id === updated.id ? updated : x)),
    error: () => this.error.set('Modifica fallita'),
  }); }
}
```

Sul server Express 5 il **router** associa metodo/percorso, il **controller** traduce HTTP, il **service** applica il caso d'uso e il **repository** possiede le query e la transazione. Il router è montato su `/todos`; nell'estratto `auth` è un middleware che verifica l'identità e imposta `res.locals.actor`, mentre `service` è iniettato alla composizione dell'app. Una Promise rifiutata nell'handler asincrono arriva al middleware di errore di Express 5, che mappa `NotFoundError` a `404` e gli altri guasti a `5xx`, come nell'[esempio Express](../../guides/express/07-todolist-end-to-end.md#validazione-errori-e-cleanup).

```ts
// todo-service.ts (estratto 1/2)
import { Router, type RequestHandler } from 'express';
interface Todo { id: string; title: string; completed: boolean }
interface TodosService { complete(id: string, actorId: string): Promise<Todo> }
function todosRouter(service: TodosService, auth: RequestHandler<{ id: string }>) {
  const router = Router();
  const complete: RequestHandler<{ id: string }> = async (req, res) => {
    res.json(await service.complete(req.params.id, res.locals.actor.id));
  };
  router.patch('/:id', auth, complete);
  return router;
}
```

Qui il **repository** implementa il port `completeOwnedAndEnqueue`: seleziona il Todo dell'attore con lock, aggiorna solo il passaggio `false → true` e registra l'evento nell'outbox **nella stessa transazione**; un Todo già completato non genera un secondo evento. Il service restituisce `Todo` o segnala assenza/non autorizzazione. L'interfaccia è dell'applicazione, non un'API di Express:

```ts
// todo-service.ts (estratto 2/2)
interface TodoRepository {
  completeOwnedAndEnqueue(id: string, actorId: string): Promise<Todo | null>;
}
export class NotFoundError extends Error {}
function makeTodosService(repo: TodoRepository): TodosService {
  return { async complete(id, actorId) {
    const todo = await repo.completeOwnedAndEnqueue(id, actorId);
    if (!todo) throw new NotFoundError('Todo non trovato');
    return todo;
  } };
}
```

L'evento di integrazione contiene solo i dati che servono al consumer, senza copiare il modello interno:

```ts
type TodoCompleted = {
  eventId: string;
  type: 'TodoCompleted';
  todoId: string;
  userId: string;
  version: 1;
};
```

Il consumer deduplica `eventId` in storage durevole. Il relay non invia nulla se la transazione fa rollback. Le scelte di broker, database e BFF aggiungono operazioni e contratti: per una TodoList reale con un solo team, la stessa separazione di responsabilità in un monolite modulare può essere più economica.
