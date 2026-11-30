# Autenticazione e sicurezza Symfony

La sicurezza Symfony identifica l'utente (**autenticazione**) e decide se può compiere un'azione (**autorizzazione**). Il SecurityBundle, pacchetto da installare e configurare, collega firewall, authenticator e controlli dei permessi; non sostituisce la validazione dei dati né la sicurezza dell'infrastruttura. Il riferimento è Symfony 8.2.

## Indice

- [Identità e firewall](#identità-e-firewall)
- [Autorizzazione](#autorizzazione)
- [Sicurezza web e API](#sicurezza-web-e-api)

## Identità e firewall

### User provider, authenticator e sessione

- **User provider:** carica un oggetto che implementa `UserInterface` da database, memoria o altra fonte, usando un identificatore come l'email. Un utente non deve essere necessariamente una entity Doctrine. In una sessione stateful, il provider può anche aggiornare l'utente fra richieste.
- **Authenticator:** riconosce una richiesta di login, estrae e verifica le credenziali e produce l'identità autenticata; può essere integrato (per esempio `form_login`) o personalizzato. Un login web usa tipicamente form e cookie di sessione; una route di login e la sua pagina vanno comunque definite.
- **Firewall:** seleziona il contesto di sicurezza della richiesta. Symfony usa il **primo** firewall il cui pattern corrisponde; un firewall senza pattern va posto per ultimo. Firewall distinti non condividono automaticamente l'autenticazione.

In un firewall con sessione, Symfony conserva l'autenticazione tra richieste e ricarica l'utente tramite provider; logout e scadenza della sessione terminano quel contesto. Il cookie di sessione è inviato automaticamente dal browser: impostare `Secure`, `HttpOnly` e `SameSite` secondo il contesto e proteggere le azioni che modificano stato. Non conservare il plaintext della password nell'oggetto utente serializzato in sessione.

### Firewall stateless e access control

`stateless: true` evita di usare la sessione per autenticare: il client deve presentare una credenziale valida a ogni richiesta, tipicamente `Authorization: Bearer …` per un'API (Application Programming Interface). Stateless non significa pubblico né autorizzato; serve comunque verificare token e permessi.

`access_control` applica regole a path, metodo e altri attributi della richiesta. Vale **solo la prima regola che corrisponde**: le eccezioni pubbliche devono precedere una regola più ampia. Ad esempio, con un firewall che copre `/admin`:

```yaml
security:
    access_control:
        - { path: '^/admin/login$', roles: PUBLIC_ACCESS }
        - { path: '^/admin', roles: ROLE_ADMIN }
```

La regola `ROLE_ADMIN` limita l'accesso alla zona, ma non controlla automaticamente chi possiede il singolo documento. Un utente non autenticato viene inviato all'**entry point** del firewall (redirect al login web oppure risposta `401` per un'API); un utente autenticato senza permesso riceve normalmente `403`. Nel contratto HTTP (Hypertext Transfer Protocol), `401` richiede una challenge `WWW-Authenticate`; gestire esplicitamente il formato JSON (JavaScript Object Notation) desiderato e vedere [status e sicurezza API](../../topics/api/16-restful-apis.md#autenticazione-autorizzazione-e-rate-limiting). Una risposta `404` può celare una risorsa vietata, se questa è la policy applicativa.

## Autorizzazione

### Ruoli, voter e permessi sulle risorse

I **ruoli** (`ROLE_USER`, `ROLE_ADMIN`) descrivono privilegi generali; `IS_AUTHENTICATED_FULLY` è un attributo di autenticazione. Possono proteggere una route, ma non verificano la proprietà o lo stato di una risorsa. `isGranted($attribute, $subject)` restituisce un `bool`; `denyAccessUnlessGranted()` interrompe il controller con un'eccezione di accesso negato se la decisione è negativa.

Un **voter** valuta un'azione e un oggetto concreto: `supports()` seleziona attributo e tipo di subject; `voteOnAttribute()` usa l'utente del token e i dati della risorsa per concedere o negare. Dopo aver caricato il record nel controller, per esempio:

```php
$post = $postRepository->find($id)
    ?? throw $this->createNotFoundException();
$this->denyAccessUnlessGranted('POST_EDIT', $post);
```

Il voter associato a `POST_EDIT` deve confrontare l'utente con il proprietario del post; il solo parametro `{id}` o un ruolo non bastano. La strategia decisionale predefinita è `affirmative`: se più voter votano sullo stesso controllo, un voto favorevole può prevalere su uno contrario. `consensus`, `unanimous` e `priority` cambiano l'aggregazione; scegliere la strategia in base alla policy e provare i casi di conflitto, invece di distribuire lo stesso vincolo fra voter indipendenti.

### Risorse annidate e multi-tenant

Per `/projects/{project}/posts/{post}`, verificare che il post appartenga al progetto **e** che l'utente possa accedere a quel progetto. In un sistema multi-tenant, applicare il tenant corrente già nelle query di elenco e dettaglio, poi controllare l'azione sul record: un voter eseguito dopo una query non filtrata non impedisce che titoli, conteggi o esistenza di altri tenant siano esposti.

Testare almeno utente anonimo, proprietario, altro proprietario e altro tenant, sia sul dettaglio sia sugli elenchi; verificare status/redirect e dati restituiti. Usare il client di test Symfony e un database isolato quando il filtro dipende dalla query; il [capitolo testing](07-testing-deployment.md#test-symfony) tratta gli strumenti generali.

## Sicurezza web e API

### Password, CSRF e escaping Twig

- **Password:** configurare `password_hashers` (normalmente `auto`) e usare `UserPasswordHasherInterface::hashPassword($user, $plaintext)` prima di salvare l'utente: restituisce una stringa hash, non il plaintext. L'authenticator verifica la password tramite l'hasher configurato; il rehash di hash legacy richiede un percorso di aggiornamento persistente. Non usare hash veloci generici per password.
- **CSRF (Cross-Site Request Forgery):** i form HTML (HyperText Markup Language) gestiti dal Form component hanno protezione automatica per impostazione predefinita se la funzionalità è installata e attiva. Per form HTML manuali generare e verificare il token; per `form_login` abilitare `enable_csrf: true`. È rilevante quando il browser invia cookie di autenticazione automaticamente, anche se l'endpoint restituisce JSON; un'API che usa solo bearer token nell'header non eredita quel rischio nello stesso modo. `SameSite` aiuta, ma non copre ogni caso.
- **Output:** Twig esegue escaping automatico dell'HTML in `{{ value }}`; `|raw` lo disattiva e può introdurre cross-site scripting (XSS). Non inserire input non attendibile in JavaScript, CSS o URL assumendo che l'escaping HTML basti. La [validazione dell'input](02-routing-requests-validation.md#input-validator-e-serializer) controlla forma e vincoli, non autorizzazione né escaping. Il [flusso dei form](05-twig-forms-assets.md#form-web) è trattato nel capitolo UI.

### Token, rate limiter, upload e trusted proxies

- **Token API:** l'authenticator `access_token` legge per default il bearer token dall'header `Authorization` e delega a un token handler la verifica e il caricamento dell'identità; preferire un firewall stateless. Non trasportare token in URL, che possono finire nei log. Il firewall non emette automaticamente JWT (JSON Web Token) né abilita da solo OAuth 2.0 o OpenID Connect (OIDC). Symfony 8.2 offre `oidc_login`, assente nella 7.4 LTS (Long-Term Support), ma richiede provider esterno, configurazione e pacchetti aggiuntivi.
- **Rate limiter:** `login_throttling` e il componente opzionale RateLimiter possono limitare tentativi di login e altre operazioni; scegliere chiave e storage condiviso quando ci sono più istanze. Poiché il limite applicativo richiede l'avvio di PHP, la protezione contro attacchi volumetrici va posta anche su proxy/web server.
- **Upload:** `UploadedFile` e i constraint `File`/`Image` aiutano a validare dimensione e tipo. Generare un nome lato server, non fidarsi dell'estensione o del nome forniti dal client e conservare i file privati fuori dalla directory pubblica; controllare autorizzazione sia al caricamento sia al download. Per i limiti del runtime vedi [sicurezza PHP](../../topics/php/21-php-runtime-ecosystem.md#password-sessioni-csrf-e-upload).
- **Secret e HTTPS:** tenere valori in chiaro e chiavi private di produzione fuori dal repository; usare variabili d'ambiente o il vault Symfony, i cui file cifrati possono essere versionati. Terminare il traffico esterno su HTTPS (Hypertext Transfer Protocol Secure). Dietro un reverse proxy, configurare solo proxy e header `Forwarded`/`X-Forwarded-*` affidabili: fidarsi di header controllabili dal client può falsare IP, host e schema della richiesta.
