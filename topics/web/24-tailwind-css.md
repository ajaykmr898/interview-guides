# Tailwind CSS

Tailwind CSS è un framework *utility-first*: combina classi CSS (Cascading Style Sheets) a scopo singolo nel markup e genera il CSS necessario dalle classi rilevate nelle sorgenti. Non fornisce di base componenti interattivi né richiede JavaScript nel browser per usare il CSS compilato.

## Indice

- [Fondamenti e setup](#fondamenti-e-setup)
- [Composizione delle utility](#composizione-delle-utility)
- [Tema e CSS personalizzato](#tema-e-css-personalizzato)
- [Produzione e migrazione](#produzione-e-migrazione)

## Fondamenti e setup

### Utility-first, Preflight e CSS generato

Classi come `flex`, `gap-4`, `p-4`, `text-lg` e `bg-sky-600` esprimono proprietà mirate; la loro composizione descrive l'aspetto di un elemento senza creare una classe CSS per ogni componente. A differenza degli stili inline, possono usare varianti per breakpoint e stati e valori coerenti con il tema. Il compilatore produce un foglio statico dalle classi che trova: non valuta la logica dell'app durante l'esecuzione.

**Preflight** è l'insieme di stili base incluso nell'import standard. Riduce differenze tra browser, ma azzera anche margini e stili predefiniti di heading e liste: in un'app con CSS o librerie esistenti, controllare gli effetti del reset prima di aggiungere nuovi override. La semantica degli elementi resta definita dall'HTML (HyperText Markup Language), anche se il loro aspetto predefinito cambia.

### Installazione e integrazione nel build

Nella v4 si importa Tailwind dal CSS con `@import "tailwindcss";`. Vite usa il plugin `@tailwindcss/vite`, PostCSS usa `@tailwindcss/postcss`, mentre la CLI (Command-Line Interface) è nel pacchetto `@tailwindcss/cli`: il processo di build scansiona le sorgenti e scrive il CSS da servire. Il Play CDN (Content Delivery Network) compila nel browser ed è destinato alle prove, non alla produzione; per il bundling in generale vedere [Build tools](../node-tooling/09-build-tools.md#bundling-e-code-splitting).

```css
/* CSS di ingresso elaborato da Tailwind v4 */
@import "tailwindcss";
```

Il CSS finale deve essere incluso nella pagina o caricato dal framework. Tailwind non aggiunge gestione di stato, menu o modal: per quelle interazioni serve codice applicativo o un'altra libreria.

## Composizione delle utility

### Layout, spaziatura, tipografia e valori arbitrari

Le utility di layout (`grid`, `flex`, `grid-cols-2`), spaziatura (`gap-4`, `px-4`), tipografia (`text-lg`, `font-semibold`) e colore (`bg-sky-600`) sono componibili nello stesso attributo `class`. Il significato di Flexbox, Grid e cascade rimane quello del [CSS](02-css-scss.md#flexbox-e-grid); Tailwind fornisce nomi di classe per generare quelle dichiarazioni.

```html
<article class="grid gap-4 rounded-lg bg-white p-4 shadow-sm">
  <h2 class="text-lg font-semibold">Riepilogo</h2>
  <p class="text-gray-700">Dati aggiornati.</p>
</article>
```

Un valore arbitrario come `w-[37px]` genera una classe con quel valore anche se non è nel tema: utile per un caso isolato, ma ripeterlo disperde i design token. Se il valore arriva solo a runtime da dati o preferenze, uno stile inline o una CSS custom property può essere più appropriato; le utility offrono in cambio varianti e vincoli condivisi che uno stile inline da solo non offre.

### Breakpoint e varianti di stato

Una classe senza prefisso vale a tutte le larghezze; `sm:` e `md:` aggiungono regole da una larghezza minima in su (*mobile-first*), non indicano «solo su schermi piccoli/medi». Nella configurazione standard v4 `sm` parte da `40rem` e `md` da `48rem`; i valori possono essere ridefiniti nel tema.

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-2">
  <div>Prima</div><div>Seconda</div>
</div>
<button type="button" class="bg-sky-600 px-4 py-2 text-white hover:bg-sky-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sky-700 disabled:opacity-50">
  Salva
</button>
```

Le *varianti* applicano la stessa utility solo quando una condizione è vera: `hover:` per hover su dispositivi che lo supportano, `focus:` per qualsiasi focus, `focus-visible:` quando il browser indica un focus da mostrare, `disabled:` per lo stato disabilitato. `group-*` legge lo stato di un antenato marcato `group` (per esempio `group-hover:`); `peer-*` quello di un fratello **precedente** marcato `peer` (per esempio `peer-invalid:`). `aria-*` (Accessible Rich Internet Applications) e `data-*` reagiscono ad attributi già presenti: cambiano lo stile, non aggiornano da sole lo stato o gli attributi di accessibilità. Per le media query sottostanti vedere [Responsive design](02-css-scss.md#responsive-design).

## Tema e CSS personalizzato

### Design token, @theme e dark mode

I *design token* sono valori condivisi di colori, spaziatura e tipografia. In v4 `@theme` definisce theme variables CSS con nomi che Tailwind interpreta per generare utility e varianti; una normale custom property in `:root` conserva il valore a runtime, ma **non** crea una nuova utility. Per esempio `--color-brand-600` abilita `bg-brand-600` quando la classe è rilevata nelle sorgenti.

```css
@import "tailwindcss";
@theme {
  --color-brand-600: #135e75;
}
```

La variante `dark:` usa per default la preferenza di sistema `prefers-color-scheme`. Per un selettore manuale si ridefinisce con `@custom-variant dark` e si gestisce nell'app la scelta dell'utente; la classe `dark:` da sola non crea un interruttore né salva la preferenza. Questo è diverso dal `data-bs-theme` di [Bootstrap](23-bootstrap.md#personalizzazione-e-qualità).

### @utility, @apply e cascade

Usare CSS ordinario quando una regola non è esprimibile chiaramente con utility. `@utility` registra una nuova utility che può ricevere varianti; `@layer components` ospita classi riusabili che le utility possono sovrascrivere. `@apply` inserisce dichiarazioni di utility esistenti in una regola CSS, utile per markup di terze parti non controllabile direttamente: non è necessario per ogni componente.

```css
@utility content-auto { content-visibility: auto; }
@layer components {
  .chip { @apply rounded-full bg-sky-100 px-2 py-1 text-sm; }
}
```

Le regole personalizzate partecipano alla cascade e all'ordine dei layer: se un override non funziona, controllare prima layer e specificità invece di aggiungere `!important`. La [cascade CSS](02-css-scss.md#cascade-specificità-ed-ereditarietà) è spiegata nel capitolo generale.

## Produzione e migrazione

### Scansione delle sorgenti e classi dinamiche

Tailwind tratta le sorgenti come testo: riconosce nomi di classi **completi**, non esegue il codice né ricostruisce stringhe interpolate. `bg-${color}-600` non garantisce la generazione delle classi finali; una mappa con valori letterali come `"bg-green-600"` e `"bg-red-600"` sì. Questo è un vincolo della build, distinto dalla scelta dinamica della classe a runtime.

La v4 rileva automaticamente le sorgenti, ma ignora normalmente percorsi come `node_modules`, file esclusi da `.gitignore` e CSS. `@source` aggiunge esplicitamente sorgenti escluse, per esempio una libreria di interfaccia in una dipendenza; `@source inline("bg-red-600")` forza la generazione di una classe anche senza un token in un file scansionato. Usarli per casi mirati, non per compensare sistematicamente classi costruite per concatenazione. In monorepo controllare anche la directory di partenza della scansione.

### Accessibilità, manutenzione e confronto con Bootstrap

Tailwind produce stili, non semantica o comportamento: nomi accessibili, navigazione da tastiera, focus, contrasto e messaggi d'errore spettano all'app. Preflight non rende automaticamente accessibili i componenti; verificare anche la preferenza di movimento ridotto quando si usano animazioni. Per i criteri generali vedere [HTML e Web](01-html-web.md#accessibilità).

| Scelta | Tailwind CSS | Bootstrap |
| --- | --- | --- |
| Punto di partenza | Utility da comporre per un design proprio | Componenti visivi e utility già definiti |
| Interazioni | Nessun plugin incluso nel CSS | Plugin JavaScript per componenti come modal e dropdown |
| Trade-off | Più classi nel markup; riuso tramite componenti o CSS mirato | Stili pronti; personalizzazione e CSS inutilizzato da gestire |

Una build genera le utility rilevate, ma include anche gli stili base e le variabili necessarie: misurare il CSS prodotto e verificare che classi usate nei template esterni non manchino. Estrarre componenti quando un pattern di markup si ripete; per il modello di [Bootstrap](23-bootstrap.md#fondamenti-e-adozione) vedere il capitolo dedicato.

### Migrazione da v3 e compatibilità

In v3 erano comuni `tailwind.config.js`, direttive `@tailwind` e un plugin PostCSS fornito da `tailwindcss`. La v4 usa configurazione principalmente nel CSS con `@theme` e `@import "tailwindcss"`; PostCSS e CLI hanno pacchetti separati. Un file di configurazione JavaScript legacy si può caricare con `@config`, ma non viene rilevato automaticamente e opzioni come `safelist` non sono supportate: usare `@source inline()` quando serve una lista esplicita. `@custom-variant` definisce una variante riutilizzabile per condizioni non già coperte.

La v4 richiede browser moderni (Chrome 111+, Safari 16.4+, Firefox 128+) e non è progettata per essere combinata con preprocessori come Sass (Syntactically Awesome Style Sheets). Se occorrono browser più vecchi, valutare v3.4; in una migrazione reale controllare anche utility rinominate, Preflight e differenze delle varianti. Le regole generiche di Sass restano in [CSS e SCSS](02-css-scss.md#scss-e-organizzazione-degli-stili).
