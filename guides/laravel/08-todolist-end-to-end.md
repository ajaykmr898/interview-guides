# Esempio TodoList end-to-end Laravel

Questa TodoList è un esempio end-to-end di API JSON: route, Form Request, controller ed Eloquent implementano lo stesso contratto osservabile. I file mostrati sono quelli minimi per il flusso; le route sono pubbliche solo per mantenere l'esempio focalizzato.

## Indice

- [Modello e contratto REST](#modello-e-contratto-rest)
- [Struttura e responsabilità Laravel](#struttura-e-responsabilità-laravel)
- [Flusso CRUD ed errori](#flusso-crud-ed-errori)
- [Test rappresentativo](#test-rappresentativo)

## Modello e contratto REST

### Todo, identificatore stringa ed endpoint

`Todo { id: string, title: string, completed: boolean }` è la rappresentazione JSON della risorsa. L'`id` è un UUID (Universally Unique Identifier) generato da Eloquent e conservato in una colonna `uuid`: rimane stringa in model binding, URL e risposta. Il contratto è quello condiviso in [AGENTS.md](../../AGENTS.md#scope-and-ownership):

| Richiesta | Successo | Regola |
| --- | --- | --- |
| `GET /todos` | `200 Todo[]` | Elenco, anche vuoto. |
| `POST /todos` con `{ "title": string }` | `201 Todo` | Titolo trim non vuoto; `completed=false`. |
| `PATCH /todos/{id}` con `{ "title"?, "completed"? }` | `200 Todo` | Almeno un campo; `completed` deve essere un booleano JSON. |
| `DELETE /todos/{id}` | `204` senza body | Elimina la risorsa. |

Per input invalido restituire `400` con `errors`; per ID sconosciuto `404`. Gli errori server restano `5xx` senza dettagli interni nel body. La semantica generale di metodi e status è in [API RESTful](../../topics/api/16-restful-apis.md#contratto-http-delle-risorse).

## Struttura e responsabilità Laravel

### Routes, controller e Form Request

File minimi: `bootstrap/app.php` registra `routes/api.php`; questo definisce le quattro route verso `app/Http/Controllers/TodoController.php`; `app/Http/Requests/TodoRequest.php` valida POST e PATCH; `app/Models/Todo.php` e una migration `database/migrations/*_create_todos_table.php` definiscono persistenza e JSON. Nel nuovo skeleton Laravel `routes/api.php` va abilitato: `install:api` lo crea ma installa anche Sanctum; per questo esempio basta creare il file e aggiungere `api: __DIR__.'/../routes/api.php'` alla chiamata `withRouting(...)` esistente in `bootstrap/app.php`. Impostare nella stessa chiamata `apiPrefix: ''` evita il prefisso `/api` predefinito e mantiene gli URL del contratto.

```php
// routes/api.php
use App\Http\Controllers\TodoController;
use Illuminate\Support\Facades\Route;

Route::get('/todos', [TodoController::class, 'index']);
Route::post('/todos', [TodoController::class, 'store']);
Route::patch('/todos/{todo}', [TodoController::class, 'update']);
Route::delete('/todos/{todo}', [TodoController::class, 'destroy']);
```

Il gruppo `api` è stateless; la route usa `{todo}` perché il parametro `Todo $todo` del controller attiva il model binding implicito. Per un'app reale aggiungere autenticazione e Policy secondo la [sicurezza Laravel](04-auth-security.md#autenticazione-e-autorizzazione); il solo fatto che l'ID sia un UUID non autorizza l'accesso.

La Form Request normalizza prima di validare. La regola Laravel `boolean` accetta anche `0`, `1`, `"0"` e `"1"`; `boolean:strict` richiede `true` o `false`. `missing` impedisce di impostare `completed` nel POST, mentre `FailOnUnknownFields` rifiuta altre chiavi. `after()` segnala un PATCH senza campi ammessi:

```php
// app/Http/Requests/TodoRequest.php
namespace App\Http\Requests;

use Illuminate\Contracts\Validation\Validator as ValidatorContract;
use Illuminate\Foundation\Http\Attributes\FailOnUnknownFields;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Http\Exceptions\HttpResponseException;
use Illuminate\Validation\Validator;

#[FailOnUnknownFields]
class TodoRequest extends FormRequest
{
    public function authorize(): bool { return true; }
    protected function prepareForValidation(): void
    {
        if (is_string($this->input('title'))) {
            $this->merge(['title' => trim($this->input('title'))]);
        }
    }
    public function rules(): array
    {
        return [
            'title' => $this->isMethod('post') ? ['required', 'string', 'max:255'] : ['sometimes', 'required', 'string', 'max:255'],
            'completed' => $this->isMethod('post') ? ['missing'] : ['sometimes', 'boolean:strict'],
        ];
    }
    public function after(): array
    {
        return [function (Validator $validator): void {
            if ($this->isMethod('patch') && ! array_key_exists('title', $this->all()) && ! array_key_exists('completed', $this->all())) {
                $validator->errors()->add('body', 'Indicare title o completed.');
            }
        }];
    }
    protected function failedValidation(ValidatorContract $validator): void
    {
        throw new HttpResponseException(response()->json(['errors' => $validator->errors()], 400));
    }
}
```

### Model Eloquent e migration

`HasUuids` genera l'identificatore stringa; `Fillable` limita il mass assignment e `Visible` mantiene il JSON alle tre proprietà del contratto. Il cast rende `completed` booleano in serializzazione, indipendentemente dal tipo fisico della colonna:

```php
// app/Models/Todo.php
namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Attributes\Visible;
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;

#[Fillable(['title', 'completed'])]
#[Visible(['id', 'title', 'completed'])]
class Todo extends Model
{
    use HasUuids;
    protected function casts(): array { return ['completed' => 'boolean']; }
}
```

```php
// database/migrations/*_create_todos_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('todos', function (Blueprint $table): void {
            $table->uuid('id')->primary();
            $table->string('title');
            $table->boolean('completed')->default(false);
            $table->timestamps();
        });
    }
    public function down(): void { Schema::dropIfExists('todos'); }
};
```

La colonna UUID evita conversioni tra ID numerico e stringa; costa più spazio di un intero e richiede coerenza tra schema, model e client. Per migration e mass assignment vedere [Eloquent](03-eloquent-database.md#modelli-e-query-eloquent).

## Flusso CRUD ed errori

### GET, POST, PATCH e DELETE

Il controller usa solo dati validati; Eloquent restituisce model o collection, che `response()->json()` serializza secondo `Visible` e cast. `create()` inserisce la riga e restituisce il model; `update()` persiste i campi ammessi; `delete()` rimuove la riga. Ogni scrittura riguarda una sola riga: qui non serve una transazione esplicita né un service/repository; introdurli se un'operazione deve coordinare più scritture o regole di dominio.

```php
// app/Http/Controllers/TodoController.php
namespace App\Http\Controllers;

use App\Http\Requests\TodoRequest;
use App\Models\Todo;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Response;

class TodoController extends Controller
{
    public function index(): JsonResponse { return response()->json(Todo::all()); }
    public function store(TodoRequest $request): JsonResponse
    {
        $todo = Todo::create(['title' => $request->validated('title'), 'completed' => false]);
        return response()->json($todo, 201);
    }
    public function update(TodoRequest $request, Todo $todo): JsonResponse
    {
        $todo->update($request->validated());
        return response()->json($todo);
    }
    public function destroy(Todo $todo): Response
    {
        $todo->delete();
        return response()->noContent();
    }
}
```

Il flusso è: `GET` legge `Todo::all()` e restituisce `[]` se vuoto; `POST` trim/valida, forza `completed=false` e risponde `201`; `PATCH` applica solo `title` e/o `completed` presenti e risponde `200`; `DELETE` elimina e risponde `204` senza body. Il model binding cerca il UUID per `PATCH`/`DELETE` prima dell'azione. Per collection grandi aggiungere paginazione solo cambiando esplicitamente il contratto `Todo[]`.

### Validazione, 400, 404 e fallimenti server

Laravel restituisce normalmente `422` JSON per una `ValidationException`: qui `failedValidation()` della Form Request usa `HttpResponseException` per produrre il `400` richiesto, con `{"errors":{"title":["..."]}}` o chiave `body` per PATCH vuoto. `title` non stringa o vuoto dopo `trim`, `completed` non booleano e campi imprevisti falliscono prima del controller. Questa personalizzazione appartiene al contratto dell'esempio, non è il default Laravel; vedere [validazione e status](02-routing-requests-validation.md#eccezioni-404-e-status-di-validazione).

Il model binding implicito restituisce `404` se l'ID non identifica un Todo; un UUID malformato non deve produrre un errore server. Lasciare propagare eccezioni inattese di database o runtime al gestore Laravel, con `APP_DEBUG=false` in produzione e logging interno: il client riceve un `5xx` non divulgativo. La validazione non sostituisce [autorizzazione](04-auth-security.md#gates-policies-e-permessi-sulle-risorse).

## Test rappresentativo

### Feature test HTTP con database controllato

Un feature test usa un database di test e `RefreshDatabase`, poi verifica il contratto HTTP e lo stato persistito. L'esempio Pest copre creazione, trim, ID stringa, aggiornamento, cancellazione, input invalido e ID assente:

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);
test('CRUD Todo', function () {
    $created = $this->postJson('/todos', ['title' => '  Studiare  '])
        ->assertCreated()->assertJsonPath('title', 'Studiare')->assertJsonPath('completed', false);
    $id = $created->json('id');
    expect($id)->toBeString();
    $this->assertDatabaseHas('todos', ['id' => $id, 'title' => 'Studiare']);
    $this->getJson('/todos')->assertOk()->assertJsonPath('0.id', $id);
    $this->patchJson("/todos/{$id}", ['completed' => true])->assertOk()->assertJsonPath('completed', true);
    $this->deleteJson("/todos/{$id}")->assertNoContent();
    $this->assertDatabaseMissing('todos', ['id' => $id]);
});
test('errori Todo', function () {
    $this->postJson('/todos', ['title' => '   '])->assertStatus(400)->assertJsonStructure(['errors' => ['title']]);
    $id = $this->postJson('/todos', ['title' => 'Valido'])->json('id');
    $this->patchJson("/todos/{$id}", [])->assertStatus(400)->assertJsonStructure(['errors' => ['body']]);
    $this->patchJson("/todos/{$id}", ['completed' => 1])->assertStatus(400);
    $this->patchJson('/todos/00000000-0000-0000-0000-000000000000', ['completed' => true])->assertNotFound();
});
```

Il `PATCH` vuoto viene provato su un ID esistente: su un ID assente il binding produrrebbe `404` prima della validazione. I [test Laravel](07-testing-deployment.md#test-laravel) spiegano il confine tra test di contratto e fakes.
