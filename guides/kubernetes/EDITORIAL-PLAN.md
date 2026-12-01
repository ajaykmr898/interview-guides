# Piano editoriale — Kubernetes

Requisiti dei capitoli di questa directory. Seguire [AGENTS.md](../../AGENTS.md): tutte le voci **Da coprire** sono obbligatorie; P0/P1/P2 determinano la profondità. Verificare API e comportamento nella [documentazione ufficiale Kubernetes](https://kubernetes.io/docs/) quando si completano i capitoli.

## Ambito e confini

- Trattare Kubernetes come piattaforma di orchestrazione: stato desiderato, controller, workload e operatività del cluster. Per image, Dockerfile, Compose e runtime dei container rinviare a [Docker](../../topics/devops/32-docker.md); non presumere che Kubernetes richieda Docker Engine sui nodi.
- Per processi, filesystem e rete dell'host rinviare a [Linux](../../topics/linux/29-linux-fundamentals.md); per HTTP, TLS e reverse proxy generici a [Web server](../../topics/web-servers/31-apache-http-server-nginx.md). Spiegare qui solo risorse e comportamenti Kubernetes.
- Per CI/CD, backup e observability generica rinviare ad [Architettura e DevOps](../../topics/engineering/15-architecture-devops.md). Menzionare Helm, Kustomize, CNI (Container Network Interface), CSI (Container Storage Interface) e Gateway API nel loro ruolo, distinguendo API core, estensioni, controller e strumenti esterni. Non trasformare i capitoli in un riferimento YAML esaustivo.
- La guida riguarda l'infrastruttura, non un framework applicativo: i capitoli TodoList ed ecosistema librerie definiti per guide framework/libreria non si applicano. Includere solo esempi minimi di manifest e comandi quando chiariscono un comportamento.

## `01-cluster-architecture-api.md` — Architettura del cluster e API Kubernetes

**Da coprire:**
- **P0 — Cluster e riconciliazione:** control plane e worker node; API server, etcd, scheduler, controller manager, kubelet e container runtime; stato desiderato vs osservato e riconciliazione asincrona. Distinguere cluster, node, Pod e container.
- **P0 — Oggetti API:** `apiVersion`, `kind`, `metadata`, `spec` e `status`; manifest dichiarativi, namespace, label e selector; `kubectl` come client API, non come orchestratore autonomo.
- **P1 — Confini e operatività:** ruolo di kube-proxy quando presente, add-on DNS e componenti opzionali del cloud; differenza fra risorse namespaced e cluster-scoped e tra modifica imperativa e gestione dichiarativa.
- **P2 — Estensibilità:** CustomResourceDefinition (CRD), controller/operator e API extension; quando servono e rischio di dipendenza da implementazioni specifiche.

## `02-workloads-scheduling.md` — Pod, workload e scheduling Kubernetes

**Da coprire:**
- **P0 — Pod e controller:** Pod come unità schedulata con container che condividono rete e volumi; ciclo di vita, restart del container vs sostituzione del Pod; Deployment, ReplicaSet, replica desiderata, rollout e rollback. Distinguere Pod creato direttamente da Pod gestito.
- **P0 — Salute e risorse:** readiness, liveness e startup probe con effetti distinti; request vs limit CPU/memoria, scheduling e rischio di throttling/OOM.
- **P1 — Tipi di workload:** StatefulSet per identità stabile, DaemonSet per nodo, Job e CronJob per lavoro a completamento; casi d'uso e limiti rispetto a Deployment.
- **P1 — Scheduling e disponibilità:** node selector, affinity/anti-affinity, taint/toleration, topology spread, PodDisruptionBudget (PDB) e HorizontalPodAutoscaler (HPA); distinguere replica, disponibilità e autoscaling.
- **P2 — Container nel Pod:** init container e sidecar; cenno a priority/preemption e vincoli di scheduling senza catalogare tutte le opzioni.

## `03-services-networking.md` — Servizi e networking Kubernetes

**Da coprire:**
- **P0 — Rete e discovery:** indirizzo del Pod e raggiungibilità fra Pod secondo il modello di rete; Service e selector, EndpointSlice, ClusterIP e DNS; distinguere identità del Service da Pod effimeri.
- **P0 — Esposizione:** NodePort, LoadBalancer, Ingress e Gateway API; ruolo di Ingress controller/Gateway controller e delle implementazioni esterne; differenza fra routing interno ed esposizione HTTP/TLS.
- **P1 — Isolamento:** NetworkPolicy ingress/egress, dipendenza dal plugin CNI che la applica e comportamento quando non esiste una policy; limiti del Service come confine di sicurezza.
- **P1 — Diagnosi:** porte `port`/`targetPort`, selector e endpoint vuoti, DNS e connessione Pod-to-Pod; distinguere problemi di applicazione, Service e policy.
- **P2 — Pattern avanzati:** headless Service e cenno a service mesh, evitando di attribuire a Kubernetes core il comportamento di prodotti esterni.

## `04-configuration-storage.md` — Configurazione e storage Kubernetes

**Da coprire:**
- **P0 — Configurazione:** ConfigMap vs Secret, uso come variabile d'ambiente o volume, aggiornamento dei Pod e limiti dei Secret come protezione delle credenziali; separare configurazione da image.
- **P0 — Persistenza:** volume del Pod vs PersistentVolume (PV), PersistentVolumeClaim (PVC) e StorageClass; provisioning dinamico, mount e ciclo di vita dei dati rispetto al Pod.
- **P1 — Dati stateful:** access mode e reclaim policy, vincoli del volume, StatefulSet e PVC per replica, backup/ripristino; distinguere persistenza da disponibilità e backup.
- **P1 — Distribuzione dei secret:** cifratura a riposo e accesso RBAC, secret esterni/CSI driver quando utili; limiti delle variabili d'ambiente e dei manifest nel repository.
- **P2 — Storage avanzato:** CSI, snapshot e considerazioni di portabilità tra provider; non duplicare i dettagli dei filesystem Linux.

## `05-security.md` — Sicurezza Kubernetes

**Da coprire:**
- **P0 — Accesso all'API:** autenticazione vs autorizzazione, Role/ClusterRole e binding RBAC, ServiceAccount e identità dei workload; principio del privilegio minimo.
- **P0 — Sicurezza dei Pod:** security context, esecuzione non root, capability, privileged mode e Pod Security Standards/Admission; distinguere policy di ammissione da isolamento effettivo del runtime.
- **P1 — Confini del cluster:** namespace, ResourceQuota/LimitRange, NetworkPolicy e isolamento multi-tenant; limiti dei namespace come confine di sicurezza.
- **P1 — Supply chain e dati:** registry, provenienza e aggiornamento delle image, credenziali, protezione dei Secret e accesso a etcd; separare difese Kubernetes da sicurezza dell'applicazione.
- **P2 — Estensioni:** admission webhook/policy engine e audit log, con trade-off di disponibilità e gestione operativa.

## `06-delivery-operations-troubleshooting.md` — Delivery, operatività e troubleshooting Kubernetes

**Da coprire:**
- **P0 — Applicazione e rollout:** `kubectl apply`, `diff`, `get`, `describe`, `logs` ed `exec`; rollout status/history/undo, strategie RollingUpdate/Recreate e rischio di rollback senza schema dati compatibile.
- **P0 — Diagnosi:** Pod Pending, CrashLoopBackOff, ImagePullBackOff e probe fallite; eventi, status, log e resource pressure; procedura breve per isolare causa nel manifest, node, rete o applicazione.
- **P1 — Configurazione e rilascio:** manifest riusabili, Kustomize e Helm come strumenti distinti, separazione per ambiente e gestione dei Secret; collegare le pipeline generiche al capitolo DevOps.
- **P1 — Osservabilità e capacità:** metriche, log ed eventi Kubernetes, uso di requests/limits, HPA e dimensionamento; distinguere metriche disponibili da add-on necessari.
- **P2 — Gestione del cluster:** upgrade di control plane/node, compatibilità API, alta disponibilità, backup di etcd e differenze fra cluster gestito e self-managed; spiegare responsabilità e trade-off, non fornire una procedura operativa esaustiva.
