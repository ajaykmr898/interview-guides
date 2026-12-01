# Docker

Docker è una piattaforma per costruire, distribuire ed eseguire applicazioni in container. Questo capitolo riguarda il suo modello operativo; per kernel, processi e filesystem vedere [Fondamenti di Linux](../linux/29-linux-fundamentals.md).

## Indice

- [Modello Docker e isolamento](#modello-docker-e-isolamento)
- [Immagini e build](#immagini-e-build)
- [Esecuzione e risorse](#esecuzione-e-risorse)
- [Docker Compose](#docker-compose)
- [Sicurezza e produzione](#sicurezza-e-produzione)

## Modello Docker e isolamento

### Container vs macchine virtuali

Un **container** esegue processi isolati con namespace e può avere limiti di risorse; condivide il kernel dell'ambiente Docker. Una **macchina virtuale (VM)** avvia invece un sistema operativo guest con il proprio kernel sopra un hypervisor. Il container di norma richiede meno avvio e memoria, ma l'isolamento non equivale a quello di una VM e non rende sicuro codice non fidato per definizione.

Su Docker Desktop i container Linux girano dentro una VM Linux: condividono il kernel di quella VM, non il kernel Windows/macOS. Kernel e [processi](../linux/29-linux-fundamentals.md#processi-e-servizi) sono descritti nel capitolo Linux; qui conta il confine creato da Docker.

### Docker Engine, immagini, container e registry

**Docker Engine** comprende il daemon `dockerd`, che gestisce image, container, reti e volumi, e un'API (Application Programming Interface) usata dal client `docker`. Il client può parlare anche con un daemon remoto: percorsi di build e bind mount non hanno sempre lo stesso host. L'accesso all'API del daemon è una capacità amministrativa da proteggere.

Un'**image** è un artefatto immutabile di layer filesystem e configurazione; `docker run` ne crea un **container**, aggiungendo uno strato scrivibile temporaneo e avviando il processo configurato. Eliminare il container elimina quello strato, non l'image né i volumi nominati. Un **registry** conserva image per `pull`/`push`. Un tag come `app:stable` è un riferimento aggiornabile; un digest `sha256:...` identifica il contenuto, utile per riprodurre un deploy, ma va aggiornato deliberatamente quando esce una correzione.

`docker build` produce un'image dal Dockerfile e dal contesto; `docker pull` la scarica dal registry; `docker run` crea e avvia un container; `docker push` pubblica un'image taggata se si dispone delle autorizzazioni. Non chiamare «image» il processo in esecuzione.

## Immagini e build

### Dockerfile, build context, layer e cache

Un **Dockerfile** dichiara come costruire l'image. `FROM` sceglie la base, `WORKDIR` la directory delle istruzioni successive, `COPY` porta file dal *build context* nell'image e `RUN` esegue un comando **durante la build**. `CMD` definisce il comando predefinito **all'avvio**; `ENTRYPOINT` in forma exec fissa l'eseguibile principale e può ricevere argomenti da `CMD`. Gli argomenti passati a `docker run image ...` sostituiscono `CMD`, non l'`ENTRYPOINT` in forma exec. Usare la forma JSON exec per il processo principale quando deve ricevere direttamente i segnali.

Il contesto è il percorso finale di `docker build -t app:demo .`: `COPY` non può leggere liberamente file fuori da `.`. `.dockerignore` esclude file prima che entrino nel contesto, riducendo trasferimento e rischio di copiare `.git`, `.env` o `node_modules`. Le istruzioni che cambiano il filesystem producono layer riutilizzabili; una modifica ai file copiati invalida la cache delle istruzioni dipendenti. Copiare prima manifest e lockfile, installare dipendenze, poi copiare il codice permette di riusare l'installazione quando cambia solo il sorgente. Cancellare in un layer successivo un segreto già copiato non lo rimuove dalla storia dell'image.

`EXPOSE 3000` documenta la porta attesa dal processo, **non** la pubblica sull'host: occorrono `docker run -p ...` o `ports` in Compose. `USER` imposta l'identità predefinita del processo; `ENV` definisce valori nell'image, mentre `ARG` è un parametro di build. Nessuno dei due è adatto a conservare credenziali.

### Build multi-stage e immagine finale

Una *multi-stage build* usa più `FROM`: compila o testa in uno stage e copia nell'ultimo solo gli artefatti necessari con `COPY --from=build`. Riduce tool e file nell'image finale, ma non elimina dipendenze runtime indispensabili: un bundle Node che importa moduli deve averli anche nello stage finale. Per un server senza fase di compilazione lo stage aggiuntivo può non offrire vantaggi.

BuildKit può riusare cache di build e montare temporaneamente cache o secret durante un `RUN`; i secret mount non restano nell'image, salvo che la build ne copi il contenuto negli artefatti. Evitare `ARG`/`ENV` per token: possono comparire in metadata o layer. Pinning della base per digest aumenta la riproducibilità, mentre richiede aggiornamenti espliciti per ricevere fix.

### Esempio Dockerfile

Esempio per un'app Node con `package.json`, `package-lock.json` e `server.js`: predisporre `.dockerignore` per escludere `node_modules`, `.env` e altri file non necessari. `npm ci` usa il lockfile e fallisce se non è coerente; `--omit=dev` lascia fuori le dipendenze di sviluppo. L'app deve ascoltare sulla porta 3000 e non richiedere scritture in `/app` come utente `node`.

```dockerfile
FROM node:lts-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Il tag `node:lts-alpine` è mobile e pratico per l'esempio, non una garanzia di build identiche nel tempo. Alpine può richiedere verifiche di compatibilità con moduli nativi; scegliere la base dopo aver misurato sicurezza, dimensione e compatibilità.

## Esecuzione e risorse

### CLI e ciclo di vita del container

Il processo avviato da `CMD`/`ENTRYPOINT` è normalmente il **PID 1** nel container: quando termina, il container passa a `exited` con il suo exit code. `docker stop` invia il segnale di arresto configurato, poi forza la terminazione allo scadere del timeout; l'app deve gestire lo shutdown e chiudere le risorse. `docker exec` avvia un processo aggiuntivo solo in un container in esecuzione, non ne cambia l'image.

| Comando | Risultato utile | Limite |
| --- | --- | --- |
| `docker build -t app:demo .` / `docker images` | Costruisce un'image dal contesto corrente / elenca image locali. | Il tag può essere riassegnato. |
| `docker pull image:tag` / `docker push image:tag` | Scarica / pubblica un'image nel registry. | `push` richiede accesso e nome del repository corretti. |
| `docker run -d --name app -p 127.0.0.1:3000:3000 app:demo` | Crea e avvia un container, pubblicando la porta solo su loopback dell'host. | Il processo deve ascoltare su `0.0.0.0:3000` nel container. |
| `docker ps` / `docker ps -a` | Elenca container attivi / anche terminati. | Un container assente può essere stato rimosso. |
| `docker logs app` / `docker exec -it app sh` | Legge stdout/stderr / apre una shell nel container attivo. | `exec` non funziona dopo l'arresto. |
| `docker inspect app` | Espone stato, mount, rete, health ed exit code in JSON. | Può rivelare configurazione sensibile. |
| `docker stop app` / `docker rm app` | Arresta / rimuove un container fermo. | `rm` elimina il writable layer, non i volumi nominati. |

Usare `docker run` con `--name app` solo se quel nome è libero; la tabella mostra effetti, non una sequenza da eseguire alla cieca. Per l'uso dei comandi e degli exit status della shell vedere [Bash](../linux/30-bash-commands-scripting.md#comandi-e-composizione).

### Volumi, bind mount e reti

Lo strato scrivibile appartiene al container: ricrearlo può perdere file non persistiti. `COPY` inserisce file nell'image durante la build; un mount collega dati **a runtime** senza ricostruire l'image. Un **volume nominato** è gestito da Docker e sopravvive alla rimozione del container; è adatto a dati applicativi persistenti. Un **bind mount** collega un percorso dell'host al container, utile per sorgenti o configurazione in sviluppo, ma dipende dal filesystem e dai permessi dell'host. Entrambi possono *nascondere* i file preesistenti nel punto di mount; un volume vuoto può essere inizializzato con i file già presenti nell'image. Persistenza non significa backup: pianificare copia e ripristino dei dati.

Una rete **bridge** collega container sullo stesso host Docker. Su una rete definita dall'utente, Docker fornisce risoluzione dei nomi dei container; Compose crea una rete di progetto e usa i nomi dei servizi. `localhost` dentro il container indica il container stesso. `EXPOSE` non apre una porta all'esterno; `-p HOST_PORT:CONTAINER_PORT` pubblica il servizio sull'host. Senza indirizzo host esplicito, la porta può essere raggiungibile da altre macchine: scegliere il bind e le regole di rete in base all'esposizione voluta. La comunicazione fra container sulla stessa rete non richiede una porta pubblicata sull'host.

### Variabili d'ambiente, configurazione e segreti

Passare configurazione di runtime con `docker run -e NOME=valore` o con `environment`/`env_file` di Compose, dopo averla validata nell'app. I valori nell'ambiente possono essere visibili a processi e strumenti di ispezione; non scriverli in Dockerfile, layer o log. Per secret a runtime Compose può montare file per servizio, come spiegato [più sotto](#configurazione-e-comandi); per secret necessari **durante la build** usare i mount temporanei di BuildKit, non `ARG`. Per il confine fra configurazione, release e [segreti](../engineering/15-architecture-devops.md#container-e-deployment) vedere il capitolo DevOps.

## Docker Compose

Docker Compose V2 usa la sintassi `docker compose` per definire e gestire un'applicazione con più container. Legge preferibilmente `compose.yaml`: il file descrive i servizi e le risorse del progetto, non costruisce da solo un'image.

| Strumento | Responsabilità |
| --- | --- |
| `Dockerfile` | Definisce come costruire una singola image; `docker build` la produce. |
| Docker Compose | Definisce in `compose.yaml` servizi, reti, volumi e configurazione e li avvia su un Docker Engine. |
| Kubernetes | Orchestra workload containerizzati su un cluster, con gestione dichiarativa e riconciliazione; non legge `compose.yaml` come sostituto dei propri manifest. |

### Servizi, reti e dipendenze

Ogni voce di `services` usa `image` oppure `build` (un contesto con Dockerfile), con porte, mount e variabili propri. Compose crea una rete predefinita del progetto: i servizi collegati si raggiungono per nome, per esempio `db:5432`; `localhost` dentro `app` indica `app`, non il database. `networks` definisce reti aggiuntive per limitare la comunicazione; `volumes` dichiara dati persistenti fuori dallo strato scrivibile del container. `docker compose down` rimuove container e reti del progetto, ma conserva normalmente i volumi nominati; `down -v` li elimina.

`depends_on` nella forma breve ordina l'avvio, senza attendere che il servizio accetti richieste. Con `condition: service_healthy`, Compose attende l'health check del servizio dipendente **all'avvio**; l'app deve comunque gestire interruzioni successive, credenziali errate e migrazioni non pronte. Un health check misura solo la condizione che verifica, non tutta la readiness applicativa.

### Configurazione e comandi

`environment` passa valori al processo nel container; `env_file` carica variabili da un file. Il `.env` di progetto o l'ambiente della shell alimenta l'interpolazione `${VAR}` del file Compose, ma non inietta automaticamente ogni variabile nei container: serve un riferimento in `environment` o `env_file`. Per credenziali, preferire `secrets`: Compose le monta come file in `/run/secrets/<nome>` solo nei servizi autorizzati; l'app deve leggerle da lì. Anche un file secret va protetto e tenuto fuori dal repository.

| Comando Compose V2 | Uso |
| --- | --- |
| `docker compose config` | Risolve e valida la configurazione; può mostrare valori sensibili interpolati. |
| `docker compose up -d --build` | Costruisce se richiesto e avvia i servizi in background. |
| `docker compose ps` / `docker compose logs -f app` | Mostra stato e log del servizio `app`. |
| `docker compose exec app sh` | Apre una shell nel container `app` già avviato. |
| `docker compose run --rm app <comando>` | Avvia un processo temporaneo con la configurazione del servizio. |
| `docker compose down` | Ferma e rimuove container e reti del progetto, conservando i volumi nominati. |

Per casi specifici: `profiles` attiva servizi opzionali con `--profile`; più file `-f` si uniscono nell'ordine indicato, con override da verificare tramite `config`. `docker compose up --watch` richiede regole `develop.watch` e serve al ciclo di sviluppo. `docker compose up --scale app=3` crea più repliche locali, ma una porta host fissa per replica può entrare in conflitto; Compose non offre da solo l'orchestrazione multi-host di Kubernetes.

### Esempio Compose

Con il Dockerfile precedente, l'app Node deve ascoltare su `0.0.0.0:3000` e usare `DB_HOST`, `DB_PASSWORD` e i valori predefiniti `postgres` per utente/database. Impostare `DB_PASSWORD` nell'ambiente locale prima di usare Compose, senza salvarla nel repository. La porta dell'app è accessibile solo dall'host; PostgreSQL non pubblica porte. Il volume usa il percorso dell'image ufficiale PostgreSQL 18.

```yaml
services:
  app:
    build: .
    ports: ["127.0.0.1:3000:3000"]
    environment:
      DB_HOST: db
      DB_PASSWORD: "${DB_PASSWORD:?impostare DB_PASSWORD}"
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_PASSWORD: "${DB_PASSWORD:?impostare DB_PASSWORD}"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U postgres"]
      interval: 5s
      retries: 5
    volumes: ["db_data:/var/lib/postgresql"]
volumes:
  db_data:
```

`pg_isready` verifica che PostgreSQL accetti connessioni TCP, non che l'app possa autenticarsi o che lo schema sia migrato. La password in `environment` rende l'esempio breve per sviluppo locale: per un uso reale prevedere un secret e un'app capace di leggerlo dal file montato.

## Sicurezza e produzione

### Health check, log e troubleshooting

Un container può essere `created`, `running` o `exited`; un `HEALTHCHECK` aggiunge uno stato distinto (`starting`, `healthy`, `unhealthy`) mentre il processo gira. Il comando di check deve verificare una capacità significativa, non solo che il processo esista. Un risultato `unhealthy` **non** riavvia da solo il container con le normali restart policy: queste reagiscono all'uscita del processo. `depends_on: condition: service_healthy` aspetta il check iniziale, senza garantire disponibilità futura. Un container privo di health check non diventa `healthy` per il solo fatto di essere `running`.

Per diagnosticare: `docker ps -a` mostra stato e uscita, `docker logs` stdout/stderr, `docker inspect` dettaglia `State.ExitCode`, health, mount e rete; `docker exec` aiuta solo se il processo è ancora attivo. Distinguere fallimento di build (contesto/lockfile), errore di avvio (comando o permessi), `OOMKilled` e limiti di memoria, porta non pubblicata o backend non raggiungibile. Le cause di [CPU, memoria e porte](../linux/29-linux-fundamentals.md#rete-e-diagnosi) si osservano anche sull'host; le [metriche e tracing](../engineering/15-architecture-devops.md#observability) hanno la definizione generale nel capitolo DevOps.

### Isolamento, privilegi e supply chain

Eseguire l'app come utente non root (`USER` nel Dockerfile) e concedere solo capability, mount e accessi di rete necessari. Evitare `--privileged` e il mount del socket Docker in workload non fidati: chi controlla il daemon può agire sull'host. La modalità rootless esegue daemon e container in uno user namespace con privilegi ridotti, ma richiede compatibilità dell'ambiente e non rende sicura un'image vulnerabile.

Scegliere image di origine verificabile, aggiornare basi e dipendenze, eseguire scansioni delle vulnerabilità e valutare provenienza e contenuto dell'artefatto. Una scansione non prova assenza di difetti; un digest evita cambiamenti silenziosi del tag, ma congela anche vulnerabilità finché non viene aggiornato. Non includere credenziali nei layer: rimuoverle con un `RUN` successivo non cancella la loro esposizione precedente.

### Immagini ottimizzate e pratiche di produzione

Ridurre contesto e dipendenze, ordinare il Dockerfile per riusare la cache e usare multi-stage quando separa davvero build e runtime. Una base più piccola può ridurre download e superficie d'attacco, ma Alpine, `scratch` o distroless possono mancare di librerie e strumenti richiesti: verificare compatibilità e diagnosi prima di adottarli. Limitare CPU e memoria con opzioni come `--cpus` e `--memory` secondo misure reali; senza limiti un container può competere per le risorse dell'host.

Per produzione, trattare image come artefatti versionati, configurare shutdown, restart policy e health check coerenti con l'app, mantenere dati in volumi con backup testati e inviare i log a un sistema gestito. `on-failure` riavvia dopo uscita non zero; `always` e `unless-stopped` hanno semantiche diverse dopo uno stop manuale: scegliere in base al servizio, non per abitudine. Compose resta utile per ambienti controllati, ma non fornisce da solo scheduling e riconciliazione multi-host. Per [pipeline, rilascio e rollback](../engineering/15-architecture-devops.md#ci-e-cd) vedere il capitolo generale.
