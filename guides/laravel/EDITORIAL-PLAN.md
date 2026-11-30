# Piano editoriale — Laravel

Requisiti dei capitoli di questa directory. Seguire [AGENTS.md](../../AGENTS.md): tutte le voci **Da coprire** sono obbligatorie; P0/P1/P2 determinano la profondità.

## Ambito e confini

- Usare Laravel 13 come riferimento corrente, verificando API, configurazione e compatibilità sulle [guide ufficiali](https://laravel.com/docs/13.x) quando si completeranno i capitoli. Distinguere comportamenti del framework, pacchetti ufficiali, scelte della community e differenze delle versioni precedenti.
- Trattare qui routing, container, Eloquent, Blade, Artisan e integrazioni Laravel. Per sintassi e OOP usare [PHP Core](../../topics/php/19-php-core.md) e [PHP Advanced](../../topics/php/20-php-advanced.md); per Composer, PSR e PHP-FPM usare [PHP Runtime](../../topics/php/21-php-runtime-ecosystem.md).
- Per SQL, indici e isolamento usare [MySQL](../../topics/databases/17-mysql.md); per metodi/status HTTP e contratti REST usare [API RESTful](../../topics/api/16-restful-apis.md); per architettura, CI e test generali usare [Engineering](../../topics/engineering/15-architecture-devops.md). Spiegare solo comportamento e decisioni specifiche di Laravel.
- Tenere gli esempi di dominio piccoli. Service e repository non sono layer obbligatori in Laravel: introdurli quando semplificano regole riusabili o confini esterni.

## `01-bootstrap-container-configuration.md` — Bootstrap, container e configurazione Laravel

**Da coprire:**
- **P0 — Applicazione e lifecycle:** entry point, bootstrap, service provider, pipeline della richiesta e risposta; distinguere il ciclo Laravel dal processo PHP-FPM.
- **P0 — Service container:** risoluzione automatica, binding di interfacce, injection in controller e servizi, differenze tra `bind`, `singleton` e `scoped`; scegliere il lifetime coerente con richiesta o job.
- **P1 — Configurazione e Artisan:** `config/`, `.env`, `env()` nei file di configurazione, cache della configurazione e comandi Artisan; distinguere configurazione di Laravel da `php.ini`.
- **P1 — Provider e facades:** `register` vs `boot`, facades come accesso a servizi nel container, trade-off rispetto a dependency injection esplicita.
- **P2 — Confini del bootstrap:** binding contestuali, stato condiviso e rischio di catturare dati di richiesta in singleton o processi persistenti; rinvio al capitolo 07.

## `02-routing-requests-validation.md` — Routing, richieste e validazione Laravel

**Da coprire:**
- **P0 — Routing e middleware:** route e gruppi, `web` vs `api` secondo lo scheletro/versione in uso, ordine e ruolo dei middleware, controller e risposte; distinguere route Laravel da semantica HTTP generale.
- **P0 — Input e validazione:** `Request`, input non attendibile, `validate()` e Form Request, regole, normalizzazione, dati validati e autorizzazione; non confondere validazione con permesso sulla risorsa.
- **P0 — Errori e risposte:** JSON/status, 404 per route/model binding, errori di validazione e gestione delle eccezioni; distinguere il 422 JSON predefinito da contratti che richiedono 400.
- **P1 — Binding e risorse:** route model binding implicito/esplicito, nomi e parametri; API Resources, collection e paginazione senza duplicare il contratto REST.
- **P2 — Personalizzazione HTTP:** rate limiter, rendering delle eccezioni e middleware mirati, solo quando il contratto o il contesto lo richiede.

## `03-eloquent-database.md` — Eloquent, schema e persistenza Laravel

**Da coprire:**
- **P0 — Modelli e query:** Eloquent ORM, query builder, `find`/`first`/`get`, creazione e aggiornamento, mass assignment, cast e serializzazione; distinguere model da record e dalla risposta HTTP.
- **P0 — Relazioni:** relazioni principali, caricamento lazy/eager, problema N+1 e selezione dei dati; spiegare quando una relazione non equivale a un JOIN SQL.
- **P0 — Schema:** migration, ordine e rollback, schema builder, seeder e factory; distinguere migrazione dello schema da deployment e backup.
- **P1 — Consistenza e costo:** `DB::transaction`, eccezioni e rollback, query parametrizzate, query log/profiling, indici e concorrenza rimandati a MySQL; trade-off tra Eloquent e query builder.
- **P1 — API del modello:** scope, accessor/mutator, eventi e soft deletes con casi d'uso e limiti; evitare logica di business implicita in observer quando rende il flusso opaco.
- **P2 — Mapping avanzato:** relazioni polimorfiche e operazioni bulk, quando servono e quali eventi/cast possono bypassare; nessun catalogo esaustivo di metodi.

## `04-auth-security.md` — Autenticazione e sicurezza Laravel

**Da coprire:**
- **P0 — Identità e permessi:** autenticazione vs autorizzazione, guard/provider, session auth, middleware `auth`, Gates e Policies; autorizzare la singola operazione e risorsa anche dopo l'autenticazione.
- **P0 — Sicurezza web:** sessioni/cookie, protezione CSRF, hashing delle password, escaping Blade e validazione dell'input; chiarire quali difese sono automatiche e quali richiedono configurazione o codice applicativo.
- **P1 — API e token:** Sanctum per sessioni SPA e token semplici, scelta rispetto a sessioni web; Passport solo quando serve OAuth2. Verificare pacchetti, middleware e versioni effettive.
- **P1 — Confini operativi:** rate limiting, upload e storage, secret/config, cifratura, proxy fidati e HTTPS; non sostituire autorizzazione e validazione con middleware generici.
- **P2 — Autorizzazione complessa:** policy per risorse annidate e multi-tenant, rischi di scope o query non filtrate; collegare ai test di accesso del capitolo 07.

## `05-blade-frontend.md` — Blade e frontend Laravel

**Da coprire:**
- **P0 — Rendering Blade:** view, layout, direttive, escaping `{{ }}` vs output raw e passaggio di dati dal controller; distinguere rendering server da serializzazione JSON.
- **P0 — Form web:** CSRF, vecchi input, error bag e validazione, redirect/flash e metodi HTTP simulati; distinguere il flusso web dal contratto API.
- **P1 — Composizione e asset:** componenti Blade e slot, Vite/asset, cache delle view e responsabilità del browser; accessibilità e HTML canonici in [HTML e Web](../../topics/web/01-html-web.md).
- **P1 — Scelte frontend:** Blade server-rendered vs SPA, Livewire e Inertia come integrazioni con responsabilità diverse; verificare se ogni opzione è built-in, ufficiale o community.
- **P2 — Presentazione avanzata:** localizzazione e rendering parziale solo nei casi rilevanti; evitare una guida separata al frontend JavaScript.

## `06-queues-events-cache.md` — Queue, eventi e cache Laravel

**Da coprire:**
- **P0 — Job e worker:** dispatch, driver `sync` vs backend asincrono, `queue:work`, retry, fallimenti e idempotenza; distinguere successo dell'invio in coda da completamento del job.
- **P0 — Eventi e listener:** evento di dominio/applicazione, listener sincrono o queued e confine con i job; non usare eventi per nascondere dipendenze critiche.
- **P1 — Scheduler:** definizione delle attività, processo che avvia lo scheduler, overlap e fallimenti; distinguere scheduling dall'esecuzione dei worker.
- **P1 — Cache:** store, TTL, invalidazione e lock quando supportati dal backend; la cache non è la fonte autorevole dei dati.
- **P1 — Consistenza:** dispatch dopo commit, retry di side effect e deduplica; segnalare le garanzie effettive del backend e del database.
- **P2 — Integrazioni:** mail, notifications, filesystem e broadcasting come API del framework o pacchetti opzionali; rinvio al capitolo ecosistema per la scelta dei driver.

## `07-testing-deployment.md` — Testing, deployment e performance Laravel

**Da coprire:**
- **P0 — Test Laravel:** feature test HTTP, unit test, asserzioni su response e database, `RefreshDatabase`, factory e fakes per queue/eventi; distinguere test del contratto da test dell'implementazione.
- **P1 — Configurazione e deploy:** ambiente, `APP_DEBUG`, secret, cache di config/route/view, migration e rollback, health check e riavvio dei processi long-running dopo il rilascio.
- **P1 — Osservabilità e performance:** log, eccezioni, query N+1, profiling prima di ottimizzare, cache e configurazione dei worker; distinguere costi Laravel da OPcache/PHP-FPM generici.
- **P1 — Aggiornamenti:** versione Laravel/PHP e dipendenze compatibili, upgrade guide, cambiamenti di skeleton/default e test di regressione; non attribuire comportamento corrente a versioni legacy.
- **P2 — Runtime specializzati:** Octane e worker persistenti, stato di richiesta da azzerare e limiti; confrontare con il ciclo Laravel/FPM ordinario senza guida operativa estesa.

## `08-todolist-end-to-end.md` — Esempio TodoList end-to-end Laravel

**Da coprire:**
- **P0 — Modello e contratto:** usare `Todo { id: string, title: string, completed: boolean }` e `GET /todos → Todo[]`, `POST /todos { title } → 201 Todo`, `PATCH /todos/{id} { title?, completed? } → Todo`, `DELETE /todos/{id} → 204` come in [AGENTS.md](../../AGENTS.md). Usare un identificatore stringa coerente nel model, nelle route e nel JSON.
- **P0 — Struttura Laravel:** mostrare file minimi, routes, controller, Form Request/validazione, Eloquent model e migration; service/repository solo se la logica lo giustifica.
- **P0 — Flusso CRUD:** seguire ogni endpoint da route e validazione fino a Eloquent e response, `completed=false` alla creazione e `204` senza body alla cancellazione.
- **P1 — Validazione ed errori:** trim e titolo non vuoto, `completed` booleano, almeno un campo nel `PATCH`, `400` per input invalido, `404` per ID sconosciuto e fallimenti server non divulgativi. Spiegare e personalizzare il 422 JSON predefinito di Laravel per rispettare il 400 del contratto condiviso.
- **P1 — Test rappresentativo:** feature test HTTP con database controllato che verifichi almeno un percorso valido e uno di errore, status e risposta JSON.
- **P2 — Trade-off:** motivare UUID/string ID, transazioni o service/repository solo se necessari; evitare layer fittizi.

## `09-ecosystem-libraries.md` — Ecosistema, librerie e convenzioni Laravel

**Da coprire:**
- **P0 — Criteri e stato:** selezione curata per colloqui; distinguere funzionalità built-in, pacchetti ufficiali Laravel e community. Per ogni opzione: scopo, caso d'uso, alternativa, trade-off, stato, compatibilità/manutenzione e link alla documentazione ufficiale. Datare **Last reviewed** al completamento.
- **P1 — UI e autenticazione:** starter kit, Blade/Vite, Sanctum/Passport e alternative frontend pertinenti; non presentare integrazioni community come funzionalità core.
- **P1 — Dati e asincronia:** database/queue/cache/search, driver e tool di osservabilità pertinenti; separare astrazioni Laravel da servizi esterni o pacchetti aggiuntivi.
- **P1 — Testing e qualità:** runner, analisi statica, debugging e convenzioni di progetto; confrontare opzioni con strumenti già inclusi senza aggiungere un catalogo esaustivo.
- **P2 — Opzioni specialistiche:** runtime persistenti, realtime e integrazioni mirate, con vincoli di versione e segnali di manutenzione verificati alla data di review.
