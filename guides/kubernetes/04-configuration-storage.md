# Configurazione e storage Kubernetes

Kubernetes separa la **configurazione** dall'image del container e offre **volumi** per dati che non devono restare nel writable layer. ConfigMap e Secret forniscono valori ai Pod; PersistentVolume e PersistentVolumeClaim collegano i Pod a storage con un ciclo di vita distinto. Per image e mount Docker vedere [Docker](../../topics/devops/32-docker.md#volumi-bind-mount-e-reti).

## Indice

- [Configurazione applicativa](#configurazione-applicativa)
- [Volumi e persistenza](#volumi-e-persistenza)
- [Dati stateful e storage avanzato](#dati-stateful-e-storage-avanzato)

## Configurazione applicativa

### ConfigMap e Secret

Una **ConfigMap** è un oggetto namespaced che contiene configurazione non riservata come coppie chiave/valore. Un **Secret** ha una funzione simile per password, token o certificati: evita di inserirli nell'image o direttamente nel manifest del Pod, ma **non** è una cassaforte automaticamente sicura. I valori `data` dei Secret sono codificati in Base64, non cifrati; la cifratura dei Secret in `etcd` va configurata o verificata nel cluster. Entrambi sono adatti a configurazioni piccole, non a grandi file o database.

| Scelta | Uso tipico | Limite |
| --- | --- | --- |
| ConfigMap | Parametri non sensibili separati dalla build. | Chi può leggerla nell'API vede i valori; non usarla per credenziali. |
| Secret | Credenziali richieste da specifici Pod. | Accesso API, mount, log e permessi dell'app restano da proteggere. |

L'applicazione deve validare e gestire l'assenza dei valori richiesti. Un riferimento obbligatorio a ConfigMap/Secret o a una chiave inesistente può impedire l'avvio del container; usare riferimenti opzionali solo se l'app ha un comportamento definito senza quei dati. Per autorizzazione e identità dei workload vedere [Sicurezza Kubernetes](05-security.md#identita-e-autorizzazione).

### Variabili d'ambiente, mount e aggiornamenti

Un container può leggere una chiave tramite `env[].valueFrom` o più chiavi tramite `envFrom`, oppure montare ConfigMap/Secret come file read-only tramite un volume. La variabile d'ambiente è fissata alla creazione del container: una modifica dell'oggetto non aggiorna il processo già in esecuzione, quindi pianificare una ricreazione del Pod. È facile per un'app leggere una variabile, ma il valore può essere esposto a processi, strumenti di diagnosi o log.

I file montati sono aggiornati **eventualmente** dal kubelet dopo la modifica dell'oggetto; il processo deve rileggerli o fare reload per usare il nuovo valore. Un mount tramite `subPath` non riceve questi aggiornamenti automatici. Anche i file Secret vanno montati solo nei container che ne hanno bisogno. `immutable: true` evita modifiche accidentali, ma richiede un nuovo oggetto e Pod aggiornati per cambiare valore. Nessuna di queste modalità modifica l'image del container.

## Volumi e persistenza

### Volumi del Pod, PV, PVC e StorageClass

Un **volume del Pod** è dichiarato in `spec.volumes` e montato dai singoli container con `volumeMounts`: i container non vedono automaticamente tutti i volumi del Pod. Un volume `emptyDir` nasce con il Pod, sopravvive al restart di un container e scompare quando il Pod lascia il node. Serve per dati temporanei condivisi, non per persistenza dopo la sostituzione del Pod; il [ciclo di vita dei Pod](02-workloads-scheduling.md#pod-container-e-ciclo-di-vita) è nel capitolo workload.

Un **PersistentVolume (PV)** è una risorsa del cluster che rappresenta capacità di storage; un **PersistentVolumeClaim (PVC)** è una richiesta namespaced di dimensione e modalità d'accesso, associata a un PV compatibile. Il Pod usa il PVC, non sceglie direttamente il disco: un PVC associato resta distinto dal Pod che lo monta. Una **StorageClass** descrive provisioner e parametri; se esiste un provisioner compatibile, un PVC può creare dinamicamente un PV invece di attendere uno preesistente. Se nessun PV o provisioner soddisfa la richiesta, il PVC resta `Pending` e il Pod non può usare il volume.

Esempio di richiesta di 10 GiB: richiede un PV compatibile oppure una StorageClass predefinita con provisioning disponibile; non garantisce che il disco esista subito.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi
```

Nel Pod si riferisce `data` tramite `volumes[].persistentVolumeClaim.claimName` e lo si monta nel container con `volumeMounts`; PVC e Pod devono trovarsi nello stesso namespace. Il percorso montato può nascondere file già presenti nell'image, quindi scegliere il mount point consapevolmente.

### Provisioning, access mode e reclaim policy

L'**access mode** indica come un volume può essere montato, nei limiti del driver: `ReadWriteOnce` (RWO) permette lettura/scrittura da un node e **non** significa un solo Pod; `ReadWriteMany` (RWX) richiede uno storage capace di accesso da più node. `ReadWriteOncePod` limita a un Pod alla volta quando il driver CSI (Container Storage Interface) lo supporta. Non trattare queste modalità come autorizzazioni filesystem: l'app e lo storage devono gestire accessi concorrenti e permessi.

La **reclaim policy** del PV stabilisce cosa accade allo storage quando il PVC associato viene eliminato: `Delete` può rimuovere anche il volume sottostante, mentre `Retain` lo lascia da recuperare e pulire manualmente. È diversa dal ciclo di vita del Pod e dalla retention dei PVC di uno StatefulSet. Controllare la policy reale prima di cancellare un claim; un `Retain` evita una rimozione automatica, ma non costituisce un backup. Il binding/provisioning può essere differito con `WaitForFirstConsumer` per scegliere storage compatibile con il node del Pod, utile in topologie a zone.

## Dati stateful e storage avanzato

### StatefulSet, backup e ripristino

Uno **StatefulSet** assegna identità stabili ai Pod; con `volumeClaimTemplates` crea un PVC distinto per replica, riutilizzabile dal Pod sostitutivo. Il default conserva i PVC quando lo StatefulSet viene ridotto o eliminato, ma una retention policy configurata può cambiarlo: verificare PVC e reclaim policy prima di operazioni distruttive. Un Deployment con PVC può bastare quando non servono identità stabili; il confronto fra [workload](02-workloads-scheduling.md#statefulset-e-daemonset) è nel capitolo dedicato.

Persistenza non garantisce disponibilità né integrità applicativa. Un database può richiedere replica, transazioni e recupero coerente oltre al volume; pianificare backup separati, retention fuori dal dominio di guasto e prove di ripristino. Uno snapshot dello storage è utile per un punto nel tempo, ma può non essere consistente con le scritture dell'app e non sostituisce da solo una copia indipendente. Per i principi generali di [backup e rilascio](../../topics/engineering/15-architecture-devops.md#container-e-deployment) vedere DevOps.

### CSI, snapshot e secret esterni

La **CSI** consente a driver esterni di integrare provisioning, mount e altre capacità di storage con Kubernetes. Una StorageClass dipende dal driver installato e dalla sua configurazione: access mode, espansione, topologia e snapshot non sono universali. `VolumeSnapshot` richiede le relative estensioni/controller e un driver CSI che supporti snapshot; verificare anche la possibilità di ripristino nel provider scelto. Cambiare provider può richiedere migrazione dei dati e dei manifest.

Per credenziali conservate fuori dal cluster, un'integrazione opzionale come **Secrets Store CSI Driver** può montarle da un provider esterno in file del Pod. Non è il comportamento dei Secret Kubernetes nativi: identità verso il provider, autorizzazioni, rotazione e disponibilità del servizio esterno vanno configurate e verificate. Sincronizzare quei valori in un Secret Kubernetes è una scelta separata e ne reintroduce le responsabilità di protezione nell'API.
