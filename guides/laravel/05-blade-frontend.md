# Blade e frontend Laravel

Blade è il template engine incluso in Laravel: compila le view in PHP e genera HTML sul server. Form, componenti e asset completano la pagina; il browser la interpreta e gestisce le interazioni.

## Indice

- [Rendering Blade](#rendering-blade)
- [Form web e stato della richiesta](#form-web-e-stato-della-richiesta)
- [Asset e scelte frontend](#asset-e-scelte-frontend)

## Rendering Blade

### View, layout, direttive ed escaping

Le view `.blade.php` risiedono in `resources/views`. Un controller passa dati espliciti con `return view('posts.show', ['post' => $post]);`: Laravel renderizza HTML nella risposta, mentre `response()->json(...)` serializza dati per un client. La scelta della risposta dipende dal contratto della route, non dal model; vedere [controller e risposte](02-routing-requests-validation.md#controller-e-risposte-web-o-json).

Un layout espone sezioni con `@yield('content')`; la pagina lo estende con `@extends('layouts.app')` e riempie `@section('content')`. Le direttive `@if` e `@foreach` esprimono condizioni e iterazioni nel template, senza spostare query o regole di dominio nella view:

```blade
@extends('layouts.app')
@section('content')
    <h1>{{ $post->title }}</h1>
    @if ($post->published)
        <p>Pubblicato</p>
    @endif
@endsection
```

`{{ $value }}` applica escaping HTML, anche negli attributi; `{!! $value !!}` emette HTML raw e va riservato a contenuto fidato o sanitizzato per il contesto. L'escaping non sostituisce [validazione e autorizzazione](04-auth-security.md#sessioni-cookie-csrf-e-password).

### Componenti e slot

Un componente Blade incapsula markup riusabile e riceve dati tramite attributi; il contenuto interno diventa lo slot predefinito, mentre `<x-slot:...>` definisce slot nominati. Per esempio, supponendo un componente `alert` già definito:

```blade
<x-alert type="warning">
    <x-slot:title>Attenzione</x-slot:title>
    Controlla i dati inseriti.
</x-alert>
```

Un componente serve a riusare presentazione, non a nascondere query o autorizzazioni. Per frammenti semplici di template si può usare `@include`; gli slot sono utili quando la struttura contiene punti di inserimento variabili.

## Form web e stato della richiesta

### CSRF, error bag e old input

Nei form con effetti sullo stato sotto il middleware `web`, `@csrf` inserisce il campo del token anti-CSRF (Cross-Site Request Forgery); il controllo della richiesta è descritto in [sicurezza web](04-auth-security.md#sessioni-cookie-csrf-e-password). Dopo una validazione fallita di una richiesta web tradizionale, Laravel reindirizza alla pagina precedente e salva temporaneamente errori e input nella sessione. `old('title', $post->title)` ripopola il campo; `$errors` e `@error` leggono l'error bag condiviso con le view del gruppo `web`.

```blade
<form method="POST" action="{{ route('posts.update', $post) }}">
    @csrf
    @method('PATCH')
    <label for="title">Titolo</label>
    <input id="title" name="title" value="{{ old('title', $post->title) }}">
    @error('title') <p>{{ $message }}</p> @enderror
    <button type="submit">Salva</button>
</form>
```

Con più form nella stessa pagina, un error bag nominato separa i messaggi: `$request->validateWithBag('post', [...])` nel controller e `@error('title', 'post')` nella view. Le regole e i dati validati restano nel [controller o Form Request](02-routing-requests-validation.md#input-form-request-e-dati-validati); il feedback nel template non convalida l'input.

### Redirect, flash e metodi simulati

Dopo un'operazione riuscita, `return redirect()->route('posts.index')->with('status', 'Salvato');` evita un nuovo invio del form al refresh; `session('status')` legge il messaggio flash nella richiesta successiva. Per errori di validazione, Laravel esegue il redirect con errori e input flash automaticamente nel flusso web; `withInput()` serve quando si costruisce manualmente un redirect.

I form HTML inviano direttamente solo `GET` e `POST`: `@method('PATCH')` genera `_method` nascosto, così Laravel instrada il `POST` verso la route `PATCH`; non cambia il metodo trasmesso dal browser. Un client API invia il metodo HTTP reale e riceve tipicamente JSON/status (per validazione, il default Laravel è `422`), senza dipendere da redirect, sessione o error bag; vedere [status e contratto API](02-routing-requests-validation.md#eccezioni-404-e-status-di-validazione).

## Asset e scelte frontend

### Vite e asset

Vite è il bundler degli asset nello skeleton Laravel; il plugin Laravel e la direttiva `@vite(['resources/css/app.css', 'resources/js/app.js'])` collegano gli entry point alla view. In sviluppo la direttiva usa il server Vite con hot reload; dopo la build usa asset compilati e versionati. Il browser scarica ed esegue CSS e JavaScript, quindi il rendering Blade sul server non elimina il lavoro del client.

Le view Blade vengono compilate su richiesta quando manca la versione compilata o cambia il template. `php artisan view:cache` le precompila nel deploy; `view:clear` svuota la cache. Questa cache riguarda i template compilati, non la risposta HTML né gli asset Vite. Per semantica HTML e accessibilità vedere [HTML e Web](../../topics/web/01-html-web.md#accessibilit%C3%A0).

### Blade, SPA, Livewire e Inertia

| Scelta | Responsabilità e caso d'uso | Stato e limite |
| --- | --- | --- |
| Blade | Laravel genera pagine HTML sul server; adatto a interazioni semplici e navigazione tradizionale. | Incluso nel framework; aggiornamenti dinamici richiedono nuove richieste o JavaScript. |
| SPA separata | Il client JavaScript gestisce view e stato e chiama API Laravel. | Scelta architetturale, non funzionalità Laravel; richiede gestione esplicita del contratto API e dell'autenticazione. |
| Livewire | Componenti PHP/Blade aggiornano parti della UI tramite richieste al server; utile per interattività mantenendo la logica in PHP. | Pacchetto della community, incluso in uno starter kit ufficiale Laravel; comporta round trip e stato del componente da gestire. |
| Inertia | Route e controller Laravel forniscono page props a componenti React, Vue o Svelte, con navigazione SPA. | Integrazione esterna usata negli starter kit ufficiali; richiede un frontend JavaScript e non equivale a una API REST separata. |

La localizzazione usa `__('messages.welcome')` nelle view e file di lingua sotto `lang/` (generabili con `lang:publish`); la locale determina la traduzione, mentre `{{ }}` continua a fare escaping dell'output. Per aggiornare solo una parte di pagina, Blade offre `@fragment('name') ... @endfragment` e `view(...)->fragment('name')`: la risposta contiene quel frammento; il client lo inserisce nel DOM e il markup deve restare accessibile.
