# Domain-Driven Design (DDD)

Il **Domain-Driven Design (DDD)** modella software e confini a partire dalle regole del business, con esperti del dominio e sviluppatori che condividono un linguaggio preciso. È utile quando il dominio ha comportamenti e ambiguità da chiarire; non impone microservizi, classi per ogni dato o un framework specifico.

## Indice

- [DDD strategico](#ddd-strategico)
- [DDD tattico](#ddd-tattico)
- [TodoList e confini architetturali](#todolist-e-confini-architetturali)

## DDD strategico

### Scopo, dominio e Ubiquitous Language

Il **dominio** è l'insieme dei problemi e delle attività di business che il sistema affronta; il **modello di dominio** seleziona concetti, relazioni e regole utili a risolverli. DDD **strategico** chiarisce linguaggi e confini fra modelli; DDD **tattico** usa Entity, Value Object e Aggregate per esprimere regole all'interno di un confine. Interviste, esempi concreti e revisione con esperti servono a scoprire eccezioni: i nomi delle classi da soli non costituiscono un modello.

L'**Ubiquitous Language** è il vocabolario condiviso da esperti e sviluppatori in conversazioni, documenti, test e codice **dentro un bounded context**. Per esempio, «completare un Todo» deve avere una definizione verificabile: cambia stato una sola volta e può generare una notifica. Se per un altro team «chiuso» include anche «annullato», usare lo stesso termine senza traduzione produce errori. Il linguaggio evolve quando cambia la comprensione del dominio; non richiede un glossario globale che appiattisca differenze reali.

### Subdomains e Bounded Contexts

Un **subdomain** è un'area del problema di business. Un **Bounded Context** è il confine entro cui un particolare modello e il suo linguaggio hanno significato coerente: definisce responsabilità, regole e contratto con l'esterno. Un subdomain può richiedere più modelli e un modello può coprire più aree; la corrispondenza uno a uno è una scelta, non una legge.

| Tipo di subdomain | Significato | Esempio nella TodoList |
| --- | --- | --- |
| **Core** | Capacità che differenzia il prodotto e merita attenzione progettuale. | Pianificazione e completamento delle attività, se sono il valore centrale. |
| **Supporting** | Necessario al core, ma non il principale differenziatore. | Invio delle notifiche, se supporta il workflow Todo. |
| **Generic** | Problema comune risolvibile spesso con soluzioni standard. | Gestione dell'identità, se non è un vantaggio competitivo. |

La classificazione dipende dall'impresa: in un prodotto di notifiche, la consegna potrebbe essere il core. I bounded context «Gestione attività» e «Notifiche» possono usare modelli diversi anche per lo stesso utente: il primo conserva l'assegnatario del Todo, il secondo destinatario e preferenze. La [distinzione strategica](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis) evita di decidere i confini partendo da tabelle o cartelle.

### Context Mapping e Anti-Corruption Layer

Il **Context Mapping** descrive come bounded context collaborano, chi pubblica un contratto e chi dipende dal significato dei dati. Non basta disegnare una freccia: occorre chiarire identità, traduzioni, ownership ed evoluzione del contratto. In questo esempio «Gestione attività» pubblica `TodoCompleted`; «Notifiche» lo interpreta come richiesta di valutare una notifica, non importa l'Entity `Todo` o le sue regole interne.

Un **Anti-Corruption Layer (ACL)** traduce un modello esterno nel linguaggio locale, utile quando si integra un sistema legacy o un altro context con termini diversi. Se un'API (Application Programming Interface) esterna usa `closed` anche per attività annullate, l'ACL non deve mapparlo ciecamente a `completed: true`: verifica la semantica e traduce solo i casi equivalenti. L'ACL protegge il modello, ma aggiunge mapping, test e manutenzione; per modelli già compatibili può bastare un adapter semplice. Vedi il [pattern ACL](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/acl.html).

## DDD tattico

### Entity e Value Object

| Concetto | Identità e confronto | Comportamento e uso |
| --- | --- | --- |
| **Entity** | Identità stabile nel tempo; due istanze con lo stesso identificativo rappresentano la stessa cosa anche se cambiano attributi. | Contiene transizioni e regole del ciclo di vita, per esempio `Todo.complete()`. |
| **Value Object** | Nessuna identità propria: due valori equivalenti sono intercambiabili. | È di norma immutabile e valida/descrive un concetto, per esempio un titolo non vuoto. |

Il `Todo` è Entity perché interessa **quale** attività sia stata completata; `TodoTitle` è Value Object perché interessa **il valore** del titolo. Un Value Object può racchiudere regole e comportamento, non è necessariamente una stringa con un alias di tipo. L'immutabilità evita che una modifica indiretta aggiri la validazione:

```ts
class TodoTitle {
  readonly value: string;
  constructor(raw: string) {
    const value = raw.trim();
    if (!value) throw new Error('Titolo vuoto');
    this.value = value;
    Object.freeze(this);
  }
}
```

`new TodoTitle('  Studiare  ').value` restituisce `'Studiare'`; un input vuoto dopo `trim()` solleva un errore, da tradurre in `400` al confine HTTP (Hypertext Transfer Protocol). `readonly` protegge il codice TypeScript, `Object.freeze` anche l'istanza a runtime; qui basta perché il valore è una stringa. Due titoli con lo stesso valore sono equivalenti per il dominio, ma `===` fra istanze JavaScript confronta i riferimenti: se serve, definire un confronto per valore. La classe non deve conoscere request, database o framework.

### Aggregate, Aggregate Root e invarianti

Un **Aggregate** è un insieme di Entity e Value Object che deve mantenere alcune **invarianti** in una stessa transazione. Una sola Entity è l'**Aggregate Root**: l'esterno invoca i suoi metodi, invece di cambiare direttamente i membri interni. L'Aggregate può essere formato anche dalla sola root; il suo confine segue le regole da rendere atomiche, non il grafo delle tabelle o tutte le relazioni del database.

Nell'esempio `Todo` è root di un Aggregate piccolo. Le invarianti locali sono titolo non vuoto, proprietà stabile e un solo evento di completamento per il passaggio `false → true`:

```ts
type TodoCompleted = Readonly<{ todoId: string }>;
class Todo {
  constructor(readonly id: string, readonly ownerId: string,
              private title: TodoTitle, private completed = false) {}
  getTitle(): string { return this.title.value; }
  isCompleted(): boolean { return this.completed; }
  rename(raw: string): void { this.title = new TodoTitle(raw); }
  complete(): TodoCompleted | null {
    if (this.completed) return null;
    this.completed = true;
    return { todoId: this.id };
  }
}
```

`complete()` muta lo stato e restituisce un domain event solo alla prima transizione; `null` significa che era già completato. Il costruttore dell'esempio assume un `TodoTitle` già validato e un identificativo assegnato dall'application layer. Se una regola coinvolge altri Todo o utenti, non basta allargare indefinitamente l'Aggregate: servono coordinamento esplicito, vincoli persistenti o consistenza eventuale secondo il requisito. Anche aggiornamenti concorrenti sullo stesso Aggregate richiedono lock o versioning nel repository.

### Repository, Domain Service e Application Service

| Ruolo | Responsabilità | Limite |
| --- | --- | --- |
| **Repository** | Carica e salva Aggregate tramite un contratto vicino al dominio, nascondendo query e storage. | Deve rendere espliciti transazioni e conflitti; non è un wrapper generico di ogni tabella. |
| **Domain Service** | Esprime una regola di business che non appartiene naturalmente a una Entity o a un Value Object. | Non spostare qui ogni metodo solo per mantenere Entity senza comportamento. |
| **Application Service** | Orchestra un caso d'uso: identità/permessi, caricamento, invocazione del dominio, persistenza e risposta. | Non dovrebbe ridefinire le invarianti già possedute dall'Aggregate. |

Per `completeTodo`, l'Application Service ottiene un `Todo` tramite Repository, controlla il soggetto, chiama `complete()` e salva lo stato. Un Domain Service non serve per questa regola locale; sarebbe pertinente, per esempio, a una decisione che combina più Aggregate e non appartiene a uno solo. È un componente del modello, non un microservizio distribuito. Anche allora una regola che richiede consistenza immediata fra Aggregate deve gestire concorrenza e transazioni, non affidarsi al solo metodo di un service.

Questo port TypeScript rende esplicita la dipendenza dell'application layer. L'adapter di `save` deve aggiornare l'Aggregate e, se presente, registrare l'evento per pubblicazione **nella stessa transazione**; deve anche rilevare aggiornamenti concorrenti, per esempio tramite una versione persistita:

```ts
interface TodoRepository {
  get(id: string): Promise<Todo | null>;
  save(todo: Todo, event: TodoCompleted | null): Promise<void>;
}
async function completeTodo(id: string, actorId: string, repo: TodoRepository): Promise<Todo> {
  const todo = await repo.get(id);
  if (!todo || todo.ownerId !== actorId) throw new Error('Todo non trovato');
  await repo.save(todo, todo.complete());
  return todo;
}
```

`actorId` arriva da un'identità verificata. `get()` è asincrono e può restituire `null`; `save()` risolve senza valore dopo commit o rifiuta la Promise per conflitto/guasto. In caso di conflitto, ricaricare e rivalutare il caso d'uso; non ripubblicare l'evento di un tentativo fallito. L'errore «non trovato» può diventare `404` senza rivelare se l'identificativo esiste per un altro utente. Il caller mappa il `Todo` in una rappresentazione pubblica senza esporre `ownerId` o dettagli interni. L'esempio non implementa l'adapter di persistenza, ma ne definisce il contratto necessario.

### Domain Events e Integration Events

Un **Domain Event** esprime un fatto significativo nel modello, per esempio `TodoCompleted` restituito dall'Aggregate: può attivare regole interne nello stesso bounded context. Un **Integration Event** comunica quel fatto a sistemi esterni **dopo il commit**; è un contratto pubblico più stabile e può includere `eventId`, versione e dati minimi. Non sono obbligatoriamente lo stesso oggetto né devono avere tutti i campi dell'Entity.

L'application/infrastructure layer trasforma l'evento interno in evento di integrazione e usa un'outbox per evitare il dual write tra database e broker. Il consumer «Notifiche» può riceverlo più volte e deve deduplicare; la consegna della notifica resta eventualmente consistente. L'[esempio microservizi](42-microservices-architecture.md#database-per-servizio-e-consistenza-eventuale) approfondisce pubblicazione, retry e limiti. Un domain event può restare interamente locale anche se non esistono microservizi.

## TodoList e confini architetturali

### Modello di dominio per i Todo

Nel bounded context **Gestione attività**, il contratto esterno `Todo { id: string, title: string, completed: boolean }` è una rappresentazione per il client, non la definizione completa del modello interno. L'Aggregate `Todo` include identità, proprietario, `TodoTitle` e transizione di completamento; il Repository lo ricostruisce e lo persiste, mentre l'Application Service espone il caso d'uso. `POST /todos` crea un titolo valido con `completed: false`; `PATCH /todos/{id}` può rinominare o completare, ma input e autorizzazione restano responsabilità del confine applicativo. Per il contratto HTTP e gli esempi di framework vedi [API REST](../api/16-restful-apis.md#contratto-http-delle-risorse), [Angular TodoList](../../guides/angular/14-todolist-end-to-end.md) ed [Express TodoList](../../guides/express/07-todolist-end-to-end.md).

Il modello può essere più semplice se il Todo gestisce solo dati senza regole di business sostanziali: DDD non richiede un Value Object, Repository e Domain Service per ogni campo o tabella. Qui `TodoTitle` e l'evento hanno senso perché rendono esplicite due regole; altre astrazioni richiederebbero un problema concreto.

### DDD, Clean Architecture e Hexagonal Architecture

| Approccio | Domanda principale | Cosa non prescrive |
| --- | --- | --- |
| **DDD** | Quali modelli, termini, invarianti e confini descrivono il business? | Una struttura unica di layer, linguaggio o runtime. |
| **Clean Architecture** | Verso quali regole devono puntare le dipendenze del codice? | La scelta dei subdomain o del linguaggio di business. |
| **Hexagonal Architecture (Ports and Adapters)** | Quali porte espone il core e quali adapter collegano interfaccia utente, storage e servizi esterni? | Il contenuto del modello di dominio o il numero di deployment. |

Sono compatibili: DDD chiarisce il modello, mentre Clean/Hexagonal possono isolare quel modello da HTTP e database. Nel codice sopra `TodoRepository` è una porta e il database un adapter; cambiare adapter non deve cambiare il significato di «completare». Il costo è mapping e più confini da mantenere: per una TodoList semplice può bastare una struttura meno stratificata. Vedi [principi e dipendenze](15-architecture-devops.md#principi-e-dipendenze).

### Bounded Context e microservizi

Un **Bounded Context** delimita un modello, non obbliga a creare un processo o repository separato. Può essere un modulo in un monolite modulare; se team, scalabilità o rilascio richiedono autonomia, può diventare candidato a microservizio. Un microservizio può esporre un context coerente, ma la scelta di deployment considera anche latenza, disponibilità, dati e costi operativi. Nell'esempio «Gestione attività» e «Notifiche» potrebbero essere moduli della stessa applicazione prima di essere servizi distinti. Per le differenze operative vedi [monolite e microservizi](42-microservices-architecture.md#monolite-monolite-modulare-e-microservizi).
