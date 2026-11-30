# Testing, deployment e performance Laravel

Il testing Laravel verifica il comportamento dell'applicazione con richieste, database e servizi controllati; il deployment pubblica codice e configurazione coerenti e ne controlla la salute. Le prestazioni dipendono dal lavoro misurato, non solo dalle cache del framework.

## Indice

- [Test Laravel](#test-laravel)
- [Deployment e operatività](#deployment-e-operatività)
- [Performance ed evoluzione](#performance-ed-evoluzione)

## Test Laravel

### Feature test HTTP e unit test

Un **feature test** avvia l'applicazione Laravel e attraversa route, middleware, controller e risposta; `getJson()`/`postJson()` restituiscono una `TestResponse` su cui verificare status e body. Un **unit test** isolato verifica una regola senza avviare Laravel né accedere ai suoi servizi. Per un endpoint, preferire asserzioni sul contratto osservabile (status, JSON, persistenza e permessi) a verifiche dei metodi interni; testare anche input invalido e risorsa inesistente secondo il [contratto HTTP](02-routing-requests-validation.md#eccezioni-404-e-status-di-validazione).

Esempio Pest per un'app che accetta `POST /api/posts { title }` e restituisce `title` nel JSON:

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);
test('crea il post', function () {
    $this->postJson('/api/posts', ['title' => 'Titolo'])
        ->assertCreated()->assertJsonPath('title', 'Titolo');
    $this->assertDatabaseHas('posts', ['title' => 'Titolo']);
});
```

`php artisan test` esegue la suite configurata con Pest o PHPUnit. Nei test HTTP lasciare normalmente attivo l'handler delle eccezioni per verificare la risposta reale; `withoutExceptionHandling()` serve a diagnosticare un errore durante lo sviluppo, non a mascherare un contratto errato.

### Database, factory e fakes

`RefreshDatabase` prepara lo schema di test e isola le scritture: se lo schema è già aggiornato, usa una transazione anziché migrare a ogni test. Non elimina dati lasciati da test che non usano il trait; usare un database di test separato. Una factory fornisce dati minimi e plausibili (`Post::factory()->make()` senza insert, `create()` con insert); `assertDatabaseHas()` verifica righe persistite, mentre le asserzioni sulla response verificano ciò che il client riceve. Per factory e migration vedere [persistenza Laravel](03-eloquent-database.md#migration-seeder-e-factory).

`Queue::fake()` intercetta job e `Queue::assertPushed(Job::class)` verifica l'invio; `Event::fake()` e `Event::assertDispatched(...)` fanno lo stesso per gli eventi. Sono utili per evitare effetti esterni e controllare che una richiesta li avvii, ma non provano che `handle()` o i listener funzionino: testarli separatamente o usare un'integrazione reale mirata. Applicare `Event::fake()` selettivamente o dopo le factory se queste dipendono da eventi Eloquent.

## Deployment e operatività

### Configurazione, cache e migrazioni

Un rilascio deve usare ambiente, secret e dipendenze coerenti con l'artefatto: `APP_DEBUG=false` in produzione evita la divulgazione di dettagli nelle pagine d'errore; non versionare `.env` o credenziali. Conservare la chiave applicativa in modo sicuro e stabile. `config:cache` consolida la configurazione per il rilascio; dopo, `env()` nella logica applicativa non legge `.env`, quindi accedere ai valori tramite `config()`. Vedere [configurazione e ambienti](01-bootstrap-container-configuration.md#directory-configurazione-e-ambienti).

| Comando | Effetto | Quando usarlo |
| --- | --- | --- |
| `php artisan config:cache` | Compila i file `config/` in una cache. | Dopo aver impostato le variabili del rilascio. |
| `php artisan route:cache` | Compila le registrazioni delle route. | Se il numero di route rende misurabile il costo di registrazione; rigenerare dopo modifiche. |
| `php artisan view:cache` | Precompila i template Blade. | Quando si distribuiscono view server-rendered; rigenerare dopo modifiche. |

`php artisan migrate --force` applica migration in produzione senza prompt: eseguirlo nel rilascio con backup e schema compatibile con la versione precedente durante un rollout graduale. `migrate:rollback` esegue il `down()` dell'ultimo batch, ma non ripristina automaticamente dati persi né annulla il codice; progettare un percorso di rollback prima di modifiche distruttive. Per la semantica delle [migration](03-eloquent-database.md#evoluzione-dello-schema-e-rollback) e del [rilascio generale](../../topics/engineering/15-architecture-devops.md#container-e-deployment) vedere i capitoli dedicati.

### Log, health check e riavvio dei worker

I canali di `config/logging.php` indirizzano i log; registrare eccezioni e contesto operativo utile, evitando secret, token e dati sensibili. Le eccezioni non gestite possono essere riportate dal framework anche con `APP_DEBUG=false`; log e metriche devono mostrare tassi di errore, latenza e fallimenti delle queue dopo il deploy.

La route health `/up` configurata in `bootstrap/app.php` restituisce `200` se Laravel si avvia senza eccezioni e `500` se il bootstrap fallisce: da sola non verifica database, cache o worker. Per dipendenze critiche si possono aggiungere controlli tramite l'evento `DiagnosingHealth`, mantenendo il check rapido e affidabile.

Queue worker, Reverb e Octane sono processi long-running che mantengono codice e stato caricati. Dopo il rilascio, `php artisan reload` in Laravel 13 ne richiede il riavvio; fuori da piattaforme che lo gestiscono automaticamente serve un process manager che li faccia ripartire. Per i soli worker queue, `queue:restart` chiede un'uscita ordinata dopo il job corrente e usa la cache per il segnale. Controllare che i processi ripartano davvero e che i job falliti non aumentino; vedere [job e worker](06-queues-events-cache.md#job-e-worker).

## Performance ed evoluzione

### Profiling, N+1 e cache

Misurare prima di ottimizzare: `DB::listen()` osserva query e durata, `DB::whenQueryingForLongerThan()` segnala tempo cumulativo di query oltre una soglia nella richiesta. Un N+1 si manifesta come molte query simili su relazioni; usare eager loading mirato dopo aver misurato, non caricare sempre tutto. Vedere [relazioni Eloquent](03-eloquent-database.md#relazioni-e-n1) e [query profiling](03-eloquent-database.md#query-profiling-indici-e-operazioni-bulk).

La cache applicativa riduce letture ripetute, ma introduce TTL, invalidazione e possibile staleness: scegliere chiavi e punti di invalidazione in base ai dati, come nel [capitolo cache](06-queues-events-cache.md#store-ttl-invalidazione-e-lock). Per le queue misurare backlog e durata dei job; adeguare numero di worker, `--timeout`, `retry_after` e memoria al carico senza perdere idempotenza. OPcache, pool PHP-FPM e `php.ini` appartengono al [runtime PHP](../../topics/php/21-php-runtime-ecosystem.md#opcache-profiling-e-colli-di-bottiglia), non sono cache Laravel.

### Upgrade, compatibilità e Octane

Prima di un upgrade confrontare la versione PHP, `composer.lock`, pacchetti e [upgrade guide](https://laravel.com/docs/13.x/upgrade) della release di destinazione. Laravel 13 richiede PHP 8.3 o superiore; non attribuire a un progetto aggiornato i default dello skeleton nuovo senza confrontare `bootstrap/app.php`, configurazione e route. Eseguire test di regressione su HTTP, autorizzazioni, database e job, poi monitorare il rilascio; cambiamenti di dipendenze o middleware possono mutare il comportamento anche con codice applicativo invariato.

**Octane** è un pacchetto ufficiale opzionale che mantiene l'applicazione avviata in worker persistenti su server compatibili. Riduce il costo di bootstrap per richiesta, ma stato statico e singleton che catturano la `Request` possono sopravvivere tra richieste: risolvere dati di richiesta nel ciclo corrente e liberare risorse pesanti. Riavviare i worker dopo il deploy e misurare memoria e latenza; nel normale ciclo PHP-FPM lo stato applicativo ordinario viene ricreato per richiesta. Per il confine tra processi vedere [bootstrap Laravel](01-bootstrap-container-configuration.md#entry-point-bootstrap-e-ciclo-della-richiesta) e [runtime web PHP](../../topics/php/21-php-runtime-ecosystem.md#runtime-web-e-php-fpm).
