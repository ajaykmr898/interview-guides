# Ecosistema, librerie e convenzioni Laravel

L'ecosistema Laravel comprende API (Application Programming Interface) incluse nel framework, pacchetti ufficiali opzionali e integrazioni della community. La scelta dipende dal contratto dell'applicazione, dall'infrastruttura e dal costo operativo, non dalla popolarità del pacchetto.

## Indice

- [Criteri di scelta e stato](#criteri-di-scelta-e-stato)
- [Interfaccia e autenticazione](#interfaccia-e-autenticazione)
- [Dati, asincronia e osservabilità](#dati-asincronia-e-osservabilità)
- [Testing, qualità e tooling](#testing-qualità-e-tooling)

## Criteri di scelta e stato

### Built-in, ufficiale e community

**Built-in** significa disponibile nel framework; un driver può comunque richiedere un servizio esterno. **Ufficiale** indica un pacchetto mantenuto da Laravel ma installabile separatamente; **community** indica un progetto esterno, anche quando compare in uno starter kit ufficiale. Uno starter kit copia codice e dipendenze nell'applicazione: non rende ogni sua libreria parte del core.

Preferire prima l'API già disponibile, poi un pacchetto quando risolve un requisito concreto. Confrontare capacità, vincoli di licenza o hosting, manutenzione, compatibilità con PHP/Laravel e possibilità di sostituzione; per la gestione delle dipendenze vedere [Composer e versioni](../../topics/php/21-php-runtime-ecosystem.md#composer-e-autoloading).

### Compatibilità, manutenzione e Last reviewed

**Last reviewed: 2026-11-30.** Riferimento: Laravel 13, che richiede PHP 8.3 o superiore ([requisiti ufficiali](https://laravel.com/docs/13.x/deployment)). Nelle tabelle, «13.x» indica una guida ufficiale per questa linea, non un pacchetto già installato; per le opzioni community sono indicati documentazione o release correnti. Prima di adottare o aggiornare, controllare vincoli Composer/npm, release e test del progetto: il supporto del framework non garantisce quello di ogni major del pacchetto. Guide Laravel 13, documentazione Livewire/Inertia/Pest e [release Larastan](https://github.com/larastan/larastan/releases) sono i segnali di manutenzione consultati alla data indicata.

## Interfaccia e autenticazione

### Starter kit, frontend e asset

| Opzione e stato | Quando usarla; alternativa | Limite e compatibilità |
| --- | --- | --- |
| [Starter kit React, Vue, Svelte o Livewire](https://laravel.com/docs/13.x/starter-kits) — ufficiali, opzionali; guida 13.x | Avvio rapido con autenticazione e interfaccia; alternativa: progetto Laravel senza kit. | Il codice generato diventa responsabilità dell'app; scegliere stack e dipendenze prima di personalizzarlo. |
| [Blade](https://laravel.com/docs/13.x/blade) — built-in, guida 13.x | HTML (HyperText Markup Language) renderizzato sul server per form e pagine tradizionali; alternativa: Inertia o API con frontend separato. | Interazioni ricche richiedono JavaScript o ulteriori richieste; vedere [Blade e frontend](05-blade-frontend.md#rendering-blade). |
| [Vite con plugin Laravel](https://laravel.com/docs/13.x/vite) — integrazione ufficiale nello skeleton 13.x; Vite è esterno | Compila CSS (Cascading Style Sheets) e JavaScript e versiona gli asset per Blade o frontend JavaScript; alternativa: asset statici semplici senza bundling. | Richiede toolchain Node e build nel deploy; non è un sistema di rendering. |
| [Livewire 4](https://livewire.laravel.com/docs/4.x/installation) — community, documentazione 4.x; usato nel kit ufficiale 13.x | Interfaccia interattiva guidata da PHP e Blade; alternativa: Blade puro o Inertia. | Le interazioni fanno richieste al server; verificare dipendenze e comportamento dello stato del componente. |
| [Inertia](https://inertiajs.com/) — progetto esterno, usato nei kit React/Vue/Svelte 13.x | Componenti JavaScript con route/controller Laravel e page props; alternativa: API separata. | Richiede stack frontend e contratto delle props; non fornisce automaticamente una API pubblica. |

### Sessioni, Sanctum e Passport

| Opzione e stato | Quando usarla; alternativa | Limite e compatibilità |
| --- | --- | --- |
| [Session auth](https://laravel.com/docs/13.x/authentication) — built-in, guida 13.x | Browser e applicazione web sullo stesso backend; alternativa: token per client non browser. | Cookie e protezione CSRF (Cross-Site Request Forgery) vanno configurati nel contesto corretto; non sostituisce le Policy. |
| [Sanctum](https://laravel.com/docs/13.x/sanctum) — pacchetto ufficiale opzionale, guida 13.x | SPA (Single-Page Application) proprietaria con cookie oppure API token semplici per mobile/terze parti; alternativa: sessione web o Passport. | Le due modalità hanno flussi diversi; le token abilities non sostituiscono l'autorizzazione della risorsa. |
| [Passport](https://laravel.com/docs/13.x/passport) — pacchetto ufficiale opzionale, guida 13.x | Server OAuth 2.0 (Open Authorization) quando servono client e grant OAuth; alternativa: Sanctum per token semplici. | Maggiori chiavi, tabelle e complessità operativa; non serve per il normale login via sessione. |
| [Fortify](https://laravel.com/docs/13.x/fortify) — pacchetto ufficiale opzionale, guida 13.x | Backend headless per login, registrazione e reset password; alternativa: starter kit completo o flow propri. | Non fornisce UI: gli starter kit ne includono le azioni, ma il frontend resta da scegliere. |
| [Socialite](https://laravel.com/docs/13.x/socialite) — pacchetto ufficiale opzionale, guida 13.x | Login tramite provider OAuth esterno; alternativa: credenziali proprie. | Gestire credenziali e callback del provider; non è un server OAuth come Passport. |

Uno starter kit usa Fortify per le funzionalità di autenticazione, ma kit, guard e autorizzazione restano decisioni distinte. Per sessioni, token e Policy vedere [autenticazione e sicurezza](04-auth-security.md#autenticazione-e-autorizzazione).

## Dati, asincronia e osservabilità

### Database, queue, cache e search

| Opzione e stato | Quando usarla; alternativa | Limite e compatibilità |
| --- | --- | --- |
| [Eloquent e query builder](https://laravel.com/docs/13.x/eloquent) — built-in, guida 13.x | Persistenza relazionale: model e relazioni, oppure query builder per query mirate. | Database/driver vanno configurati; Eloquent può creare N+1, mentre il query builder rinuncia alle API del model. |
| [Queue](https://laravel.com/docs/13.x/queues) — astrazione built-in, guida 13.x | Job fuori dalla risposta HTTP (Hypertext Transfer Protocol); alternativa: esecuzione `sync` quando non serve asincronia. | Backend `database`, Redis o altro e worker sono operativi separati; dispatch non significa job completato. |
| [Cache](https://laravel.com/docs/13.x/cache) — astrazione built-in, guida 13.x | Ridurre letture ripetute con store configurato; alternativa: leggere la fonte autorevole. | Store locale e condiviso hanno garanzie diverse; scadenza e invalidazione restano responsabilità applicative. |
| [Scout](https://laravel.com/docs/13.x/scout) — pacchetto ufficiale opzionale, guida 13.x | Ricerca sui model con engine `database`; alternativa: query SQL (Structured Query Language) quando bastano filtri semplici. | Engine esterni richiedono servizio e libreria client con sincronizzazione dell'indice; l'engine `collection` carica i record in PHP ed è solo per insiemi piccoli. |
| [Horizon](https://laravel.com/docs/13.x/horizon) — pacchetto ufficiale opzionale, guida 13.x | Dashboard e gestione dei worker per queue Redis; alternativa: worker Laravel e monitoring propri. | Richiede Redis come backend della queue; non gestisce altri driver. |

Le astrazioni Laravel non installano automaticamente Redis, un motore di ricerca o un servizio cloud. Per comportamento di job/cache vedere [queue ed eventi](06-queues-events-cache.md#job-e-worker); per relazioni e transazioni vedere [Eloquent](03-eloquent-database.md#modelli-e-query-eloquent).

### Log, metriche e runtime specializzati

| Opzione e stato | Quando usarla; alternativa | Limite e compatibilità |
| --- | --- | --- |
| [Log ed exception reporting](https://laravel.com/docs/13.x/logging) — built-in, guida 13.x | Tracciare errori e contesto operativo; alternativa: inviare i canali a un sistema esterno. | Log da soli non danno metriche aggregate; evitare dati sensibili e definire retention. |
| [Pulse](https://laravel.com/docs/13.x/pulse) — pacchetto ufficiale opzionale, guida 13.x | Metriche aggregate su richieste, query e job; alternativa: log o APM (Application Performance Monitoring) esterno. | Storage ufficiale su MySQL/MariaDB/PostgreSQL; accesso alla dashboard da autorizzare, costo di raccolta da misurare. |
| [Telescope](https://laravel.com/docs/13.x/telescope) — pacchetto ufficiale opzionale, guida 13.x | Debug dettagliato di richieste, query, job ed eccezioni; alternativa: log per diagnosi mirate. | Registra dati applicativi: filtrare/limitare raccolta e proteggere dashboard, soprattutto in produzione. |
| [Octane](https://laravel.com/docs/13.x/octane) — pacchetto ufficiale opzionale, guida 13.x | Worker HTTP persistenti dopo profiling; alternativa: normale ciclo PHP-FPM. | Richiede server compatibile e gestione dello stato fra richieste; vedere [deployment](07-testing-deployment.md#performance-ed-evoluzione). |
| [Reverb](https://laravel.com/docs/13.x/reverb) — pacchetto ufficiale opzionale, guida 13.x | Server WebSocket per broadcasting real-time; alternativa: broadcaster esterno o polling. | Processo persistente, connessioni e capacità da gestire; canali privati richiedono autorizzazione. |

## Testing, qualità e tooling

### Test runner e analisi statica

| Opzione e stato | Quando usarla; alternativa | Limite e compatibilità |
| --- | --- | --- |
| [`php artisan test`](https://laravel.com/docs/13.x/testing) — runner built-in, guida 13.x | Esegue la suite con Pest o PHPUnit e integra gli helper HTTP/database; alternativa: eseguire direttamente il binario del runner. | I test Feature richiedono ambiente e database di test isolati; non sostituisce la copertura del contratto. |
| [Pest](https://pestphp.com/docs/installation) / [PHPUnit](https://docs.phpunit.de/en/12.5/) — progetti esterni, supportati dai test Laravel 13 | Pest per sintassi a funzioni; PHPUnit per test a classi; entrambi usano le API di test Laravel. | Scegliere major compatibile con il PHP del progetto: Pest 5 richiede PHP 8.4+, mentre Laravel 13 parte da PHP 8.3. |
| [Larastan](https://github.com/larastan/larastan) — community, serie 3.x con release per Laravel 13 | Estende PHPStan per inferire tipi di Eloquent e convenzioni Laravel; alternativa: [PHPStan](https://phpstan.org/user-guide/getting-started) senza estensione. | Non prova correttezza runtime; aggiornare Larastan e PHPStan insieme e verificare i vincoli Composer. |

Per test HTTP, fakes e regressioni vedere [testing Laravel](07-testing-deployment.md#test-laravel); per il ruolo generale dell'analisi statica vedere [PHP Runtime](../../topics/php/21-php-runtime-ecosystem.md#testing-e-diagnostica).

### Debugging e convenzioni di progetto

| Opzione e stato | Quando usarla; alternativa | Limite e compatibilità |
| --- | --- | --- |
| [Pint](https://laravel.com/docs/13.x/pint) — pacchetto ufficiale incluso nelle nuove app, guida 13.x | Formattazione PHP coerente in locale e CI (Continuous Integration); alternativa: regole di stile del team con altri formatter. | Non verifica tipi, sicurezza o comportamento; controllare la presenza nelle app migrate. |

Convenzione pratica: mantenere piccolo il set di dipendenze, fissare le versioni in lockfile, aggiornare con [upgrade guide](https://laravel.com/docs/13.x/upgrade) e test di regressione. Per una diagnosi partire da log e test; usare Telescope per eventi dettagliati e Pulse per metriche aggregate solo quando servono e proteggere l'accesso a entrambi.
