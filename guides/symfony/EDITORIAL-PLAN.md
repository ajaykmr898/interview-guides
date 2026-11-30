# Piano editoriale — Symfony

Requisiti dei capitoli di questa directory. Seguire [AGENTS.md](../../AGENTS.md): ogni voce **Da coprire** è obbligatoria; P0/P1/P2 ne determina la profondità.

## Ambito e confini

- Usare [Symfony 8.2](https://symfony.com/releases/8.2) come riferimento stabile corrente e distinguere [Symfony 7.4 LTS](https://symfony.com/releases/7.4) quando supporto, requisiti PHP o migrazione cambiano la scelta. Verificare API e pacchetti nelle [guide ufficiali](https://symfony.com/doc/current/) durante la scrittura dei capitoli; non attribuire componenti opzionali al core o allo skeleton minimo.
- Trattare qui HttpKernel, DependencyInjection, Routing, Security, Validator, Twig, Messenger e integrazioni Symfony. Per sintassi/OOP usare [PHP Core](../../topics/php/19-php-core.md) e [PHP Advanced](../../topics/php/20-php-advanced.md); per Composer, PSR e PHP-FPM usare [PHP Runtime](../../topics/php/21-php-runtime-ecosystem.md).
- Per SQL, indici e isolamento usare [MySQL](../../topics/databases/17-mysql.md); per metodi/status e contratti REST usare [API RESTful](../../topics/api/16-restful-apis.md); per architettura, CI e test generali usare [Engineering](../../topics/engineering/15-architecture-devops.md); per HTML e accessibilità usare [HTML e Web](../../topics/web/01-html-web.md). Spiegare localmente solo comportamento e decisioni specifiche di Symfony.
- Distinguere componenti Symfony, bundle/ricette Flex, librerie esterne e servizi infrastrutturali. Doctrine ORM è un'integrazione opzionale: entità, repository e migration non sono funzionalità del kernel. Introdurre service applicativi solo quando chiariscono regole o confini; non imporre layer fittizi.

## `01-bootstrap-container-configuration.md` — Bootstrap, container e configurazione Symfony

**Da coprire:**
- **P0 — Applicazione e ciclo:** front controller `public/index.php`, Kernel, HttpKernel, Request/Response ed eventi principali; distinguere il ciclo della richiesta dal processo PHP-FPM.
- **P0 — Container:** service definition, autowiring/autoconfiguration, alias di interfacce e dependency injection; distinguere servizio condiviso dal dato legato alla richiesta.
- **P1 — Configurazione:** `config/`, parametri, variabili d'ambiente e secrets, compilazione/cache del container e ambienti; ruolo di Composer, Symfony Flex, ricette e bundle senza confonderli con componenti del framework.
- **P1 — Console e debugging:** `bin/console`, ispezione di route/container/config e configurazione per ambiente; distinguere configurazione Symfony da `php.ini`.
- **P2 — Estensione e lifetime:** compiler pass e service decoration, reset dello stato nei processi persistenti; motivare quando servono e rinviare al capitolo 07.

## `02-routing-requests-validation.md` — Routing, richieste e validazione Symfony

**Da coprire:**
- **P0 — Routing e controller:** attributi/route configuration, parametri, generazione URL, controller, `Request` e `Response` di HttpFoundation; distinguere route da semantica HTTP generale.
- **P0 — Input e validazione:** dati non attendibili, constraint di Validator su DTO o model, normalizzazione e mapping dell'input; validazione distinta da autorizzazione.
- **P0 — Risposte ed errori:** JSON, status, eccezioni HTTP, `404`, `400` e fallimenti server; gestione esplicita degli errori di validazione senza presumere uno status automatico.
- **P1 — Serializer e API:** normalizzazione/deserializzazione, gruppi e forme della risposta; limiti dei DTO e confine tra Serializer, Validator e controller.
- **P2 — Pipeline HTTP:** listener/subscriber, priorità degli eventi, sub-request e custom argument resolver solo quando il comportamento richiede estensione.

## `03-doctrine-database.md` — Doctrine, schema e persistenza Symfony

**Da coprire:**
- **P0 — Integrazione opzionale:** DoctrineBundle/ORM rispetto a DBAL e SQL; entity, mapping, repository, EntityManager, `persist()`/`flush()` e Unit of Work; distinguere entity, riga e risposta HTTP.
- **P0 — Relazioni e schema:** associazioni principali, lazy/eager loading e N+1; migration generate/revisionate, esecuzione e rollback, fixture solo per test o seed controllato.
- **P1 — Query e consistenza:** QueryBuilder/DQL vs DBAL, parametri, transazioni e rollback; implicazioni di identity map, aggiornamenti bulk e limiti del repository.
- **P1 — Performance:** profiling delle query, paginazione, indici e concorrenza rinviati a MySQL; costo di hydrate e fetch join.
- **P2 — Mapping avanzato:** lifecycle callbacks/listener, tipi custom e ottimizzazione batch con rischi di stato/side effect; evitare un catalogo ORM.

## `04-security-authentication.md` — Autenticazione e sicurezza Symfony

**Da coprire:**
- **P0 — Identità e permessi:** firewall, user provider, authenticator, sessione/stateless, access control, ruoli e voter; distinguere autenticazione da autorizzazione della singola risorsa.
- **P0 — Sicurezza web:** hashing password, CSRF nei form, escaping Twig e validazione input; chiarire difese integrate e responsabilità applicative.
- **P1 — API e sessioni:** login web, bearer token/API, ordine delle regole `access_control`, differenza tra `401` e `403`; non presentare JWT/OAuth/OIDC come inclusi automaticamente.
- **P1 — Confini operativi:** rate limiter, upload, secret, trusted proxies e HTTPS; permessi e filtri dei dati anche dopo il firewall.
- **P2 — Autorizzazione complessa:** voter per risorse annidate/multi-tenant, decision strategy e test dei permessi; spiegare il rischio di query non filtrate.

## `05-twig-forms-assets.md` — Twig, form e asset Symfony

**Da coprire:**
- **P0 — Rendering Twig:** view/template, inheritance, include/componenti, escaping automatico vs output raw e dati dal controller; distinguere HTML server-side da JSON.
- **P0 — Form web:** Form component opzionale, data mapping, validazione, CSRF, errori, redirect/flash e metodo HTTP; distinguere flusso web da API JSON.
- **P1 — Asset e frontend:** AssetMapper/importmap, Symfony Reprise e Webpack Encore: build, dipendenze e scelta; distinguere opzione consigliata corrente da integrazioni in mantenimento ridotto.
- **P1 — Interattività:** Stimulus/Turbo e Symfony UX come pacchetti opzionali, alternativa a frontend separato, costi e responsabilità del browser; accessibilità nel topic HTML.
- **P2 — Presentazione avanzata:** traduzione/localizzazione e rendering parziale solo nei casi rilevanti; nessuna guida JavaScript generica.

## `06-messenger-events-cache.md` — Messenger, eventi e cache Symfony

**Da coprire:**
- **P0 — Message bus e worker:** message/handler, bus, `sync` vs transport asincrono, consumo, retry/failure transport e idempotenza; dispatch diverso da esecuzione completata.
- **P0 — EventDispatcher:** eventi e listener/subscriber sincroni, priorità e confine rispetto a Messenger; evitare dipendenze critiche nascoste in eventi.
- **P1 — Cache:** pool/adapters, TTL, invalidazione e lock quando necessari; distinguere cache locale da backend condiviso e fonte autorevole.
- **P1 — Consistenza:** transazione dati, dispatch dopo commit/outbox quando serve, deduplica e side effect ripetuti; verificare garanzie effettive del transport.
- **P2 — Integrazioni:** Scheduler, Mailer/Notifier e Mercure come componenti/bundle opzionali; processi, infrastruttura e rinvio al capitolo ecosistema.

## `07-testing-deployment.md` — Testing, deployment e performance Symfony

**Da coprire:**
- **P0 — Test Symfony:** PHPUnit, `KernelTestCase`, `WebTestCase`/client HTTP, asserzioni su status/body e database di test; test del contratto vs implementazione, isolamento e fake dove utili.
- **P1 — Configurazione e deploy:** `APP_ENV`/`APP_DEBUG`, secrets, cache warmup, asset, migration, health check e riavvio dei worker; distinguere deploy da backup e runtime PHP-FPM.
- **P1 — Osservabilità e performance:** Monolog, profiler/toolbar, eccezioni, query N+1, profiling prima della cache e costo del container/worker.
- **P1 — Upgrade:** release stabili vs LTS, requisiti PHP, deprecation e upgrade guide, compatibilità bundle e test di regressione.
- **P2 — Runtime specializzati:** worker persistenti e integrazioni server, reset dello stato richiesta e limiti rispetto al ciclo ordinario.

## `08-todolist-end-to-end.md` — Esempio TodoList end-to-end Symfony

**Da coprire:**
- **P0 — Modello e contratto:** usare `Todo { id: string, title: string, completed: boolean }` e `GET /todos → Todo[]`, `POST /todos { title } → 201 Todo`, `PATCH /todos/{id} { title?, completed? } → Todo`, `DELETE /todos/{id} → 204` come in [AGENTS.md](../../AGENTS.md). Identificatore stringa coerente in entity, route e JSON.
- **P0 — Struttura Symfony:** file minimi, route/controller, input DTO e Validator, Doctrine entity/repository e migration; service solo se la logica lo richiede.
- **P0 — Flusso CRUD:** seguire ogni endpoint dall'input alla persistenza e risposta; `completed=false` alla creazione e `204` senza body alla cancellazione.
- **P1 — Validazione ed errori:** trim e titolo non vuoto, `completed` booleano, almeno un campo nel `PATCH`, `400` input invalido, `404` ID sconosciuto e `5xx` non divulgativo; esplicitare mapping di errori/exception in JSON.
- **P1 — Test rappresentativo:** feature test HTTP con database controllato per percorso valido ed errore, status, JSON e persistenza.
- **P2 — Trade-off:** UUID/string ID, transazioni e service/repository solo se necessari; evitare layer fittizi.

## `09-ecosystem-libraries.md` — Ecosistema, librerie e convenzioni Symfony

**Da coprire:**
- **P0 — Criteri e stato:** selezione curata per colloqui; distinguere componenti built-in, bundle/pacchetti ufficiali e community. Per ogni opzione: scopo, caso d'uso, alternativa, trade-off, stato, compatibilità/manutenzione e link alla documentazione ufficiale. Datare **Last reviewed** al completamento.
- **P1 — UI e API:** Twig/Form, AssetMapper, Reprise/Encore, Symfony UX e API Platform; distinguere pacchetto ufficiale, esterno e servizio.
- **P1 — Dati e asincronia:** Doctrine ORM/DBAL e migration, Messenger transport, Cache adapters, Scheduler e Mercure; driver vs infrastruttura esterna.
- **P1 — Testing e qualità:** PHPUnit, MakerBundle, profiler/toolbar, Monolog e analisi statica; confrontare strumenti inclusi/opzionali senza catalogo esaustivo.
- **P2 — Opzioni specialistiche:** realtime, runtime persistenti e servizi esterni con vincoli di versione e segnali di manutenzione alla data di review.
