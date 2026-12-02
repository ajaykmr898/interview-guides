# Esempio TodoList end-to-end su AWS

Questo esempio mostra **due deployment alternativi** della stessa TodoList su Amazon Web Services (AWS): **A, Angular + Node.js/Express + DynamoDB**, e **B, Angular + una piccola API PHP senza Laravel + DynamoDB**. Cambia il runtime dell'API, non il contratto né i componenti condivisi. Le configurazioni sono illustrative: non sono state eseguite né distribuite su un account AWS.

## Indice

- [Architettura di deployment](#architettura-di-deployment)
- [Richiesta, dati e sicurezza](#richiesta-dati-e-sicurezza)
- [Scenario A: Angular e Node.js/Express](#scenario-a-angular-e-nodejsexpress)
- [Scenario B: Angular e PHP](#scenario-b-angular-e-php)
- [Delivery, operazioni e alternative](#delivery-operazioni-e-alternative)

## Architettura di deployment

### Diagramma AWS e responsabilità dei componenti

```mermaid
flowchart LR
  browser[Browser Angular] -. DNS lookup .-> r53[Route 53]
  r53 -. Alias .-> cf[CloudFront + WAF]
  browser -->|HTTPS| cf
  cf -->|asset statici + OAC| s3[S3 privato]
  cf -->|HTTPS /api/*| alb[ALB pubblico]
  alb -->|HTTP nella VPC| task[ECS Fargate: Node oppure Nginx + PHP-FPM]
  task -->|SDK + gateway endpoint| ddb[DynamoDB]
  task -->|segreti runtime| secret[Secrets Manager]
  task -. stdout/stderr .-> logs[CloudWatch Logs]
  pipeline[Pipeline] -. image/configurazione .-> task
  iam[IAM roles e policy] -. autorizzazioni .-> task
```

Le frecce continue sono traffico applicativo; le tratteggiate indicano risoluzione DNS (Domain Name System), deployment o autorizzazione e log. Route 53 risolve il nome, non inoltra byte HTTP. La pipeline configura risorse e task sul *control plane*; il browser non possiede credenziali AWS. S3 contiene solo la build Angular, DynamoDB i Todo; Secrets Manager fornisce solo segreti realmente necessari. AWS Identity and Access Management (IAM) limita ciò che CloudFront, ECS e codice applicativo possono fare. Per responsabilità dei servizi vedi [architettura](01-architecture-well-architected.md), [rete](03-vpc-networking-edge.md) e [dati](05-storage-databases.md).

### Angular su S3/CloudFront e API Express su ECS/Fargate

La build Angular viene caricata in Amazon Simple Storage Service (S3) e servita da Amazon CloudFront, content delivery network (CDN). Un cache behavior predefinito usa S3 per asset e percorsi della single-page application (SPA); un behavior `/api/*`, valutato prima del default, usa l'Application Load Balancer (ALB) come origin. AWS Web Application Firewall (WAF) può proteggere la distribuzione con regole contestuali, per esempio rate-based sull'API. Il frontend resta quello del [capitolo Angular](../angular/14-todolist-end-to-end.md): componente, service iniettabile e `HttpClient`, con base URL `/api` in questo deployment.

L'ALB inoltra a un service Amazon Elastic Container Service (ECS) su AWS Fargate. Nello scenario A il target è un container Express che ascolta su porta applicativa; nello scenario B è Nginx davanti a PHP FastCGI Process Manager (PHP-FPM). ECS mantiene task sani e li distribuisce su più Availability Zone (AZ). Una task definition descrive image, porte, CPU/memoria, ruoli, segreti e log; il service mantiene il *desired count*. Fargate gestisce i nodi, ma rete, release, capacità e salute dell'applicazione restano scelte del team. Vedi [compute AWS](04-compute-containers.md#ecs-task-service-ed-elastic-container-registry).

### ALB, Route 53, ACM, VPC e DynamoDB

Registrare `example.com` presso un registrar, creare una *public hosted zone* Route 53 e delegare il dominio ai suoi name server. Un record Alias `app.example.com` punta alla distribuzione CloudFront. Nell'alternativa con API separata, un Alias `api.example.com` punta all'ALB. Il record non crea la distribuzione, il certificato o l'accesso all'origin. [Route 53 Alias](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html).

AWS Certificate Manager (ACM) fornisce il certificato per `app.example.com` usato nel tratto browser→CloudFront: per un dominio custom CloudFront, il certificato ACM deve essere in `us-east-1`. Nella topologia principale, un Alias `origin-api.example.com` risolve l'ALB ed è il nome configurato come origin CloudFront. L'ALB ha un listener HTTPS con certificato nella **Region dell'ALB** che copre `origin-api.example.com`; nell'alternativa con API diretta copre `api.example.com`. CloudFront→ALB usa HTTPS e verifica il nome nel certificato; qui non si inoltra l'header `Host` del viewer all'origin. ALB→task può usare HTTP nella Virtual Private Cloud (VPC) se il modello di sicurezza lo consente. Validare il dominio e monitorare il rinnovo del certificato. HTTPS sul primo tratto non cifra automaticamente gli altri. [Requisiti TLS CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html), [TLS verso custom origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-cloudfront-to-custom-origin.html).

DynamoDB è il database regionale dell'esempio. L'API vi accede con il ruolo del task e con la chiave interna della lista; l'ALB non accede al database. Il target group dell'ALB punta alla porta HTTP del container frontend dell'API e controlla `/health`, non la porta FastCGI. Il listener HTTPS inoltra solo ai target sani, secondo regole e health check configurati.

### Domini separati vs CloudFront `/api/*`: DNS, TLS, CORS e cache

| Topologia | URL del browser | Decisioni necessarie |
| --- | --- | --- |
| Stessa origin CloudFront | `https://app.example.com/api/todos` | Behavior `/api/*` verso ALB, cache API disabilitata, metodi e header/cookie/query necessari inoltrati. Evita Cross-Origin Resource Sharing (CORS). |
| API su dominio separato | `https://app.example.com` e `https://api.example.com/todos` | Alias e certificato HTTPS dell'ALB, CORS ristretto all'origin del frontend e credenziali/cookie gestiti esplicitamente. |

Il contratto logico resta `/todos`: nella prima topologia Express o il front controller PHP monta le route sotto `/api`, quindi l'origin riceve `/api/todos`. **CloudFront non rimuove automaticamente `/api`**; lasciare vuoto l'Origin Path dell'API, che aggiungerebbe un altro prefisso, oppure configurare e verificare una riscrittura intenzionale. Il behavior CloudFront deve scegliere il gruppo completo di metodi (`GET`, `HEAD`, `OPTIONS`, `PUT`, `POST`, `PATCH`, `DELETE`); l'API accetta solo quelli del contratto, rifiutando `PUT` e gli altri non previsti. Inoltrare `Authorization`, cookie e query string solo quando usati dal contratto. Non usare una cache condivisa per dati Todo personali senza una chiave e una policy che isolino ogni identità: qui la cache dell'API è disabilitata. Per la semantica dei metodi vedi [REST](../../topics/api/16-restful-apis.md#contratto-http-delle-risorse), [metodi CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html).

CloudFront davanti a un ALB **internet-facing** non lo rende automaticamente privato: chi conosce l'endpoint ALB potrebbe raggiungerlo direttamente. Se tutto il traffico deve passare per CloudFront, limitare l'ALB ai prefix list CloudFront dove appropriato e verificare un origin header segreto, gestito e ruotato come credenziale, o valutare un'architettura origin privata supportata. Con `api.example.com` diretto, questa restrizione non si applica senza cambiare la topologia. [Restrizione origin ALB](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html).

### Bucket S3 privato, OAC, SPA e cache behaviors

Usare un bucket S3 privato con Block Public Access e un **Origin Access Control (OAC)** sul normale origin S3 REST, non sul website endpoint. La bucket policy consente `s3:GetObject` al principal CloudFront, limitato all'ARN (Amazon Resource Name) della distribuzione tramite `AWS:SourceArn`; non serve rendere pubblici gli oggetti. Se si usa cifratura con chiave AWS Key Management Service (KMS) gestita dal cliente, servono anche permessi coerenti sulla chiave. [OAC per S3](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html).

`index.html` usa caching breve o revalidation; file JS/CSS con hash nel nome possono avere cache lunga e immutabile. Per una route SPA come `/todos/123`, una CloudFront Function associata **solo al behavior statico** può riscrivere il percorso a `/index.html`; richieste `/api/*`, file assenti e risposte `400`/`404`/`5xx` dell'API non devono diventare `index.html` con `200`. Una *custom error response* `403/404 → 200 index.html` sull'intera distribuzione sarebbe pericolosa con l'origin API. Verificare anche la route `/` e il *default root object*.

### Subnet Multi-AZ, ALB pubblico, task privati e VPC endpoints

La VPC ha un blocco Classless Inter-Domain Routing (CIDR), subnet pubbliche e private in almeno due AZ e route table separate. Le subnet pubbliche hanno una route verso l'Internet Gateway per l'ALB; i task Fargate stanno in subnet private senza public IP. Il security group ALB accetta HTTPS dai viewer/origin previsti, quello dei task accetta solo la porta HTTP dal security group ALB; l'egress dei task raggiunge DynamoDB e servizi AWS necessari. Un Network Address Translation (NAT) Gateway per AZ può dare egress dove serve, con costo e disponibilità propri. Per CIDR, route e security group vedi [VPC AWS](03-vpc-networking-edge.md#internet-gateway-nat-gateway-e-vpc-endpoint).

Un **DynamoDB gateway endpoint** nelle route table delle subnet private evita di passare dal NAT per DynamoDB; non è un interface endpoint e richiede policy e permessi IAM adeguati. Se si elimina il NAT, il pull ECR da Fargate richiede gli **interface endpoint** `ecr.api` e `ecr.dkr` e un **S3 gateway endpoint** per gli image layer; `awslogs` richiede l'interface endpoint CloudWatch Logs, e i segreti referenziati richiedono l'endpoint Secrets Manager. Abilitare private DNS sugli interface endpoint e consentire HTTPS dai task ai loro security group; eventuali chiamate ulteriori richiedono endpoint o egress propri. [ECR in VPC](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html), [rete Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html).

## Richiesta, dati e sicurezza

### Flusso browser → API → Todo persistito

Il modello esterno è `Todo { id: string, title: string, completed: boolean }`; `id` è generato dal server, `completed` nasce `false`. Entrambi gli scenari riusano il contratto JSON (JavaScript Object Notation) REST (Representational State Transfer):

| Operazione | Richiesta logica | Risposta dopo persistenza |
| --- | --- | --- |
| Lista | `GET /todos` | `200` e `Todo[]` |
| Creazione | `POST /todos { title }` | `201` e nuovo `Todo` |
| Modifica | `PATCH /todos/{id} { title?, completed? }` | `200` e `Todo` aggiornato |
| Eliminazione | `DELETE /todos/{id}` | `204` senza corpo |

Il service Angular invia `/api/todos`; CloudFront passa la richiesta all'ALB, che seleziona un task sano. Router/controller traducono HTTP; il service verifica corpo, identità e regole; il repository chiama DynamoDB e restituisce un `Todo` senza chiavi tecniche. Il titolo deve essere una stringa non vuota dopo `trim()`, `completed` un booleano, `PATCH` deve avere almeno un campo ammesso. Input errato → `400`, ID inesistente → `404`, guasto AWS/non previsto → `5xx` con log server e risposta senza dettagli sensibili. Il browser aggiorna la vista solo dopo la risposta riuscita. Per UI e layer applicativi vedi [Angular](../angular/14-todolist-end-to-end.md) ed [Express](../express/07-todolist-end-to-end.md).

### Chiavi DynamoDB, access pattern e `Query` senza `Scan` ordinario

La tabella `todos` usa **partition key** `listId` e **sort key** `todoId`, entrambe stringhe. L'API usa `listId = "demo"` per la singola lista illustrativa e traduce `todoId` in `id` nella risposta. `GET /todos` esegue `Query` con uguaglianza su `listId`; `Scan` leggerebbe l'intera tabella e non è il percorso ordinario. La stessa partition key per tutto il traffico della demo può diventare una *hot partition*: per utenti reali usare, se gli access pattern lo permettono, `userId` + `todoId` e derivare `userId` da identità verificata. Non basta accettare un ID utente nel body. Vedi [DynamoDB](05-storage-databases.md#dynamodb-access-pattern-e-consistenza).

La lettura DynamoDB è eventualmente consistente per default; se un `GET` subito dopo `POST` deve riflettere la scrittura, richiedere una lettura fortemente consistente sulla tabella o usare il risultato della scrittura per aggiornare la UI. `Query` ha pagine limitate: continuare con `LastEvaluatedKey` come `ExclusiveStartKey` finché manca. Il contratto `Todo[]` richiede comporre tutte le pagine, accettabile solo per liste piccole; per liste grandi estendere esplicitamente l'API con un cursore e aggiornare il client. Query e indici consumano capacità; scegliere on-demand o provisioned e limiti di costo in base al carico, senza assumere che DynamoDB distribuisca uniformemente una chiave unica. [Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html), [paginazione](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html).

### `GetItem`, `PutItem`, `UpdateItem`, `DeleteItem` e paginazione

| Route | Operazione DynamoDB | Condizione/esito necessario |
| --- | --- | --- |
| Lookup interno per modifica, se necessario | `GetItem` con `{ listId, todoId }` | Se manca `Item`, restituire `404`; usare `ConsistentRead` quando serve il valore più recente. Non aggiunge una route pubblica al contratto. |
| `POST /todos` | `PutItem` con chiavi e `{ title, completed: false }` | ID generato dal server; `attribute_not_exists(listId)` evita sovrascrittura sulla stessa chiave composita. Un'improbabile collisione va gestita, non ignorata. |
| `PATCH /todos/{id}` | `UpdateItem` con soli campi presenti e `ReturnValues=ALL_NEW` | `attribute_exists(listId)` evita che l'update crei un nuovo item; errore condizionale → `404`, dopo validazione. |
| `DELETE /todos/{id}` | `DeleteItem` con `attribute_exists(listId)` | Errore condizionale → `404`; successo → `204` dopo conferma della scrittura. |

Per modifiche concorrenti, una condizione su una versione dell'item può impedire il *lost update*; il conflitto va comunicato, non trasformato in successo. Ritentare throttling o errori transitori con backoff e limite, mantenendo idempotenti le scritture; non ritentare indiscriminatamente errori di validazione o permesso. `UpdateItem` senza condizione può creare un item nuovo: è un errore frequente in questa API. Le operazioni DynamoDB sono asincrone per il client Node.js e restituiscono risultati/exception da verificare; l'SDK PHP espone metodi che restituiscono un `Result` o sollevano un'eccezione.

### Confini di fiducia, IAM del workload e Secrets Manager

La policy **task role** permette al codice solo `dynamodb:Query`, `GetItem`, `PutItem`, `UpdateItem`, `DeleteItem` sulla tabella necessaria; la **task execution role** permette all'agente ECS di fare pull ECR, inviare log e leggere i segreti referenziati dalla task definition. La pipeline di deploy ha un terzo ruolo con permessi limitati a upload asset, push image e aggiornamento delle risorse previste. I tre principal non vanno scambiati. [Ruolo di esecuzione ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html).

Gli SDK nel task usano credenziali temporanee del task role, senza access key nell'image o variabili d'ambiente statiche. `TODOS_TABLE`, Region e `LIST_ID` sono configurazione non segreta; un token esterno eventuale vive in AWS Secrets Manager o Systems Manager Parameter Store, referenziato dal task e ruotato con procedura. DynamoDB non richiede una password applicativa: non inventare un secret per accedervi. La demo con lista `demo` non isola utenti; per produzione richiedere autenticazione, autorizzare ogni `listId`/`todoId` e ridurre i dati restituiti. WAF e IAM non sostituiscono tale controllo applicativo.

## Scenario A: Angular e Node.js/Express

### Build Angular e pubblicazione S3/CloudFront

Eseguire test e build Angular di produzione; caricare **il contenuto** della directory di output nel bucket privato, non i sorgenti. Pubblicare prima asset con nomi hashati e cache lunga, poi `index.html` con cache breve, così una pagina nuova non punta ad asset ancora assenti. Configurare il base URL del service Angular a `/api` e verificare sia `/` sia una route SPA ricaricata direttamente. La pipeline usa il proprio ruolo IAM per `s3:PutObject` nel prefisso previsto; il browser legge solo tramite CloudFront/OAC. Un'invalidazione CloudFront serve per oggetti non versionati ancora in cache, in genere `index.html`, non per ogni file con hash.

### API Express e AWS SDK for JavaScript v3

L'app Express monta le route Todo sotto `/api/todos` e un `/health` HTTP che verifica almeno l'avvio del processo. Router, controller, service e repository restano come nel [capitolo Express](../express/07-todolist-end-to-end.md#struttura-e-responsabilità); qui il repository usa **AWS Software Development Kit (SDK) for JavaScript v3** (`@aws-sdk/client-dynamodb` e `@aws-sdk/lib-dynamodb`). `DynamoDBDocumentClient` converte oggetti JavaScript in attributi DynamoDB. Non passare chiavi AWS al costruttore: nel task Fargate la credential chain usa il task role.

Esempio del percorso `GET /todos`, con tutte le pagine e proiezione dal modello interno:

```js
const { DynamoDBClient } = require('@aws-sdk/client-dynamodb');
const { DynamoDBDocumentClient, QueryCommand } = require('@aws-sdk/lib-dynamodb');
const db = DynamoDBDocumentClient.from(new DynamoDBClient({}));
async function list(listId, table) {
  let key; const todos = [];
  do {
    const page = await db.send(new QueryCommand({ TableName: table,
      KeyConditionExpression: 'listId = :id', ExpressionAttributeValues: { ':id': listId },
      ...(key ? { ExclusiveStartKey: key } : {}) }));
    todos.push(...(page.Items ?? []).map(({ todoId, title, completed }) => ({ id: todoId, title, completed })));
    key = page.LastEvaluatedKey;
  } while (key);
  return todos;
}
```

Il controller passa `process.env.TODOS_TABLE` e il `listId` autorizzato al repository. Per `POST`, usare `PutCommand` con condizione di assenza; per `PATCH`, costruire una `UpdateExpression` **solo dai campi validati**, usare `ConditionExpression: 'attribute_exists(listId)'` e `ReturnValues: 'ALL_NEW'`; per `DELETE`, `DeleteCommand` con la stessa condizione. `GetCommand` legge un singolo Todo quando serve. La risposta di `UpdateCommand` con `ALL_NEW` contiene gli attributi aggiornati da convertire in `Todo`; `ConditionalCheckFailedException` diventa `404` per update/delete su ID assente. Errori di permesso, rete o throttling non diventano `404`: log e `5xx` dopo retry mirato. [Esempi AWS SDK v3](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/javascript_dynamodb_code_examples.html).

### Dockerfile Node.js, `.dockerignore`, build e push ECR

Un Dockerfile multi-stage per l'API JavaScript già adattata a DynamoDB; il lockfile è obbligatorio per `npm ci`. In produzione fissare anche il digest della base image dopo test e aggiornamenti periodici:

```dockerfile
FROM node:24-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
FROM node:24-bookworm-slim
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package.json ./
COPY --chown=node:node src/ ./src/
USER node
EXPOSE 3000
CMD ["node", "src/server.cjs"]
```

La `.dockerignore` limita il build context; verificare anche altri file locali di credenziali, che non devono entrare nell'image:

```dockerignore
.git
node_modules
coverage
.env*
```

Il processo deve ascoltare sulla porta 3000 su tutte le interfacce del container e gestire `SIGTERM` per terminare richieste in corso. Per build context, layer e multi-stage vedi [Docker](../../topics/devops/32-docker.md).

Con repository Amazon Elastic Container Registry (ECR) `todo-node` **già creato**, credenziali CLI temporanee e `ACCOUNT_ID`/`AWS_REGION` valorizzati nella shell, i passaggi essenziali sono:

```bash
REGISTRY="${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
IMAGE="${REGISTRY}/todo-node:rev-abc123"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$REGISTRY"
docker build -t "$IMAGE" .
docker push "$IMAGE"
aws ecr describe-images --repository-name todo-node --image-ids imageTag=rev-abc123 --region "$AWS_REGION" --query 'imageDetails[0].imageDigest' --output text
```

La pipeline deve usare il digest restituito, per esempio `.../todo-node@sha256:<digest>`, nella **nuova revisione della task definition**. Un tag mutabile `latest` non identifica in modo stabile una release. [Autenticazione ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html), [digest ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html).

### Task e service ECS Fargate, ALB, health check e scaling

La task definition Node usa `FARGATE`, rete `awsvpc`, image al digest, container port `3000`, CPU/memoria misurate, task execution role, task role, `TODOS_TABLE` e `LIST_ID` come environment e `awslogs` su un log group con retention. Il service distribuisce più task in subnet private di AZ distinte e registra i loro IP in un target group di tipo `ip`; `assignPublicIp` resta disabilitato. Il listener HTTPS dell'ALB inoltra alla porta 3000 e verifica `/health`. Configurare deployment rolling, soglie di task sani e autoscaling su metriche appropriate (per esempio CPU/memoria e richieste), senza supporre che lo scaling protegga da un database sovraccarico.

Sequenza di verifica: attendere stabilità del service e target healthy, richiedere `/health`, creare un Todo via `POST /api/todos` aspettando `201` e `completed: false`, leggerlo via `GET`, modificarlo via `PATCH` e cancellarlo via `DELETE` aspettando `204`; controllare anche `400` e `404`. Se la release fallisce, ripristinare la task definition precedente o usare il rollback del deployment dopo aver verificato compatibilità di dati e route. Il controllo HTTP del target non dimostra da solo che tutti i CRUD funzionino.

## Scenario B: Angular e PHP

### API PHP e AWS SDK for PHP

Lo scenario B usa lo **stesso Angular, DNS, CloudFront, ALB, VPC e DynamoDB**. Il backend è una piccola API PHP **senza Laravel**: `public/index.php` è il front controller, legge metodo e path `/api/todos`, valida JSON e delega a funzioni/service per le stesse quattro operazioni. `GET /todos` usa `query()` e pagina `LastEvaluatedKey`; `POST` usa `putItem()`, `PATCH` `updateItem()`, `DELETE` `deleteItem()` con condizioni come nella tabella comune. I risultati DynamoDB sono valori tipizzati; il modello REST elimina `listId` e rinomina `todoId` in `id`. Per request lifecycle, Composer e PHP-FPM vedi [runtime PHP](../../topics/php/21-php-runtime-ecosystem.md#runtime-web-e-php-fpm).

Esempio con **AWS SDK for PHP v3** installato da `composer.lock`: il client legge Region dalla configurazione e credenziali temporanee del task role dalla credential chain, senza chiavi statiche.

```php
<?php
require __DIR__ . '/../vendor/autoload.php';
$ddb = new Aws\DynamoDb\DynamoDbClient(['region' => getenv('AWS_REGION'), 'version' => 'latest']);
$ddb->putItem([
    'TableName' => getenv('TODOS_TABLE'),
    'Item' => ['listId' => ['S' => $listId], 'todoId' => ['S' => $id],
               'title' => ['S' => $title], 'completed' => ['BOOL' => false]],
    'ConditionExpression' => 'attribute_not_exists(listId)',
]);
```

`$listId`, `$id` e `$title` provengono dal service dopo identificazione e validazione: il snippet mostra **solo il write AWS**, non un handler HTTP completo. `putItem()` restituisce un `Result` o solleva un'eccezione; il controller restituisce il `Todo` creato con `201` solo dopo il successo. `getItem()` restituisce una mappa senza `Item` quando la chiave manca; `updateItem()` con `ReturnValues => 'ALL_NEW'` fornisce gli attributi aggiornati, e gli errori condizionali di update/delete diventano `404`. [Esempi PHP DynamoDB](https://docs.aws.amazon.com/sdk-for-php/v3/developer-guide/php_dynamodb_code_examples.html), [credential chain PHP](https://docs.aws.amazon.com/sdk-for-php/v3/developer-guide/guide_credentials_default_chain.html).

### Nginx e PHP-FPM nei container ECS

Nello stesso task Fargate, **Nginx** riceve HTTP sulla porta `8080` dall'ALB e passa richieste PHP a **PHP-FPM** su `127.0.0.1:9000`; i container del task condividono `localhost`. L'ALB non parla FastCGI e non punta mai alla porta 9000. Entrambe le image contengono `public/index.php` nello **stesso percorso** `/srv/app/public/index.php`: Nginx deve conoscere il file per `try_files`, PHP-FPM deve poterlo eseguire. [Rete Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html), [Nginx/PHP-FPM](../../topics/web-servers/31-apache-http-server-nginx.md#php-fpm-laravel-e-symfony).

Estratto `nginx.conf`, incluso un blocco che impedisce di eseguire altri file `.php` dal document root:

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

`/health` è gestito dal front controller e risponde `200` solo se il runtime PHP è pronto; se Nginx è vivo ma FPM non risponde, il target deve risultare unhealthy. I due container inviano log su stdout/stderr e hanno limiti/health check appropriati. Per produzione preferire processi non-root, document root in sola lettura dove possibile, e path temporanei scrivibili limitati.

### Docker, ECR, task Fargate e differenze rispetto a Node.js

La pipeline esegue `composer install --no-dev` da lockfile in un ambiente PHP compatibile e costruisce due image: Nginx con `nginx.conf` e `public/`, PHP-FPM con `public/`, `src/` e `vendor/`. Un esempio minimo dell'image PHP, assumendo che `vendor/` sia già stato prodotto e verificato in CI:

```dockerfile
FROM php:8.5-fpm-alpine
WORKDIR /srv/app
COPY --chown=www-data:www-data public/ public/
COPY --chown=www-data:www-data src/ src/
COPY --chown=www-data:www-data vendor/ vendor/
USER www-data
```

Verificare nel build che le estensioni PHP richieste dal lockfile siano presenti e che PHP-FPM ascolti sulla porta 9000. La `.dockerignore` PHP esclude `.git`, `.env*`, test e credenziali, **non** `vendor/` in questo modello di build. Pubblicare entrambe le image in ECR e referenziarne i digest nella stessa revisione di task definition; l'execution role fa pull/log e il task role concede DynamoDB all'API PHP. ALB indirizza solo al container Nginx sulla porta 8080. Per il resto valgono lo stesso service multi-AZ, target group, health check, scaling, smoke test e rollback dello scenario A; cambiano build Composer, runtime PHP, web server e due image da coordinare, non la rete o il contratto Todo.

## Delivery, operazioni e alternative

### Build, deployment, migrazione, backup e monitoraggio

Preparare con Infrastructure as Code (IaC) hosted zone, certificati validati, VPC, endpoint, bucket/OAC, CloudFront, ALB, ECR, ruoli, tabella DynamoDB, ECS e log. Separare gli ambienti e proteggere lo state dell'IaC; verificare il piano prima dell'apply. Un frammento Terraform mostra **solo** il bucket degli asset e il blocco dell'accesso pubblico, non l'intera architettura (provider e nome bucket sono configurati nell'ambiente):

```hcl
variable "bucket_name" { type = string }
resource "aws_s3_bucket" "angular" {
  bucket = var.bucket_name
}
resource "aws_s3_bucket_public_access_block" "angular" {
  bucket                  = aws_s3_bucket.angular.id
  block_public_acls       = true
  ignore_public_acls      = true
  block_public_policy     = true
  restrict_public_buckets = true
}
```

La bucket policy per OAC, il lifecycle, il logging e la distribuzione vanno definiti separatamente. Una modifica alle chiavi primarie DynamoDB richiede una nuova tabella e una migrazione pianificata: non trattarla come una migrazione SQL in-place. Per cambi compatibili, pubblicare prima l'API capace di leggere vecchi e nuovi dati, poi il frontend; pianificare backfill, verifica e rollback dati. Abilitare backup o point-in-time recovery (PITR) e provare il restore: il ripristino DynamoDB crea **una nuova tabella**, non annulla le scritture sulla tabella corrente. [Terraform](../../topics/devops/34-terraform.md), [backup DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Backup-and-Restore.html).

### CI/CD, digest immutabili, verifiche e invalidazioni CloudFront

Pipeline comune: **test → build → push → deploy → verify**. Testare contratto e validazioni, compilare Angular e l'API scelta, scansionare le image, inviarle a ECR e registrare una task definition con digest immutabili. Aggiornare il service ECS, attendere target sani e fare smoke test reali sui quattro metodi Todo; bloccare la promozione se falliscono. Solo allora pubblicare gli asset Angular: file con hash prima di `index.html`. Se `index.html` è ancora in cache, invalidarlo o attendere la TTL breve; i nomi versionati evitano invalidazioni generalizzate. Conservare digest, task definition e asset della release precedente per rollback coerente. [Invalidazioni CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html).

Un rollback ECS può ripristinare il task precedente dopo un deployment fallito, anche con *deployment circuit breaker* configurato, ma non ripristina automaticamente dati, bucket o frontend. Il circuit breaker richiede una release precedente completata; per errori emersi dopo il completamento servono allarmi, intervento e una procedura di rollback. [Failure detection ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-failure-detection.html).

### Log CloudFront, ALB, container e audit CloudTrail

Abilitare gli **access log CloudFront** (standard logging v2 verso CloudWatch Logs o S3, secondo costi e consultazione) e gli **access log ALB** verso una destinazione supportata. I log ALB distinguono risposta del load balancer e del target; i container Node o Nginx/PHP scrivono su stdout/stderr, raccolti con `awslogs` in CloudWatch Logs. Propagare un request ID tra CloudFront, ALB e applicazione quando configurato, includendolo nei log senza dati personali o segreti. Impostare retention, cifratura e permessi dei log in base alla sensibilità dei dati. [CloudFront logging](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/standard-logging.html), [ALB logging](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-logs.html), [ECS awslogs](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html).

Una dashboard CloudWatch mostra richieste/errori CloudFront, `HTTPCode_Target_5XX_Count` e `UnHealthyHostCount` dell'ALB, CPU/memoria ECS e throttling/errori DynamoDB; gli allarmi devono avere soglie e destinatari verificati. AWS CloudTrail registra le **chiamate di gestione** a risorse AWS per audit: non è un access log HTTP della TodoList. Per le chiamate ai dati DynamoDB occorre configurare gli eventuali *data events* pertinenti, con costi e volume da valutare. [Monitoring AWS](07-observability-reliability-cost.md), [data events DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/logging-using-cloudtrail.html).

### Diagnosi di errori CDN, ALB, ECS, DynamoDB, DNS e TLS

| Sintomo | Primo controllo e causa probabile |
| --- | --- |
| `403/404` su asset o route SPA | Verificare OAC, bucket policy, object key, default root object e rewrite della route statica; distinguere il `404` legittimo dell'API. |
| `502` da CloudFront verso ALB | Verificare origin domain, certificato/chain e protocollo HTTPS; controllare `X-Cache` e log CloudFront. |
| `502/503` ALB | Controllare target healthy, porta/path `/health`, security group, timeout e log del target; `503` può indicare assenza di target disponibili. |
| Task ECS non avviato o unhealthy | Leggere service events, stop reason, log container, digest ECR, execution role, endpoint/NAT e risorse CPU/memoria. |
| DynamoDB `AccessDenied` o throttling | Controllare task role, ARN tabella, endpoint policy, hot key e metriche di capacità; backoff limitato per throttling, non per `AccessDenied`. |
| Dominio/TLS non funzionante | Verificare delega NS, Alias, validazione ACM, Region del certificato, nome dell'origin e certificato effettivamente servito. |

Seguire la richiesta dal browser a CloudFront, ALB, task e DynamoDB; non attribuire ogni `5xx` all'ultimo servizio. Una risposta `400` indica input errato e `404` può essere un Todo inesistente: cercare nei log applicativi prima di cambiare l'infrastruttura.

### Errori, health check, rollback e costi

`/health` deve rimanere economico e verificare la readiness essenziale del runtime: se interroga DynamoDB a ogni probe, un problema transitorio può far rimuovere tutti i target. Tenere un endpoint di salute e uno smoke test CRUD separati. Configurare timeouts, retry mirati e graceful shutdown; una release incompatibile con i dati richiede un rollback applicativo o migrazione correttiva, non soltanto la task definition precedente. Alarm e backup vanno provati.

Applicare TLS, IAM minimo, task privati, cifratura e retention dei log, aggiornamenti delle image, autorizzazione per lista e una regola WAF rate-based commisurata al traffico. Multi-AZ riduce il rischio di guasto di una AZ, ma non elimina errori di deploy o cancellazioni logiche; backup e restore coprono un rischio diverso. Le voci di costo da stimare sono **ALB, task Fargate sempre attivi, NAT Gateway o interface endpoint, richieste/egress CloudFront, S3, capacità DynamoDB, WAF e log**. NAT ed endpoint hanno modelli di costo diversi; confrontarli sul traffico reale e impostare budget/allarmi prima di produrre carico. [Sicurezza e costi AWS](07-observability-reliability-cost.md).

### ECS/Fargate vs Lambda/API Gateway con DynamoDB

| Scelta | Quando è utile | Trade-off principale |
| --- | --- | --- |
| ALB + ECS/Fargate | API Express o PHP con runtime/container esistente, traffico stabile, controllo del web server e del ciclo di deploy. | Task e ALB hanno costi anche con poco traffico; scaling e health check sono responsabilità operative. |
| Amazon API Gateway + AWS Lambda | API stateless a traffico variabile, funzioni brevi e modello a consumo; SDK DynamoDB e stesso contratto REST. | Limiti di durata e payload, cold start, packaging e integrazione HTTP diversi; PHP richiede un runtime/packaging compatibile da verificare. |

La variante Lambda non richiede una coda o nuovi microservizi per questa TodoList; scegliere in base a carico, latenza, team e costi misurati. Il frontend S3/CloudFront e la tabella DynamoDB possono restare gli stessi. [Compute e serverless AWS](04-compute-containers.md), [messaging e integrazione](06-serverless-messaging.md).

### Ambiente didattico economico vs deployment di produzione

Per una demo a basso costo, usare un ambiente temporaneo, limite di spesa, una lista sintetica e smantellare le risorse al termine. Ridurre task e log, scegliere capacità DynamoDB in base all'uso ed evitare NAT se gli endpoint necessari coprono davvero il traffico. Questo **non** è un profilo di disponibilità per produzione: un solo task o una sola AZ espongono a indisponibilità; ALB, CloudFront, WAF ed endpoint possono comunque generare costi anche con poche richieste.

In produzione mantenere almeno due AZ e task, dominio/certificati monitorati, autorizzazione per utente, backup con restore provato, allarmi, deployment reversibile e osservabilità con retention. Valutare WAF, limiti di richiesta e protezione dell'origin in base al rischio. Nessuno dei due scenari è stato distribuito qui: nomi, ruoli, policy e risorse devono essere istanziati e verificati nell'account e nella Region scelti.
