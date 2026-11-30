# Piano editoriale — web

Requisiti specifici dei capitoli di questa directory. Per le regole editoriali comuni e i criteri di accettazione, seguire [AGENTS.md](../../AGENTS.md).

## `01-html-web.md` — HTML e Web Platform

**Da coprire:**
- Struttura documento: `<!DOCTYPE html>`, `html`, `head`, `body`, `lang`, charset, viewport; HTML vs HTML5.
- Tag, elementi, attributi; block/inline come concetti di rendering; elementi semantici vs generici.
- Semantica: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`; headings e gerarchia.
- Form: `form`, `label`, `input`, `select`, `textarea`, `button`; `name`, `value`, `type`, `autocomplete`, `required`, `pattern`; constraint validation; `GET` vs `POST`.
- Accessibility: WCAG, semantic HTML, ARIA, keyboard navigation, focus, `alt`, accessibilità dei form e messaggi d'errore.
- SEO e metadati: `title`, `meta description`, canonical, robots, Open Graph, structured data a livello introduttivo.
- DOM, BOM, CSSOM, render tree; parsing, reflow/layout, paint, compositing; script `defer` vs `async` vs module.
- Browser APIs: Fetch, Web Storage, Cookies, History, URL, Intersection/Mutation/ResizeObserver (definizioni brevi).
- HTTP/HTTPS: richiesta/risposta, metodi, status code, headers, caching, ETag, TLS, DNS, HTTP/2 e HTTP/3 (overview).
- Same-origin policy, CORS/preflight, XSS, CSRF, CSP; differenza authentication vs authorization.

**Confronti/snippet:** `section` vs `div`, `button` vs link, `async` vs `defer`, cookie vs localStorage vs sessionStorage; esempio di HTML semantico e form accessibile.

**Confine:** DOM manipulation e JavaScript event handling approfonditi nel capitolo JavaScript su asincronia e DOM.

## `02-css-scss.md` — CSS e SCSS

**Da coprire:**
- Cascade, specificity, inheritance, origin/layers, selettori, pseudo-classi, pseudo-elementi.
- Box model e `box-sizing`, display modes, unità `px`, `rem`, `em`, `%`, `vh`, `dvh`, ecc.
- Positioning: static, relative, absolute, fixed, sticky; containing block, `z-index` e stacking context.
- Flexbox: main/cross axis, align/justify, grow/shrink/basis; Grid: tracks, `fr`, areas, `minmax`, `auto-fit`.
- Responsive design, mobile-first, media queries, container queries; overflow, aspect ratio, immagini responsive.
- CSS variables/custom properties; `calc()`, `clamp()`, `min()`, `max()`; logical properties.
- Modern CSS: nesting, `@layer`, `:is()`, `:where()`, `:has()`; transforms, transitions, animations, View Transitions (overview).
- SCSS: variabili, nesting, mixin, funzioni, moduli `@use`/`@forward`; differenza SCSS vs CSS moderno.
- Organizzazione CSS: BEM, utility-first, design tokens; performance, maintainability e accessibility (`prefers-reduced-motion`).

**Confronti/snippet:** Flexbox vs Grid, `em` vs `rem`, `visibility:hidden` vs `display:none`, CSS custom properties vs SCSS variables.

**Confine:** ViewEncapsulation, `:host`, `::ng-deep` e component styling nel capitolo Angular su direttive e styling dei componenti.

## `22-pwa.md` — Progressive Web App (PWA)

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Modello progressivo:** definire Progressive Web App (PWA), progressive enhancement e differenza tra sito installabile, esperienza offline e Single-Page Application (SPA); installazione e service worker sono capacità distinte, non requisiti equivalenti.
- **P0 — Manifest e installazione:** collegamento del web app manifest, `name`/`short_name`, icone, `start_url`, `scope` e `display`; condizioni di installabilità, contesto sicuro HTTPS e differenze di supporto/prompt tra browser e sistemi operativi. Distinguere la scelta dell'utente dall'installazione del service worker.
- **P0 — Service worker:** registrazione e scope, esecuzione separata dalla pagina, eventi `install`/`activate`/`fetch`, controllo dei client, ciclo `installing` → `waiting` → `active`; spiegare quando una nuova versione prende il controllo e i rischi di `skipWaiting()`/`clients.claim()`.
- **P0 — Offline e cache:** precache vs runtime cache, fallback di navigazione, strategie cache-first/network-first/stale-while-revalidate con freschezza e failure mode; Cache Storage distinta da HTTP cache e storage dei dati applicativi. Non promettere offline completo solo perché esiste un service worker.
- **P1 — Dati e sincronizzazione:** IndexedDB per dati strutturati e mutazioni offline, coda/replay quando torna la rete, conflitti, idempotenza e conferma all'utente; distinguere letture stale da scritture non ancora confermate dal server.
- **P1 — Sicurezza e risorse:** HTTPS/secure context, caching di risposte autenticate, logout e dati su dispositivi condivisi, versionamento/pulizia delle cache, quota ed eviction; valutare quando una cache offline è inopportuna.
- **P1 — Qualità e verifica:** test di prima visita, ritorno offline, aggiornamento con tab già aperte, errori di rete, storage e varianti browser; controllare installabilità e comportamento reale oltre a un audit automatico. Performance, responsive design e accessibilità restano requisiti web anche in una PWA.
- **P2 — Capacità opzionali:** Push API/Notifications e Background Sync (incluso periodic sync) con permessi, servizio push/backend, supporto non uniforme e fallback; non trattarle come funzionalità garantite di ogni PWA.

**Confronti/snippet per il completamento:** installabilità vs offline, PWA vs SPA, Cache Storage vs HTTP cache vs IndexedDB, cache-first vs network-first, service worker install vs installazione dell'app. Esempi brevi di manifest, registrazione e una strategia offline solo quando chiariscono il comportamento.

**Confini:** per semantica HTTP, cache di rete, secure context e sicurezza browser rinviare a [HTML e Web](01-html-web.md#browser-e-caricamento-delle-risorse); per Fetch, Promise e gestione degli errori a [JavaScript async e DOM](../javascript/04-javascript-async-dom.md#web-api-e-fetch); per asset versionati/build a [Build tools](../node-tooling/09-build-tools.md#source-map-e-analisi-del-bundle); per responsive design e accessibilità a [CSS e SCSS](02-css-scss.md#responsive-design) e [HTML e Web](01-html-web.md#accessibilità). Le integrazioni specifiche di Angular/React restano nelle rispettive guide.

## `23-bootstrap.md` — Bootstrap

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Fondamenti e adozione:** definire Bootstrap come toolkit CSS con componenti e plugin JavaScript opzionali; Reboot, CDN vs installazione tramite package manager/build, CSS da solo vs bundle JavaScript. Usare Bootstrap 5.3 come riferimento stabile, distinguendo le prerelease 6; chiarire che Bootstrap 5 non richiede jQuery e che alcuni plugin richiedono Popper.
- **P0 — Layout responsive:** `.container` vs `.container-fluid`, `.row`, colonne e griglia a 12 colonne; breakpoint mobile-first basati su larghezza minima, gutter e varianti responsive. Distinguere la grid di Bootstrap dal layout CSS Grid e collegare Flexbox e media queries al capitolo CSS.
- **P0 — Componenti e utility:** classi di spaziatura, display, flex e testo; componenti rappresentativi (bottoni, navbar, card, modal), distinguendo markup/classi CSS da comportamenti dei plugin. `data-bs-*`, API JavaScript, eventi e transizioni; ruolo di Popper per dropdown, tooltip e popover senza catalogare ogni componente.
- **P1 — Form e accessibilità:** controlli e feedback visivi, validazione nativa/server rispetto agli stili di validazione Bootstrap; etichette e messaggi accessibili, focus, tastiera, ARIA e contrasto. Evidenziare che gli stili non garantiscono da soli accessibilità o validazione dei dati.
- **P1 — Personalizzazione e manutenzione:** variabili/mappe Sass vs CSS custom properties a runtime, color modes, override e specificity; import selettivi, dimensione del bundle e CSS inutilizzato. Inquadrare le differenze di migrazione v4→v5, in particolare jQuery e attributi `data-bs-*`.
- **P2 — Integrazione specialistica:** utility API per classi personalizzate e gestione dei plugin imperativi in framework a componenti, con attenzione al ciclo di vita e alla proprietà del DOM.

**Confronti/snippet per il completamento:** `.container` vs `.container-fluid`, grid Bootstrap vs CSS Grid, CSS-only vs plugin JavaScript, Sass vs CSS custom properties, stili di validazione vs validazione effettiva. Usare esempi minimi solo quando chiariscono un comportamento.

**Confini:** per Flexbox, CSS Grid, responsive design, cascade e Sass rinviare a [CSS e SCSS](02-css-scss.md#flexbox-e-grid) e [Responsive design](02-css-scss.md#responsive-design); per semantica, form e accessibilità a [HTML e Web](01-html-web.md#form-e-validazione) e [Accessibilità](01-html-web.md#accessibilità); per bundling generico a [Build tools](../node-tooling/09-build-tools.md#bundling-e-code-splitting). Le integrazioni specifiche di Angular/React restano nelle rispettive guide.

## `24-tailwind-css.md` — Tailwind CSS

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Modello e setup:** definire Tailwind CSS come framework utility-first che genera CSS dalle classi rilevate nelle sorgenti, senza componenti interattivi predefiniti né JavaScript runtime richiesto; ruolo di Preflight. Per v4 distinguere `@import "tailwindcss"` e integrazioni Vite, PostCSS o CLI dal Play CDN, destinato allo sviluppo e non alla produzione.
- **P0 — Utility e varianti:** comporre classi per layout, spaziatura, tipografia e colori; breakpoint mobile-first, varianti `hover:`, `focus:` e `disabled:`, e differenza tra classi responsive e CSS sottostante. Spiegare valori arbitrari come eccezioni ai design token e che le varianti cambiano la condizione di applicazione, non il significato della utility.
- **P0 — Rilevamento delle classi:** scansione testuale delle sorgenti e generazione delle sole classi riconosciute; perché concatenazioni/interpolazioni di frammenti non producono CSS affidabile e perché scegliere nomi completi, rilevabili staticamente. Distinguere CSS generato in build da comportamento dinamico dell'applicazione.
- **P1 — Tema e personalizzazione:** `@theme` e theme variables in v4 per token e utility generate, differenza rispetto a normali CSS custom properties; dark mode tramite preferenza di sistema o attivazione esplicita, varianti `group`, `peer`, `aria-*` e `data-*`; `@utility`, `@apply` e layer CSS quando servono stili riusabili, con attenzione alla cascade.
- **P1 — Qualità e trade-off:** Preflight e integrazione con CSS esistente, classi numerose nel markup vs riuso di componenti, output CSS e costi di build; semantic HTML, focus visibile, contrasto e movimento ridotto restano responsabilità del progetto. Confrontare utility-first e componenti Bootstrap senza attribuire a Tailwind comportamenti JavaScript o accessibilità automatica.
- **P2 — Sorgenti e migrazione:** `@source` e `@source inline()` per sorgenti escluse e classi da includere esplicitamente, `@custom-variant` per casi ricorrenti; differenze v3→v4 su configurazione CSS-first, direttive/import, pacchetti di build, supporto browser e preprocessori. Segnalare la configurazione JavaScript legacy solo per compatibilità.

**Confronti/snippet per il completamento:** utility vs stile inline, classi statiche vs classi costruite a runtime, `@theme` vs custom property ordinaria, `@apply` vs composizione nel markup, Tailwind CSS vs Bootstrap; esempi brevi di varianti responsive e theme solo quando chiariscono il comportamento.

**Confini:** per cascade, Flexbox, CSS Grid, media query, custom properties e Sass rinviare a [CSS e SCSS](02-css-scss.md#cascade-specificità-ed-ereditarietà) e [Responsive design](02-css-scss.md#responsive-design); per semantica e accessibilità a [HTML e Web](01-html-web.md#accessibilità); per build e bundling generici a [Build tools](../node-tooling/09-build-tools.md#bundling-e-code-splitting). Per il confronto con un toolkit di componenti rinviare a [Bootstrap](23-bootstrap.md#fondamenti-e-adozione); le integrazioni specifiche di Angular/React restano nelle rispettive guide.
