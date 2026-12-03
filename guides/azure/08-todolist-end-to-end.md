# Esempio TodoList end-to-end su Azure

Questa **TodoList end-to-end** collega una UI Angular a un'API Node.js/Express **oppure** PHP senza Laravel, entrambe con Azure Cosmos DB for MongoDB basato su Request Unit (RU). È un progetto di deployment: i dettagli della UI e delle regole applicative sono nei capitoli [Angular](../angular/14-todolist-end-to-end.md), [Express](../express/07-todolist-end-to-end.md) e [runtime PHP](../../topics/php/21-php-runtime-ecosystem.md).

## Indice

- [Architettura di deployment](#architettura-di-deployment)
- [Contratto, dati e sicurezza](#contratto-dati-e-sicurezza)
- [Scenario A: Angular e Node.js/Express](#scenario-a-angular-e-nodejsexpress)
- [Scenario B: Angular e PHP](#scenario-b-angular-e-php)
- [Delivery, operazioni e alternative](#delivery-operazioni-e-alternative)

## Architettura di deployment

### Diagramma Azure: traffico, control plane e log

```mermaid
flowchart LR
  B[Browser] -.->|risolve il dominio| DNS[Azure DNS]
  B -->|HTTPS| FD[Front Door / WAF]
  FD -->|asset statici| WEB[Blob static website $web]
  FD -->|/api/*| CA[Container Apps: Node oppure Nginx + PHP-FPM]
  CA -->|MongoDB + TLS| PE[Private Endpoint + Private DNS]
  PE --> DB[(Cosmos DB for MongoDB RU)]
  ENTRA[Microsoft Entra ID] -.->|token managed identity| CA
  CA -.->|pull image| ACR[Container Registry]
  CA -.->|secret reference| KV[Key Vault]
  CI[Pipeline CI/CD] -.->|deploy via ARM| ARM[Azure Resource Manager]
  ARM -.-> FD
  ARM -.-> WEB
  ARM -.-> CA
  ARM -.-> DB
  ARM -.-> ACR
  ARM -.-> KV
  FD -.->|telemetria configurata| MON[Azure Monitor / Log Analytics]
  CA -.-> MON
  DB -.-> MON
```

Le frecce piene sono traffico utente/dati; quelle tratteggiate mostrano risoluzione, **control plane** e telemetria. Azure DNS risolve il nome, non trasporta la richiesta HTTP. La pipeline gestisce risorse tramite Azure Resource Manager (ARM); l'API usa il **data plane** MongoDB. L'identità gestita serve per ACR e Key Vault, mentre l'autorizzazione dei Todo resta nel backend.

### Angular su Blob static website, Front Door e DNS

La build Angular produce HTML, JavaScript e CSS da caricare nel container `$web` di uno Storage account con **static website** attivo. L'endpoint `web.core.windows.net` serve file con **lettura anonima** e non offre autenticazione utente o header personalizzati direttamente; non ha la semantica di una origin S3 protetta con Origin Access Control. Front Door può aggiungere caching, regole e Web Application Firewall (WAF), ma un origin pubblico resta raggiungibile direttamente se non lo si limita. [Static website Azure](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website).

Delegare la zona di `example.com` ad **Azure DNS**, creare il record per `app.example.com` verso Front Door, validare il custom domain e abilitare HTTPS con certificato gestito; monitorare lo stato del certificato e il rinnovo. Front Door usa due origin group: endpoint static website per i file, Container App per l'API. Per dettagli su DNS, origin e scelta Standard/Premium vedere [Networking ed edge](03-networking-edge.md#azure-dns-e-front-door).

### Route `/api/*`, HTTPS, cache, SPA e dominio separato

La UI chiama `/api/todos`; il prefisso pubblico `/api` è un **mount** del contratto REST `/todos` condiviso. Configurare una route Front Door `/api/*` verso l'origin API e inoltrare il path invariato: Express monta `/api/todos`, PHP lo legge nel front controller. Se invece si rimuove `/api` con una rewrite, farlo una sola volta e aggiornare test e probe. Lasciare la cache **disabilitata** sulla route API e inoltrare metodi, query string e header necessari, inclusi `Authorization` e content type. La route statica punta al sito `$web`: asset con hash possono avere cache lunga; `index.html` richiede caching breve o revalidation per caricare la release nuova.

Il routing client di una Single Page Application (SPA) richiede fallback a `index.html` per URL **statici senza estensione**, configurato con una regola all'edge; il documento di errore dello Storage non trasforma da solo un `404` in risposta `200`. Non riscrivere `/api/*`, asset inesistenti o errori backend in HTML. Con `api.example.com` separato servono record, certificato, route e una policy Cross-Origin Resource Sharing (CORS) esplicita sul backend; il dominio unico `/api/*` evita il CORS browser ma non l'autorizzazione. [Route e fallback](03-networking-edge.md#route-statiche-e-api-cache-e-fallback-spa).

### Origin pubblici vs Front Door Premium Private Link

| Topologia | Percorso e limite |
| --- | --- |
| **Didattica** | Front Door Standard/Premium → sito statico e Container Apps con endpoint pubblici; proteggere WAF, TLS, credenziali e, dove possibile, restringere l'accesso diretto agli origin. Front Door non li rende privati automaticamente. |
| **Hardened** | Front Door **Premium Private Link** → sottorisorsa Storage **`web`** e Container Apps environment interno con private endpoint approvati; l'origin non richiede un endpoint Internet pubblico. Verificare supporto di Region, tier e prerequisiti prima del design. |

Per Container Apps privato serve un environment **workload profiles** con VNet personalizzata, virtual IP interno e accesso pubblico disabilitato. La Container App ha comunque ingress `external` **all'interno dell'environment** per essere raggiunta dalla VNet/Private Link; `internal` la renderebbe accessibile direttamente solo alle app dello stesso environment. Front Door Premium richiede approvazione della connessione Private Link. Per Storage selezionare la sottorisorsa **`web`**, non `blob`; il sito continua a usare lettura anonima al suo endpoint, mentre la rete limita chi può raggiungerlo. [Front Door–Storage privato](https://learn.microsoft.com/en-us/azure/frontdoor/how-to-enable-private-link-storage-static-website), [Front Door–Container Apps privato](https://learn.microsoft.com/en-us/azure/container-apps/front-door-custom-virtual-network-private-link).

### Container Apps, VNet, Cosmos DB e Key Vault

**Azure Container Registry (ACR)** conserva le image del backend; **Container Apps environment** definisce rete e log, l'**app** l'ingress e la configurazione, la **revision** la versione e le **replica** le istanze. Node ascolta sulla porta `3000`; nello scenario PHP Nginx ascolta su `8080` e parla FastCGI con PHP-FPM su `9000`. In entrambi i casi l'ingress HTTPS di Container Apps inoltra alla porta HTTP dell'app, non alla porta FPM. Usare probe e min/max repliche basati su carico misurato. [Compute Container Apps](04-compute-containers.md#container-registry-e-container-apps).

Per il database privato integrare l'environment nella Virtual Network (VNet), creare un **Private Endpoint** per Cosmos DB for MongoDB RU e collegare la relativa **Private DNS zone** alla VNet. La risoluzione del nome MongoDB dal workload deve dare l'indirizzo privato; il private endpoint non disabilita automaticamente l'accesso pubblico dell'account. Le subnet possono usare Network Security Group (NSG) e regole di egress; **NAT Gateway** serve solo quando occorre egress Internet con IP stabile, non per raggiungere Cosmos tramite Private Link. [Private Endpoint Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-configure-private-endpoints), [rete Azure](03-networking-edge.md#rete-virtuale-e-connettività-privata).

## Contratto, dati e sicurezza

### Flusso browser → API → Todo persistito

Il modello esterno è `Todo { id: string, title: string, completed: boolean }`; `ownerId` e `version` sono interni. La UI Angular usa template, componente, service injectable e `HttpClient`; il service chiama `/api/todos`, gestisce `400`/`404`/errori di rete e aggiorna lo stato visibile **dopo** la risposta. Il backend verifica l'identità, ricava `ownerId`, valida input e delega la persistenza al repository. [Flusso Angular](../angular/14-todolist-end-to-end.md#flusso-crud-e-stato).

| Operazione pubblica (prefisso `/api`) | Esito e vincoli |
| --- | --- |
| `GET /todos` | `200 Todo[]` dell'utente autorizzato. |
| `POST /todos { title }` | `201 Todo` con `completed: false`; `title` deve essere stringa non vuota dopo `trim()`. |
| `PATCH /todos/{id} { title?, completed? }` | `200 Todo`; almeno un campo ammesso, titolo non vuoto se presente e `completed` booleano. |
| `DELETE /todos/{id}` | `204` senza corpo. |

Input non valido → `400`, ID inesistente o non appartenente all'utente → `404`, guasto infrastrutturale → `5xx` con log server e risposta senza segreti. Il percorso di `POST` è: click → `HttpClient` → Front Door `/api/*` → ingress Container Apps → router/controller o front controller PHP → service (validazione e ownership) → repository MongoDB → conferma di scrittura → `201` → UI. Nessun `201` prima dell'esito della persistenza. [Contratto condiviso](../../AGENTS.md#scope-and-ownership).

### Collection MongoDB RU, shard key, CRUD e paginazione

Creare una collection `todos` in **Cosmos DB for MongoDB (RU)** con shard key `ownerId`. Un documento è `{ _id: string, ownerId: string, title: string, completed: boolean, version: number }`; mappare `_id` a `id` nelle risposte. Generare ID stringa univoci nell'app; in una collection sharded l'unicità automatica di `_id` vale per shard key. La lista filtra `ownerId`; lettura, update e delete filtrano **sia `ownerId` sia `_id`** per non cercare ordinariamente tutte le partizioni e per imporre ownership. Il valore di `ownerId` proviene da un'identità verificata, non dal body client. [Sharding e query](05-storage-databases.md#documenti-shard-key-query-indici-e-paginazione).

```bash
az cosmosdb mongodb collection create --resource-group "$RG" --account-name "$COSMOS" --database-name todo --name todos --shard ownerId
```

Il database `todo` e l'account MongoDB RU devono già esistere; se si usa throughput condiviso a livello database, configurarlo lì invece di assegnarne uno dedicato alla collection. [Azure CLI collection](https://learn.microsoft.com/en-us/cli/azure/cosmosdb/mongodb/collection).

`insertOne()` crea il Todo, `find({ ownerId })` lista, `findOne({ ownerId, _id })` recupera; `updateOne()` e `deleteOne()` verificano `matchedCount`/`deletedCount` o gli equivalenti del driver. Usare `sort({ _id: 1 }).limit(n)` con cursor MongoDB; per liste grandi estendere il contratto con un cursor di pagina e filtro `_id > ultimoId`, invece di `skip` profondo. La demo `GET /todos` restituisce l'intera lista solo perché è piccola: non troncarla silenziosamente. Verificare indici e piano con `explain`; nelle versioni MongoDB RU 3.6+ `_id` e shard key sono indicizzati, non tutti i campi. Un solo `ownerId` molto trafficato può diventare hot partition. [Indexing MongoDB RU](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/indexing).

### Consistenza, concorrenza, throttling e costi RU

La **consistency** è configurata sull'account Cosmos DB; `readConcern` e `writeConcern` MongoDB vengono mappati alle garanzie del servizio, quindi verificare le letture dopo scrittura, soprattutto tra Region. Per evitare lost update, leggere `version` e fare una scrittura condizionale con filtro `{ ownerId, _id, version }`, `$set` dei campi ammessi e `$inc` della versione; `matchedCount === 0` richiede distinzione fra ID assente e conflitto. Anche `deleteOne` può includere `version` nel filtro. Un conflitto può dare `409` se il contratto espone la precondizione; non importare `ETag` o SDK **Cosmos DB for NoSQL** nel driver MongoDB. [Feature MongoDB RU](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/feature-support-50), [consistency](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/consistency-mapping).

```javascript
const result = await todos.updateOne(
  { ownerId, _id: id, version },
  { $set: { completed: true }, $inc: { version: 1 } }
);
if (result.matchedCount === 0) throw new Error('Todo assente o modificato');
```

Ogni operazione consuma **Request Unit (RU)**; throughput in RU/s, indici, dimensione dei documenti e query cross-partition guidano costo e latenza. Se la capacità è superata, il protocollo MongoDB può riportare **`16500 TooManyRequests`**, distinto dall'HTTP `429` dell'API NoSQL; server-side retry, se abilitato, può nascondere l'errore aumentando il tempo. Usare retry limitati con backoff solo per errori transitori e misurare RU, hot partition e tempi prima di aumentare throughput. [Throttling MongoDB RU](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/prevent-rate-limiting-errors).

### Managed identity, ACR, Key Vault e autorizzazione dati

Assegnare alla Container App una **managed identity** con permesso di pull su ACR e lettura del secret in **Azure Key Vault**; scope e ruoli possono essere separati. La secret reference rende disponibile al processo la connection string MongoDB come variabile d'ambiente, senza inserirla in image, codice o log. Ruotare le credenziali e aggiornare le revisioni che mantengono pool di connessioni. La connection string autentica il **data plane MongoDB RU** tramite credenziali e Transport Layer Security (TLS): il token Entra usato per Key Vault **non** dà automaticamente accesso dati MongoDB. [Identità e credenziali](02-identity-security.md#acr-database-e-confini-delle-credenziali), [secret reference](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets).

Il backend valida la sessione/token del chiamante e autorizza **ogni** lista e singolo Todo con `ownerId`; Front Door e WAF filtrano traffico ma non applicano questa regola di dominio. Separare privilegi di deployment (ARM), pull ACR, lettura Key Vault e credenziali MongoDB. Per produzione preferire accesso privato a Cosmos e restringere l'origin; controllare separatamente il public network access di ogni servizio.

## Scenario A: Angular e Node.js/Express

### Build Angular e pubblicazione degli asset

Partire dalla UI del [TodoList Angular](../angular/14-todolist-end-to-end.md): il service usa `HttpClient` con base path `/api/todos`, non l'URL diretto di Container Apps. In CI eseguire test e build; leggere la cartella di output effettiva da `angular.json` (nelle build recenti può contenere `browser/`). Pubblicare l'intera cartella nel container `$web`, poi verificare `index.html` e un asset con hash attraverso **Front Door**. L'upload richiede permessi Storage per il principal CI; l'abilitazione del sito è un'operazione distinta.

```bash
npm ci && npm test -- --watch=false && npm run build
az storage blob service-properties update --account-name "$STORAGE" --static-website --index-document index.html
az storage blob upload-batch --account-name "$STORAGE" --destination '$web' --source "$DIST_DIR" --auth-mode login --overwrite true
```

`STORAGE` e `DIST_DIR` sono variabili della pipeline; l'account, Front Door, DNS e il routing sono già creati con IaC. L'asset upload non sostituisce la configurazione di route, certificato, fallback SPA e cache descritta sopra. [Static website con Azure CLI](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website-how-to?tabs=azure-cli).

### API Express e driver MongoDB per Cosmos DB

Riutilizzare i ruoli **router → controller → service → repository** del [TodoList Express](../express/07-todolist-end-to-end.md); qui la persistenza è MongoDB RU anziché quella del capitolo Express. `express.json()` acquisisce il body; router monta `/api/todos`, controller restituisce status e JSON, service valida e autorizza, repository usa il driver ufficiale `mongodb`. Un client condiviso per replica apre il pool all'avvio e viene chiuso su `SIGTERM`; non aprire una connessione per richiesta. Verificare che `MONGODB_URI` sia presente e che il database sia raggiungibile prima di marcare la replica pronta.

```javascript
const { MongoClient } = require('mongodb');
const { randomUUID } = require('node:crypto');
const client = new MongoClient(process.env.MONGODB_URI);
await client.connect();
const todos = client.db('todo').collection('todos');
const doc = { _id: randomUUID(), ownerId, title, completed: false, version: 0 };
await todos.insertOne(doc);
// Il controller espone { id: doc._id, title, completed } con HTTP 201.
```

Questo frammento presuppone `title` già validato e `ownerId` estratto da un token verificato. `insertOne()` è asincrono: se fallisce, il controller non invia `201`. `findOne()` restituisce `null` se assente; `updateOne()` e `deleteOne()` richiedono il controllo dei conteggi. Gestire la chiusura del server HTTP e di `client.close()` durante il drain della replica. [Node.js MongoDB driver](https://www.mongodb.com/docs/drivers/node/current/crud/query/retrieve/).

### Dockerfile, `.dockerignore`, build e push ACR

Una image **multi-stage** installa le dipendenze in uno stage, copia solo runtime e sorgenti e avvia l'API con utente non root. Questo esempio assume `api/package-lock.json`, `api/src/server.cjs` e dipendenze di produzione `express`/`mongodb`; il server ascolta su `0.0.0.0:3000`. `.dockerignore` esclude almeno `.git`, `.env*`, `node_modules`, `dist` e test.

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY package.json ./
COPY src/ ./src/
USER node
EXPOSE 3000
CMD ["node", "src/server.cjs"]
```

```bash
LOGIN_SERVER=$(az acr show --name "$ACR" --query loginServer -o tsv)
IMAGE="$LOGIN_SERVER/todo-api:$GIT_SHA"
az acr login --name "$ACR"
docker build -f api/Dockerfile -t "$IMAGE" api
docker push "$IMAGE"
```

`ACR` e `GIT_SHA` sono definiti in CI; concedere alla pipeline il push e alla managed identity della Container App il pull. Conservare il **digest** restituito dal registry e usare `repository@sha256:…` nel deployment: il tag basato su commit facilita la ricerca, mentre il digest identifica esattamente il contenuto. Non copiare `.env` o credenziali nell'image. [ACR CLI](https://learn.microsoft.com/en-us/cli/azure/acr).

### Container Apps: ingress, probe, revisioni e scaling

Creare l'environment e l'app con IaC; associare image per digest, managed identity, registry, secret reference e `MONGODB_URI`. L'ingress termina TLS e inoltra a `targetPort: 3000`. Per il percorso privato, l'environment è interno ma l'**ingress dell'app è `external`** per rendere l'origin raggiungibile via Private Link; nel percorso pubblico è raggiungibile anche da Internet, salvo restrizioni configurate. Un endpoint `/health/live` verifica il processo; `/health/ready` verifica la capacità di servire richieste (inclusa la dipendenza dati con timeout breve). Non riavviare ogni replica per un guasto momentaneo del database tramite liveness. [Probe Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/health-probes).

```bash
az containerapp ingress enable --name "$APP" --resource-group "$RG" --type external --target-port 3000
az containerapp update --name "$APP" --resource-group "$RG" --image "$IMAGE_REF" --min-replicas 1 --max-replicas 3
```

`IMAGE_REF` è il riferimento **digest** verificato; l'app e la sua identità devono già esistere. Limitare repliche per rispettare il budget RU: più repliche non aumentano la capacità del database. Una modifica del template crea una nuova **revision**; verificare readiness, log e route Front Door prima di spostare tutto il traffico. Con modalità a revisioni multiple si può fare rollout/rollback di traffico; con modalità single il ripristino usa la revision precedente riattivata o una nuova deploy dell'image precedente. [Revisioni Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/revisions).

### Creazione di un Todo: trace, verifica e rollback

Una richiesta autenticata `POST https://app.example.com/api/todos` porta `{ "title": "  Preparare colloquio  " }`. Front Door la inoltra senza cache, Express ricava `ownerId` dal token, fa `trim()` del titolo, inserisce il documento e risponde `201` con `{ "id": "…", "title": "Preparare colloquio", "completed": false }`; la UI aggiorna lo stato solo allora. Verificare anche `400` per titolo vuoto o `completed` non booleano, `404` per ID non trovato e `5xx` per guasto reale, senza esporre la connection string. Il `GET` successivo deve leggere il Todo dello stesso owner.

Correlare l'ID di richiesta nei log Front Door, Container Apps e trace applicativi; misurare latenza e RU del database. Se la nuova revision fallisce smoke test o health check, riportare traffico alla revision sana o ridistribuire il digest precedente. **Rollback di codice non ripristina dati**: schema/documenti devono restare compatibili e il restore Cosmos va pianificato separatamente.

## Scenario B: Angular e PHP

### API PHP e MongoDB PHP Library

La stessa UI, route `/api/*`, collection e regola di ownership restano identiche. Il backend è **PHP senza Laravel**: un front controller `public/index.php` smista metodo e path; funzioni o classi piccole separano validazione, logica e repository. Installare l'estensione `mongodb` e la **MongoDB PHP Library** `mongodb/mongodb` con Composer: la libreria usa l'estensione, mentre [PDO](../../topics/php/21-php-runtime-ecosystem.md#pdo-e-accesso-ai-dati) riguarda database SQL. Eseguire `composer install --no-dev` durante la build e verificare la compatibilità delle versioni prima del deploy. [MongoDB PHP Library](https://www.mongodb.com/docs/php-library/current/get-started/).

```php
<?php
require __DIR__ . '/../vendor/autoload.php';
$uri = getenv('MONGODB_URI') ?: throw new RuntimeException('URI assente');
$todos = (new MongoDB\Client($uri))->selectCollection('todo', 'todos');
$doc = ['_id' => bin2hex(random_bytes(16)), 'ownerId' => $ownerId,
        'title' => $title, 'completed' => false, 'version' => 0];
$todos->insertOne($doc);
```

Qui `$ownerId` deriva da autenticazione verificata e `$title` è già validato e ripulito. Il controller restituisce `201` solo dopo `insertOne`; converte `_id` in `id`, senza esporre `ownerId` e `version`. `findOne()` restituisce `null` se assente; `updateOne()->getMatchedCount()` e `deleteOne()->getDeletedCount()` distinguono l'ID non trovato. Catturare eccezioni del driver, loggare senza segreti e inviare risposta `5xx` generica. La libreria usa operazioni sincrone per la richiesta PHP. [Update PHP](https://www.mongodb.com/docs/php-library/current/crud/update/).

### Nginx e PHP-FPM come HTTP origin

**PHP-FPM (FastCGI Process Manager)** esegue PHP e parla FastCGI, non HTTP. Nella stessa Container App usare due container della medesima revision: Nginx riceve HTTP su `8080`, inoltra a PHP-FPM su `127.0.0.1:9000`. Entrambi hanno `public/index.php` allo stesso path; solo l'image FPM contiene codice e vendor completi. Nginx non deve esporre file `.php` arbitrari. In alternativa Apache HTTP Server con FastCGI è possibile, ma non cambia il contratto. [PHP-FPM](../../topics/php/21-php-runtime-ecosystem.md#php-fpm-pool-worker-e-phpini), [container multipli](https://learn.microsoft.com/en-us/azure/container-apps/containers).

```nginx
server {
    listen 8080;
    root /srv/app/public;
    location / { try_files $uri /index.php$is_args$args; }
    location = /index.php {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME /srv/app/public/index.php;
        fastcgi_pass 127.0.0.1:9000;
    }
    location ~ \.php$ { return 404; }
}
```

La configurazione del pool FPM deve rendere disponibile `MONGODB_URI` al worker tramite `env[MONGODB_URI] = $MONGODB_URI` (FPM pulisce l'environment per impostazione predefinita). Per `GET /health/live` Nginx può rispondere direttamente; `/health/ready` deve raggiungere PHP e, se necessario, il database. [Configurazione FPM](https://www.php.net/manual/en/install.fpm.configuration.php).

### Docker, ACR, Container Apps e differenze da Node.js

Una build PHP separa Composer e runtime. Nel contesto `api/`, questo Dockerfile presuppone `composer.json`, `composer.lock`, `public/` e `src/`. L'image Nginx copia lo stesso `public/index.php` e la configurazione precedente; solo la porta `8080` è target dell'ingress.

```dockerfile
FROM php:8.4-fpm AS vendor
RUN pecl install mongodb && docker-php-ext-enable mongodb
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer
WORKDIR /srv/app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-interaction --prefer-dist --no-scripts \
    && composer check-platform-reqs --no-dev
FROM php:8.4-fpm
RUN pecl install mongodb && docker-php-ext-enable mongodb
WORKDIR /srv/app
COPY --from=vendor /srv/app/vendor ./vendor
COPY src/ ./src/
COPY public/ ./public/
```

Il Composer stage non esegue script di progetto; `check-platform-reqs` verifica l'estensione usata per installare i package. Usare le stesse versioni PHP/estensione nello stage finale, fissandole per una build riproducibile, ed eseguire una verifica runtime. Impostare nel pool FPM `env[]` in modo mirato, eseguire i processi con privilegi minimi e non inserire URI o segreti nelle image. Il secondo Dockerfile contiene solo il web server e il front controller:

```dockerfile
FROM nginx:stable-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY public/ /srv/app/public/
EXPOSE 8080
```

Fare build e push delle **due image** su ACR con tag commit, usando `LOGIN_SERVER` e `GIT_SHA` già definiti come nello scenario Node:

```bash
docker build -f api/Dockerfile.php -t "$LOGIN_SERVER/todo-php:$GIT_SHA" api
docker build -f api/Dockerfile.nginx -t "$LOGIN_SERVER/todo-nginx:$GIT_SHA" api
docker push "$LOGIN_SERVER/todo-php:$GIT_SHA"
docker push "$LOGIN_SERVER/todo-nginx:$GIT_SHA"
```

Risolvere i due digest e aggiornare **insieme** i container nel template della Container App: Nginx è il container ingress, FPM è sidecar della stessa revision. Configurare pull con managed identity, secret reference, probe, scaling e log come nello scenario Node; target port `8080`. Verificare `POST`, `GET`, errori e rollback della **coppia di digest**. Evitare che la nuova image Nginx instradi verso una vecchia FPM o viceversa. Un'istanza PHP-FPM serve un numero limitato di richieste concorrenti per pool; dimensionare worker, memoria e repliche misurando carico e RU, senza cambiare la logica Todo.

## Delivery, operazioni e alternative

### Azure CLI, Bicep/Terraform e pipeline CI/CD

La **Azure CLI** esegue comandi imperativi di build, upload, deploy e verifica; **Bicep** o [Terraform](../../topics/devops/34-terraform.md) descrivono stato desiderato di resource group, DNS, Front Door, Storage, ACR, VNet/Private Endpoint/DNS privato, Cosmos RU, Container Apps, identità, Key Vault e diagnostica. Per esempio, un registry senza admin user in Bicep:

```bicep
param registryName string
resource registry 'Microsoft.ContainerRegistry/registries@2023-07-01' = {
  name: registryName
  location: resourceGroup().location
  sku: { name: 'Basic' }
  properties: { adminUserEnabled: false }
}
```

Questo è solo il frammento ACR: la topologia completa richiede le altre risorse e i loro collegamenti. La pipeline GitHub Actions o Azure DevOps segue **test → build Angular/API → push ACR → deploy per digest → smoke test → promozione**; usa federazione OpenID Connect (OIDC) verso Entra e ruoli minimi per upload Storage, push ACR e deploy ARM, invece di una credenziale Azure permanente. Tenere `dev`, `staging` e `prod` separati; testare la nuova revision prima di spostare traffico. Con asset hashati, invalidare/revalidare `index.html`; conservare compatibilità API e documenti durante il rollout. [Federazione GitHub Actions](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect), [Bicep ACR](https://learn.microsoft.com/en-us/azure/templates/microsoft.containerregistry/2023-07-01/registries).

### Log Front Door/WAF, Container Apps e Application Insights

Abilitare **diagnostic settings** per access/WAF log Front Door e metriche. Per Container Apps scegliere la destinazione **Azure Monitor** e instradare console/system log a Log Analytics con diagnostic settings: le tabelle nuove sono `ContainerAppConsoleLogs` e `ContainerAppSystemLogs`; la precedente destinazione Log Analytics usa tabelle `_CL` e un'API di ingestione legacy. **Application Insights** raccoglie trace e dipendenze applicative quando l'app è strumentata; non appare automaticamente dal solo deploy. Registrare un correlation ID senza token, URI MongoDB o contenuto sensibile. **Azure Activity Log** documenta modifiche al control plane ARM, non ogni richiesta Todo. [Destinazione log Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/migrate-logs-azure-monitor), [Front Door diagnostics](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-logs).

```kusto
ContainerAppConsoleLogs
| where TimeGenerated > ago(1h) and ContainerAppName == 'todo-api'
| project TimeGenerated, RevisionName, ContainerName, Log
| order by TimeGenerated desc
```

La query vale per la destinazione Azure Monitor; adattare nome app e schema se l'environment usa ancora le tabelle `_CL`. Dashboard e alert utili: errori `5xx`, latenza API, revision non ready, pull falliti, throttling MongoDB RU e saturazione di budget. Impostare retention e sampling in base a volume/costi, poi verificare che una richiesta di prova sia tracciabile da edge a repository.

### Diagnosi: DNS, edge, startup, ACR, Cosmos e Private Link

| Sintomo | Primo controllo e causa frequente |
| --- | --- |
| DNS/TLS non funziona | Record verso Front Door, validazione custom domain, certificato, route associata. |
| `403/404` su asset o deep link | Permessi/endpoint `$web`, origin path, route statica, fallback SPA solo per navigazione client; non mascherare asset assenti. |
| `502/503` su `/api/*` | Health dell'origin, ingress/porta target, approvazione Private Link, timeout e probe; controllare log della revision. |
| Replica non ready o restart | Startup/liveness/readiness, binding `0.0.0.0`, FPM su `9000`, memoria e variabili richieste. |
| Pull ACR fallito | Digest esistente, login server, managed identity e ruolo pull, accesso di rete al registry. |
| Mongo auth o timeout | Secret URI, TLS, credenziali, risoluzione Private DNS verso IP privato, route/NSG e public access dell'account. |
| Latenza alta o `16500` | RU/s, indici, query cross-partition, retry e hot shard; distinguere da un `429` HTTP prodotto dall'API. |

Separare errori di edge, runtime e data plane: uno `404` di Front Door non dimostra che il repository MongoDB abbia cercato l'ID. Verificare dall'interno della VNet la risoluzione del FQDN Cosmos, senza sostituire nell'URI il nome host con l'IP privato (TLS e routing richiedono il nome). [Rete e Private Link](03-networking-edge.md#rete-virtuale-e-connettività-privata).

### Costi e sicurezza: demo vs produzione

La demo con origin pubblici e una sola Region è più semplice, ma espone endpoint diretti e non fornisce alta disponibilità regionale. In produzione valutare Front Door Premium Private Link, WAF con regole monitorate, accesso Cosmos privato, TLS end-to-end, identity minima, rotazione credenziali, rate limiting, autorizzazione per `ownerId` e backup/restore testato. **Zone redundancy**, replica geografica e failover aumentano resilienza ma anche complessità e costo; non sono implicitamente attivi. Scegliere backup periodico o continuo secondo Recovery Point Objective (RPO) e Recovery Time Objective (RTO), verificando disponibilità e limiti del proprio account. [Backup Cosmos](https://learn.microsoft.com/en-us/azure/cosmos-db/online-backup-and-restore).

Front Door tier, WAF, Private Link, Container Apps (repliche minime), Log Analytics, Storage e RU/s contribuiscono separatamente al costo. `minReplicas: 0` può ridurre costo idle ma introduce cold start; `minReplicas: 1` evita scale-to-zero ma costa anche senza richieste. Misurare traffico, log e RU, impostare budget/alert e scegliere la topologia in base a requisiti effettivi. [Cost management](07-observability-reliability-cost.md).

### Azure Static Web Apps, Functions e API separata

**Azure Static Web Apps** offre deploy frontend e integrazione API più guidati quando il sito statico è il centro del progetto; qui Blob + Front Door mostra esplicitamente edge, origin e rete. **Azure Functions** è alternativa per handler brevi e carico intermittente; **API Management** aggiunge governance, policy e portale API quando serve, con costo e hop ulteriori. Con `api.example.com` la separazione dei deploy è semplice ma richiede CORS, DNS e TLS propri; con `/api/*` sullo stesso dominio Front Door gestisce il routing e il browser non esegue CORS. Verificare feature e tier correnti prima di adottare una variante. [Serverless e integrazione](06-serverless-integration.md), [edge](03-networking-edge.md).
