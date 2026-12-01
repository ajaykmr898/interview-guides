# Bootstrap

Bootstrap è un toolkit di CSS (Cascading Style Sheets) per layout responsive, utility e componenti visivi, con plugin JavaScript opzionali per le interazioni. Fornisce convenzioni e stili pronti, ma non sostituisce semantica HTML, validazione dei dati o logica applicativa.

## Indice

- [Fondamenti e adozione](#fondamenti-e-adozione)
- [Layout responsive](#layout-responsive)
- [Componenti e interazioni](#componenti-e-interazioni)
- [Personalizzazione e qualità](#personalizzazione-e-qualità)

## Fondamenti e adozione

### Toolkit, Reboot e modalità di distribuzione

**Reboot** applica stili di base coerenti agli elementi HTML e modifica alcuni default del browser: va considerato quando Bootstrap entra in un progetto con CSS esistente. Classi come `.btn`, `.card` e `.form-control` compongono l'aspetto; il comportamento interattivo di modal, dropdown o navbar collassabile richiede anche il relativo plugin JavaScript.

| Distribuzione | Quando conviene | Limite |
| --- | --- | --- |
| File compilati tramite CDN (Content Delivery Network) | Prototipi e pagine senza pipeline di build | Include il CSS scelto per intero; personalizzazione tramite override |
| Pacchetto npm e build | Temi Sass, import selettivi e integrazione nel progetto | Richiede compilazione e gestione degli asset |

Il CSS può essere usato da solo per grid, utility e componenti statici. Aggiungere JavaScript solo per i componenti che lo richiedono; il file `bootstrap.bundle.min.js` include anche Popper, mentre `bootstrap.min.js` non lo include.

### Versioni e dipendenze JavaScript

Al 30 novembre 2026, [Bootstrap 5.3 è la linea stabile e Bootstrap 6 è in alpha](https://getbootstrap.com/docs/versions/). Gli esempi qui usano la v5.3. Rispetto alla v4, la v5 non richiede jQuery; dropdown, tooltip e popover usano Popper per il posizionamento. Se si importano plugin singolarmente, verificare le loro dipendenze e includere Popper dove richiesto.

## Layout responsive

### Container, grid e breakpoint

La **grid Bootstrap** usa Flexbox: un container contiene righe `.row`, che contengono colonne. Il default è una griglia a 12 colonne; `.col` distribuisce lo spazio disponibile, mentre `.col-6` occupa metà riga. I breakpoint sono *mobile-first* e basati su larghezza minima: `.col-md-6` vale da `md` (768 px nella configurazione standard v5.3) in su, non solo alla larghezza `md`.

```html
<div class="container">
  <div class="row g-3">
    <div class="col-12 col-md-6">Prima</div>
    <div class="col-12 col-md-6">Seconda</div>
  </div>
</div>
```

Su viewport stretti le colonne occupano tutta la riga; da `md` ne occupano metà. `.container` ha larghezza massima che cambia per breakpoint e padding laterale; `.container-fluid` resta larga al 100%. La grid Bootstrap è un sistema di classi basato su Flexbox, distinto dal modulo CSS Grid: per le differenze tra i due modelli vedere [CSS e SCSS](02-css-scss.md#flexbox-e-grid).

### Gutter e utility responsive

I *gutter* sono lo spazio tra colonne: `.g-3` regola entrambi gli assi, `.gx-3` quello orizzontale, `.gy-3` quello verticale; `.g-0` li elimina. Bootstrap usa padding nelle colonne e margini negativi nelle righe, quindi gutter personalizzati troppo ampi possono causare overflow se il container non li compensa.

Le utility applicano regole mirate senza creare un componente: `.p-3` aggiunge padding, `.mb-2` margine inferiore, `.d-flex` abilita Flexbox, `.justify-content-between` distribuisce gli elementi, `.text-center` allinea il testo. Varianti come `.d-none .d-md-block` nascondono sotto `md` e mostrano da `md` in poi; verificare l'effetto sul contenuto accessibile, non usare `display: none` per occultare solo visivamente informazioni necessarie. Per media query e responsive design in generale vedere [CSS e SCSS](02-css-scss.md#responsive-design).

## Componenti e interazioni

### Componenti CSS e form

`.btn` con `.btn-primary`, `.card` e i controlli `.form-control` forniscono stile, non una logica applicativa. La navbar può essere statica, ma il menu collassabile ha bisogno del plugin Collapse; una modal ha bisogno del plugin Modal e di markup coerente con la documentazione. Scegliere l'elemento HTML in base all'azione: un link naviga, un pulsante esegue un'azione.

Per i form, Bootstrap fornisce controlli e feedback visivi. `.was-validated`, aggiunta dall'app dopo un tentativo di invio, attiva gli stili collegati alla constraint validation del browser; `.is-invalid` marca direttamente un campo, per esempio dopo una risposta del server. Queste classi non validano da sole i dati: la validazione server resta necessaria e gli errori devono essere comunicati anche come testo. Le [regole HTML dei form](01-html-web.md#form-e-validazione) restano la base.

```html
<label for="email" class="form-label">Email</label>
<input id="email" name="email" type="email" class="form-control is-invalid"
       aria-invalid="true" aria-describedby="email-error" required>
<div id="email-error" class="invalid-feedback">Inserisci un indirizzo valido.</div>
```

L'esempio rappresenta un errore già rilevato: rimuovere `.is-invalid` e aggiornare `aria-invalid` e il messaggio quando lo stato cambia. Gli stili di validazione client e i tooltip personalizzati di Bootstrap 5.3 non sono pienamente esposti alle tecnologie assistive; preferire la validazione nativa o un feedback server accessibile.

### Plugin JavaScript, data attributes e Popper

La maggior parte dei plugin si può attivare con attributi `data-bs-*` senza scrivere JavaScript applicativo. Con il plugin Modal caricato, `data-bs-toggle` e `data-bs-target` collegano il pulsante alla modal:

```html
<button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#info">Info</button>
<div class="modal fade" id="info" tabindex="-1" aria-labelledby="info-title">
  <div class="modal-dialog"><div class="modal-content">
    <div class="modal-header">
      <h2 class="modal-title fs-5" id="info-title">Info</h2>
      <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Chiudi"></button>
    </div>
    <div class="modal-body">Contenuto</div>
  </div></div>
</div>
```

In alternativa l'API JavaScript crea o recupera un'istanza del plugin per lo stesso elemento e ne chiama i metodi:

```js
const element = document.getElementById("info");
const modal = bootstrap.Modal.getOrCreateInstance(element);
element.addEventListener("shown.bs.modal", () => console.log("Aperta"), { once: true });
modal.show();
```

`getOrCreateInstance()` restituisce l'istanza della modal per l'elemento esistente. `show()` avvia la transizione e ritorna prima che finisca: l'evento `shown.bs.modal` segnala il completamento, mentre `show.bs.modal` segnala l'inizio. Un'istanza creata via API va eliminata con `dispose()` quando il componente viene rimosso; gli eventi applicativi persistenti richiedono anche la propria pulizia. Popper serve a posizionare dropdown, tooltip e popover, non le modal.

## Personalizzazione e qualità

### Sass, CSS custom properties, color modes e utility API

Con i sorgenti Sass (Syntactically Awesome Style Sheets), variabili e mappe cambiano classi, palette e breakpoint **durante la compilazione**. Le CSS custom properties `--bs-*` presenti nel CSS compilato consentono override **a runtime** nei punti in cui i componenti le usano; non rigenerano le classi della grid né cambiano i breakpoint delle media query. Scegliere override locali prima di aumentare la specificità globale; molte utility Bootstrap usano `!important`, quindi ordine e specificità degli stili vanno verificati.

Bootstrap 5.3 usa `data-bs-theme="dark"` su un elemento o su `<html>` per applicare il color mode scuro alla sua area. Non include un selettore di tema automatico per l'applicazione: la scelta dell'utente o l'eventuale sincronizzazione con il sistema sono responsabilità del progetto. Per generare nuove famiglie di utility o varianti responsive, la **Utility API** usa mappe Sass e richiede una nuova build; per un singolo valore locale può bastare una custom property o una regola CSS.

### Accessibilità, bundle e migrazione

I componenti generici richiedono nomi accessibili, markup corretto, focus e uso da tastiera; attributi ARIA (Accessible Rich Internet Applications) non riparano una semantica errata. Verificare anche il contrasto delle combinazioni di colori: la palette predefinita non garantisce tutte le soglie. Per i principi generali vedere [HTML e Web](01-html-web.md#accessibilità).

Per ridurre il bundle, includere solo i moduli Sass e i plugin JavaScript usati, rispettando le loro dipendenze; misurare anche il CSS inutilizzato dopo la build. Nel passaggio v4→v5 cambiano tra l'altro la dipendenza da jQuery e gli attributi dei plugin da `data-*` a `data-bs-*`: copiare markup v4 in una pagina v5 può lasciare interazioni inattive. Il bundling generico è trattato in [Build tools](../node-tooling/09-build-tools.md#bundling-e-code-splitting).

### Integrazione nei framework a componenti

In Angular o React il framework gestisce il ciclo di vita del Document Object Model (DOM); un plugin Bootstrap imperativo modifica elementi già renderizzati. Inizializzarlo quando l'elemento esiste, chiamare `dispose()` alla rimozione e non far gestire lo stesso stato a due sistemi indipendenti. Dove possibile usare classi CSS e stato del framework; se serve un plugin, verificare che l'integrazione non duplichi gestione di focus, eventi o markup. Le scelte specifiche restano nelle guide [Angular](../../guides/angular/README.md) e [React](../../guides/react/README.md).
