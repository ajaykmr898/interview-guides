# Testing, deployment e performance Symfony

Testing, deployment e performance coprono la verifica del comportamento dell'applicazione, il rilascio ripetibile in produzione e la misura dei suoi colli di bottiglia. In Symfony il confine importante è tra test isolati, richieste HTTP simulate e processi che restano attivi dopo una richiesta.

## Indice

- [Test Symfony](#test-symfony)
- [Deployment e osservabilità](#deployment-e-osservabilità)
- [Performance e upgrade](#performance-e-upgrade)

## Test Symfony

### KernelTestCase, WebTestCase e client HTTP

PHPUnit esegue le asserzioni; le classi di test Symfony scelgono quanta applicazione avviare:

| Tipo | Usa | Limite |
| --- | --- | --- |
| Test unitario PHPUnit | Una classe e dipendenze sostituite, senza kernel | Non verifica wiring, route o database. |
| `KernelTestCase` | `bootKernel()` e `static::getContainer()` per testare servizi configurati | Non percorre da solo il ciclo HTTP. |
| `WebTestCase` | `createClient()` e `request()` per attraversare route, eventi del kernel e controller | È più costoso; il client simula HTTP senza un server reale. |

Nel client HTTP, `assertResponseStatusCodeSame()` verifica uno status esatto; `assertResponseIsSuccessful()` accetta qualsiasi 2xx. Verificare anche il body o gli header che fanno parte del contratto, inclusi i casi di errore. Per una route che restituisce `{"slug":"intro"}`:

```php
<?php
use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

final class ArticleControllerTest extends WebTestCase
{
    public function testShow(): void
    {
        $client = static::createClient();
        $client->request('GET', '/articles/intro');
        self::assertResponseStatusCodeSame(200);
        self::assertSame(['slug' => 'intro'], json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR));
    }
}
```

L'esempio presuppone la route e il payload mostrati nel [capitolo sulle richieste](02-routing-requests-validation.md); un test reale deve usare il contratto della propria applicazione. Preferire status, payload ed effetti osservabili a dettagli come il numero di chiamate interne, salvo quando quel dettaglio è il comportamento da verificare.

### Database di test, isolamento e fake

Con `APP_ENV=test`, configurare un `DATABASE_URL` dedicato in `.env.test` o `.env.test.local` e preparare schema e fixture prima dei test che usano Doctrine. `.env.local` non viene letto nell'ambiente di test. Ripristinare i dati con transazioni e rollback o ricreazione controllata del database: l'avvio del kernel **non** isola automaticamente le scritture. Usare lo stesso motore del database di produzione quando SQL, vincoli o locking sono parte del contratto; vedere [migration e fixture](03-doctrine-database.md#migration-e-fixture).

Un fake o mock è utile per email, API remote e altri side effect non pertinenti al test. Il test del repository o di una migration richiede invece un database reale. Il test container permette di sostituire servizi prima del loro utilizzo; `WebTestCase` riavvia il kernel tra richieste successive, quindi una sostituzione fatta per la prima richiesta non persiste automaticamente nelle altre. Isolare ogni caso e non far dipendere i test dall'ordine di esecuzione.

## Deployment e osservabilità

### Ambienti, secrets, cache e migration

`APP_ENV` seleziona la configurazione (tipicamente `prod`); `APP_DEBUG=0` disattiva il debug in produzione. Passare credenziali tramite variabili d'ambiente o Symfony Secrets, senza includere nel repository la chiave privata di decifratura. Per il dettaglio della [configurazione per ambiente](01-bootstrap-container-configuration.md#ambienti-parametri-secrets-e-cache).

Una sequenza di rilascio è: distribuire codice e dipendenze Composer per produzione, configurare i secrets, compilare e scaldare la cache del container, compilare gli asset usati, applicare le migration compatibili con le versioni in esecuzione, poi eseguire un health check e spostare il traffico. `APP_ENV=prod APP_DEBUG=0 php bin/console cache:clear` ricostruisce la cache di produzione; con AssetMapper eseguire prima `importmap:install` se si usano pacchetti esterni, poi `asset-map:compile`. Encore segue la propria pipeline: [asset Symfony](05-twig-forms-assets.md#assetmapper-reprise-ed-encore).

Il deploy non sostituisce un backup verificato: prima di una migration rischiosa prevedere recupero dei dati e compatibilità temporanea fra vecchio e nuovo codice. L'health check deve confermare che l'istanza sia pronta per le dipendenze essenziali, senza esporre secrets. Dopo il rilascio, arrestare in modo controllato i consumer Messenger con `php bin/console messenger:stop-workers` e lasciare che il process manager li riavvii con il nuovo codice; su più host, il segnale richiede una cache applicativa condivisa. Vedi [Messenger e worker](06-messenger-events-cache.md#messenger-e-worker). I worker CLI sono distinti dai processi web PHP-FPM: per il loro ciclo di vita generale vedi [runtime PHP](../../topics/php/21-php-runtime-ecosystem.md#runtime-web-e-php-fpm).

### Monolog, profiler e worker

MonologBundle integra Monolog in Symfony e indirizza i log tramite channel e handler. Registrare eccezioni non gestite e contesto utile alla correlazione delle richieste; proteggere dati personali e secrets. In produzione monitorare errori, latenza e code dei worker, con alert su sintomi osservabili: un log da solo non garantisce che il servizio sia sano. Per i principi generali di [observability](../../topics/engineering/15-architecture-devops.md#observability).

Web Debug Toolbar e profiler raccolgono dettagli di richieste, servizi e query nell'ambiente di sviluppo. Non abilitarli in produzione: aggiungono overhead ed espongono dati diagnostici. Controllare anche gli errori dei job asincroni, perché una risposta HTTP riuscita non prova che il messaggio sia stato elaborato. I consumer di lunga durata vanno riavviati periodicamente o limitati per memoria/tempo quando l'uso delle risorse cresce.

## Performance e upgrade

### Profiling, N+1 e runtime persistenti

Misurare tempo, query e memoria sul percorso lento prima di introdurre cache: la cache può nascondere un problema e aggiungere invalidazione e consistenza da gestire. Il profiler aiuta in sviluppo; in produzione servono metriche e tracing con overhead controllato. Per le query ripetute in un ciclo, vedere [associazioni e N+1](03-doctrine-database.md#associazioni-caricamento-e-n1). Il container compilato riduce il costo di configurazione a runtime; un worker persistente risparmia bootstrap, ma trattiene più memoria e stato.

Nel ciclo web ordinario con PHP-FPM il processo può essere riusato, ma lo stato applicativo della richiesta viene ricreato. In integrazioni server come FrankenPHP worker mode lo stesso kernel e i servizi possono servire più richieste: non conservare `Request`, utente o risultati mutabili nelle proprietà condivise. Implementare `ResetInterface` per pulire lo stato fra richieste o usare la modalità di reset del kernel quando disponibile, accettandone il costo. Questa scelta richiede verifica di servizi e librerie che trattengono stato; non è un semplice cambio di web server. Vedi [lifetime dei servizi](01-bootstrap-container-configuration.md#autoconfiguration-decoration-e-lifetime).

### Release stabili, LTS e deprecation

Una release stabile offre funzionalità recenti con una finestra di supporto più breve; una LTS (*Long-Term Support*) privilegia la durata della manutenzione. Al 30 novembre 2026, Symfony 8.2 è la stabile corrente e richiede PHP 8.4+, mentre Symfony 7.4 è la LTS corrente e richiede PHP 8.2+. La scelta dipende da runtime disponibile, scadenze di supporto e compatibilità dei bundle, non solo dal numero di versione.

Per un upgrade major, aggiornare prima all'ultima minor della serie, eliminare le deprecation segnalate (anche tramite PHPUnit Bridge), controllare requisiti PHP e vincoli Composer dei bundle, seguire la guida ufficiale di upgrade e lanciare test di regressione su route, database e job. Una deprecation è ancora utilizzabile nella serie corrente, ma può essere rimossa nella major successiva; i test che passano non garantiscono da soli la compatibilità di una dipendenza non aggiornata.
