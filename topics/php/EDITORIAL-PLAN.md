# Piano editoriale — PHP

Requisiti dei tre capitoli di questa directory. Seguire le regole comuni in [AGENTS.md](../../AGENTS.md). Tutte le voci **Da coprire** sono obbligatorie; P0/P1/P2 determinano la profondità.

## Ambito e confini

- Trattare PHP come linguaggio e runtime, con esempi brevi in PHP e stato delle funzionalità verificato rispetto alla versione discussa. Distinguere comportamento del linguaggio, estensioni, Composer e convenzioni della community.
- Limitare il programma a tre capitoli Mid/Senior/Expert. Non duplicare routing, container, Eloquent, Blade, Artisan o altre API Laravel: appartengono a `guides/laravel/` quando la guida esisterà.
- Per SQL, indici e transazioni del database rinviare a [MySQL](../databases/17-mysql.md); per contratti HTTP a [API RESTful](../api/16-restful-apis.md); per CI, architettura e test generali a [Engineering](../engineering/15-architecture-devops.md). Qui spiegare le API e i trade-off specifici di PHP.

## `19-php-core.md` — PHP Core

**Da coprire:**
- **P0 — Sintassi e file PHP:** tag `<?php`, istruzioni, commenti, variabili, costanti, stringhe e operatori; distinguere `include`/`require` dall'autoloading e contestualizzare l'uso di PHP dentro HTML senza farne un capitolo di template.
- **P0 — Tipi e conversioni:** tipi scalari, `null`, array, dichiarazioni di parametro/ritorno, coercizione e `declare(strict_types=1)`; confrontare `==` e `===`, truthiness e casi comuni di conversione inattesa.
- **P0 — Array e iterazione:** unico tipo array ordinato usato come lista o mappa, chiavi intere/stringa, accesso e mutazione, `foreach`, copia copy-on-write e funzioni comuni; distinguere array da oggetti e iteratori.
- **P0 — Funzioni e scope:** parametri obbligatori/default/variadic, valori di ritorno, passaggio per valore e per riferimento quando utile, variabili locali/globali, closure e cattura con `use`; spiegare quando usare funzioni freccia.
- **P0 — Errori ed eccezioni:** `Throwable`, `Exception` ed `Error`, `throw`, `try`/`catch`/`finally`, propagazione e cleanup; distinguere eccezioni da warning/error reporting e non silenziare guasti operativi.
- **P1 — Sintassi e funzioni:** named arguments, unpacking, callback e funzioni di ordine superiore con casi d'uso e limiti; evitare cataloghi di funzioni standard.
- **P2 — Ambiti speciali:** superglobali e riferimenti solo come contesto per input e mutabilità; dettagli di sicurezza e request lifecycle nel capitolo runtime.

**Confronti/snippet per il completamento:** `==` vs `===`, lista vs mappa, passaggio per valore vs riferimento, `include` vs `require`, `Exception` vs `Error`. Esempi minimi di array, funzione con tipo e gestione di eccezione.

## `20-php-advanced.md` — PHP Advanced

**Da coprire:**
- **P0 — Modello a oggetti:** classi, oggetti, proprietà/metodi, visibilità, costruttore, ereditarietà, overriding, classi astratte e `final`; composizione vs ereditarietà e responsabilità del contratto pubblico.
- **P0 — Interfacce e traits:** interfacce come contratti, implementazioni multiple, traits come riuso di metodi/proprietà e risoluzione dei conflitti; distinguere riuso di codice da sostituibilità.
- **P0 — Namespace e simboli:** dichiarazione `namespace`, `use` e alias, nomi fully qualified e risoluzione; collegare i nomi dei simboli al PSR-4 senza duplicare Composer.
- **P0 — Tipi moderni:** nullable, union/intersection, `mixed`, `never`, `static` return type e `readonly` dove applicabili; limiti della tipizzazione runtime e compatibilità di override.
- **P1 — Attributes ed enum:** metadata tramite attributes e lettura con Reflection; enum pure e backed, `case`, `value` e conversione controllata. Spiegare casi d'uso e costo rispetto a costanti o classi.
- **P1 — Espressioni e API moderne:** `match`, nullsafe operator, first-class callable syntax e promoted properties; distinguere i comportamenti dalle alternative legacy e verificare la versione minima quando riportata.
- **P1 — Analisi statica:** PHPDoc per forme non esprimibili nei tipi nativi, PHPStan/Psalm come strumenti esterni, livelli di rigore, baseline e falsi positivi; non confondere analisi statica con validazione runtime.
- **P2 — Reflection e metaprogrammazione:** uso mirato in librerie e strumenti, con costo di complessità e rinvio agli attributes; evitare un catalogo delle API Reflection.

**Confronti/snippet per il completamento:** interfaccia vs classe astratta vs trait, composizione vs ereditarietà, enum vs costanti, `match` vs `switch`, tipi nativi vs PHPDoc. Esempi brevi di contratto, trait/enum e analisi di un tipo.

## `21-php-runtime-ecosystem.md` — PHP Runtime ed ecosistema

**Da coprire:**
- **P0 — Composer e autoloading:** `composer.json`, vincoli di versione, `composer.lock`, `install` vs `update`, `require` vs `require-dev`, `vendor/autoload.php` e mapping PSR-4; distinguere gestione delle dipendenze da caricamento delle classi.
- **P0 — Runtime e PHP-FPM:** CLI vs web SAPI, ciclo della richiesta, configurazione `php.ini`, PHP-FPM (FastCGI Process Manager), pool/worker e confine con web server; distinguere stato per richiesta da cache o servizi esterni.
- **P0 — Sicurezza:** validazione ai confini, escaping contestuale contro XSS, query parametrizzate contro SQL injection, password hashing/verifica, sessioni/cookie, CSRF, upload e segreti; spiegare quale controllo è applicativo e quale dipende dal server.
- **P0 — PDO:** connessione e driver, prepared statements con parametri per valori, fetch, errori ed eccezioni, transazioni con commit/rollback; non trattare gli identificatori SQL come parametri e non attribuire a PDO le garanzie del database.
- **P1 — PSR e interoperabilità:** PHP Standards Recommendations (PSR); PSR-4 per autoloading, PSR-12 per stile, PSR-3 per logging e PSR-7/15/17 per contratti HTTP quando pertinenti. Distinguere specifiche, implementazioni e supporto effettivo del progetto.
- **P1 — Testing e diagnostica:** PHPUnit o alternativa già adottata, unit/integration test, fixture e isolamento dei confini, test con PDO controllato; error reporting e log, senza duplicare la strategia generale di test.
- **P1 — Performance e deploy:** OPcache, costo di autoload/I-O e query, profiling prima dell'ottimizzazione, configurazione dei worker e deploy con cache coerente; verificare default e tuning nella versione/runtime effettivi.
- **P2 — Runtime specialistici:** JIT, preload e processi long-running come differenze dal modello request/response tradizionale; citare limiti e casi d'uso senza guida operativa estesa.

**Confronti/snippet per il completamento:** `composer install` vs `update`, PSR-4 vs `require`, CLI vs PHP-FPM, prepared statement vs concatenazione SQL, OPcache vs JIT. Esempi minimi di `composer.json`, query PDO parametrizzata e test; evitare implementazioni Laravel.
