# Routing, richieste e validazione Symfony

Il routing Symfony associa una richiesta HTTP (Hypertext Transfer Protocol) a un controller; HttpFoundation rappresenta input e risposta, mentre Validator e Serializer, quando installati, controllano i dati e le loro rappresentazioni. Il riferimento è Symfony 8.2; la semantica generale di metodi e status è in [API RESTful](../../topics/api/16-restful-apis.md#contratto-http-delle-risorse).

## Indice

- [Routing e controller](#routing-e-controller)
- [Input, Validator e Serializer](#input-validator-e-serializer)
- [Risposte, errori e pipeline HTTP](#risposte-errori-e-pipeline-http)

## Routing e controller

### Attributi Route, parametri e URL

Una **route** collega path, metodo e altri requisiti a un controller. Gli attributi `#[Route]` sono disponibili nello skeleton con Flex; configurazioni YAML o PHP offrono le stesse capacità. Il parametro `{slug}` diventa l'argomento del controller; `methods` limita i metodi accettati:

```php
<?php
namespace App\Controller;

use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Attribute\Route;

final class ArticleController
{
    #[Route('/articles/{slug}', name: 'article_show', methods: ['GET'])]
    public function show(string $slug): JsonResponse
    {
        return new JsonResponse(['slug' => $slug]);
    }
}
```

La route non verifica da sola che lo slug esista nel database: un requisito regex filtra la forma del parametro durante il match, mentre la ricerca della risorsa e il `404` relativo restano applicativi. Un path senza route corrispondente produce `404`; un metodo non consentito per un path riconosciuto produce `405`. `UrlGeneratorInterface::generate('article_show', ['slug' => 'intro'])` restituisce un path come `/articles/intro` senza prefissi applicativi; un nome di route assente o un parametro obbligatorio mancante fa fallire la generazione. Per i metodi e gli status HTTP vedere il [contratto generale](../../topics/api/16-restful-apis.md#status-code-e-header-di-risposta).

### HttpFoundation Request e Response

`Request` raccoglie path, metodo, header, query, form, file e body senza rendere affidabile l'input. Nel controller può essere iniettata come argomento; `$request->attributes` contiene anche parametri della route. Le fonti non sono intercambiabili:

| Accesso | Dato e limite |
| --- | --- |
| `$request->query->get('page')` | Parametro della query; per valori array usare `all('page')`, non `get()`. |
| `$request->request->get('title')` | Dato di form; non decodifica automaticamente il JSON del body. |
| `$request->toArray()` | Decodifica un body JSON in array; body vuoto, JSON malformato o valore non array causano `JsonException` di HttpFoundation. |
| `$request->getPayload()` | Restituisce un `InputBag` da form o JSON; il body JSON invalido può causare `JsonException`. |

`Response` contiene body, status e header; `JsonResponse` codifica dati PHP come JSON (JavaScript Object Notation), imposta `Content-Type: application/json` e restituisce un oggetto `Response`. Passare a `JsonResponse` una stringa già serializzata la codificherebbe di nuovo: per JSON già pronto usare `JsonResponse::fromJsonString()`. La selezione della route e la costruzione della risposta avvengono nella pipeline descritta in [bootstrap e HttpKernel](01-bootstrap-container-configuration.md#applicazione-e-ciclo-della-richiesta).

## Input, Validator e Serializer

### DTO, constraint e dati validati

Un **DTO (Data Transfer Object)** descrive l'input ammesso senza esporre direttamente un'entity di persistenza. Le **constraint** del Validator dichiarano condizioni; `ValidatorInterface::validate($dto)` restituisce una `ConstraintViolationListInterface`, vuota se valida, e non sceglie uno status HTTP. Esempio di forma grezza: `mixed` consente di segnalare un tipo errato tramite Validator prima di assegnarlo a una proprietà tipizzata.

```php
<?php
namespace App\Dto;

use Symfony\Component\Validator\Constraints as Assert;

final class CreateArticleInput
{
    #[Assert\NotBlank]
    #[Assert\Type('string')]
    public mixed $title = null;
}
```

Al confine della richiesta, decodificare il body, controllare che abbia la struttura attesa, copiare solo i campi ammessi nel DTO e normalizzare il titolo con `trim()` **solo dopo** aver verificato che sia una stringa. Poi validare e trasformare le violazioni in una risposta coerente col contratto. `NotBlank` da solo non sostituisce il trim, e una proprietà `string` assegnata prima di controllare l'input può generare `TypeError` invece di un errore di validazione. La validazione della forma non autorizza l'utente ad agire su una risorsa: il confine dei permessi è in [sicurezza Symfony](04-security-authentication.md#autorizzazione).

`#[MapRequestPayload]` può usare Serializer e Validator per costruire e validare automaticamente un DTO. In Symfony 8.2 le violazioni producono `422` per default; `validationFailedStatusCode: Response::HTTP_BAD_REQUEST` permette `400` quando richiesto dal contratto. Per ottenere errori in JSON dichiarare la route con `format: 'json'`. Controllare separatamente body malformati, formato non supportato e regole applicative: un DTO mappato non rende l'input attendibile né garantisce che i campi sconosciuti siano rifiutati.

### Normalizzazione e rappresentazioni JSON

Il **Serializer** converte oggetti in dati (`normalize()`), dati in oggetti (`denormalize()`), oppure oggetti in stringhe codificate (`serialize()`) e viceversa (`deserialize()`). La normalizzazione non applica automaticamente le constraint del Validator. Gli attributi `#[Groups]` e il contesto `groups` selezionano le proprietà esposte: senza una selezione esplicita, proprietà aggiunte a un oggetto potrebbero entrare nella risposta. Per un contratto API piccolo, costruire un array di output esplicito può essere più chiaro di serializzare un'intera entity.

La denormalizzazione può ignorare campi non mappati per default: se il contratto deve rifiutarli, configurare il contesto del Serializer e testare il comportamento. I gruppi di serializzazione controllano la rappresentazione, non sostituiscono l'autorizzazione. Per il confine fra entity e dato persistito vedere [Doctrine](03-doctrine-database.md#doctrine-orm-e-dbal); per media type e JSON vedere [API RESTful](../../topics/api/16-restful-apis.md#rappresentazioni-errori-e-collezioni).

## Risposte, errori e pipeline HTTP

### Status, eccezioni e risposte API

Il controller restituisce una `Response` con status e body intenzionali: `JsonResponse` usa `200` per default; per creazione e cancellazione si possono usare `Response::HTTP_CREATED` (`201`) e `Response::HTTP_NO_CONTENT` (`204`, senza body). Un `NotFoundHttpException` (per esempio tramite `createNotFoundException()` in `AbstractController`) diventa `404`; l'assenza di una route è un altro caso di `404`. Eccezioni inattese non sono errori di input: il gestore Symfony le rende come `5xx`, con dettagli di debug nascosti in produzione; il logging va configurato nel deployment.

Per un'API JSON, mappare esplicitamente JSON non valido e violazioni a `400` se questo è il contratto, e mantenere la stessa forma d'errore anche per `404` e `5xx` se richiesta. `Request::toArray()` può lanciare `Symfony\Component\HttpFoundation\Exception\JsonException`: senza gestione applicativa non va presunto che produca il JSON e lo status desiderati. `#[MapRequestPayload]` ha invece il proprio default `422` per le violazioni; il formato della route determina se la risposta d'errore è JSON o HTML. Per i significati generali degli status vedere [errori HTTP](../../topics/api/16-restful-apis.md#rappresentazioni-errori-e-collezioni).

### Listener, subscriber e sub-request

Un **listener** reagisce a un evento; un **subscriber** dichiara staticamente gli eventi cui si iscrive. In `kernel.request` può interrompere il flusso fornendo una risposta; in `kernel.exception` può convertire un'eccezione in una risposta. La priorità più alta viene eseguita prima: modificare la priorità senza conoscere i listener del framework può cambiare sicurezza o rendering degli errori. Per il normale percorso `Request → Response` vedere [eventi del kernel](01-bootstrap-container-configuration.md#request-response-ed-eventi-del-kernel).

Una **sub-request** è una richiesta interna gestita dallo stesso Kernel, con propri eventi e un `RequestStack` che distingue richiesta corrente e principale. Prima di scrivere un listener, verificare se deve agire anche sulle sub-request; un **argument resolver** personalizzato serve solo quando le regole standard non sanno costruire un parametro del controller. Queste estensioni aumentano l'accoppiamento alla pipeline e richiedono test sull'ordine degli eventi.
