# Autenticazione e sicurezza Laravel

La sicurezza Laravel combina **autenticazione** (identificare chi invia la richiesta), **autorizzazione** (decidere quali operazioni può compiere) e difese ai confini di fiducia. Una sessione o un token validi non concedono automaticamente accesso a ogni risorsa.

## Indice

- [Autenticazione e autorizzazione](#autenticazione-e-autorizzazione)
- [Sicurezza web e API](#sicurezza-web-e-api)
- [Confini di fiducia](#confini-di-fiducia)

## Autenticazione e autorizzazione

### Guard, provider e session auth

In `config/auth.php`, un **guard** stabilisce come autenticare ogni richiesta; un **user provider** recupera l'utente dallo storage, di solito tramite Eloquent. Non sono ruoli o permessi. Il guard `web` usa sessione e cookie: il browser conserva un identificatore di sessione, mentre Laravel associa la sessione all'utente autenticato. Le route del gruppo [`web`](02-routing-requests-validation.md#route-gruppi-e-model-binding) dispongono del middleware di sessione; le route API (Application Programming Interface) non ereditano automaticamente questo flusso.

`Auth::attempt($credentials)` verifica le credenziali con il provider e restituisce `bool`; dopo un login riuscito rigenerare l'identificatore di sessione per ridurre il rischio di session fixation. Al logout chiamare `Auth::logout()`, invalidare la sessione e rigenerare il token CSRF (Cross-Site Request Forgery). I kit ufficiali possono fornire questo flusso, ma una route di login scritta a mano deve implementarlo. Nel controller web, dopo aver validato `$credentials`:

```php
use Illuminate\Support\Facades\Auth;

if (Auth::attempt($credentials)) {
    $request->session()->regenerate();
    return redirect()->intended('/dashboard');
}
return back()->withErrors(['email' => 'Credenziali non valide.']);
```

Il middleware `auth` impedisce l'accesso anonimo; su una richiesta web reindirizza alla route `login` configurata, mentre una richiesta che si aspetta JSON (JavaScript Object Notation) riceve un errore di autenticazione. `auth:admin` sceglie un guard configurato. Verificare identità **e** permesso sull'operazione: `auth` non controlla chi possiede un record.

### Gates, Policies e permessi sulle risorse

Un **Gate** definisce una capacità applicativa tramite callback; una **Policy** raggruppa capacità come `view`, `create` e `update` per un Model o una risorsa. `Gate::check('update', $post)` restituisce `bool`; `Gate::authorize('update', $post)` restituisce una risposta di autorizzazione oppure lancia `AuthorizationException` se nega l'accesso, resa normalmente come HTTP (Hypertext Transfer Protocol) 403. La Policy deve valutare utente, operazione e **istanza**; controllare solo il ruolo o la presenza di login può esporre i record altrui.

```php
namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}
```

Applicare `can:update,post` alla route con `{post}` oppure chiamare `Gate::authorize('update', $post)` nel controller, prima della scrittura. Il [route model binding](02-routing-requests-validation.md#route-gruppi-e-model-binding) trova il Model ma non lo autorizza; la [validazione](02-routing-requests-validation.md#input-form-request-e-dati-validati) controlla la forma dell'input, non il permesso. Nascondere un pulsante nella view non protegge l'endpoint.

Per risorse annidate o multi-tenant, limitare anche la query al parent o al tenant corrente e verificare la Policy: un ID valido trovato fuori dallo scope può diventare un accesso indebito. `scopeBindings()` può vincolare il binding figlio al parent; `Response::denyAsNotFound()` consente un 404 intenzionale dove rivelare l'esistenza della risorsa sarebbe indesiderato. Verificare questi confini con [feature test di accesso](07-testing-deployment.md#feature-test-http-e-unit-test).

## Sicurezza web e API

### Sessioni, cookie, CSRF e password

Il cookie di sessione autentica richieste successive; perciò le operazioni con effetti effettuate dal browser richiedono protezione CSRF. Nel gruppo `web` Laravel 13 applica il middleware di protezione: controlla l'origine quando disponibile e usa il token come fallback predefinito. Inserire `@csrf` nei form Blade che inviano `POST` o simulano `PUT`, `PATCH` e `DELETE`; non presumere che una route esclusa dal middleware o una API con cookie sia protetta. Configurare cookie (`Secure`, `HttpOnly`, `SameSite`) e trasporto HTTPS (HTTP over TLS) coerentemente con il deployment.

Blade applica escaping HTML (HyperText Markup Language) a `{{ $value }}` contro XSS (Cross-Site Scripting); `{!! $value !!}` emette HTML raw e richiede contenuto fidato o sanitizzato. L'escaping non sostituisce la [validazione dell'input](02-routing-requests-validation.md#input-form-request-e-dati-validati), che controlla forma e vincoli prima dell'uso. Entrambe le difese hanno contesti diversi; nessuna autorizza una risorsa.

Le password si memorizzano con hashing **non reversibile**: `Hash::make($password)` restituisce una stringa hash e `Hash::check($password, $hash)` restituisce `bool`. Laravel supporta bcrypt e Argon2; usare l'hash, non `Crypt`, per le password. Gestire lunghezza, policy e reset delle credenziali nel flusso applicativo, senza registrare password o token nei log.

### Sanctum, token e scelta di Passport

**Sanctum** e **Passport** sono pacchetti ufficiali opzionali. In Laravel 13 `php artisan install:api` installa Sanctum e crea `routes/api.php`; il gruppo `api` da solo non introduce una sessione SPA (Single-Page Application) né protegge tutte le route. Applicare `auth:sanctum` alle route che richiedono identità.

| Scelta | Uso e limite principale |
| --- | --- |
| Sessione `web` | Browser con pagina Laravel: cookie e middleware `web`; richiede protezione CSRF per richieste con effetti. |
| Sanctum SPA | Frontend proprietario sullo stesso dominio principale: cookie di sessione e CSRF, con domini stateful e `statefulApi()` configurati; non usare token API come sostituto del flusso SPA. |
| Sanctum API token | Client esterni o mobili: bearer token con abilities, hash del token conservato sul server; gestire scadenza e revoca secondo il caso d'uso. |
| Passport | Server OAuth 2.0 (Open Authorization) quando servono grant e client OAuth; maggiore complessità, non necessario per semplici sessioni o token. |

Per la SPA, inizializzare `/sanctum/csrf-cookie`, poi autenticarsi e inviare cookie e header CSRF nelle richieste successive; tra sottodomini configurare anche dominio del cookie e CORS (Cross-Origin Resource Sharing) con credenziali. Un token Sanctum creato con `createToken()` restituisce un `NewAccessToken`; il valore `plainTextToken` è disponibile alla creazione e va trattato come segreto. Le token abilities limitano l'uso del token ma non sostituiscono Policies: nelle richieste SPA proprietarie `tokenCan()` può risultare sempre `true`. Per la semantica generale dei token e dei contratti HTTP vedere [API RESTful](../../topics/api/16-restful-apis.md#autenticazione-autorizzazione-e-rate-limiting).

## Confini di fiducia

### Rate limiting, upload e segreti

Il **rate limiting** riduce abuso e costo delle richieste, ma non prova identità né permesso. Definire un limiter con `RateLimiter::for(...)` e applicare il middleware `throttle:nome` alle route sensibili; il superamento produce HTTP 429. Laravel usa uno store di cache per i contatori: scegliere chiave, finestra e backend coerenti con client e più istanze. I kit di autenticazione possono già limitare i tentativi di login; le route personalizzate vanno valutate separatamente.

Gli **upload** sono input non attendibile: validare dimensione e tipo con le regole Laravel, autorizzare chi carica e chi legge, poi usare il filesystem configurato. `$request->file('avatar')->store('avatars')` genera un nome e restituisce il percorso nel disk predefinito, oppure `false` se la scrittura fallisce e il disk non lancia eccezioni; scegliere un disk privato per file riservati e non usare nomi o percorsi forniti dal client come destinazione pubblica. Il controllo del tipo MIME (Multipurpose Internet Mail Extensions) non garantisce che un file sia innocuo: impedire l'esecuzione di script nelle directory di storage.

I **segreti** come chiavi, password di servizio e token vanno in variabili d'ambiente o in un secret manager, non nel repository. Leggere la configurazione con `config(...)`, non con `env()` nel codice applicativo quando si usa la cache della configurazione; vedere [bootstrap e configurazione](01-bootstrap-container-configuration.md#directory-configurazione-e-ambienti). Disattivare `APP_DEBUG` in produzione per non esporre dettagli interni nelle risposte.

### Cifratura, proxy e HTTPS

`Crypt::encryptString()` cifra una stringa e restituisce una stringa cifrata; `Crypt::decryptString()` restituisce quella originale o lancia `DecryptException` se il valore non è valido. Diversamente da `Hash`, la cifratura è reversibile e dipende da `APP_KEY`: una rotazione senza gestione delle chiavi precedenti rende illeggibili i valori già cifrati e invalida le sessioni. Proteggere e pianificare la rotazione della chiave; non usarla come hash di password.

Dietro un reverse proxy che termina TLS (Transport Layer Security), Laravel deve conoscere proxy fidati e header forwarded per ricostruire schema HTTPS, host e indirizzo IP (Internet Protocol) del client. Configurare `trustProxies()` in `bootstrap/app.php` per gli indirizzi attendibili; fidarsi di header inoltrati da client arbitrari può falsare URL, log e limiti per IP. HTTPS va configurato anche su server/proxy e cookie; Laravel non cifra il trasporto da solo.
