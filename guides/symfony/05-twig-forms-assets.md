# Twig, form e asset Symfony

Twig è il template engine usato da Symfony per produrre HTML (HyperText Markup Language) sul server; Form, AssetMapper e i pacchetti Symfony UX aggiungono rispettivamente gestione dei form, asset e interattività. Sono integrazioni installabili, non funzionalità obbligatorie del kernel. Il riferimento è Symfony 8.2.

## Indice

- [Rendering Twig](#rendering-twig)
- [Form web](#form-web)
- [Asset e interattività](#asset-e-interattività)

## Rendering Twig

### Template, inheritance e componenti

Il controller sceglie una **view** e le passa dati espliciti: `AbstractController::render('article/show.html.twig', ['article' => $article])` restituisce una `Response` HTML. Il template formatta la rappresentazione, mentre caricamento dati e regole applicative restano nel controller o nei service. Per una risposta JSON (JavaScript Object Notation) usare il [confine HTTP](02-routing-requests-validation.md#risposte-errori-e-pipeline-http), non un template Twig.

L'**inheritance** (`extends` e blocchi) riusa il layout di pagina; `include()` riusa un frammento e può ricevere variabili esplicite. Per elementi riutilizzabili con prop e logica di presentazione, il pacchetto opzionale **Symfony UX Twig Component** associa un template a una classe facoltativa; non serve creare un componente per ogni `include`.

```twig
{% extends 'base.html.twig' %}
{% block body %}
    <h1>{{ article.title }}</h1>
    {{ include('article/_meta.html.twig', {article: article}) }}
{% endblock %}
```

`include()` eredita per default il contesto del chiamante: passare solo i dati necessari, o usare `with_context: false`, quando il frammento deve avere dipendenze chiare.

### Escaping e dati del controller

Twig applica **escaping HTML automatico** a `{{ value }}` per impedire che testo non attendibile diventi markup eseguibile. `|raw` lo disattiva: usarlo solo per contenuto affidabile o sanitizzato. L'escaping HTML non basta per valori inseriti in JavaScript, CSS (Cascading Style Sheets) o altri contesti; per i rischi di cross-site scripting (XSS) vedi [sicurezza Symfony](04-security-authentication.md#password-csrf-e-escaping-twig).

Passare al template solo i dati utili alla pagina, evitando di esporre proprietà sensibili di entity. Twig può mostrare o nascondere controlli in base ai permessi, ma l'autorizzazione va verificata anche nell'azione server: nascondere un pulsante non protegge la route.

## Form web

### Form component, mapping e validazione

Il **Form component** opzionale costruisce campi da un form type, rende i widget tramite il bridge Twig e mappa i valori inviati su un oggetto o data transfer object (DTO). `handleRequest($request)` riconosce la submission e applica trasformazioni/mapping; `isSubmitted()` indica se il form è stato inviato, `isValid()` esegue la validazione dopo la submission e restituisce un booleano. Un `required` HTML è solo un suggerimento al browser: i constraint del Validator restano necessari sul server. I campi con `mapped: false` non modificano l'oggetto.

Nel controller, supponendo `$task` già caricata e gestita da Doctrine, `TaskType` configurato e route `task_index` esistente:

```php
$form = $this->createForm(TaskType::class, $task);
$form->handleRequest($request);
if ($form->isSubmitted() && $form->isValid()) {
    $entityManager->flush();
    $this->addFlash('success', 'Attività salvata');
    return $this->redirectToRoute('task_index');
}
return $this->render('task/edit.html.twig', ['form' => $form]);
```

La `Response` dopo un submit valido è un redirect, evitando il reinvio del form al refresh. Se non inviato o invalido, il controller rende il form con valori ed errori; passando l'oggetto form a `render()`, Symfony imposta `422` per una submission invalida. Legare direttamente un'entity al form può modificarla prima del salvataggio: usare un DTO quando input, permessi e modello persistito richiedono confini diversi. Per la [validazione di DTO e API](02-routing-requests-validation.md#input-validator-e-serializer) vedi il capitolo richieste.

### CSRF, errori e redirect

Con il supporto **CSRF (Cross-Site Request Forgery)** installato e abilitato, i form Symfony inseriscono e verificano un token nascosto; un token mancante o non valido rende il form invalido. `form_row()` rende widget, label ed errori del campo; `form_end()` rende anche i campi rimasti, incluso il token. Per form HTML scritti a mano e login configurare/verificare la protezione separatamente, come in [sicurezza Symfony](04-security-authentication.md#password-csrf-e-escaping-twig).

```twig
{{ form_start(form) }}
{{ form_row(form.title) }}
<button type="submit">Salva</button>
{{ form_end(form) }}
```

Il redirect dopo una scrittura valida segue il pattern Post/Redirect/Get; un **flash message** vive nella sessione fino alla lettura nella richiesta successiva. In caso di errore, mostrare gli errori sul form senza salvare né redirigere: il dato inserito resta visibile. L'azione del form usa `POST` per default; i browser inviano form HTML con `GET` o `POST`. Per `PUT`, `PATCH` e `DELETE`, Symfony genera `_method`, ma il server deve avere `http_method_override` abilitato. Questo flusso web non determina la semantica di un'API JSON: vedi [contratti HTTP](../../topics/api/16-restful-apis.md#contratto-http-delle-risorse).

## Asset e interattività

### AssetMapper, Reprise ed Encore

Gli **asset** sono file CSS, JavaScript e immagini serviti al browser. I tre strumenti ufficiali hanno costi diversi; la scelta riguarda compilazione e dipendenze frontend, non il rendering Twig:

| Opzione | Uso e trade-off |
| --- | --- |
| **AssetMapper + importmap** | Scelta consigliata per nuovi progetti web Symfony: mappa asset versionati e moduli JavaScript senza bundler Node. `{{ importmap('app') }}` inserisce import map e script; `asset-map:compile` prepara gli asset per il deploy. Non compila da solo sintassi che il browser non esegue, come componenti Vue a file singolo. |
| **Symfony Reprise** | Integrazione ufficiale con Vite o Rsbuild: richiede Node e una build, utile per Sass/PostCSS, TypeScript e trasformazioni di framework frontend. Genera manifest ed entrypoint per Twig e integra Stimulus/UX. |
| **Webpack Encore** | Integrazione ufficiale storica con Webpack, ancora utilizzabile in progetti esistenti ma in **low-maintenance mode** (correzioni e sicurezza). Per un nuovo progetto con bundler, preferire Reprise salvo vincoli del progetto. |

AssetMapper non richiede una build JavaScript durante lo sviluppo; nel deployment si esegue normalmente `php bin/console asset-map:compile` per preparare i file pubblici e i manifest. Reprise ed Encore richiedono anche una pipeline Node/build; gli output compilati devono essere disponibili al server. Verificare la compatibilità dei pacchetti e il costo operativo prima di cambiare strumento.

### Symfony UX, Stimulus, Turbo e traduzioni

**Stimulus** e **Turbo** sono librerie browser integrate tramite bundle opzionali Symfony UX. Stimulus aggiunge comportamento JavaScript a elementi HTML tramite controller e attributi `data-*`; Turbo, tramite `symfony/ux-turbo`, aggiorna navigazione e porzioni della pagina con HTML restituito dal server: Drive sostituisce la pagina, Frames una sezione, Streams elementi mirati. È utile per interattività progressiva mantenendo controller e template sul server; comporta comunque JavaScript, risposte HTML coerenti e test del comportamento nel browser. Un frontend separato resta una scelta quando servono stato e interazione client più complessi.

Per la **localizzazione**, il componente Translation opzionale legge messaggi da cataloghi per locale; in Twig `{{ 'save'|trans }}` traduce la chiave secondo il locale della richiesta e usa i fallback configurati se manca la traduzione. Se nessun catalogo contiene la chiave, resta il testo originale. `_locale` nella route può selezionare la lingua. Verificare anche formati di date/numeri e testi degli errori, non solo etichette statiche.

Per riusare markup nella pagina, basta `include()`; se un endpoint deve restituire solo un blocco Twig, `AbstractController::renderBlock()` produce una `Response` con quel contenuto. Usare una sub-request solo se serve eseguire un controller separato, oppure un Turbo Frame se il browser deve richiedere e aggiornare autonomamente una sezione. L'integrazione `render_hinclude()` è deprecata in Symfony 8.2: evitare nuovi usi. Semantica dei form e [accessibilità](../../topics/web/01-html-web.md#accessibilità) restano responsabilità della UI, anche con componenti o aggiornamenti parziali.
