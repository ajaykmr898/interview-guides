# Routing, richieste e validazione Laravel

La pipeline HTTP (Hypertext Transfer Protocol) di Laravel collega una richiesta a route, middleware e controller, poi produce una risposta o rende un'eccezione. Il [lifecycle dell'applicazione](01-bootstrap-container-configuration.md#applicazione-e-lifecycle) precede questo flusso.

## Indice

- [Routing e middleware](#routing-e-middleware)
- [Request, validazione e response](#request-validazione-e-response)
- [Risorse API ed errori](#risorse-api-ed-errori)

## Routing e middleware

### Route, gruppi e model binding

Una route associa metodo e URI a una closure o a un metodo di controller. Gruppi con `prefix`, `name` e `middleware` condividono configurazione senza ripeterla; i nomi consentono di generare URL con `route('admin.posts.show', ['post' => $post])` senza fissare il percorso nel codice. Metodi, status e idempotenza appartengono al [contratto HTTP](../../topics/api/16-restful-apis.md#contratto-http-delle-risorse), non al router Laravel.

| File/gruppo | Comportamento nello scheletro Laravel 13 |
| --- | --- |
| `routes/web.php` / `web` | Disponibile normalmente; cookie, sessione, protezione CSRF (Cross-Site Request Forgery) e route model binding. |
| `routes/api.php` / `api` | Abilitabile con `php artisan install:api`, che installa anche Sanctum; route stateless con prefisso `/api` predefinito. Il gruppo include il binding, ma il rate limiting va configurato quando serve. |

```php
use App\Http\Controllers\PostController;
use Illuminate\Support\Facades\Route;

Route::prefix('admin')->name('admin.')->middleware('auth')->group(function (): void {
    Route::get('/posts/{post}', [PostController::class, 'show'])->name('posts.show');
});
```

Nel controller, `show(Post $post)` risolve **implicitamente** `{post}` se nome del parametro e type hint del model Eloquent coincidono; un record assente dà 404. Si può scegliere una chiave con `{post:slug}`. Il binding **esplicito** (`Route::model` o `Route::bind`) registra una risoluzione personalizzata quando le convenzioni non bastano. Il binding individua il model, ma non autorizza l'accesso: per quello servono [Gates o Policies](04-auth-security.md#gates-policies-e-permessi-sulle-risorse).

### Middleware e ordine di esecuzione

Un middleware intercetta la richiesta prima del controller: `handle($request, $next)` può restituire subito una risposta oppure chiamare `$next($request)`; al ritorno può modificare la risposta. Autenticazione, CSRF e throttling sono casi d'uso distinti. La sequenza effettiva combina middleware globali, del gruppo e della route; l'ordine conta, per esempio il binding deve avvenire prima di usare il model risolto in un controllo di accesso. In Laravel 13 la configurazione è in `bootstrap/app.php` tramite `withMiddleware`; una priorità esplicita serve solo quando l'ordine di assegnazione non è controllabile.

## Request, validazione e response

### Input, Form Request e dati validati

`Illuminate\Http\Request` espone body, query string, file, header e parametri di route. `input('title')` legge l'input della richiesta, `query('page')` solo la query string e `route('post')` il parametro di route, eventualmente già risolto in model. Tutto l'input esterno resta non attendibile: normalizzare il formato e applicare regole prima di usarlo.

```php
$data = $request->validate([
    'title' => ['required', 'string', 'max:255'],
    'completed' => ['sometimes', 'boolean'],
]);
```

`validate()` restituisce un array dei dati validati; se le regole falliscono lancia `ValidationException` e il controller non prosegue. `required`, `string` e `boolean` verificano vincoli diversi; `sometimes` applica la regola solo se il campo è presente. Per input più articolati, una **Form Request** concentra `rules()` e, se necessario, `prepareForValidation()` per normalizzare prima della verifica, per esempio `trim` solo dopo aver controllato che il valore sia una stringa. Il type hint della Form Request nel controller avvia la validazione prima del metodo; `validated()` restituisce l'array verificato, `safe()` un contenitore da cui selezionare campi.

`authorize()` nella Form Request può decidere se l'utente può eseguire quella richiesta: `false` produce 403. La validazione della forma dei dati non sostituisce la verifica del permesso sulla **specifica risorsa**, anche quando il payload è valido. Usare dati validati per aggiornamenti o creazioni; per l'autorizzazione vedere il [capitolo sicurezza](04-auth-security.md#gates-policies-e-permessi-sulle-risorse).

### Controller e risposte web o JSON

Il controller coordina validazione, operazione applicativa e risposta; può ricevere `Request`, Form Request, model risolti e dipendenze tramite [container](01-bootstrap-container-configuration.md#service-container-e-provider). Per il web restituisce spesso `view(...)` o `redirect(...)`; per una API usa JSON e uno status coerente con il contratto. `response()->json($data, 201)` serializza in JSON, imposta `Content-Type: application/json` e lo status indicato; per una cancellazione riuscita con 204 non inviare un body. Una API Resource definisce la rappresentazione del model quando il JSON non deve esporne automaticamente tutti gli attributi.

```php
public function store(StorePostRequest $request)
{
    $post = Post::create($request->validated());
    return response()->json(['id' => $post->id, 'title' => $post->title], 201);
}
```

Il codice assume che il model consenta esplicitamente il mass assignment dei campi validati; i dettagli sono nel [capitolo Eloquent](03-eloquent-database.md#model-mass-assignment-e-cast).

## Risorse API ed errori

### API Resources, collection e paginazione

Una `JsonResource` trasforma un model in un array tramite `toArray(Request $request)`: controlla i campi pubblicati e può includere relazioni solo se caricate. `PostResource::collection($posts)` trasforma ogni elemento di una collection; con un paginator Laravel aggiunge `data`, `links` e `meta`. Il wrapping `data` e i metadati vanno confrontati con il [contratto delle rappresentazioni](../../topics/api/16-restful-apis.md#rappresentazioni-errori-e-collezioni); se il contratto richiede un array JSON diretto, non assumere che il formato predefinito della Resource coincida.

```php
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class PostResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return ['id' => $this->id, 'title' => $this->title];
    }
}
```

La Resource serializza: non valida l'input, non autorizza l'accesso e non elimina da sola query N+1; scegliere e caricare le relazioni prima della trasformazione.

### Eccezioni, 404 e status di validazione

| Caso | Risposta Laravel abituale |
| --- | --- |
| Nessuna route compatibile o model del binding assente | 404. |
| Form Request con `authorize()` falso | 403. |
| Validazione fallita in un form web tradizionale | Redirect alla pagina precedente, errori e input nella sessione. |
| Validazione fallita quando la richiesta si aspetta JSON | JSON con `message` ed `errors`, status 422. |
| Eccezione applicativa non gestita | Errore server; non esporre dettagli interni al client. |

Il 422 JSON è il default di Laravel, mentre il [contratto TodoList](08-todolist-end-to-end.md#validazione-400-404-e-fallimenti-server) richiede 400 per input invalido: quel capitolo deve personalizzare la risposta senza cambiare indiscriminatamente ogni errore di validazione. In Laravel 13 `bootstrap/app.php` consente rendering mirato delle eccezioni con `withExceptions(...)->render(...)`; conservarne status e forma concordati con i client. Per un limite di richieste, definire un limiter con `RateLimiter::for(...)` e applicarlo alla route tramite `throttle:nome`: il superamento produce 429. Aggiungere middleware o rendering personalizzati solo per una necessità concreta del contratto, preservando autenticazione, autorizzazione e diagnostica server.
