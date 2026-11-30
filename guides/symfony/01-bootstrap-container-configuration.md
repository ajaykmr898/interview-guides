# Bootstrap, container e configurazione Symfony

Symfony è un framework PHP (PHP: Hypertext Preprocessor) composto da componenti e bundle: il bootstrap costruisce l'applicazione, il Kernel trasforma la richiesta HTTP (Hypertext Transfer Protocol) in risposta e il service container risolve le dipendenze. Qui il riferimento è Symfony 8.2; la scelta tra release stabile e 7.4 LTS (Long-Term Support) è nel [piano editoriale](EDITORIAL-PLAN.md#ambito-e-confini).

## Indice

- [Applicazione e ciclo della richiesta](#applicazione-e-ciclo-della-richiesta)
- [Service container e dependency injection](#service-container-e-dependency-injection)
- [Configurazione, Flex e console](#configurazione-flex-e-console)

## Applicazione e ciclo della richiesta

### Front controller, Kernel e HttpKernel

`public/index.php` è il **front controller**: il server web gli inoltra le richieste dell'applicazione. Nello skeleton corrente carica `vendor/autoload_runtime.php`, generato dal componente Runtime, e restituisce una factory per `App\Kernel`; il Runtime crea la `Request`, avvia il Kernel, invia la `Response` e conclude il ciclo. L'esempio presuppone lo skeleton Symfony con Runtime installato:

```php
<?php
use App\Kernel;

require_once dirname(__DIR__).'/vendor/autoload_runtime.php';

return function (array $context): Kernel {
    return new Kernel($context['APP_ENV'], (bool) $context['APP_DEBUG']);
};
```

`App\Kernel` configura bundle, container e route; **HttpKernel** orchestra la gestione della richiesta. Sono ruoli distinti: il primo definisce l'applicazione, il secondo esegue la pipeline `Request → Response`. `autoload_runtime.php` dipende dal plugin Composer del Runtime: un'installazione con plugin disabilitati può non generarlo. Per autoloading e processo PHP-FPM (FastCGI Process Manager) vedere [PHP Runtime](../../topics/php/21-php-runtime-ecosystem.md#runtime-web-e-php-fpm).

### Request, Response ed eventi del kernel

HttpFoundation rappresenta la richiesta con `Request` (metodo, URL — Uniform Resource Locator — header e input) e la risposta con `Response` (status, header e body). `HttpKernel::handle(Request)` restituisce una `Response`; route e controller possono produrla, ma anche un listener può rispondere prima del controller. Per parsing dell'input e JSON (JavaScript Object Notation) vedere [routing e validazione](02-routing-requests-validation.md#routing-e-controller).

| Fase | Comportamento essenziale |
| --- | --- |
| `kernel.request` | Inizializza il contesto; un listener può fornire subito una risposta, saltando il controller. |
| `kernel.controller` e `kernel.controller_arguments` | Seleziona il controller e ne risolve gli argomenti. |
| Controller / `kernel.view` | Il controller restituisce una `Response`; se restituisce altro, un listener `kernel.view` può convertirlo, altrimenti è un errore. |
| `kernel.exception` | Su un'eccezione, un listener può creare una risposta di errore; non è il normale percorso di successo. |
| `kernel.response` | Permette di modificare la risposta prima che `handle()` la restituisca. |
| `kernel.terminate` | Si attiva dopo l'invio della risposta se il kernel è terminabile; il lavoro occupa ancora risorse e l'invio anticipato dipende dal server. |

Nel normale PHP-FPM un worker serve più richieste, ma lo stato PHP ordinario viene ricreato per ciascuna. Il ciclo del Kernel è quindi un ciclo **per richiesta**, non la vita del processo; i runtime persistenti cambiano questo confine e richiedono attenzione allo stato dei servizi ([testing e deployment](07-testing-deployment.md#performance-e-upgrade)).

## Service container e dependency injection

### Service definition, autowiring e alias

Il **service container** conserva definizioni e crea servizi; la **dependency injection** passa le dipendenze ai costruttori o ai metodi invece di cercarle nel codice applicativo. Una service definition specifica classe, argomenti e configurazione. Con **autowiring**, Symfony usa i type hint per scegliere servizi registrati; con **autoconfiguration** aggiunge tag/comportamenti previsti per certe interfacce o attributi. Sono meccanismi distinti: l'uno risolve dipendenze, l'altro configura il servizio.

Per una classe concreta registrata, l'autowiring trova di norma la definizione con ID (identificatore) uguale al nome della classe. Se un'interfaccia ha più implementazioni o nessun alias, la scelta non è univoca e va configurata. Esempio con `App\Service\EmailNotifier` che implementa `App\Contract\NotifierInterface`:

```yaml
# config/services.yaml
services:
    _defaults: { autowire: true, autoconfigure: true }
    App\Service\EmailNotifier: ~
    App\Contract\NotifierInterface: '@App\Service\EmailNotifier'
```

Il type hint `NotifierInterface` riceve così l'implementazione indicata; un argomento scalare obbligatorio richiede invece una configurazione esplicita. Le definizioni applicative sono normalmente private: preferire injection al prelievo arbitrario dal container. Per interfacce e costruttori PHP vedere [PHP Advanced](../../topics/php/20-php-advanced.md#interfacce-e-traits).

### Autoconfiguration, decoration e lifetime

I servizi Symfony sono **shared per default**: risolvere due volte lo stesso ID nel medesimo container restituisce la stessa istanza. Non equivale a un lifetime «per richiesta»: in un worker persistente lo stesso container può servire richieste o messaggi successivi. Un servizio non dovrebbe conservare `Request`, utente o altri dati della richiesta in proprietà durature; conviene iniettare `RequestStack` e leggere `getCurrentRequest()` al momento dell'uso, gestendo anche l'assenza di una richiesta HTTP (per esempio nella CLI, Command Line Interface).

La **service decoration** avvolge un servizio esistente, conservando l'originale come servizio interno; è utile per aggiungere comportamento senza modificare la classe di un bundle. Un **compiler pass** modifica le definizioni mentre il container viene compilato, per esempio per raccogliere servizi con un tag; costa più complessità e va usato solo quando configurazione o decoration non bastano. Con autoconfiguration, un servizio che implementa `ResetInterface` riceve il tag `kernel.reset`: il suo `reset()` libera lo stato fra cicli nei runtime persistenti, mantenendo l'istanza riutilizzabile. Il [capitolo sul deployment](07-testing-deployment.md#performance-e-upgrade) tratta i worker.

## Configurazione, Flex e console

### Ambienti, parametri, secrets e cache

`config/` contiene configurazione di servizi, route e bundle; `config/packages/` raccoglie opzioni dei bundle e può avere varianti per ambiente. `APP_ENV` seleziona l'ambiente (`dev`, `prod`, `test`), mentre `APP_DEBUG` controlla il debug. I **parametri** rappresentano valori di configurazione del container; `%env(NOME)%` legge una variabile d'ambiente nelle opzioni che la supportano, senza mettere credenziali nel codice:

```yaml
# config/packages/framework.yaml
framework:
    secret: '%env(APP_SECRET)%'
```

I file `.env` forniscono valori per lo sviluppo; in produzione preferire variabili reali o il vault Symfony **Secrets**, proteggendo la chiave di decifratura. Le variabili possono essere risolte a runtime, ma modifiche a definizioni o configurazione compilata richiedono ricompilare il container. Symfony ottimizza le definizioni e conserva il container compilato in `var/cache/` per ambiente; il deploy deve usare cache coerente col codice e con `APP_ENV`. Questa configurazione applicativa è diversa da `php.ini`, che regola il runtime PHP ([PHP-FPM e php.ini](../../topics/php/21-php-runtime-ecosystem.md#php-fpm-pool-worker-e-phpini)).

### Bundle, ricette Flex e bin/console

**Composer** installa i pacchetti. Un **bundle** integra servizi e configurazione nell'app Symfony; una **ricetta Flex** automatizza file e registrazione durante l'installazione, con stato in `symfony.lock`. Flex è un plugin Composer, non il service container, e una ricetta della community non prova che il relativo pacchetto sia mantenuto. Per Composer e lockfile vedere [PHP Runtime](../../topics/php/21-php-runtime-ecosystem.md#composer-e-autoloading).

`bin/console` avvia i comandi con l'ambiente configurato, senza una richiesta HTTP corrente. I comandi di diagnostica restituiscono output alla CLI; non modificano di per sé la configurazione:

| Comando | Utilità |
| --- | --- |
| `debug:router` | Elenca route e ordine di valutazione. |
| `debug:container` / `debug:autowiring` | Mostra definizioni registrate e type hint risolvibili. |
| `debug:config framework` | Mostra la configurazione effettiva del FrameworkBundle. |
| `lint:container` | Controlla ulteriormente definizioni e alias; utile nella pipeline di verifica. |

I comandi disponibili dipendono dai bundle installati. Prima di usare un comando in `prod`, controllare ambiente e effetto: `debug:*` ispeziona, mentre `cache:clear` ricostruisce cache e container dell'ambiente selezionato.
