# Bootstrap, container e configurazione Laravel

Laravel è un framework web PHP; il suo bootstrap e service container collegano configurazione, servizi e richieste.

## Indice

- [Applicazione e lifecycle](#applicazione-e-lifecycle)
- [Service container e provider](#service-container-e-provider)
- [Facades e Artisan](#facades-e-artisan)

## Applicazione e lifecycle

### Entry point, bootstrap e ciclo della richiesta

Il **bootstrap** costruisce e configura l'applicazione prima di eseguire una richiesta. In Laravel 13 il server web indirizza le richieste a `public/index.php`, che carica l'autoloader Composer, ottiene l'applicazione da `bootstrap/app.php` e le passa la richiesta. Il kernel Hypertext Transfer Protocol (HTTP) inizializza ambiente e provider; middleware e router conducono al controller, poi la risposta attraversa i middleware in uscita ed è inviata al client.

`public/index.php` → `bootstrap/app.php` → provider → middleware → route/controller → risposta. Un'eccezione segue il meccanismo di gestione degli errori, non una normale risposta del controller. La [pipeline di routing](02-routing-requests-validation.md#routing-e-middleware) è trattata nel capitolo successivo.

Nel normale ciclo PHP-FPM (FastCGI Process Manager), un worker può servire più richieste ma lo stato PHP ordinario della richiesta viene ricreato; il ciclo Laravel non coincide con la vita del processo. Runtime persistenti come Octane cambiano questo confine: vedi [deployment e runtime specializzati](07-testing-deployment.md#performance-ed-evoluzione) e il [runtime PHP](../../topics/php/21-php-runtime-ecosystem.md#runtime-web-e-php-fpm).

### Directory, configurazione e ambienti

Le directory dello scheletro separano ingresso, codice, configurazione e file generati; non impongono layer service/repository. Nel progetto Laravel 13:

| Percorso | Responsabilità |
| --- | --- |
| `app/` | Classi applicative, per esempio controller, model e provider. |
| `bootstrap/` | Avvio dell'applicazione, provider applicativi e cache generate dal framework. |
| `config/` e `.env` | Opzioni dell'applicazione e valori specifici dell'ambiente. |
| `routes/` | Entry point HTTP e console; `api.php` è opzionale nello scheletro corrente. |
| `public/` | Document root e `index.php`; non esporre l'intero progetto al web. |
| `resources/`, `database/`, `storage/` | View/asset sorgente, migrazioni/factory, file e log generati. |
| `tests/`, `vendor/` | Test applicativi e dipendenze installate da Composer. |

`config/` definisce valori letti dall'applicazione tramite `config('app.name')`; `.env` fornisce valori per ambiente e non va versionato con credenziali. Usare `env()` nei file `config/`, non nella logica applicativa: dopo `php artisan config:cache`, Laravel non carica `.env` durante richieste o comandi e `env()` legge soltanto variabili esterne del sistema. Rigenerare la cache dopo modifiche alla configurazione; in sviluppo, dove cambia spesso, evitare di mantenerla attiva. `php.ini` configura invece il [runtime PHP](../../topics/php/21-php-runtime-ecosystem.md#runtime-web-e-php-fpm), non le opzioni Laravel.

## Service container e provider

### Binding, risoluzione e lifetime

Il **service container** crea oggetti e risolve le loro dipendenze; la **dependency injection** le rende esplicite nei costruttori o nei metodi. Laravel può costruire automaticamente classi concrete con dipendenze risolvibili, per esempio un controller; per iniettare una propria interfaccia serve un binding verso un'implementazione. Se il container non sa risolvere una dipendenza obbligatoria, la risoluzione fallisce.

| Binding | Istanza restituita | Uso e limite |
| --- | --- | --- |
| `bind` | Risoluzione transiente, normalmente una nuova istanza ogni volta. | Servizi senza stato da condividere. |
| `singleton` | La stessa istanza nel container dopo la prima risoluzione. | Servizi condivisibili; non trattenere dati della richiesta. |
| `scoped` | La stessa istanza nel ciclo di una richiesta o di un job, poi viene eliminata dal container. | Stato limitato al ciclo, anche con worker persistenti. |

In un provider, assumendo `App\Contracts\Orologio` e `App\Services\OrologioSistema` definiti nel progetto:

```php
<?php
namespace App\Providers;
use App\Contracts\Orologio;
use App\Services\OrologioSistema;
use Illuminate\Support\ServiceProvider;
class AppServiceProvider extends ServiceProvider {
    public function register(): void {
        $this->app->bind(Orologio::class, OrologioSistema::class);
    }
}
```

Un controller può poi dichiarare `Orologio` nel costruttore e ricevere `OrologioSistema`, senza chiamare `new` né conoscere l'implementazione. Per il contratto delle [interfacce PHP](../../topics/php/20-php-advanced.md#interfacce-e-traits) vedi PHP Advanced. Preferire un binding quando serve un contratto o una scelta di lifetime, non per ogni classe concreta.

Per scegliere implementazioni diverse della stessa interfaccia in consumatori specifici, il container offre il **binding contestuale** (`when()->needs()->give()`). È una scelta mirata: in worker long-running un `singleton` che conserva `Request` o altri dati di una richiesta può esporre stato obsoleto alla successiva; usare dipendenze `scoped` o risolverle nel ciclo corrente. Vedi [lifetime e deploy](07-testing-deployment.md#performance-ed-evoluzione).

### Service provider: register e boot

I **service provider** organizzano il bootstrap dei servizi Laravel e applicativi. In Laravel 13 i provider dell'applicazione sono elencati in `bootstrap/providers.php`. Il framework chiama `register()` su tutti i provider e solo dopo chiama `boot()` su ciascuno: così, durante `boot`, i binding registrati dagli altri provider sono disponibili.

| Metodo | Responsabilità | Errore comune |
| --- | --- | --- |
| `register()` | Registrare binding nel container. | Risolvere servizi, route o listener prima che tutti i provider siano registrati. |
| `boot()` | Configurare componenti che possono usare binding già registrati, per esempio view composer o eventi. | Usarlo per sostituire binding che avrebbero dovuto essere definiti in `register()`. |

`php artisan make:provider NomeProvider` genera e registra un provider nello scheletro corrente. In applicazioni create con versioni precedenti, controllare la struttura effettiva prima di cercare la registrazione nello stesso file.

## Facades e Artisan

### Facades e dependency injection

Una **facade** Laravel, come `Cache`, espone una sintassi che sembra statica ma inoltra la chiamata a un servizio risolto dal container; non è un metodo statico tradizionale. La chiamata dipende dunque dalla configurazione del container e può essere sostituita nei test. Per esempio, `Cache::get('report:42')` legge dal servizio di cache configurato e restituisce il valore associato o il default (`null` se non indicato).

| Accesso | Vantaggio | Trade-off |
| --- | --- | --- |
| Dependency injection tramite interfaccia/costruttore | Dipendenze visibili nella firma e sostituibili in modo esplicito. | Richiede passare il servizio dove serve. |
| Facade | Chiamata breve per servizi del framework e supporto ai test Laravel. | Nasconde la dipendenza nella firma; molte facades nella stessa classe possono mascherare troppe responsabilità. |

Scegliere in base a leggibilità e confine di test: una facade non rende automaticamente una classe stateless né elimina il bisogno di un contratto chiaro.

### Comandi Artisan e manutenzione

**Artisan** è la Command Line Interface (CLI) di Laravel: avvia l'applicazione nel contesto console e offre comandi per ispezione, generazione e manutenzione. `php artisan list` elenca i comandi, `help` mostra argomenti/opzioni e `make:command` genera una classe in `app/Console/Commands/`; comandi definiti in `routes/console.php` sono un'alternativa per casi brevi.

```bash
php artisan list
php artisan help config:cache
php artisan make:command InviaReport
```

Un comando personalizzato dichiara input e logica in `handle()`, dove Laravel può iniettare servizi. Se termina con successo senza ritorno esplicito, il codice d'uscita è `0`; può restituire un intero non zero o usare `fail()` per segnalare un errore. Non eseguire comandi di migrazione o cache a ogni richiesta: appartengono al flusso operativo del [deployment](07-testing-deployment.md#deployment-e-operatività).
