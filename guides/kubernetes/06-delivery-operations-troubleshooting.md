# Delivery, operatività e troubleshooting Kubernetes

La **delivery Kubernetes** applica manifest allo stato desiderato del cluster e verifica che i controller portino i workload a uno stato utilizzabile. L'accettazione di un manifest da parte dell'API non prova che i Pod siano pronti o che l'applicazione funzioni.

## Indice

- [Manifest e rollout](#manifest-e-rollout)
- [Osservabilità e diagnosi](#osservabilita-e-diagnosi)
- [Gestione del cluster](#gestione-del-cluster)

## Manifest e rollout

### kubectl apply, diff e rollout

`kubectl` interroga l'API e invia modifiche dichiarative; la [riconciliazione](01-cluster-architecture-api.md#cluster-e-componenti) avviene poi in modo asincrono. Per una verifica mirata:

| Comando | Uso |
| --- | --- |
| `kubectl diff -f manifest.yaml` | Confronta stato corrente e stato che verrebbe applicato; exit code `1` indica differenze, valori maggiori di `1` un errore. |
| `kubectl apply -f manifest.yaml` | Crea o aggiorna le risorse dichiarate; non attende che l'app sia pronta. |
| `kubectl get pods -n app -o wide` | Mostra fase, readiness, riavvii e node dei Pod nel namespace. |
| `kubectl describe pod NOME -n app` | Espone condizioni, stato dei container e eventi recenti. |
| `kubectl logs NOME -n app --previous` | Legge i log dell'istanza precedente del container, se ancora disponibili. |
| `kubectl exec -n app NOME -- cat /etc/hostname` | Esegue un comando disponibile nel container attivo per una diagnosi puntuale; le modifiche locali non sono una configurazione durevole. |

Per un Deployment, `kubectl rollout status deployment/api -n app` segue l'avanzamento; `kubectl rollout history deployment/api -n app` mostra le revisioni conservate e `kubectl rollout undo deployment/api -n app` ripristina la precedente, se esiste. Il rollback riguarda il template dei Pod, **non** migrazioni di schema, dati o effetti esterni: progettare modifiche compatibili fra vecchia e nuova versione. La cronologia dipende dai ReplicaSet conservati.

`RollingUpdate` sostituisce gradualmente i Pod: `maxSurge` limita quelli aggiuntivi, `maxUnavailable` quelli che possono mancare. Richiede capacità e [readiness](02-workloads-scheduling.md#readiness-liveness-e-startup-probe) coerenti con il traffico. `Recreate` termina i vecchi Pod prima di crearne di nuovi e comporta un'interruzione per quel Deployment. Nessuna delle due strategie rende automaticamente compatibili le versioni dell'applicazione.

### Kustomize, Helm e ambienti

Mantieni una base di manifest riusabile e varia solo ciò che dipende dall'ambiente. **Kustomize** compone base e overlay tramite patch e trasformazioni dei manifest; è utilizzabile anche da `kubectl`, per esempio con `kubectl apply -k overlays/prod`. **Helm** distribuisce un *Chart* parametrizzato tramite values e registra una *release*: `helm upgrade` e `helm rollback` operano sulle revisioni della release, diverse dalle revisioni di un Deployment. Entrambi sono strumenti di rilascio, non nuovi tipi di workload Kubernetes.

Kustomize è utile per piccole varianti di YAML senza gestire una release; Helm facilita distribuzione e aggiornamento di pacchetti, ma template e valori richiedono attenzione per capire il manifest effettivo. Il rollback di Helm non annulla modifiche ai dati applicativi.

Separa valori e credenziali per ambiente, versiona Chart o overlay e controlla i manifest risultanti prima dell'applicazione. Non salvare Secret in chiaro nel repository: vedi [configurazione e distribuzione dei Secret](04-configuration-storage.md#configmap-e-secret). Per fasi, approvazioni e rollback della pipeline in generale vedi [CI e CD](../../topics/engineering/15-architecture-devops.md#pipeline-e-rilascio).

## Osservabilità e diagnosi

### Eventi, log, metriche e capacità

Le condizioni e gli **eventi** spiegano decisioni recenti di scheduler e kubelet; `describe` li collega alla risorsa, ma gli eventi non sono una cronologia durevole. `logs` legge l'output dei container disponibile sul node: per ricerca storica, correlazione e allarmi serve una raccolta esterna. Per il quadro generale vedi [Observability](../../topics/engineering/15-architecture-devops.md#observability).

`kubectl top pod -n app` e `kubectl top node` mostrano consumo recente di CPU e memoria solo se è disponibile **Metrics Server** o un'implementazione della Metrics API. Le metriche per dashboard e storico richiedono strumenti aggiuntivi. Confronta consumo, `requests` e `limits`: request troppo alte possono impedire lo scheduling, limit CPU strette causano throttling e limit memoria strette possono causare OOM. L'**HPA (HorizontalPodAutoscaler)** varia le repliche in base alle metriche configurate, ma non aggiunge capacità ai node né risolve da solo un collo di bottiglia esterno; vedi [risorse e autoscaling](02-workloads-scheduling.md#request-limit-e-autoscaling).

### Pod Pending, CrashLoopBackOff e ImagePullBackOff

`Pending` è una fase del Pod: controlla eventi di scheduling, capacità, taint, vincoli e PersistentVolumeClaim (PVC) non associati. `CrashLoopBackOff` e `ImagePullBackOff` sono motivi di attesa mostrati per un container, **non fasi del Pod**:

| Segnale | Verifica iniziale |
| --- | --- |
| `CrashLoopBackOff` | Il processo termina ripetutamente: leggi exit code, `kubectl logs --previous`, configurazione, eventuale `OOMKilled` e probe liveness. |
| `ImagePullBackOff` | Il pull fallisce e viene ritentato: verifica nome/tag o digest dell'image, autorizzazione al registry, Secret per il pull e raggiungibilità dal node. |

Parti da `get pods -o wide` per individuare Pod e node, poi `describe pod` per condizioni ed eventi. Se il container è partito, passa ai log; se non è stato schedulato, esamina risorse, vincoli e PVC; se non può scaricare l'image, controlla registry e rete del node. Una pressione di CPU, memoria o spazio sul node può impedire il rilascio anche con manifest valido.

### Probe, rete e problemi di rilascio

Una **readiness** fallita esclude il Pod dagli endpoint idonei del Service; una **liveness** fallita provoca il riavvio del container, mentre una **startup probe** può rinviare le altre verifiche durante l'avvio. Se il rollout si blocca, confronta probe, porta, tempi di avvio e log prima di aumentare le soglie: vedi [salute dei workload](02-workloads-scheduling.md#readiness-liveness-e-startup-probe).

Se i Pod sono pronti ma il traffico fallisce, verifica in ordine selector del Service, EndpointSlice, `port`/`targetPort`, DNS e NetworkPolicy; confronta una chiamata al Pod con una al Service per isolare il livello guasto. La [diagnosi di rete](03-services-networking.md#porte-selector-endpoint-e-connessioni) approfondisce questi controlli. Dopo il rilascio, verifica anche errori applicativi e dipendenze: `rollout status` conferma l'avanzamento del controller, non il successo funzionale.

## Gestione del cluster

### Upgrade, compatibilità API e alta disponibilità

Prima di un upgrade, controlla release notes, API deprecate o rimosse nei manifest e nelle CustomResourceDefinition (CRD), controller installati e [version skew supportato](https://kubernetes.io/releases/version-skew-policy/). In un cluster gestito con `kubeadm` si aggiornano prima i componenti del control plane e poi i node; i node da aggiornare vanno drenati secondo la procedura applicabile. Disponibilità delle repliche, capacità residua e PodDisruptionBudget (PDB) condizionano le interruzioni durante il drain.

Un control plane ad alta disponibilità usa componenti ridondanti e un etcd con quorum: riduce il punto singolo di guasto dell'API, ma non garantisce la disponibilità dei workload. Servono anche repliche distribuite e dipendenze resilienti; vedi [architettura del cluster](01-cluster-architecture-api.md#cluster-e-componenti) e [scheduling](02-workloads-scheduling.md#affinity-taint-e-distribuzione-dei-pod).

### Backup di etcd e cluster gestiti

**etcd** conserva gli oggetti e lo stato dell'API Kubernetes. In un cluster self-managed occorrono snapshot protetti, conservazione e prove di ripristino coerenti con la configurazione del control plane. Il backup di etcd **non** salva automaticamente i dati applicativi nei volumi o nei database: per questi servono backup separati, vedi [dati stateful](04-configuration-storage.md#statefulset-backup-e-ripristino).

In un cluster gestito il provider può occuparsi di control plane, upgrade e ripristino di etcd, ma copertura e tempi dipendono dal servizio. Il team resta responsabile di manifest, accessi, dati applicativi e piano di recupero; verificare esplicitamente quali componenti e backup copre il contratto del provider.
