# Pod, workload e scheduling Kubernetes

Un **workload Kubernetes** descrive come eseguire e mantenere Pod nel cluster. Il **Pod** è l'unità assegnata a un node; i controller creano e sostituiscono Pod per mantenere lo stato desiderato. Per control plane, API (Application Programming Interface) e riconciliazione vedere [Architettura del cluster](01-cluster-architecture-api.md#cluster-e-componenti).

## Indice

- [Pod e controller](#pod-e-controller)
- [Salute, risorse e scheduling](#salute-risorse-e-scheduling)
- [Workload specializzati](#workload-specializzati)

## Pod e controller

### Pod, container e ciclo di vita

Un Pod contiene uno o più container strettamente collegati. Condividono lo spazio di rete, quindi possono comunicare via `localhost`; possono usare gli stessi volumi se ciascuno li monta. Non è un contenitore durevole: viene schedulato su un node una sola volta e, se serve altrove dopo un guasto, viene creato un **nuovo Pod** con un'altra identità. Per image e filesystem del container rinvia a [Docker](../../topics/devops/32-docker.md#modello-docker-e-isolamento).

Le fasi principali sono `Pending`, `Running`, `Succeeded` e `Failed`; `Running` non significa che l'app sia pronta a ricevere traffico. Se un container termina, il kubelet può **riavviarlo nello stesso Pod** secondo `restartPolicy` (`Always`, `OnFailure`, `Never`); un controller invece **sostituisce il Pod** quando quello gestito manca o va ricreato. Il restart non cambia il node del Pod: il writable layer del container non è persistente, mentre un volume `emptyDir` sopravvive al restart del container ma non alla rimozione del Pod.

Un Pod creato direttamente non riceve automaticamente una replica dopo la sua eliminazione. Per servizi continuativi si usa normalmente un controller, che conserva il numero e il template desiderati; per processi a completamento si usa un Job.

### Deployment, ReplicaSet e rollout

Un **ReplicaSet** mantiene il numero desiderato di Pod corrispondenti al suo selector e usa il template per crearne di nuovi. Un **Deployment** gestisce ReplicaSet per un'applicazione con repliche intercambiabili: quando cambia il template del Pod crea una nuova revisione e coordina il **rollout**. Di norma si modifica il Deployment, non il ReplicaSet sottostante o i singoli Pod. Selector e label del template devono corrispondere, altrimenti il Deployment non può gestire correttamente le repliche.

Nel rolling update vecchi e nuovi Pod coesistono secondo i limiti di disponibilità e sovrannumero configurati; la disponibilità effettiva dipende da readiness, capacità del cluster e compatibilità fra versioni. Il **rollback** torna a una revisione precedente del template se disponibile, ma non annulla migrazioni di database, dati scritti o effetti esterni. Repliche maggiori di uno aiutano a tollerare la perdita di un Pod, senza garantire disponibilità se tutte finiscono sullo stesso node o una dipendenza comune fallisce.

## Salute, risorse e scheduling

### Readiness, liveness e startup probe

Una **probe** è un controllo eseguito dal kubelet su un container, tramite richiesta di rete o comando. I tre tipi rispondono a domande diverse:

| Probe | Quando fallisce | Uso e limite |
| --- | --- | --- |
| **Readiness** | Il Pod non riceve traffico dai Service che lo selezionano. | Segnala disponibilità temporanea; non riavvia il container. |
| **Liveness** | Dopo la soglia di fallimenti il kubelet riavvia il container. | Recupera da blocchi non autoriparabili; un check troppo aggressivo crea restart ripetuti. |
| **Startup** | Fino al successo sospende liveness e readiness; dopo la soglia di fallimenti riavvia il container. | Concede tempo ad applicazioni lente ad avviarsi, senza allentare per sempre la liveness. |

Le probe non dimostrano che tutte le dipendenze esterne funzionino. Progettare la readiness per la capacità di servire richieste e la liveness per blocchi da cui un restart può recuperare; usare timeout e soglie coerenti con il comportamento reale. Una liveness che fallisce per una dipendenza condivisa può peggiorare un incidente riavviando tutte le repliche.

### Request, limit e autoscaling

Una **resource request** esprime CPU o memoria necessaria: lo scheduler la usa per scegliere un node con capacità allocabile sufficiente. Un **limit** impone un tetto durante l'esecuzione; su Linux la CPU oltre il limite viene rallentata (*throttling*), mentre superare il limite di memoria può terminare il container con motivo `OOMKilled`. Una request non riserva prestazioni garantite in ogni istante; un limite troppo basso può degradare o interrompere l'app. Misurare il carico prima di impostare i valori.

L'**HorizontalPodAutoscaler (HPA)** aggiorna periodicamente il numero desiderato di repliche di un workload, per esempio un Deployment, in base a metriche disponibili. Per l'utilizzo percentuale di CPU servono request CPU significative; le metriche di risorse richiedono un provider come Metrics Server. HPA non aggiunge node e non supera vincoli di scheduling o limiti del backend: può richiedere più Pod che restano `Pending`. Non confondere autoscaling delle repliche, limiti del container e disponibilità del servizio.

### Affinity, taint e distribuzione dei Pod

`nodeSelector` richiede label specifiche sul node. **Node affinity** offre vincoli obbligatori o preferenze; **Pod affinity/anti-affinity** colloca Pod vicino o lontano da altri Pod secondo label e domini topologici. Un **taint** respinge Pod da un node; una **toleration** consente di considerarlo, ma non obbliga lo scheduler a sceglierlo. Le **topology spread constraints** distribuiscono repliche fra node o zone per ridurre il rischio di un guasto comune. Vincoli rigidi eccessivi possono lasciare Pod in `Pending`.

Un **PodDisruptionBudget (PDB)** limita quante repliche sane possono essere rimosse tramite eviction volontaria, per esempio durante la manutenzione di un node. Non protegge da guasti involontari, dalla cancellazione diretta o dal rollout di un Deployment. Repliche distribuite e capacità residua restano necessarie: il PDB non crea disponibilità da solo. La **priority** può far schedulare un Pod più importante tramite *preemption* di Pod a priorità inferiore, con un costo per questi ultimi; non aumenta la capacità del cluster.

## Workload specializzati

### StatefulSet e DaemonSet

Uno **StatefulSet** gestisce Pod con identità stabile e ordinata, utile quando ciascuna replica richiede nome o volume persistente propri. La persistenza richiede storage configurato e non equivale a backup; per repliche fungibili senza identità stabile un Deployment è più semplice. Il modello di [PV e PVC](04-configuration-storage.md#volumi-e-persistenza) è nel capitolo storage.

Un **DaemonSet** assicura un Pod su ogni node idoneo, o su un sottoinsieme selezionato: serve ad agenti di log, rete o monitoraggio legati al node. Non rappresenta un numero fisso di repliche né sostituisce un Deployment per un servizio applicativo scalato in base alla domanda.

### Job, CronJob, init container e sidecar

Un **Job** gestisce Pod che devono completare un'attività e può ritentare dopo un fallimento; è adatto a batch o migrazioni controllate, non a un servizio sempre attivo. Un **CronJob** crea Job secondo una pianificazione: esecuzioni possono partire in ritardo, essere mancate o sovrapporsi secondo configurazione e stato del cluster. Progettare quindi attività idempotenti anche per i retry del Job e scegliere esplicitamente la policy di concorrenza quando conta.

Gli **init container** ordinari vengono eseguiti in sequenza prima dei container applicativi; ciascuno deve completarsi con successo prima del successivo. Sono utili per preparazione locale, non per nascondere dipendenze che l'app deve saper gestire anche dopo l'avvio. Un **sidecar** accompagna l'app per la vita del Pod, per esempio per un compito ausiliario: nel modello Kubernetes nativo è un init container riavviabile con `restartPolicy: Always`. Condivide rete e, se montati, volumi, ma aggiunge consumo di risorse e complessità di lifecycle. Non ogni Pod con più container richiede un sidecar.
