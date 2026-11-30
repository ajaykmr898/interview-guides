# Ecosistema, librerie e convenzioni Symfony

L'ecosistema Symfony comprende componenti del framework, bundle opzionali, librerie indipendenti e servizi esterni per applicazioni web e API (Application Programming Interface). Questa selezione serve a scegliere gli strumenti in un colloquio o in un progetto: ogni opzione ha un costo operativo e una compatibilità da verificare, oltre alla funzionalità che offre.

## Indice

- [Criteri di scelta e stato](#criteri-di-scelta-e-stato)
- [Frontend e API](#frontend-e-api)
- [Dati, asincronia e realtime](#dati-asincronia-e-realtime)
- [Testing, qualità e tooling](#testing-qualità-e-tooling)

## Criteri di scelta e stato

### Componenti, bundle e community

| Categoria | Confine da ricordare |
| --- | --- |
| Componenti e servizi già nel framework | Per esempio [Cache](https://symfony.com/doc/current/cache.html) e routing: disponibili nell'app Symfony, senza presumere che ogni integrazione sia attiva. |
| Bundle/componenti Symfony opzionali | Per esempio Form, Serializer, Messenger e UX: installazione e configurazione esplicite; una ricetta Flex prepara file, non l'infrastruttura esterna. |
| Progetti indipendenti | Doctrine, PHPUnit, PHPStan e API Platform hanno release e compatibilità proprie; Symfony può integrarli senza possederli. |
| Servizi esterni | Redis, broker AMQP (Advanced Message Queuing Protocol) e hub Mercure devono essere eseguiti, protetti e monitorati fuori dal processo PHP. |

Scegliere una dipendenza per un bisogno concreto: verificare versione PHP/Symfony, manutenzione, licenza, costo di build o operatività, testabilità e possibilità di rimuoverla. Un adapter o un bundle non rende disponibile il backend. Per installazione, Flex e ricette vedere [bootstrap](01-bootstrap-container-configuration.md#bundle-ricette-flex-e-binconsole); per Composer vedere [PHP Runtime](../../topics/php/21-php-runtime-ecosystem.md#composer-e-autoloading).

### Compatibilità, manutenzione e Last reviewed

**Last reviewed: 2026-11-30.** Riferimento: [Symfony 8.2 stabile](https://symfony.com/releases/8.2) (PHP 8.4+) e [Symfony 7.4 LTS](https://symfony.com/releases/7.4) (*Long-Term Support*, PHP 8.2+). Le tabelle indicano lo stato della documentazione ufficiale alla data di review, non una garanzia per ogni combinazione di pacchetti: controllare vincoli Composer/npm e note di rilascio prima di aggiornare. “Ufficiale Symfony” indica un progetto mantenuto nell'ecosistema Symfony; “indipendente” indica governance e ciclo di release separati.

## Frontend e API

### Twig, AssetMapper, Reprise e Symfony UX

Per HTML (HyperText Markup Language) reso sul server, scegliere prima come costruire template e asset; un'API JSON (JavaScript Object Notation) ha un confine diverso.

| Opzione e origine | Quando usarla | Alternativa e limite | Stato e compatibilità |
| --- | --- | --- | --- |
| [Twig/TwigBundle](https://symfony.com/doc/current/templates.html), template engine e bundle Symfony | HTML server-side e riuso dei template. | API JSON o frontend separato quando il client gestisce la UI; il template non sostituisce l'escaping contestuale di dati usati fuori HTML. | Corrente, opzionale nello skeleton minimo; verificare bundle e versione Symfony. |
| [Form component](https://symfony.com/doc/current/forms.html), Symfony | Form HTML con mapping, validazione e CSRF (Cross-Site Request Forgery). | DTO (Data Transfer Object) e Validator per API JSON; Form aggiunge configurazione non utile a un endpoint JSON semplice. | Corrente, da installare; richiede integrazione con il flusso web. |
| [AssetMapper/importmap](https://symfony.com/doc/current/frontend/asset_mapper.html), Symfony | Asset JavaScript e CSS (Cascading Style Sheets) di un'app Twig senza bundler Node. | Reprise per pipeline di bundling; alcuni pacchetti richiedono precompilazione e gli asset vanno compilati al deploy. | Stabile e raccomandato per nuovi progetti; sfrutta moduli del browser. |
| [Symfony Reprise](https://symfony.com/bundles/reprise), bundle + plugin npm Symfony | Vite/Rsbuild quando servono transpiling, framework frontend o build complessa. | AssetMapper evita Node; Reprise richiede build e sincronizzazione delle dipendenze Composer/npm. | Stabile; richiede PHP 8.4+, Symfony 7.4/8 e Node supportato: non basta il minimo PHP di Symfony 7.4. |
| [Webpack Encore](https://symfony.com/doc/current/frontend/encore/index.html), integrazione Symfony per Webpack | Mantenere build esistenti o migrare gradualmente. | Reprise per nuovi progetti con bundler; Webpack e Node aumentano tempo e superficie della build. | **Low-maintenance**: correzioni bug/sicurezza e aggiornamenti peer dependency, non nuove funzionalità. |
| [Symfony UX](https://ux.symfony.com/) (User Experience), pacchetti Symfony tra cui Stimulus/Turbo | Interattività e aggiornamenti parziali con HTML server-side. | Frontend separato per stato client e interfaccia molto complessi; UX aggiunge JavaScript, asset e test browser. | Pacchetti opzionali correnti; controllare le versioni dei singoli pacchetti e del sistema asset scelto. |

AssetMapper, Reprise ed Encore sono alternative per la pipeline degli asset, non tre bundle da installare insieme per default. Symfony UX può usare una delle pipeline supportate. Per comportamento di rendering, form e build vedere [Twig, form e asset](05-twig-forms-assets.md#asset-e-interattività).

### Serializer e API Platform

| Opzione e origine | Quando usarla | Alternativa e limite | Stato e compatibilità |
| --- | --- | --- | --- |
| [Serializer](https://symfony.com/doc/current/serializer.html), componente Symfony opzionale | Normalizzazione/deserializzazione di DTO e rappresentazioni API con gruppi. | Array di output espliciti per API piccole; gruppi e contesti richiedono test per evitare campi esposti per errore. | Corrente; installare il componente e verificare i normalizer disponibili. |
| [API Platform](https://api-platform.com/docs/core/getting-started/), progetto indipendente | API con metadati di risorsa, documentazione e convenzioni di serializzazione estese. | Controller + Serializer per contratti piccoli o molto personalizzati; l'astrazione aggiunge configurazione e vincola il modello API. | Documentazione corrente: PHP 8.2+ e integrazione Symfony `^7.4` o `^8.0`; verificare la release scelta. |

Serializer non valida da solo l'input; API Platform non elimina la necessità di autorizzazione e test del contratto. Il confine tra DTO, Validator e risposta è in [routing e validazione](02-routing-requests-validation.md#input-validator-e-serializer).

## Dati, asincronia e realtime

### Doctrine, Messenger, Cache e Scheduler

| Opzione e origine | Quando usarla | Alternativa e limite | Stato e compatibilità |
| --- | --- | --- | --- |
| [Doctrine ORM/DoctrineBundle](https://symfony.com/doc/current/doctrine.html), progetto indipendente integrato da bundle | Object-Relational Mapper (ORM): entity, repository e Unit of Work quando mapping e relazioni aiutano il dominio. | Database Abstraction Layer (DBAL) per Structured Query Language (SQL) mirato; ORM aggiunge hydration, identity map e possibili N+1. | Integrazione opzionale corrente; controllare vincoli di ORM, DBAL e bundle con la versione PHP/Symfony. |
| [Doctrine DBAL](https://www.doctrine-project.org/projects/doctrine-dbal/en/current/), progetto indipendente | SQL, query scalari/bulk e accesso senza entity. | ORM per relazioni e change tracking; DBAL richiede mapping manuale di righe e operazioni. | Corrente; driver e server database restano requisiti separati. |
| [Doctrine Migrations Bundle](https://symfony.com/doc/current/DoctrineMigrationsBundle/index.html), integrazione Doctrine | Versionare e revisionare modifiche di schema. | SQL gestito manualmente se già esiste un processo affidabile; una migration non sostituisce backup né garantisce rollback dei dati. | Opzionale e corrente; verificare compatibilità fra bundle, DBAL e database. |
| [Messenger e transport Doctrine](https://symfony.com/doc/current/messenger.html), componente/adapter Symfony | Lavoro asincrono iniziale su database già disponibile. | Transport Redis/AMQP per carichi o garanzie operative diverse; polling e tabelle queue gravano sul database. | Corrente, adapter opzionale; richiede DB, schema e worker supervisionati. |
| [Messenger e transport Redis/AMQP](https://symfony.com/doc/current/messenger.html), adapter Symfony + backend esterno | Code condivise fra processi o host con infrastruttura dedicata. | Doctrine transport se si vuole evitare un servizio aggiuntivo; qui occorrono broker, retry/failure handling e monitoraggio. | Correnti; installare il transport specifico e verificare semantica del broker e versioni del driver. |
| [Cache filesystem/APCu](https://symfony.com/doc/current/cache.html), adapter Symfony | `cache.app` locale o `cache.system` ricostruibile; filesystem è il default di `cache.app`. | Redis per condivisione fra host; filesystem e APCu non sono una cache applicativa condivisa tra server. | Componente Cache già presente nell'app Symfony; APCu dipende dall'estensione PHP. |
| [Cache Redis](https://symfony.com/doc/current/cache/adapters/redis_adapter.html), adapter Symfony + server esterno | Dati cache condivisi tra istanze o deploy. | Filesystem per singolo host; Redis richiede servizio, rete, disponibilità e strategia d'invalidazione. | Adapter corrente; verificare estensione/client e compatibilità del server. |
| [Scheduler](https://symfony.com/doc/current/scheduler.html), componente Symfony | Job periodici configurati nell'app e consumati tramite worker Messenger. | Cron per pochi comandi statici; Scheduler richiede processo attivo e gestione di frequenze, retry e duplicati. | Opzionale e corrente; worker e infrastruttura di processo non sono inclusi dall'installazione. |

Il transport sceglie **dove** viaggia un messaggio; il broker, il database e i worker determinano affidabilità e operatività reali. `cache.app` conserva dati applicativi, `cache.system` metadati ricostruibili dal codice; nessuna cache è la fonte autorevole. Per garanzie e consistenza vedere [Messenger e cache](06-messenger-events-cache.md#messenger-e-worker) e [Doctrine](03-doctrine-database.md#doctrine-orm-e-dbal).

### Mercure, server e servizi esterni

| Opzione e origine | Quando usarla | Alternativa e limite | Stato e compatibilità |
| --- | --- | --- | --- |
| [MercureBundle + hub](https://symfony.com/doc/current/mercure.html), integrazione Symfony + server Mercure esterno | Pubblicazione realtime verso molti browser tramite Server-Sent Events (SSE), con autorizzazione e recupero degli aggiornamenti. | [SSE diretto](https://symfony.com/doc/current/mercure.html) per flussi piccoli, polling per semplicità; Mercure richiede hub, segreti, connessioni persistenti e verifica della licenza del hub scelto. | Integrazione corrente e opzionale; il bundle non avvia né gestisce il hub in produzione. |
| [Symfony Runtime con FrankenPHP worker](https://symfony.com/doc/current/components/runtime.html), componente Symfony + server esterno | Ridurre il bootstrap per richieste frequenti. | PHP-FPM (FastCGI Process Manager) ordinario è più semplice; kernel riusato può trattenere stato della richiesta e memoria. | Opzione specialistica corrente; verificare reset dei servizi. `FRANKENPHP_RESET_KERNEL` è disponibile da Symfony 8.1, con costo di bootstrap. |

Redis, broker AMQP e hub Mercure sono servizi da dimensionare e aggiornare separatamente; le relative integrazioni PHP non ne garantiscono disponibilità o sicurezza. Per il confronto con il ciclo PHP-FPM e il reset dello stato vedere [runtime persistenti](07-testing-deployment.md#profiling-n1-e-runtime-persistenti). Per l'uso di Mercure nel flusso eventi vedere [integrazioni](06-messenger-events-cache.md#scheduler-mailer-notifier-e-mercure).

## Testing, qualità e tooling

### PHPUnit, MakerBundle e analisi statica

| Opzione e origine | Quando usarla | Alternativa e limite | Stato e compatibilità |
| --- | --- | --- | --- |
| [PHPUnit](https://docs.phpunit.de/), progetto indipendente | Asserzioni e suite unit/integration; `KernelTestCase` e `WebTestCase` aggiungono il bootstrap Symfony. | Test manuali non danno regressioni ripetibili; PHPUnit da solo non prepara database o servizi esterni. | Corrente; scegliere una release compatibile con PHP e con l'eventuale PHPUnit Bridge. |
| [Symfony PHPUnit Bridge](https://symfony.com/doc/current/components/phpunit_bridge.html), componente Symfony | Segnalare deprecation durante i test e supportare la matrice PHPUnit scelta. | PHPUnit diretto se il bridge non serve; bridge non sostituisce asserzioni né test applicativi. | Opzionale e corrente; da tenere allineato a Symfony/PHPUnit. |
| [MakerBundle](https://symfony.com/bundles/SymfonyMakerBundle), bundle Symfony | Generare scheletri di entity, migration, controller e test in sviluppo. | Scrittura manuale quando il codice è minimo; il generato va revisionato e non va trattato come decisione architetturale. | Corrente, installazione `--dev`; non è una dipendenza runtime necessaria. |
| [PHPStan + estensione Symfony](https://phpstan.org/user-guide/getting-started), progetto indipendente e [plugin](https://github.com/phpstan/phpstan-symfony) | Trovare errori di tipo e uso di servizi/config prima dell'esecuzione. | [Psalm](https://psalm.dev/docs/) è un'alternativa; analisi statica e baseline non provano comportamento HTTP (Hypertext Transfer Protocol) o persistenza. | Correnti; verificare versione PHP, estensione Symfony e livello di analisi nel progetto. |

Per la distinzione fra test unitari, kernel e HTTP vedere [test Symfony](07-testing-deployment.md#test-symfony); per i limiti dell'analisi statica vedere [PHP Advanced](../../topics/php/20-php-advanced.md#analisi-statica).

### Profiler, Monolog e convenzioni di progetto

| Opzione e origine | Quando usarla | Alternativa e limite | Stato e compatibilità |
| --- | --- | --- | --- |
| [WebProfilerBundle/toolbar](https://symfony.com/doc/current/profiler.html), bundle Symfony di sviluppo | Ispezionare richiesta, query, eventi e tempi in locale. | Metriche/tracing di produzione per carichi reali; il profiler aggiunge overhead e può esporre dati sensibili. | Corrente, installare `--dev`; **mai abilitarlo in produzione**. |
| [MonologBundle/Monolog](https://symfony.com/doc/current/logging.html), bundle Symfony + libreria indipendente | Log strutturati per canale, livello e handler in produzione. | Logger conforme a PHP Standards Recommendation 3 (PSR-3) per esigenze semplici; log non sostituiscono metriche, alert e protezione dei dati. | Integrazione opzionale corrente; configurare handler e destinazione per l'ambiente. |

Tenere dipendenze di sviluppo fuori dal runtime quando possibile, versionare i lockfile e trattare modifiche a ricette Flex come normali modifiche di progetto da revisionare. In colloquio distinguere sempre componente, adapter, bundle e servizio esterno; per deployment e osservabilità vedere [capitolo 07](07-testing-deployment.md#deployment-e-osservabilità).
