# Jenkins e CircleCI

Jenkins e CircleCI sono piattaforme per eseguire pipeline di CI/CD (Continuous Integration e Continuous Delivery/Deployment). Questo capitolo riguarda la loro configurazione e operatività; per le [definizioni generali di CI/CD](../engineering/15-architecture-devops.md#pipeline-e-rilascio) vedere il capitolo DevOps.

## Indice

- [Pipeline e fasi](#pipeline-e-fasi)
- [Jenkins](#jenkins)
- [CircleCI](#circleci)
- [Operatività e confronto](#operativita-e-confronto)

## Pipeline e fasi

### Trigger, build, test, artefatti e deploy

Una pipeline parte da un evento del sistema di versionamento (VCS, *Version Control System*), da un'esecuzione pianificata o manuale. Associa il run a una revisione del codice, esegue checkout, build e test, poi può pubblicare un **artefatto** identificabile e promuoverlo verso un ambiente. In Continuous Delivery il deploy può richiedere approvazione; in Continuous Deployment avviene automaticamente dopo i controlli previsti. Per [quality gate e release](../engineering/15-architecture-devops.md#pipeline-e-rilascio) vale il modello generale del repository.

L'artefatto è l'output da distribuire (per esempio un pacchetto o un'image), mentre test e controlli ne verificano l'idoneità. Conviene costruirlo una volta e promuovere **la stessa versione** tra ambienti: una nuova build dal medesimo branch potrebbe produrre un risultato diverso. Un comando che termina con errore fa fallire lo step; le fasi dipendenti non proseguono normalmente, mentre notifiche o cleanup possono essere configurati per eseguirsi anche dopo il fallimento. Un deploy completato richiede comunque verifica dell'applicazione nel target.

## Jenkins

### Controller, agent, executor e workspace

Il **controller** Jenkins conserva configurazione e stato dei job, pianifica le esecuzioni e coordina gli **agent**. Un agent è un ambiente di esecuzione (macchina, VM o container) che offre uno o più **executor**, cioè slot per task concorrenti. Il **workspace** è la directory di lavoro sul relativo agent; non è un archivio affidabile per passare artefatti fra agent o run. Label e disponibilità degli executor determinano dove e quando parte un job: `agent any` non promette una macchina o tool specifici.

Distribuire le build sugli agent evita di caricare il controller; la documentazione Jenkins raccomanda in genere zero executor sul controller. Tool, permessi, plugin e capacità dell'agent vanno però gestiti dal team. Per build riproducibili, dichiarare l'ambiente e non basarsi su file lasciati da run precedenti.

### Jenkinsfile: Declarative vs Scripted Pipeline

Il **`Jenkinsfile`** versiona la pipeline insieme al codice. Uno **stage** raggruppa passaggi visibili nel run; uno **step** esegue un'azione, per esempio `sh`, `checkout` o `archiveArtifacts`. Se il Jenkinsfile proviene da SCM, Declarative Pipeline esegue normalmente il checkout predefinito; `checkout scm` permette di renderlo esplicito quando serve. Lo stage non crea da solo un processo o un ambiente isolato.

| Stile | Struttura | Quando conviene e limite |
| --- | --- | --- |
| **Declarative** | `pipeline { agent ...; stages { stage { steps { ... } } } }` | Impone una struttura leggibile con direttive per condizioni, post-azioni e parallelismo; logiche molto dinamiche richiedono `script {}` o una libreria. |
| **Scripted** | Codice Groovy Pipeline con `node { ... }` e `stage(...)` | Offre più controllo sul flusso e sull'allocazione dell'agent, ma richiede maggior disciplina per mantenere leggibilità e gestione degli errori. |

Entrambi usano gli step Pipeline; `node` in Scripted alloca executor e workspace, mentre `agent` indica dove eseguire la Pipeline o uno stage Declarative. Lo Scripted resta soggetto al modello di esecuzione e ai permessi Jenkins, quindi non equivale a Groovy arbitrario eseguito senza vincoli.

### Esempio Jenkinsfile

Esempio minimo per un `Jenkinsfile` letto dal repository, con agent Unix, `make` e target `build` e `test`:

```groovy
pipeline {
  agent any
  stages {
    stage('Build') { steps { sh 'make build' } }
    stage('Test') { steps { sh 'make test' } }
  }
}
```

`agent any` seleziona un executor disponibile; `sh` esegue i comandi sul suo agent. Se `make build` fallisce, lo stage `Test` non viene eseguito. L'esempio presuppone che l'agent abbia `make` e che il repository sia stato caricato dal job SCM; non pubblica artefatti né distribuisce l'app.

## CircleCI

### config.yml, job, workflow ed executor

CircleCI legge `.circleci/config.yml` dal repository. `version: 2.1` seleziona lo schema di configurazione; un **job** elenca gli step da eseguire in un ambiente definito dall'**executor**, mentre un **workflow** orchestra uno o più job. `docker` esegue il job in un container Linux, `machine` in una VM; sono disponibili anche executor per altre piattaforme secondo l'offerta usata. L'executor sceglie l'ambiente, non è uno step della pipeline.

Nel workflow `requires` dichiara le dipendenze: i job senza dipendenza possono partire in parallelo se c'è capacità disponibile, quelli a valle attendono gli upstream richiesti. Ogni job ha un ambiente separato; il checkout e i file generati da un job non compaiono automaticamente in un altro. Il workflow descrive l'ordine e i gate, non sostituisce gli step del job.

### Esempio config.yml

Esempio minimo di `.circleci/config.yml` per lo stesso progetto:

```yaml
version: 2.1
jobs:
  verify:
    docker:
      - image: cimg/base:current
    steps:
      - checkout
      - run: make build
      - run: make test
workflows:
  ci:
    jobs:
      - verify
```

Il job `verify` avvia l'image base, esegue `checkout` e poi i due target `make`; il workflow `ci` lo richiama. Un `run` che esce con codice non zero fa fallire il job. `cimg/base:current` è un tag mobile adatto all'esempio; per riprodurre le build nel tempo fissare una versione dell'image e aggiornarla con criterio. Questo YAML richiede un `Makefile` con i target indicati.

## Operatività e confronto

### Docker, cache, artefatti e parallelismo

Con Jenkins, un agent Docker in Declarative Pipeline o gli step `docker.image(...).inside { ... }` richiedono il **Docker Pipeline plugin** e accesso a un Docker daemon compatibile con il workspace dell'agent. Su CircleCI l'executor `docker` fornisce un container di esecuzione, ma costruire image con comandi Docker richiede `setup_remote_docker` o un executor `machine` adatto. Per layer, Dockerfile e registry vedi [Docker](32-docker.md); la disponibilità del daemon e i privilegi necessari sono questioni operative della pipeline.

| Dato | Jenkins | CircleCI |
| --- | --- | --- |
| **Cache** | Cache locale/tool o soluzione configurata, eventualmente tramite plugin; il workspace non garantisce riuso. | `restore_cache`/`save_cache` accelerano dipendenze fra run con chiavi adeguate, per esempio legate al lockfile. |
| **File fra fasi** | Sullo stesso agent possono restare nel workspace; tra agent usare `stash`/`unstash` o storage condiviso. | `persist_to_workspace`/`attach_workspace` passano file ai job successivi dello stesso workflow. |
| **Artefatto consultabile** | `archiveArtifacts` conserva file del run secondo la policy di retention; non li pubblica automaticamente in un registry. | `store_artifacts` rende file del job scaricabili secondo la retention configurata. |

La cache è un'ottimizzazione: un miss non deve cambiare il risultato della build. Un artefatto destinato al deploy va versionato e conservato nel repository appropriato, non affidato alla cache. Jenkins offre `parallel` e `matrix` per stage o varianti; CircleCI esegue job indipendenti in parallelo e `parallelism` replica un job per suddividere test, ma lo split va configurato. Più concorrenza può ridurre la latenza, aumentando uso di executor, code, costi e rischio di conflitti su risorse condivise.

### Variabili d'ambiente, credenziali e Secret

Le variabili d'ambiente configurano job ed executor, ma non sono un deposito sicuro per password. In Jenkins conservare le credenziali nello store e associarle al job per ID, per esempio con `withCredentials` (Credentials Binding plugin), restringendo lo scope allo step necessario. In CircleCI usare variabili di progetto o **contexts** per condividere credenziali con accesso controllato; i valori non vanno inseriti nel YAML versionato.

Il mascheramento nei log riduce esposizioni accidentali ma non impedisce a codice della pipeline di leggere o inviare fuori un secret: evitare `echo`, tracing di shell e interpolazione di valori sensibili nei comandi. Proteggere branch, revisioni di plugin/orb e approvazioni dei job di deploy; non dare credenziali di produzione a job che eseguono modifiche non fidate.

### Trigger, approvazioni e rollback

Jenkins può reagire a webhook del VCS, polling SCM, cron o avvii manuali; CircleCI supporta trigger dal VCS, schedulati, via API e manuali. Filtri su branch/tag e condizioni determinano quali run arrivano al deploy: una pipeline verde su un branch non autorizza automaticamente la produzione.

Per un gate manuale Jenkins offre `input` (step o direttiva di stage); in CircleCI un job `type: approval` nel workflow sospende i job successivi che lo dichiarano in `requires`. L'approvazione autorizza la continuazione, non verifica che il rilascio sia sano. In caso di regressione si promuove un artefatto precedente o si usa il rollback del target; la pipeline deve poi verificare lo stato ottenuto. Né Jenkins né CircleCI invertono automaticamente dati scritti o migrazioni incompatibili; per il caso Kubernetes vedi [rollout e rollback](../../guides/kubernetes/06-delivery-operations-troubleshooting.md#kubectl-apply-diff-e-rollout).

### Jenkins vs CircleCI: differenze e trade-off

| Aspetto | Jenkins | CircleCI |
| --- | --- | --- |
| **Gestione** | Il team gestisce controller, agent, aggiornamenti, plugin e backup; forte controllo sull'ambiente. | CircleCI Cloud gestisce il servizio; CircleCI Server richiede gestione propria. Un self-hosted runner sposta l'esecuzione su infrastruttura del team, senza rendere Cloud self-hosted. |
| **Pipeline ed estensioni** | Groovy/Jenkinsfile e plugin offrono molta flessibilità, ma introducono compatibilità e manutenzione da governare. | YAML, reusable config e orb favoriscono riuso dichiarativo, con dipendenza dalle funzionalità e versioni della piattaforma. |
| **Esecuzione e costo** | Agent e capacità sono scelti e amministrati dal team; contano infrastruttura e lavoro operativo. | Executor gestiti o runner propri; contano consumo, concorrenza, limiti del piano e gestione dei runner. |

Le **Shared Libraries** Jenkins riusano codice Pipeline fra repository, ma una libreria *trusted* va protetta perché può avere privilegi elevati sul controller. CircleCI riusa command, job ed executor parametrizzati e distribuisce configurazione tramite **orb**: versionarli e valutarne la provenienza evita cambiamenti inattesi. Matrix e job paralleli aiutano test su più ambienti, ma non eliminano code o dipendenze. Un Jenkinsfile non si trasferisce direttamente in CircleCI YAML: trigger, credenziali, step, plugin ed executor richiedono una mappatura esplicita.
