# Progressive Web App (PWA)

Una Progressive Web App (PWA) è un'applicazione web che può offrire un'esperienza installabile e capacità come l'uso offline, sfruttando funzionalità del browser dove disponibili. Rimane accessibile tramite URL (Uniform Resource Locator) e richiede una progettazione esplicita per funzionare senza rete.

## Indice

- [Fondamenti e installazione](#fondamenti-e-installazione)
- [Service worker e aggiornamenti](#service-worker-e-aggiornamenti)
- [Offline e dati](#offline-e-dati)
- [Sicurezza, capacità e verifica](#sicurezza-capacità-e-verifica)

## Fondamenti e installazione

### Progressive enhancement, PWA e SPA

Il *progressive enhancement* mantiene utilizzabili le funzioni essenziali sul web e aggiunge installazione, cache o altre capacità solo nei browser che le supportano. Una Single-Page Application (SPA) aggiorna l'interfaccia senza ricaricare l'intero documento: può essere una PWA, ma nessuna delle due caratteristiche implica l'altra.

| Capacità | Cosa offre | Cosa non garantisce |
| --- | --- | --- |
| Installazione | Icona e possibile finestra dedicata, secondo browser e sistema | Accesso offline o sincronizzazione |
| Service worker | Intercettazione delle richieste delle pagine controllate | Installazione dell'app o cache automatica di tutto |
| Offline | Risorse e dati scelti disponibili senza rete | Tutte le funzioni server disponibili |

### Manifest, installabilità e supporto del browser

Il *web app manifest* è un file JSON (JavaScript Object Notation) collegato dalle pagine con `<link rel="manifest" href="/app.webmanifest">`. `name` e `short_name` identificano l'app; `icons` fornisce le icone; `start_url` è la pagina aperta dall'icona; `scope` delimita le navigazioni considerate interne all'app installata; `display` richiede una modalità visiva, che il browser può adattare. Lo scope del manifest è distinto dallo scope del service worker.

```json
{
  "name": "Appunti",
  "short_name": "Appunti",
  "icons": [
    { "src": "/icons/192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/512.png", "sizes": "512x512", "type": "image/png" }
  ],
  "start_url": "/app/",
  "scope": "/app/",
  "display": "standalone"
}
```

Per la promozione all'installazione servono un manifest adeguato e HTTPS (Hypertext Transfer Protocol Secure), con eccezioni locali come `localhost` per lo sviluppo. I browser Chromium richiedono, tra l'altro, nome, icone 192/512, `start_url` e `display`; requisiti, prompt e modalità di aggiunta alla schermata iniziale variano per browser e sistema operativo. Alcuni browser permettono anche di installare un normale sito senza promuoverlo come PWA. L'utente decide se installare; `beforeinstallprompt` non è universale e non va assunto come unico percorso. Un service worker può essere registrato anche senza installazione e non è requisito universale per installare.

## Service worker e aggiornamenti

### Registrazione, scope e ciclo di vita

Un *service worker* è uno script eseguito separatamente dalla pagina, senza accesso diretto al Document Object Model (DOM). Può essere avviato e terminato dal browser per gestire eventi; lo stato volatile in memoria non è affidabile tra eventi. Richiede un contesto sicuro. `register()` restituisce una `Promise` che risolve con una `ServiceWorkerRegistration` oppure rifiuta in caso di errore: la registrazione riuscita non significa che la pagina corrente sia già controllata.

```js
if ("serviceWorker" in navigator) {
  navigator.serviceWorker.register("/sw.js")
    .catch((error) => console.error("Registrazione fallita", error));
}
```

Lo scope predefinito della registrazione è la directory dello script (`/` nell'esempio), salvo opzioni e vincoli del server. Durante `install`, `event.waitUntil(promise)` attende il precache essenziale: se la promessa fallisce, fallisce l'installazione. `activate` è adatto alla pulizia delle vecchie cache. Solo un worker attivo che controlla una pagina riceve i suoi eventi `fetch`; `event.respondWith()` deve fornire una `Response` o una promessa di `Response`. Alla prima visita la pagina che registra il worker normalmente non è ancora controllata.

### Controllo delle pagine e nuove versioni

Quando cambia lo script, il browser installa una nuova versione. Se quella precedente controlla ancora pagine aperte, la nuova resta in `waiting`; diventa `active` quando quei client non usano più la precedente. La sequenza `installing` → `waiting` → `active` descrive quindi soprattutto un aggiornamento: alla prima installazione l'attesa può non essere visibile.

`skipWaiting()` anticipa l'attivazione; `clients.claim()` permette al worker attivo di prendere il controllo di pagine già aperte nel suo scope. Usarli senza coordinare pagina, asset e cache può mescolare versioni incompatibili. Meglio notificare l'aggiornamento e ricaricare in un momento sicuro, oppure progettare risorse compatibili tra versioni. La pulizia delle cache va versionata e non deve eliminare risorse ancora necessarie a client aperti.

## Offline e dati

### Precache, runtime cache e strategie

Il *precache* salva durante l'installazione un insieme noto di risorse essenziali, spesso legate alla versione della build; la *runtime cache* salva risposte incontrate durante l'uso. Cache, pagina offline e dati necessari devono esistere prima di scollegarsi: la presenza del worker da sola non rende l'app completamente offline.

| Strategia | Utile per | Limite principale |
| --- | --- | --- |
| Cache-first | Asset statici versionati | Può servire contenuti obsoleti finché non si aggiorna la cache |
| Network-first | Dati che richiedono freschezza | Attesa o errore senza rete se manca una risposta locale |
| Stale-while-revalidate | Risorse leggibili anche se leggermente vecchie | La risposta immediata può essere stale; il refresh vale per la visita successiva |

Per le navigazioni si può servire una pagina di fallback dopo un errore di rete. Nell'esempio `/offline.html` deve esistere e il worker `/sw.js` deve essere già attivo e controllare la pagina:

```js
self.addEventListener("install", (event) => {
  event.waitUntil(caches.open("shell-v1")
    .then((cache) => cache.addAll(["/offline.html"])));
});
self.addEventListener("fetch", (event) => {
  if (event.request.mode !== "navigate") return;
  event.respondWith(fetch(event.request).catch(async () =>
    (await caches.match("/offline.html")) ?? Response.error()));
});
```

`fetch()` rifiuta per errori di rete, ma una risposta HTTP (Hypertext Transfer Protocol) `500` resta una risposta: se va sostituita, occorre verificarne esplicitamente lo status. Per aggiornamenti in background durante un evento, usare `event.waitUntil()` per dare tempo al worker di completare il lavoro; nessuna strategia elimina la necessità di decidere freschezza, errori e limiti di spazio.

### Cache Storage, dati locali e sincronizzazione

| Meccanismo | Uso tipico | Distinzione |
| --- | --- | --- |
| HTTP cache | Risposte gestite dal browser secondo header e richieste HTTP | Non è la cache applicativa gestita dal worker |
| Cache Storage | Coppie `Request`/`Response` salvate e invalidate esplicitamente dall'app | Non gestisce automaticamente scadenza o coerenza dei dati |
| IndexedDB | Record strutturati e coda di modifiche locali con operazioni asincrone | Non sostituisce la cache delle risposte HTTP |

Per una scrittura offline, salvare in IndexedDB un'operazione con stato *in attesa* e mostrarla come non ancora confermata dal server. Al ritorno della rete, riprovare con identificatori idempotenti e gestire conflitti o modifiche concorrenti prima di segnare il dato come sincronizzato. Una lettura dalla cache può essere stale; una scrittura locale può fallire definitivamente sul server. Se Background Sync non è disponibile, riprendere la coda quando l'app si riapre o torna online, senza promettere una consegna automatica.

## Sicurezza, capacità e verifica

### Contenuti privati, storage e limiti

HTTPS protegge registrazione e trasporto; il worker e Cache Storage restano dati dell'origine, non dell'account utente. Evitare di salvare risposte autenticate quando non serve; se vengono salvate, separarle per utente, escludere dati sensibili e rimuoverle al logout, soprattutto sui dispositivi condivisi. Le regole della cache applicativa vanno gestite esplicitamente anche quando il server invia header HTTP di cache.

Versionare le cache degli asset e cancellare quelle obsolete dopo un aggiornamento sicuro. Cache Storage e IndexedDB condividono limiti di quota per origine e possono essere rimossi dal browser o dall'utente; gestire errori di scrittura e offrire recupero dalla rete. Una cache offline non è adatta a dati che devono essere sempre aggiornati o non devono rimanere sul dispositivo.

### Push, background sync e permessi

La Push API (Application Programming Interface) riceve messaggi tramite un servizio push e una sottoscrizione gestita dal backend; il service worker può mostrare una notifica con la Notifications API solo secondo consenso e supporto del browser. Chiedere il permesso in un contesto comprensibile all'utente e prevedere disattivazione e fallback.

Background Sync può riattivare un worker per ritentare operazioni quando torna la connettività, ma ha supporto limitato e non garantisce tempi né consegna. Periodic Background Sync serve ad aggiornamenti ricorrenti, è sperimentale e il browser può differirlo o non eseguirlo in base a permessi e politiche. Nessuna di queste capacità è implicita in una PWA; il percorso base deve funzionare anche senza di esse.

### Test offline, aggiornamenti e qualità

- Provare prima visita e ritorno offline separatamente: il primo caricamento potrebbe non avere ancora un worker attivo né risorse precached.
- Verificare navigazioni, risorse mancanti, errori di rete e risposte server non riuscite; controllare che un dato stale o una mutazione pendente siano riconoscibili.
- Aggiornare con più schede aperte e controllare worker `waiting`, cambio di versione, cache obsolete e compatibilità degli asset.
- Simulare quota esaurita, storage rimosso, logout, supporto API assente e diverse combinazioni browser/sistema; verificare l'installazione reale oltre agli audit automatici.
- Misurare anche performance e garantire responsive design e accessibilità, con i principi in [CSS e SCSS](02-css-scss.md#responsive-design) e [HTML e Web](01-html-web.md#accessibilità).

Per semantica HTTP, sicurezza e cache di rete vedere [HTML e Web](01-html-web.md#browser-e-caricamento-delle-risorse); per Fetch e gestione degli errori [JavaScript async e DOM](../javascript/04-javascript-async-dom.md#web-api-e-fetch); per asset versionati e build [Build tools](../node-tooling/09-build-tools.md#source-map-e-analisi-del-bundle).
