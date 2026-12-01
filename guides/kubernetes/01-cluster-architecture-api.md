# Architettura del cluster e API Kubernetes

Kubernetes è una piattaforma per dichiarare ed eseguire workload containerizzati su un **cluster**. L'API (Application Programming Interface) conserva lo stato desiderato; i controller cercano di avvicinare lo stato reale a quello richiesto, anche dopo guasti o cambiamenti. Per image e isolamento dei container vedere [Docker](../../topics/devops/32-docker.md).

## Indice

- [Cluster e componenti](#cluster-e-componenti)
- [Stato desiderato e oggetti API](#stato-desiderato-e-oggetti-api)
- [Estensibilità e confini](#estensibilita-e-confini)

## Cluster e componenti

### Control plane e worker node

Un cluster comprende un **control plane**, che espone l'API e coordina le risorse, e uno o più **worker node**, che eseguono i workload. Un **node** è una macchina fisica o virtuale registrata nel cluster; un **Pod** è l'unità schedulata su un node e può contenere uno o più container che condividono rete e volumi. Cluster, node, Pod e container indicano quindi livelli diversi, non repliche dello stesso oggetto.

La separazione dei ruoli è logica: in cluster piccoli componenti del control plane e workload possono condividere macchine; in produzione la topologia dipende dai requisiti di disponibilità. Il control plane decide *dove* e *quanti* Pod servono, ma l'esecuzione effettiva dipende dai node e dal runtime.

### API server, etcd, scheduler e controller manager

| Componente | Responsabilità | Distinzione utile |
| --- | --- | --- |
| `kube-apiserver` | Espone e valida la Kubernetes API; è il punto di accesso dei client e degli altri componenti. | Una richiesta accettata non implica che il workload sia già pronto. |
| `etcd` | Conserva i dati del cluster usati dall'API, inclusi gli oggetti e la configurazione. | La perdita dei dati di etcd può compromettere lo stato del cluster; richiede protezione e backup. |
| `kube-scheduler` | Assegna a un node i Pod ancora senza assegnazione, considerando vincoli e risorse disponibili. | Sceglie il node; non avvia direttamente i container. |
| `kube-controller-manager` | Esegue controller che osservano gli oggetti API e riconciliano lo stato, per esempio creando Pod mancanti. | La riconciliazione è continua e asincrona. |

Il `cloud-controller-manager`, quando usato, integra l'API del cloud provider per risorse come node e load balancer. È distinto dai controller generali e può non essere presente in un cluster locale o con altre integrazioni.

### Kubelet, runtime, kube-proxy e DNS

Su ogni worker node il **kubelet** osserva i Pod assegnati e chiede al **container runtime** di avviare e mantenere i container. Il runtime comunica con kubelet tramite la CRI (Container Runtime Interface); Kubernetes non richiede Docker Engine sul node. Per la differenza fra image e container rinvia al [capitolo Docker](../../topics/devops/32-docker.md#modello-docker-e-isolamento).

`kube-proxy`, dove presente, configura regole di rete per i Service; alcune implementazioni di rete svolgono questo ruolo senza eseguirlo. Il DNS (Domain Name System) del cluster, in genere fornito da un add-on, risolve i nomi dei Service. Entrambi sono importanti per la raggiungibilità, ma non creano né schedulano Pod: il comportamento di [Service e DNS](03-services-networking.md#rete-del-cluster-e-discovery) è nel capitolo networking.

## Stato desiderato e oggetti API

### Riconciliazione e stato osservato

Un controller confronta lo stato **desiderato** dichiarato nell'oggetto con quello **osservato** e avvia azioni correttive. Se un Deployment richiede tre repliche ma ne restano due, i controller creano un Pod sostitutivo, lo scheduler lo assegna e il kubelet tenta di eseguirlo. Il processo non è una transazione immediata: vincoli di scheduling, image non scaricabili o errori dell'app possono impedire il risultato. Il [ciclo dei workload](02-workloads-scheduling.md#pod-e-controller) approfondisce Deployment e Pod.

Perciò un'operazione API riuscita conferma l'accettazione dell'oggetto, non la disponibilità dell'applicazione. Osservare `status`, eventi e condizioni per capire se il cluster sta convergendo e perché potrebbe non riuscirci.

### Manifest, metadata, spec e status

Un **manifest** YAML o JSON rappresenta un oggetto API. `apiVersion` sceglie gruppo e versione dell'API, `kind` il tipo di risorsa; `metadata` contiene nome, namespace e label. Per gli oggetti che la prevedono, `spec` descrive lo stato desiderato, mentre `status` descrive quello osservato ed è aggiornato dai componenti Kubernetes. Non tutti i tipi di oggetto hanno gli stessi campi o una `spec`.

Questo Pod didattico mostra i campi principali; `status` è assente perché viene aggiornato dal sistema. Una modifica diretta a un Pod non sostituisce la gestione tramite controller:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
  labels:
    app: demo
spec:
  containers:
    - name: web
      image: nginx:stable
```

Il tag `stable` può cambiare nel tempo; per deploy riproducibili valutare un digest e aggiornamenti pianificati, come nel [capitolo Docker](../../topics/devops/32-docker.md#docker-engine-immagini-container-e-registry).

### Namespace, label, selector e kubectl

Un **namespace** delimita il nome e l'organizzazione delle risorse namespaced: due Pod possono avere lo stesso nome in namespace diversi. Una **label** è una coppia chiave/valore usata per classificare oggetti; un **selector** individua un insieme di oggetti tramite label, per esempio i Pod gestiti da un controller o raggiunti da un Service. Label e selector devono corrispondere: un selector sbagliato può lasciare un Service senza endpoint. Le annotation contengono metadati non usati come criterio di selezione.

`kubectl` è un client della Kubernetes API: `kubectl get pods -n team-a -l app=web` legge i Pod corrispondenti nel namespace indicato; non effettua lo scheduling. Un comando imperativo modifica direttamente lo stato live; con `kubectl apply -f pod.yaml` si invia una configurazione dichiarativa da mantenere nel tempo. Mescolare modifiche manuali e manifest per lo stesso oggetto può creare drift o conflitti: scegliere un processo di gestione coerente e verificare poi lo stato effettivo.

## Estensibilità e confini

### Risorse namespaced e cluster-scoped

Pod, Deployment e Service sono **namespaced**: il loro nome è unico entro il namespace e i comandi possono selezionarlo con `-n`. Node, Namespace, PersistentVolume e CustomResourceDefinition sono **cluster-scoped**: un namespace non ne cambia l'identità. Questa distinzione incide su permessi, query e ownership, ma un namespace da solo non è un confine di sicurezza completo; l'[autorizzazione Kubernetes](05-security.md#identita-e-autorizzazione) richiede controlli espliciti.

### CRD, controller e operator

Una **CustomResourceDefinition (CRD)** registra nell'API un nuovo tipo di risorsa con gruppo, versione e schema: il cluster può conservarne e servirne le istanze come altri oggetti. Una CRD **da sola** non realizza la logica di riconciliazione. Un **custom controller** osserva quelle risorse ed esegue le azioni necessarie; il pattern **operator** combina risorse e controller per codificare conoscenza operativa di un'applicazione o servizio.

Le CRD sono utili quando serve un'API dichiarativa specifica; l'API aggregation può invece delegare a un API server aggiuntivo comportamenti più specializzati, con maggiore costo operativo. Prima di adottare un'estensione valutare compatibilità di versioni, permessi, manutenzione del controller e dipendenza dal provider: un manifest custom non è portabile in un cluster privo dell'estensione.
