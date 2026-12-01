# Apache HTTP Server e Nginx

Apache HTTP Server (`httpd`) e Nginx sono server HTTP (Hypertext Transfer Protocol): ricevono richieste, servono risorse oppure le inoltrano a un'applicazione. Possono entrambi agire da reverse proxy, con modelli di concorrenza e configurazione diversi. Apache HTTP Server non è [Apache Solr](../search/26-solr-solarium.md), il motore di ricerca.

## Indice

- [Ruoli e architetture](#ruoli-e-architetture)
- [Instradamento e integrazioni](#instradamento-e-integrazioni)
- [Sicurezza e prestazioni](#sicurezza-e-prestazioni)
- [Diagnosi e confronto](#diagnosi-e-confronto)

## Ruoli e architetture

### Web server e reverse proxy

Un *origin server* produce la risposta per una risorsa. Un web server può servire file dal proprio filesystem; come *reverse proxy*, invece, riceve la richiesta del client, la passa a un backend e restituisce la risposta. Il client parla con il proxy, che può terminare TLS (Transport Layer Security), applicare regole di routing o distribuire traffico. Un *forward proxy* rappresenta il client verso i server remoti: è un ruolo diverso e non va abilitato accidentalmente. Per metodi, status e semantica della [cache HTTP](../web/01-html-web.md#http-https-e-cache) vedere il capitolo Web.

La scelta tra risposta statica, proxy HTTP e gateway FastCGI dipende dal tipo di risorsa e dall'applicazione a valle: una configurazione valida per un file non implica che sia corretta per una route dinamica.

### Apache HTTP Server: MPM, moduli, VirtualHost e .htaccess

Apache usa un **Multi-Processing Module (MPM)** per gestire connessioni e concorrenza. `prefork` usa processi senza thread; `worker` usa processi con thread; `event` aggiunge una gestione più efficiente delle connessioni inattive, come quelle keep-alive. La disponibilità e la scelta dell'MPM dipendono dalla piattaforma e dai moduli: Apache non è semplicemente «un processo per richiesta».

Le capacità sono fornite da moduli: per esempio `mod_proxy` con `mod_proxy_http` per backend HTTP, `mod_proxy_fcgi` per FastCGI, `mod_ssl` per TLS. Un `<VirtualHost>` raccoglie le direttive di un sito su un indirizzo/porta; `ServerName` identifica l'host previsto. Se nessun nome corrisponde, interviene il virtual host predefinito per quell'indirizzo/porta: verificare quale viene scelto prima di diagnosticare il routing.

`.htaccess` permette override per directory solo se `AllowOverride` lo consente. È utile in hosting condiviso senza accesso alla configurazione principale, ma Apache deve cercare e leggere questi file durante le richieste; le direttive ammesse dipendono dalla configurazione. Quando si controlla il server, preferire regole centralizzate e `AllowOverride None` dove gli override non servono.

### Nginx: master, worker, server block e location

Nginx ha un processo *master* che legge la configurazione e gestisce i *worker*; i worker servono richieste con I/O event-driven. Questo favorisce molte connessioni concorrenti, ma non elimina i limiti di CPU, memoria, disco o backend. Un blocco `server` seleziona l'host in base a `listen` e `server_name`; `default_server` controlla il fallback per una coppia indirizzo/porta.

Dentro `server`, una `location = /path` ha priorità esatta. Altrimenti Nginx ricorda il prefisso più lungo e valuta le regex `~`/`~*` in ordine di apparizione; la prima regex corrispondente può prevalere sul prefisso, salvo `^~`. Le riscritture e i redirect interni possono avviare una nuova ricerca delle `location`: verificare il percorso effettivo, non soltanto l'ordine visivo dei blocchi.

`root` aggiunge l'URI al percorso base, mentre `alias` sostituisce la parte di URI corrispondente alla `location`. Per esempio `/img/a.png` con `root /srv/site` punta a `/srv/site/img/a.png`; con `alias /srv/site/assets/` dentro `location /img/` punta a `/srv/site/assets/a.png`. Un slash errato può cambiare il file servito.

## Instradamento e integrazioni

### File statici, reverse proxy e upstream

La *document root* contiene i file pubblici: il server traduce l'URI in un percorso e deve poterlo leggere. Usare una directory pubblica dedicata, separata da configurazione, dipendenze e upload non affidabili; controllare listing e permessi. Un front controller riceve le URI che non corrispondono a file statici, senza richiedere un file fisico per ogni route.

Per un backend HTTP, Apache usa `ProxyPass` e, per i redirect del backend, `ProxyPassReverse`; quest'ultimo riscrive header di risposta selezionati, non URL nel body HTML. Nginx usa `proxy_pass`. In entrambi i casi verificare slash, prefissi URI e host inoltrato: in una `location` di prefisso Nginx, un URI incluso in `proxy_pass` sostituisce quel prefisso, mentre senza URI il path viene inoltrato secondo le regole del proxy. In una `location` regex non specificare un URI in `proxy_pass`, perché il prefisso da sostituire non è definibile. Un *upstream* è un gruppo di backend: `upstream` in Nginx, balancer di `mod_proxy` in Apache con i moduli necessari.

Il proxy deve decidere quali header di provenienza trasmettere (`Host`, `X-Forwarded-For`, `X-Forwarded-Proto`): un'applicazione deve fidarsi solo dei proxy realmente controllati e non assumere che gli header forniti dal client siano autentici. Con più proxy, verificare quali hop aggiungono o sostituiscono i valori della catena; una voce iniziale può provenire dal client. Un backend in ascolto su loopback o rete privata non deve diventare raggiungibile direttamente da Internet.

### PHP-FPM, Laravel e Symfony

PHP-FPM (FastCGI Process Manager) esegue PHP tramite il protocollo **FastCGI**, non riceve richieste HTTP come un server web. Apache passa gli script con `mod_proxy_fcgi`; Nginx con `fastcgi_pass` e parametri come `SCRIPT_FILENAME`, che deve identificare lo script reale. Il socket o la porta FPM va esposto solo al server autorizzato; pool, worker e ciclo della richiesta sono spiegati in [PHP Runtime ed ecosistema](../php/21-php-runtime-ecosystem.md#runtime-web-e-php-fpm).

Per Laravel e Symfony la document root è normalmente `public/`: asset esistenti sono serviti dal web server, le altre route raggiungono il front controller `public/index.php`. Non esporre la root del progetto, `.env`, `vendor/` o PHP caricato dagli utenti. Le scelte di [deployment Laravel](../../guides/laravel/07-testing-deployment.md) e [deployment Symfony](../../guides/symfony/07-testing-deployment.md) restano nelle rispettive guide.

### Node.js ed Express

Un'app Node.js/Express espone HTTP su una porta o un socket interno; Apache o Nginx possono farle da reverse proxy per TLS, file statici e routing. Non usare FastCGI per questo flusso. Se Express deve ricostruire IP e protocollo originali, configurare `trust proxy` per i soli hop fidati: un valore troppo permissivo rende controllabili dal client le informazioni derivate dagli header forwarded. Vedere [avvio, shutdown e reverse proxy](../../guides/express/06-testing-operations-migrations.md#avvio-shutdown-e-reverse-proxy).

## Sicurezza e prestazioni

### HTTPS, TLS e header

Con HTTPS il server termina TLS usando certificato e chiave privata validi per l'host, poi può parlare con il backend su una connessione separata. Apache usa `mod_ssl` con `SSLEngine` e file di certificato/chiave nel virtual host; Nginx usa `listen ... ssl`, `ssl_certificate` e `ssl_certificate_key` nel blocco `server`. Il redirect HTTP→HTTPS indirizza i client verso la versione cifrata; se il backend è remoto, valutare TLS anche sul tratto interno. Monitorare scadenza e rinnovo dei certificati, evitando di presumere che ricarica e percorsi siano identici tra installazioni.

Gli header di sicurezza, per esempio `Strict-Transport-Security` e `Content-Security-Policy`, vanno impostati secondo il dominio e l'applicazione; HSTS va introdotto solo quando HTTPS funziona stabilmente per gli host interessati. Il proxy deve preservare o ricostruire correttamente host e schema per redirect, cookie `Secure` e URL assoluti. La semantica degli [header HTTP](../web/01-html-web.md#http-https-e-cache) e la sicurezza dell'applicazione restano temi distinti.

### Cache, compressione e load balancing

La cache del proxy conserva risposte per richieste successive, riducendo carico e latenza del backend; la cache HTTP del client è gestita dal browser. Chiavi, durata e invalidazione devono tenere conto di `Host`, URI, query, header rilevanti e identità dell'utente. Non inserire risposte personalizzate o autenticate in una cache condivisa senza una politica esplicita: uno status `200` non implica che la risposta sia pubblica. Apache usa moduli come `mod_cache`, Nginx direttive come `proxy_cache`; comportamento e default vanno verificati nella configurazione effettiva.

La compressione riduce i byte trasferiti per contenuti adatti, ma usa CPU e può essere inutile per asset già compressi; Apache può usare `mod_deflate`, Nginx `gzip`. Negoziare con `Accept-Encoding` e mantenere coerente `Vary`. Il load balancing distribuisce richieste fra istanze, per esempio con round robin o algoritmi legati alle connessioni, ma non corregge un backend lento o uno stato di sessione conservato solo in un processo. Timeout, tentativi e rilevamento dei guasti variano tra moduli, versioni e offerte: verificare come un backend viene escluso e reinserito prima di promettere failover. Un retry dopo un guasto può duplicare una scrittura già eseguita; valutare [idempotenza e retry](../api/16-restful-apis.md#affidabilità-delle-operazioni).

### Hardening e limiti operativi

Ridurre superficie esposta: directory pubblica minima, listing disabilitato se non necessario, endpoint amministrativi e socket FPM non pubblici, forward proxy non abilitato per errore. Limitare dimensione del body, timeout e numero di connessioni secondo il traffico; buffering e keep-alive spostano il consumo di memoria tra proxy e backend. Applicare rate limiting dove utile, ma autenticazione e autorizzazione restano responsabilità dell'applicazione. Per [permessi e servizi](../linux/29-linux-fundamentals.md#identità-e-permessi) e [container/deployment](../engineering/15-architecture-devops.md#container-e-deployment) vedere i capitoli dedicati.

## Diagnosi e confronto

### Log e troubleshooting

L'*access log* registra richieste e status; l'*error log* spiega errori del server o del proxy. Apache usa `CustomLog`/`ErrorLog`, Nginx `access_log`/`error_log`. Usare timestamp e request ID coerenti tra proxy e backend, evitando credenziali, cookie o dati personali nei log. Distinguere `403` da permessi/regole, `404` da mapping o route, `502` da backend irraggiungibile/risposta non valida e `504` da timeout del gateway; sono indizi, non diagnosi definitive. Controllare anche DNS, porte e servizi secondo [Linux: rete e diagnosi](../linux/29-linux-fundamentals.md#rete-e-diagnosi).

Prima del reload, controllare sintassi e moduli caricati: `apachectl configtest` (o `httpd -t`, secondo installazione) e `nginx -t`. Un test sintattico non verifica certificati scaduti, file leggibili dal worker o risposte corrette del backend: provare una richiesta reale, controllare log e misurare latenza, saturazione di worker, errori upstream e consumo di risorse. Ricaricare la configurazione con la procedura del sistema; i comandi e i percorsi dei servizi dipendono dalla distribuzione.

### Apache vs Nginx: differenze e trade-off

| Aspetto | Apache HTTP Server | Nginx |
| --- | --- | --- |
| Concorrenza | MPM `prefork`, `worker` o `event`; comportamento e memoria dipendono dall'MPM e dai moduli. | Worker event-driven; molte connessioni non implicano automaticamente backend più veloci. |
| Configurazione | `VirtualHost`, moduli e override `.htaccess` quando consentiti. | `server`/`location` in configurazione centrale; nessun `.htaccess` equivalente. |
| Proxy e PHP | `mod_proxy_http`, `mod_proxy_fcgi` e, per il bilanciamento, moduli dedicati. | `proxy_pass`, `fastcgi_pass` e gruppi `upstream`. |
| Scelta pratica | Utile se servono moduli o delega per directory; verificare costo e controllo degli override. | Utile per statici e proxy con configurazione centralizzata; richiede attenzione a precedenze e mapping dei path. |

Non scegliere per un presunto vincitore universale: misurare workload, memoria, latenza del backend e competenze operative. `event` rende imprecisa l'equazione «Apache bloccante, Nginx asincrono»; PHP-FPM può essere il limite di concorrenza per entrambi.

### Esempi minimi di configurazione Apache e Nginx

Gli host `example.test`, `/srv/site/public` e i backend su loopback sono segnaposto. Prima di applicare questi frammenti servono directory leggibili, DNS/hosts coerenti, porta HTTP in ascolto, moduli abilitati e servizi backend attivi. Gli esempi usano HTTP senza TLS per brevità: non esporli pubblicamente così come sono.

Apache 2.4: file statici dalla document root; `/api/` viene inoltrato al backend come `/` (per esempio `/api/items` → `/items`). Richiede `mod_dir`, `mod_proxy` e `mod_proxy_http`:

```apacheconf
<VirtualHost *:80>
    ServerName example.test
    DocumentRoot "/srv/site/public"
    <Directory "/srv/site/public">
        Require all granted
        DirectoryIndex index.html
    </Directory>
    ProxyPass "/api/" "http://127.0.0.1:3000/"
    ProxyPassReverse "/api/" "http://127.0.0.1:3000/"
</VirtualHost>
```

Nginx: gli stessi percorsi, con `upstream` nel contesto `http`; `proxy_pass` con `/` finale sostituisce `/api/` con `/`. Il backend deve essere in ascolto su `127.0.0.1:3000`:

```nginx
upstream api {
    server 127.0.0.1:3000;
}
server {
    listen 80;
    server_name example.test;
    root /srv/site/public;
    index index.html;
    location / { try_files $uri $uri/ =404; }
    location /api/ {
        proxy_set_header Host $host;
        proxy_pass http://api/;
    }
}
```

Per un'app PHP separata, impostare la document root su `/srv/app/public`, contenente solo `index.php` come script PHP eseguibile; upload e altri script non fidati vanno fuori da tale directory. In Apache 2.4.10 o successivo, **dentro il suo `<VirtualHost>`**, `mod_dir` invia le URI senza file a `index.php`, mentre `mod_proxy` e `mod_proxy_fcgi` passano PHP al socket FPM indicato:

```apacheconf
DocumentRoot "/srv/app/public"
<Directory "/srv/app/public">
    Require all granted
    DirectoryIndex disabled
    DirectoryIndex index.php
    FallbackResource /index.php
</Directory>
<FilesMatch "\.php$">
    SetHandler "proxy:unix:/run/php/php-fpm.sock|fcgi://localhost/"
</FilesMatch>
```

In Nginx, **dentro il suo `server`**, `try_files` manda le URI non statiche al front controller; la `location` esatta esegue solo `index.php`, mentre la regex rifiuta altri percorsi `.php`. Il file `fastcgi_params` deve fornire i parametri FastCGI comuni, incluso `QUERY_STRING`; file e socket devono esistere e possono avere nomi diversi sulla distribuzione:

```nginx
root /srv/app/public;
index index.php;
location / { try_files $uri /index.php$is_args$args; }
location = /index.php {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root/index.php;
    fastcgi_pass unix:/run/php/php-fpm.sock;
}
location ~ \.php$ { return 404; }
```

Questi frammenti chiariscono il confine: le richieste HTTP arrivano ad Apache/Nginx, gli script PHP a FPM e le route al framework. Percorsi, moduli, header forwarded, certificati e policy di accesso vanno adattati e verificati prima del deploy.
