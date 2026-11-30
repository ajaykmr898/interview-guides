# PHP Runtime ed ecosistema

Il runtime PHP (PHP: Hypertext Preprocessor) esegue codice da riga di comando o nel web; Composer, standard condivisi ed estensioni collegano il linguaggio a dipendenze, messaggi HTTP (Hypertext Transfer Protocol) e database. Questo capitolo tratta i confini operativi senza entrare nelle funzionalità dei framework.

## Indice

- [Composer e autoloading](#composer-e-autoloading)
- [Standard PSR e interoperabilità](#standard-psr-e-interoperabilità)
- [Runtime web e PHP-FPM](#runtime-web-e-php-fpm)
- [Sicurezza applicativa](#sicurezza-applicativa)
- [PDO e accesso ai dati](#pdo-e-accesso-ai-dati)
- [Testing e diagnostica](#testing-e-diagnostica)
- [Prestazioni e deployment](#prestazioni-e-deployment)

## Composer e autoloading

### composer.json, lockfile e dipendenze

**Composer** risolve e installa le dipendenze di un progetto PHP. `composer.json` dichiara pacchetti, vincoli di versione, requisiti della piattaforma e regole di autoload; `composer.lock` registra le versioni risolte per ripetere l'installazione. Un vincolo come `^8.2` consente versioni compatibili secondo le regole di Composer: non indica una versione esatta.

```json
{
  "require": { "php": "^8.2", "ext-pdo": "*" },
  "autoload": { "psr-4": { "App\\": "src/" } }
}
```

| Comando | Effetto principale | Uso tipico |
| --- | --- | --- |
| `composer install` | Con un lockfile, installa le versioni bloccate; senza, risolve le dipendenze e crea il lockfile. | Setup, integrazione continua e deploy riproducibili. |
| `composer update` | Risolve nuovamente entro i vincoli e aggiorna il lockfile. | Aggiornamento intenzionale delle dipendenze, seguito da verifica. |

`require` contiene dipendenze necessarie all'esecuzione; `require-dev` quelle del progetto radice per sviluppo e test. `--no-dev` le esclude dall'installazione. Versionare il lockfile nelle applicazioni; nelle librerie i consumatori risolvono comunque secondo i propri vincoli. Non usare `update` durante ogni deploy: cambierebbe le versioni installate.

### PSR-4 e caricamento delle classi

**Autoloading** carica una classe quando viene usata. La PHP Standard Recommendation 4 (PSR-4) mappa un prefisso di namespace a una directory: con `"App\\": "src/"`, `App\Report\Builder` corrisponde a `src/Report/Builder.php` (maiuscole coerenti). Composer genera l'autoloader in `vendor/autoload.php`, che l'entry point include una volta:

```php
<?php
require __DIR__ . '/vendor/autoload.php';
```

| PSR-4 tramite autoloader | `require`/`include` diretto |
| --- | --- |
| Risolve file di classi e simboli analoghi su richiesta; richiede mapping e nomi coerenti. | Valuta subito un file nel punto della chiamata; utile anche per file che non dichiarano classi. |

Composer gestisce le dipendenze e **genera** il loader; PSR-4 definisce la convenzione di caricamento. Per la [risoluzione dei namespace](20-php-advanced.md#namespace-e-risoluzione-dei-nomi) e la [semantica di `require`](19-php-core.md#sintassi-e-file-php) vedi i capitoli del linguaggio. Dopo modifiche al mapping o all'autoload ottimizzato, rigenerare l'autoloader nel processo di build.

## Standard PSR e interoperabilità

### Stile, logging e contratti HTTP

Le **PHP Standard Recommendations (PSR)** sono specifiche di interoperabilità della PHP Framework Interop Group (PHP-FIG), non librerie incluse nel linguaggio. Un progetto può adottarne alcune; le interfacce richiedono implementazioni concrete.

| Standard | Contratto o convenzione | Quando conta |
| --- | --- | --- |
| PSR-4 | Autoloading da namespace a file. | Librerie e applicazioni con classi organizzate per namespace. |
| PSR-12 | Stile condiviso del codice PHP. | Revisione e formatter; non cambia il runtime. |
| PSR-3 | Interfaccia comune per i logger. | Cambiare backend di log senza legare il chiamante a una libreria. |
| PSR-7 / PSR-15 / PSR-17 | Messaggi HTTP / request handler e middleware / factory di messaggi. | Componenti HTTP interoperabili, se lo stack adottato li supporta. |

Le PSR HTTP definiscono oggetti e interfacce PHP; metodi, status e semantica dei [contratti RESTful](../api/16-restful-apis.md#contratto-http-delle-risorse) restano un tema distinto. Verificare il supporto effettivo del progetto prima di introdurre adapter o pacchetti.

## Runtime web e PHP-FPM

### CLI, SAPI e ciclo della richiesta

Una **Server Application Programming Interface (SAPI)** è il modo in cui PHP viene avviato e collegato all'ambiente. La CLI (Command Line Interface) esegue script da terminale, per esempio comandi o job; nel web PHP-FPM (FastCGI Process Manager) riceve la richiesta inoltrata dal server, popola i dati di input e produce la risposta. Lo script web viene eseguito per ogni richiesta, poi le normali variabili di richiesta sono eliminate; sessioni, database e cache esterne conservano dati solo quando usati esplicitamente.

| CLI | Web con PHP-FPM |
| --- | --- |
| Processo avviato da un comando; input/output e durata dipendono dallo script. | Il server web riceve HTTP e passa la richiesta a un worker PHP tramite FastCGI; il worker genera la risposta. |
| `$_SERVER` riflette l'ambiente CLI e non offre automaticamente un contesto HTTP. | Parametri, header e cookie appartengono alla richiesta corrente; non presumere stato applicativo condiviso fra richieste. |

Un processo CLI persistente o un worker web può mantenere cache e risorse proprie, ma questo non equivale a persistenza affidabile dello stato utente. Per i [contratti HTTP](../api/16-restful-apis.md#contratto-http-delle-risorse) vedi il capitolo API.

### PHP-FPM, pool, worker e php.ini

**PHP-FPM** gestisce pool di processi worker PHP. Il server web riceve la richiesta HTTP e la inoltra a FPM; FPM esegue PHP, non sostituisce il server web. Pool diversi possono avere utenti, limiti e impostazioni distinti; il numero di worker limita la concorrenza e va dimensionato con memoria e tempi reali delle richieste. L'endpoint FastCGI deve essere accessibile solo a componenti fidati.

`php.ini` e i file `.ini` aggiuntivi configurano estensioni, limiti, errori e OPcache. CLI e FPM possono caricare configurazioni differenti: verificare la SAPI e il file effettivo prima di diagnosticare un comportamento. Le direttive del pool e del server web (per esempio timeout e dimensione massima della richiesta) sono ulteriori confini operativi.

## Sicurezza applicativa

### Input, output, query e segreti

Trattare dati da `$_GET`, `$_POST`, cookie, header e file come non affidabili: controllare presenza, tipo, formato, limiti e autorizzazione **al confine applicativo**. La validazione dell'input non rende sicuro l'output: per prevenire **cross-site scripting (XSS)** fare escaping nel contesto di destinazione. `htmlspecialchars()` con encoding esplicito è adatto a testo e attributi quotati in HTML (HyperText Markup Language); JavaScript, indirizzi web e fogli di stile richiedono regole proprie.

```php
<?php
$nome = $_GET['nome'] ?? '';
echo htmlspecialchars($nome, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
```

Per prevenire l'injection nel linguaggio SQL (Structured Query Language), usare query parametrizzate per i valori, non concatenare input nella query; nomi di tabelle, colonne e direzioni di ordinamento vanno scelti da una lista consentita. L'esempio di accesso ai dati è [più sotto](#connessioni-prepared-statements-e-fetch); le [query sicure in MySQL](../databases/17-mysql.md#scritture-upsert-e-query-sicure) approfondiscono il lato database. Tenere segreti fuori dal codice versionato, limitarne l'accesso nel runtime e non inserirli nei log. Connessioni cifrate, permessi dei processi e restrizioni di rete dipendono anche dalla configurazione del server.

### Password, sessioni, CSRF e upload

- **Password:** `password_hash()` crea un hash adatto alle password; `password_verify()` restituisce `bool` e confronta la password con l'hash salvato. Non salvare password in chiaro né usare hash generici al loro posto; valutare `password_needs_rehash()` quando cambiano algoritmo o costo.
- **Sessioni e cookie:** `session_start()` apre o riprende la sessione, di norma identificata da un cookie; i dati di `$_SESSION` sono lato server, l'ID è un segreto nel browser. Rigenerare l'ID dopo l'autenticazione e configurare `Secure`, `HttpOnly`, `SameSite` e modalità strict secondo il flusso dell'applicazione. I cookie client restano modificabili dall'utente.
- **CSRF (Cross-Site Request Forgery):** per azioni che cambiano stato e usano credenziali inviate automaticamente dal browser, verificare un token anti-CSRF o una difesa equivalente. `SameSite` riduce alcuni attacchi, ma non sostituisce sempre un controllo applicativo.
- **Upload:** controllare `$_FILES['file']['error']`, dimensione e tipo effettivo; generare un nome server-side, conservare il file fuori da directory eseguibili e usare `move_uploaded_file()`, controllandone il risultato `bool`. I limiti di upload del server e di `php.ini` sono difese aggiuntive, non validazione del contenuto.

## PDO e accesso ai dati

### Connessioni, prepared statements e fetch

**PHP Data Objects (PDO)** è un'Application Programming Interface (API) di accesso ai database con driver specifici. `new PDO($dsn, ...)` apre una connessione; il DSN (Data Source Name) indica driver e destinazione. Il driver richiesto deve essere installato. `prepare()` restituisce uno statement (`false` in caso di errore senza modalità eccezioni); `execute()` associa i valori ai placeholder e restituisce `bool`; `fetch(PDO::FETCH_ASSOC)` restituisce una riga associativa oppure `false` se non ne restano. In modalità eccezioni, gli errori delle operazioni generano `PDOException`.

```php
<?php
$pdo = new PDO('sqlite::memory:'); // richiede pdo_sqlite
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
$pdo->exec('CREATE TABLE utenti (id INTEGER PRIMARY KEY, nome TEXT)');
$pdo->exec("INSERT INTO utenti (nome) VALUES ('Ada')");
$stmt = $pdo->prepare('SELECT nome FROM utenti WHERE id = :id');
$stmt->execute(['id' => 1]);
$riga = $stmt->fetch(PDO::FETCH_ASSOC); // ['nome' => 'Ada'] oppure false
```

| Query parametrizzata | Concatenazione di input nella SQL |
| --- | --- |
| Separa la struttura SQL dai **valori** e riduce il rischio di injection; il driver può preparare nativamente oppure PDO può emulare. | L'input può alterare la sintassi SQL; non usarla per valori non affidabili. |

I placeholder rappresentano valori completi, non identificatori SQL o frammenti arbitrari. `prepare()` può non far validare la query al server finché non viene eseguita, se la preparazione è emulata; non assumere un vantaggio di performance universale. Per [query](../databases/17-mysql.md#query-e-modifiche) e [indici](../databases/17-mysql.md#indici-e-piani-di-esecuzione) vedi MySQL.

### Errori, transazioni e rollback

In PHP 8+ `PDO::ERRMODE_EXCEPTION` è il default, ma impostarlo esplicitamente rende chiaro il contratto anche su installazioni precedenti. Una `PDOException` può nascere dalla connessione, dalla preparazione o dall'esecuzione: gestirla al confine dell'operazione senza esporre dettagli del database al client.

`beginTransaction()` avvia una transazione (ritorna `true` o lancia `PDOException` se già attiva o non supportata); `commit()` conferma e `rollBack()` annulla le modifiche non confermate, restituendo `bool` secondo l'esito. Eseguire rollback in caso di errore e poi rilanciare o trasformare l'eccezione. Per esempio, con `$pdo` connesso e la tabella già presente:

```php
<?php
$pdo->beginTransaction();
try {
    $stmt = $pdo->prepare('UPDATE utenti SET nome = :nome WHERE id = :id');
    $stmt->execute(['nome' => 'Ada', 'id' => 1]);
    $pdo->commit();
} catch (Throwable $e) {
    if ($pdo->inTransaction()) { $pdo->rollBack(); }
    throw $e;
}
```

PDO non può garantire da solo atomicità e isolamento: dipendono da driver, motore e istruzioni SQL; alcuni DDL possono causare commit impliciti. Per [transazioni e concorrenza](../databases/17-mysql.md#transazioni-e-concorrenza) vedi MySQL.

## Testing e diagnostica

### Test unitari e di integrazione

Un test **unitario** verifica una regola PHP isolando accesso a file, rete e database; un test **di integrazione** verifica anche driver, schema e query reali. PHPUnit, se adottato dal progetto, offre `TestCase`, asserzioni ed aspettative sulle eccezioni; una fixture prepara dati controllati e va isolata tra test. Per PDO usare un database di test con schema noto e rollback o ricreazione dello stato: SQLite in memoria è utile, ma non prova la compatibilità con MySQL.

```php
<?php
function titolo(string $s): string {
    $s = trim($s);
    if ($s === '') { throw new InvalidArgumentException('Titolo vuoto'); }
    return $s;
}
final class TitoloTest extends \PHPUnit\Framework\TestCase {
    public function testRifiutaSpazi(): void {
        $this->expectException(InvalidArgumentException::class);
        titolo('   ');
    }
}
```

Per strategia di test e [pipeline di integrazione continua](../engineering/15-architecture-devops.md#ci-e-cd) vedi Engineering; qui conta usare la stessa configurazione PHP, estensioni e driver dell'ambiente che si intende verificare.

### Error reporting e log

`error_reporting` seleziona i diagnostici; `display_errors` li inserisce nell'output, `log_errors` li invia al logger configurato. In produzione registrare gli errori e disabilitarne la visualizzazione verso il client, che potrebbe rivelare percorsi o segreti. Gestire le eccezioni previste senza sopprimere guasti con `@`; per la distinzione tra [warning e `Throwable`](19-php-core.md#errori-ed-eccezioni) vedi PHP Core. Evitare dati sensibili nei log e includere contesto sufficiente a correlare l'errore alla richiesta.

## Prestazioni e deployment

### OPcache, profiling e colli di bottiglia

**OPcache** conserva il bytecode compilato degli script in memoria condivisa, evitando parsing e compilazione ripetuti. Prima di ottimizzare, misurare con profiling tempi di accesso a file e rete, query, autoload e memoria: OPcache non corregge query lente o chiamate esterne. Autoload ottimizzato e cache possono ridurre accessi al filesystem, ma il beneficio va misurato nel carico reale.

| OPcache | JIT (Just-In-Time) |
| --- | --- |
| Riusa bytecode già compilato tra richieste dei worker. | Compila a codice macchina parti eseguite frequentemente; può aiutare carichi CPU intensivi, non garantisce vantaggi nelle comuni richieste dominate da I/O. |

Con `opcache.validate_timestamps` disattivato, il deploy deve invalidare o riavviare la cache affinché il nuovo codice sia eseguito. Verificare impostazioni e memoria della SAPI effettiva; non presumere che la configurazione CLI coincida con quella FPM.

### Worker, processi long-running, preload e JIT

La capacità del pool dipende da worker disponibili, memoria per processo, durata delle richieste e limiti di backend: aumentare i worker senza misura può saturare memoria o database. Il **preload** (PHP 7.4+) carica simboli all'avvio del processo e li rende disponibili alle richieste successive, usando memoria permanente e richiedendo riavvio per aggiornare il codice preloaded.

Il **JIT** (PHP 8.0+) è una funzionalità di OPcache per alcuni percorsi di codice caldi; abilitarlo solo dopo misure mirate. `opcache.jit` è disabilitato per default da PHP 8.4: verificare versione e configurazione effettiva. Processi **long-running** (per esempio consumer CLI) non ripartono a ogni job: devono liberare risorse e azzerare eventuale stato specifico della richiesta, altrimenti accumulano memoria o dati fra lavori. Per l'ordinario [ciclo request/response](#cli-sapi-e-ciclo-della-richiesta) vale il modello per richiesta descritto sopra.
