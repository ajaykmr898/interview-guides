# Eloquent, schema e persistenza Laravel

Eloquent è l'ORM (Object-Relational Mapper) di Laravel: associa una classe Model a una tabella e offre query, relazioni e scritture. Il query builder costruisce query senza creare Model; entrambi usano la connessione configurata dall'applicazione.

## Indice

- [Modelli e query Eloquent](#modelli-e-query-eloquent)
- [Relazioni e caricamento dei dati](#relazioni-e-caricamento-dei-dati)
- [Schema e migrazioni](#schema-e-migrazioni)
- [Consistenza e prestazioni](#consistenza-e-prestazioni)

## Modelli e query Eloquent

### Model, mass assignment e cast

Un **Model** è un oggetto PHP con attributi, stato e comportamento Eloquent; una riga è il dato nel database. Il Model non è la risposta HTTP (Hypertext Transfer Protocol): quando viene serializzato, `toArray()` include attributi e relazioni già caricate, soggetti a regole come `hidden`/`visible`. Per un contratto pubblico esplicito usare le [API Resources](02-routing-requests-validation.md#api-resources-collection-e-paginazione).

Il **mass assignment** riempie più attributi da un array tramite `create()`, `fill()` o `update()` su un'istanza. In Laravel 13 `#[Fillable([...])]` dichiara i campi ammessi; `Guarded` definisce quelli protetti. I campi non fillable possono essere scartati silenziosamente per impostazione predefinita; in sviluppo `Model::preventSilentlyDiscardingAttributes()` può trasformare il caso in eccezione. Passare `$request->all()` senza validazione può consentire modifiche inattese, per esempio a `is_admin`; la protezione del Model non sostituisce [validazione e autorizzazione](02-routing-requests-validation.md#input-form-request-e-dati-validati).

```php
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Model;

#[Fillable(['title', 'published'])]
class Post extends Model
{
    protected function casts(): array { return ['published' => 'boolean']; }
}
```

Un **cast** converte il valore di un attributo quando Eloquent lo legge o lo assegna sul Model, per esempio `0/1` in `bool`; non valida l'input e non cambia il tipo della colonna. `create([...])` inserisce e restituisce il Model creato; l'eventuale errore del database genera un'eccezione.

### Query builder, scope e scritture

| Lettura Eloquent | Risultato |
| --- | --- |
| `Post::find($id)` | Model per chiave primaria oppure `null`. |
| `Post::where('published', true)->first()` | Primo Model corrispondente oppure `null`. |
| `Post::where('published', true)->get()` | `Illuminate\Database\Eloquent\Collection` di Model, anche vuota. |
| `findOrFail()` / `firstOrFail()` | Model oppure `ModelNotFoundException`, resa come 404 HTTP se non intercettata. |

`Post::query()` crea un Eloquent builder: i vincoli si compongono prima di `get()`, `first()` o di una scrittura. `DB::table('posts')` usa invece il query builder di base: `get()` restituisce una `Illuminate\Support\Collection` di oggetti `stdClass`, senza cast, relazioni o eventi del Model. Preferire Eloquent quando servono quelle semantiche; il query builder è utile per proiezioni, aggregazioni, JOIN o operazioni bulk mirate.

```php
$post = Post::create(['title' => 'Bozza', 'published' => false]);
$post->update(['published' => true]);
$published = Post::where('published', true)->get();
```

`update([...])` sull'istanza riempie e salva il Model e restituisce un `bool`; una scrittura bulk sul builder restituisce invece il numero di righe interessate. Entrambe possono fallire con un'eccezione del database.

Uno **scope locale** incapsula un vincolo riusabile: in Laravel 13 un metodo del Model marcato `#[Scope]` modifica l'Eloquent builder ed è richiamabile nella catena; uno scope globale si applica invece automaticamente alle query del Model. Gli scope rendono coerenti filtri frequenti, ma non devono essere l'unico controllo di autorizzazione: una query che li rimuove può ampliare i risultati.

Un **accessor** trasforma un attributo quando lo si legge; un **mutator** quando lo si assegna, tramite un metodo che restituisce `Attribute` con callback `get`/`set`. Servono per rappresentazioni locali al Model, non per nascondere effetti di business. I Model emettono eventi come `created`, `updated` e `deleted`; un observer raggruppa handler, ma regole indispensabili nascoste negli eventi rendono il flusso difficile da seguire e non coprono ogni scrittura.

Con `SoftDeletes` e colonna `deleted_at`, `delete()` marca il record e le query Eloquent ordinarie lo escludono; `withTrashed()` lo include, `restore()` lo ripristina e `forceDelete()` lo elimina davvero. È utile per recupero o audit applicativo, ma non equivale a backup né a cancellazione fisica; `DB::table(...)` non applica lo scope Eloquent dei soft delete.

## Relazioni e caricamento dei dati

### Relazioni e N+1

Le relazioni dichiarano come i Model si associano: `hasOne`/`hasMany` per un figlio o molti figli, `belongsTo` dal figlio al proprietario, `belongsToMany` tramite tabella pivot. Il metodo di relazione restituisce un oggetto `Relation` su cui comporre query; la proprietà restituisce un Model, `null` o una collection, caricandoli se necessario.

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class);
    }
}
```

Leggere `$post->comments` per molti post senza precaricamento può causare **N+1**: una query per i post più una per ciascun post. La relazione non implica automaticamente un `JOIN` SQL: `with('comments')` carica tipicamente i post e poi i commenti con una query separata; `whereHas()` filtra per esistenza della relazione. Usare JOIN espliciti quando servono righe o aggregazioni combinate, distinguendo la duplicazione delle righe dalla costruzione di Model. Per JOIN e piani SQL vedere [MySQL](../../topics/databases/17-mysql.md#select-join-e-aggregazioni).

Una relazione **polimorfica** (`morphTo`/`morphMany`) fa riferire lo stesso figlio a tipi di Model diversi, per esempio commenti di post o video. Riduce tabelle di associazione distinte, ma rende meno diretta l'integrità referenziale del database e richiede attenzione ai tipi ammessi.

### Lazy loading, eager loading e serializzazione

**Lazy loading** esegue la query della relazione quando si accede alla proprietà per la prima volta; è comodo per un singolo Model, costoso in cicli. **Eager loading** con `with()` carica le relazioni insieme alla query iniziale, `load()` le carica su Model già recuperati. Selezionare solo relazioni e colonne necessarie, conservando chiavi primaria/esterna richieste per associare i risultati.

```php
$posts = Post::with('comments')->get();
foreach ($posts as $post) {
    echo $post->comments->count();
}
```

`toArray()` e `toJson()` serializzano anche le relazioni **caricate**, quindi la forma può variare con la query e può esporre attributi non previsti; una Resource controlla l'output e `whenLoaded()` evita di provocare caricamenti durante la serializzazione. Precaricare senza criterio aumenta comunque dati trasferiti e memoria: misurare le query e la dimensione della risposta.

## Schema e migrazioni

### Migration, seeder e factory

Una **migration** è una modifica versionata dello schema: `up()` applica la modifica e `down()` descrive il rollback quando possibile. Lo schema builder (`Schema`, `Blueprint`) crea o altera tabelle e colonne senza scrivere SQL per ogni driver. I file in `database/migrations` hanno timestamp nel nome che stabilisce l'ordine di esecuzione.

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::create('posts', function (Blueprint $table): void {
    $table->id();
    $table->string('title');
    $table->boolean('published')->default(false);
    $table->timestamps();
});
```

Un **seeder** inserisce dati iniziali o di sviluppo tramite `run()`; `php artisan db:seed` avvia `DatabaseSeeder`. Una **factory** definisce attributi plausibili per test e seed: `make()` crea Model non salvati, `create()` li persiste. Tenerli separati dalle migration: il seed non è la definizione dello schema e i dati di test non devono diventare dati di produzione per errore.

### Evoluzione dello schema e rollback

`php artisan migrate` applica le migration pendenti e ne registra i batch; `migrate:status` mostra lo stato. `migrate:rollback` esegue `down()` sull'ultimo batch, che può includere più file; il rollback non garantisce il recupero di dati eliminati da una modifica distruttiva. Progettare cambi compatibili con codice vecchio e nuovo durante il rilascio, e provare avanti/indietro dove ha senso.

La migration cambia lo schema, mentre **deployment** coordina codice, processi e tempi di rilascio; il **backup** protegge i dati e richiede una procedura di ripristino distinta. Per indici, vincoli e operatività del database vedere [MySQL](../../topics/databases/17-mysql.md#operatività-ed-evoluzione).

## Consistenza e prestazioni

### Transazioni, errori e concorrenza

`DB::transaction()` esegue la closure passata sulla stessa connessione in una transazione: commit e restituzione del risultato della closure se termina, rollback e rilancio se lancia un'eccezione. Usarla quando più scritture devono riuscire insieme; una singola scrittura ordinaria non richiede automaticamente un wrapper. L'opzione `attempts` può ripetere la closure dopo un deadlock, quindi evitare effetti esterni non idempotenti al suo interno.

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function (): void {
    $post = Post::create(['title' => 'Nuovo', 'published' => false]);
    $post->comments()->create(['body' => 'Primo commento']);
});
```

Il codice assume che i due Model consentano il mass assignment dei campi mostrati e usino la stessa connessione. La transazione non sostituisce vincoli, lock o gestione dei conflitti; isolamento, deadlock e retry sono approfonditi in [MySQL](../../topics/databases/17-mysql.md#transazioni-e-concorrenza).

### Query profiling, indici e operazioni bulk

Il query builder usa binding dei **valori** per le query parametrizzate; PDO (PHP Data Objects) non può fare binding dei nomi di colonna, quindi ordinamenti o selezioni dinamiche devono usare una allowlist. Per SQL raw con valori esterni servono binding espliciti. `DB::listen()` osserva SQL, binding e durata delle query; `DB::whenQueryingForLongerThan()` segnala tempo cumulativo oltre una soglia. Per debug mirato `DB::enableQueryLog()` e `getQueryLog()` raccolgono le query sulla connessione, con costo di memoria. Profilare prima di ottimizzare e non registrare binding sensibili nei log.

Eloquent e query builder non creano indici automaticamente per ogni filtro: verificare piano e selettività nel [capitolo MySQL](../../topics/databases/17-mysql.md#indici-e-piani-di-esecuzione). Per molti record usare paginazione o elaborazione a chunk invece di caricare tutto in memoria.

Le operazioni bulk riducono query e idratazione, ma cambiano la semantica: `Post::where('published', false)->update(['published' => true])` aggiorna righe senza caricare i Model e non emette i loro eventi `saving`/`updated`; `DB::table('posts')->where('published', false)->update(['published' => true])` evita anche cast e mutator di Eloquent. Quando servono invarianti o side effect per ogni Model, aggiornare le istanze consapevolmente o spostare la regola in un confine esplicito, accettando il costo maggiore.
