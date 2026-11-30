# Bootstrap progetto ed esempi GET lista Angular

Il **bootstrap di un progetto Angular** crea un workspace tramite Angular CLI (Command-Line Interface) e ne fissa le convenzioni iniziali. Gli esempi successivi confrontano cinque modi alternativi di caricare una lista con una richiesta GET; se ne sceglie uno per componente.

## Indice

- [Bootstrap e baseline](#bootstrap-e-baseline)
- [Directory e workflow](#directory-e-workflow)
- [GET lista: contesto comune](#get-lista-contesto-comune)
- [GET con HttpClient e subscribe](#get-con-httpclient-e-subscribe)
- [GET con HttpClient map e take](#get-con-httpclient-map-e-take)
- [GET con fetch e async await](#get-con-fetch-e-async-await)
- [GET con fetch e Promise chain](#get-con-fetch-e-promise-chain)
- [GET con Axios](#get-con-axios)

## Bootstrap e baseline

Prima di generare file, il team definisce scopo, utenti, regole business, contratti API (Application Programming Interface), routing, stato, UI, accessibilità e requisiti di test. Copilot può proporre opzioni e verifiche, ma le scelte che cambiano comportamento o architettura richiedono una decisione del team. Per l'uso di [Copilot nel repository Angular](12-ai-copilot-angular.md#contesto-e-istruzioni-del-progetto) vedi il capitolo dedicato.

Verificare versione di Node.js e opzioni supportate dalla CLI installata; le domande di `ng new` permettono di scegliere funzionalità come routing e stili. Eseguire il comando fuori da un workspace Angular esistente:

```bash
ng new --help
ng new nome-progetto
cd nome-progetto
ng serve
```

Subito dopo, registrare nel `README.md` prerequisiti, versioni, package manager e comandi reali per installare, avviare, compilare e testare. Conservare nel repository il lockfile generato; non mettere segreti nel bundle frontend. Eseguire una build iniziale e il test configurato prima di aggiungere librerie o cambiare runner: `ng build` e `ng test` sono i comandi CLI tipici, ma controllare `package.json` e `angular.json` per il progetto concreto. Per [workspace e bootstrap](01-core-architecture.md#workspace-e-bootstrap) e [build tools](../../topics/node-tooling/09-build-tools.md#build-in-ci) vedi i capitoli canonici.

## Directory e workflow

Partire dalla struttura generata dalla CLI e creare cartelle solo quando hanno contenuto reale. Una feature può crescere così, senza imporre tutti i livelli a una piccola applicazione; il lockfile mostrato presuppone npm:

```text
nome-progetto/
├── AGENTS.md                         # se il client usato lo supporta
├── .github/                         # aggiungere solo le parti necessarie
│   ├── copilot-instructions.md
│   ├── instructions/
│   ├── agents/
│   ├── prompts/
│   └── skills/
├── README.md
├── angular.json
├── package.json
├── package-lock.json
├── docs/
│   ├── product/
│   ├── architecture/decisions/
│   ├── features/nome-feature/
│   ├── ux/
│   └── testing/
└── src/app/
    ├── app.config.ts
    ├── app.routes.ts
    ├── core/
    ├── shared/
    └── features/nome-feature/
        ├── pages/
        ├── ui/
        ├── data-access/
        ├── models/
        └── state/
```

`docs/product` conserva requisiti approvati; `architecture/decisions` registra decisioni durevoli; `features` contiene le specifiche, `ux` il design approvato e `testing` la strategia. In `src/app`, `core` ospita infrastruttura applicativa, `shared` elementi con riuso reale e `features` mantiene vicini pagina, UI, accesso dati e stato della stessa funzionalità. Creare `state` solo quando lo stato deve essere condiviso; seguire nomi di file e convenzioni prodotti dalla versione CLI del progetto.

Per Copilot, aggiungere `.github/copilot-instructions.md` per poche regole persistenti; usare `.github/instructions/`, `.github/agents/`, `.github/prompts/` o `.github/skills/` soltanto per esigenze ricorrenti e con supporto verificato nel client. Il workflow è: chiarire requisiti e criteri di accettazione → fissare baseline di build/test → implementare una feature verticale piccola → controllare diff, errori, accessibilità e test → aggiornare documentazione e stato del lavoro. Per [struttura delle feature](01-core-architecture.md#struttura-dellapplicazione) e [istruzioni AI](12-ai-copilot-angular.md#contesto-e-istruzioni-del-progetto) vedi i capitoli dedicati.

## GET lista: contesto comune

I cinque esempi leggono `https://dummyjson.com/todos`, che restituisce un oggetto con `todos`, `total`, `skip` e `limit`. È un'API dimostrativa diversa dal contratto `GET /todos → Todo[]` dell'[esempio TodoList end-to-end](14-todolist-end-to-end.md#modello-e-contratto-rest). La forma della risposta è documentata da [DummyJSON](https://dummyjson.com/docs/todos); il tipo TypeScript descrive l'attesa, ma non valida il JSON a runtime.

```ts
// todo.model.ts — condiviso dalle cinque varianti
export interface Todo { id: number; todo: string; completed: boolean; userId: number; }
export interface TodoResponse { todos: Todo[]; total: number; skip: number; limit: number; }
export const TODOS_URL = 'https://dummyjson.com/todos';
```

```html
<!-- todos.html — condiviso dalle cinque varianti -->
@if (error) { <p role="alert">{{ error }}</p> }
<ul>
  @for (todo of todos; track todo.id) {
    <li>{{ todo.todo }} — {{ todo.completed ? 'Completata' : 'Da fare' }}</li>
  }
</ul>
```

Ogni blocco seguente è una **componente alternativa completa** che usa questi due file; non dichiarare tutte le varianti insieme con lo stesso selector. Per gli esempi `HttpClient`, registrare `provideHttpClient()` nei provider dell'app se la configurazione del progetto lo richiede o per configurare le feature HTTP. Il [capitolo HTTP Angular](06-rxjs-http-routing.md#httpclient-e-interceptor) tratta service, interceptor e stati di caricamento in dettaglio.

## GET con HttpClient e subscribe

`HttpClient.get<T>()` restituisce un Observable cold: la richiesta parte alla subscription. `takeUntilDestroyed` annulla una richiesta ancora attiva quando il componente termina.

```ts
import { HttpClient } from '@angular/common/http';
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { TODOS_URL, type Todo, type TodoResponse } from './todo.model';

@Component({ selector: 'app-todos', templateUrl: './todos.html' })
export class Todos {
  private readonly http = inject(HttpClient);
  private readonly destroyRef = inject(DestroyRef);
  todos: Todo[] = [];
  error = '';
  constructor() { this.getList(); }
  private getList(): void {
    this.http.get<TodoResponse>(TODOS_URL).pipe(takeUntilDestroyed(this.destroyRef)).subscribe({
      next: response => this.todos = response.todos,
      error: () => this.error = 'Caricamento non riuscito.',
    });
  }
}
```

## GET con HttpClient map e take

`map` estrae la lista prima della subscription. `take(1)` riproduce la variante del file sorgente, ma è normalmente superfluo per una singola risposta `HttpClient`, che completa da sé.

```ts
import { HttpClient } from '@angular/common/http';
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { map, take } from 'rxjs';
import { TODOS_URL, type Todo, type TodoResponse } from './todo.model';

@Component({ selector: 'app-todos', templateUrl: './todos.html' })
export class Todos {
  private readonly http = inject(HttpClient);
  private readonly destroyRef = inject(DestroyRef);
  todos: Todo[] = [];
  error = '';
  constructor() { this.getList(); }
  private getList(): void {
    this.http.get<TodoResponse>(TODOS_URL)
      .pipe(map(response => response.todos), take(1), takeUntilDestroyed(this.destroyRef))
      .subscribe({
        next: todos => this.todos = todos,
        error: () => this.error = 'Caricamento non riuscito.',
      });
  }
}
```

## GET con fetch e async await

`fetch` restituisce una Promise: uno status HTTP di errore non la rifiuta, quindi verificare `response.ok`. `AbortController` cancella la richiesta quando il componente viene distrutto.

```ts
import { Component, DestroyRef, inject } from '@angular/core';
import { TODOS_URL, type Todo, type TodoResponse } from './todo.model';

@Component({ selector: 'app-todos', templateUrl: './todos.html' })
export class Todos {
  private readonly abort = new AbortController();
  todos: Todo[] = [];
  error = '';
  constructor() {
    inject(DestroyRef).onDestroy(() => this.abort.abort());
    void this.getList();
  }
  private async getList(): Promise<void> {
    try {
      const response = await fetch(TODOS_URL, { signal: this.abort.signal });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json() as TodoResponse;
      this.todos = data.todos;
    } catch {
      if (!this.abort.signal.aborted) this.error = 'Caricamento non riuscito.';
    }
  }
}
```

## GET con fetch e Promise chain

La stessa richiesta può usare `.then()`/`.catch()`; anche qui il controllo di `response.ok` distingue errore HTTP da risposta riuscita.

```ts
import { Component, DestroyRef, inject } from '@angular/core';
import { TODOS_URL, type Todo, type TodoResponse } from './todo.model';

@Component({ selector: 'app-todos', templateUrl: './todos.html' })
export class Todos {
  private readonly abort = new AbortController();
  todos: Todo[] = [];
  error = '';
  constructor() {
    inject(DestroyRef).onDestroy(() => this.abort.abort());
    this.getList();
  }
  private getList(): void {
    fetch(TODOS_URL, { signal: this.abort.signal })
      .then(response => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json() as Promise<TodoResponse>;
      })
      .then(data => this.todos = data.todos)
      .catch(() => { if (!this.abort.signal.aborted) this.error = 'Caricamento non riuscito.'; });
  }
}
```

## GET con Axios

Axios è una libreria esterna: usare questa variante solo se il progetto ha già la dipendenza e una ragione per preferirla. La risposta contiene i dati in `response.data`; `signal` permette la cancellazione con `AbortController`. A differenza di `HttpClient`, non passa automaticamente dagli interceptor Angular.

```ts
import { Component, DestroyRef, inject } from '@angular/core';
import axios from 'axios';
import { TODOS_URL, type Todo, type TodoResponse } from './todo.model';

@Component({ selector: 'app-todos', templateUrl: './todos.html' })
export class Todos {
  private readonly abort = new AbortController();
  todos: Todo[] = [];
  error = '';
  constructor() {
    inject(DestroyRef).onDestroy(() => this.abort.abort());
    this.getList();
  }
  private getList(): void {
    axios.get<TodoResponse>(TODOS_URL, { signal: this.abort.signal })
      .then(response => this.todos = response.data.todos)
      .catch(error => { if (!axios.isCancel(error)) this.error = 'Caricamento non riuscito.'; });
  }
}
```

`fetch` e Axios possono essere utili in codice non Angular o in progetti che li usano già; per un service Angular con interceptor e Observable, scegliere normalmente `HttpClient`. Per [Promise e fetch](../../topics/javascript/04-javascript-async-dom.md#web-api-e-fetch) e [cancellazione delle richieste Axios](https://github.com/axios/axios#cancellation) vedi le fonti dedicate.
