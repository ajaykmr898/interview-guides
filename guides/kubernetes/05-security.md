# Sicurezza Kubernetes

La **sicurezza Kubernetes** combina controllo dell'accesso all'API (Application Programming Interface), vincoli sui Pod e isolamento di rete e dati. Nessun singolo meccanismo rende sicuro un workload: l'ammissione verifica la configurazione richiesta, mentre il runtime e l'applicazione devono rispettare i propri confini. Per [cluster e API](01-cluster-architecture-api.md#cluster-e-componenti) vedere il capitolo introduttivo.

## Indice

- [Identità e autorizzazione](#identita-e-autorizzazione)
- [Sicurezza dei workload](#sicurezza-dei-workload)
- [Confini e policy del cluster](#confini-e-policy-del-cluster)

## Identità e autorizzazione

### Autenticazione, RBAC e binding

L'**autenticazione** stabilisce l'identità di un client dell'API; l'**autorizzazione** decide se quell'identità può compiere un'azione su una risorsa. RBAC (Role-Based Access Control) descrive permessi come `get`, `list` o `create` su tipi di risorsa; le regole concedono accesso, senza un meccanismo di *deny* esplicito. Un'identità autenticata non riceve automaticamente diritti amministrativi.

| Risorsa RBAC | Ambito e ruolo |
| --- | --- |
| `Role` | Definisce permessi per risorse nel proprio namespace. |
| `ClusterRole` | Definisce permessi riusabili o per risorse cluster-scoped; da solo non li concede. |
| `RoleBinding` | Assegna un Role o ClusterRole a soggetti **solo nel namespace** del binding. |
| `ClusterRoleBinding` | Assegna un ClusterRole a livello di cluster. |

Questo Role consente la lettura dei Pod nel namespace `app`, se quel namespace esiste. Non abilita nessuno finché un RoleBinding non lo assegna a un soggetto:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: app
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```

Nel manifest `apiGroups: [""]` indica il gruppo API core dei Pod. Concedere solo verbi e risorse necessari, preferendo binding namespaced quando basta. `list`/`watch` di Secret può esporre tutti i valori nel namespace; anche il permesso di creare Pod può consentire di montarli indirettamente. Verificare permessi effettivi e percorsi di escalation, non solo il nome del Role.

### ServiceAccount e privilegi minimi

Un **ServiceAccount** è l'identità namespaced usata da un Pod quando chiama l'API; non è l'utente Linux del processo. Se non specificato, il Pod riceve il ServiceAccount `default` del namespace. Assegnare un account dedicato ai workload che necessitano dell'API, con RoleBinding minimo; se l'app non deve usarla, disabilitare il mount automatico del token con `automountServiceAccountToken: false`.

Il token del ServiceAccount è una credenziale: non salvarlo in image o log e non presumere che un namespace impedisca di abusare di un account troppo potente. I diritti di lettura dell'API sono distinti dai permessi sui file montati e dalla possibilità di connettersi ad altri servizi.

## Sicurezza dei workload

### Security context e Pod Security Admission

Il **security context** configura l'identità e alcune restrizioni del processo nel Pod o nel singolo container. `runAsNonRoot` verifica l'esecuzione non root; `runAsUser`, `capabilities`, `allowPrivilegeEscalation` e `readOnlyRootFilesystem` aiutano a ridurre i privilegi quando l'app li supporta. Non applicarli alla cieca: porte, scritture e driver possono richiedere modifiche all'image o al mount. `privileged: true` amplia drasticamente l'accesso al node e va riservato a componenti che ne hanno una necessità verificata. Per la base su [processi e permessi Linux](../../topics/linux/29-linux-fundamentals.md#identita-e-permessi) vedere il capitolo dedicato.

I **Pod Security Standards** definiscono i livelli `privileged` (senza restrizioni), `baseline` (blocca escalation note) e `restricted` (hardening più severo, con maggiori vincoli di compatibilità). Il controller integrato **Pod Security Admission (PSA)** può applicarli per namespace: `enforce` rifiuta Pod non conformi, `warn` avvisa e `audit` aggiunge un'annotazione all'evento di audit senza bloccare. Scegliere e provare il livello compatibile col workload; `warn` e `audit` da soli non impongono la policy. La vecchia `PodSecurityPolicy` è stata rimossa in Kubernetes v1.25: non usarla nei manifest correnti.

PSA valuta la specifica **all'ammissione**; non controlla ogni comportamento del processo dopo l'avvio e non sostituisce patch del node, isolamento del runtime o autorizzazione applicativa. Un Pod ammesso può comunque contenere software vulnerabile o esporre dati.

### Image, registry e protezione dei Secret

Usare image da registry affidabili, aggiornare basi e dipendenze, verificare provenienza e risultati delle scansioni. Un digest evita che un tag mobile cambi silenziosamente, ma richiede una procedura per ricevere correzioni; una scansione non dimostra l'assenza di vulnerabilità. Le credenziali per scaricare da registry privati (`imagePullSecrets`) hanno uno scopo diverso dai Secret letti dall'app. Per build, layer e [tag vs digest](../../topics/devops/32-docker.md#docker-engine-immagini-container-e-registry) vedere Docker.

Un **Secret Kubernetes** non equivale a cifratura: Base64 codifica `data`, mentre `etcd` conserva i Secret non cifrati per impostazione predefinita se non è configurata la cifratura a riposo. Limitare accesso API ed `etcd`, montare il Secret solo nei container necessari ed evitare valori in manifest condivisi, variabili esposte o log. Anche chi può creare Pod nel namespace può spesso leggere indirettamente i Secret facendoli montare. Il confronto fra [ConfigMap, Secret e secret esterni](04-configuration-storage.md#configurazione-applicativa) è nel capitolo configurazione. Il Secret non sostituisce validazione, autenticazione e protezione dei dati nell'app.

## Confini e policy del cluster

### Namespace, quota e NetworkPolicy

Un **namespace** separa nomi e ambito di molte policy, ma non costituisce da solo un confine forte fra tenant. `ResourceQuota` limita il totale di risorse o oggetti ammessi nel namespace; `LimitRange` impone minimi/massimi a Pod, container e PVC e può assegnare request/limit predefiniti ai container. Queste risorse riducono consumo accidentale o eccessivo, senza garantire capacità disponibile né isolare dati. Una quota può far accettare un Deployment mentre i suoi nuovi Pod vengono rifiutati: controllare eventi e stato del controller.

Le **NetworkPolicy** limitano ingress ed egress dei Pod solo se il plugin di rete le applica; senza policy Kubernetes la comunicazione è generalmente consentita. Definire regole esplicite per i flussi necessari, incluso DNS quando si usa una deny policy. Non confondere un Service `ClusterIP` con una barriera di sicurezza: il [comportamento di rete](03-services-networking.md#networkpolicy-e-limiti-di-isolamento) è nel capitolo networking. Per tenant con diversi livelli di fiducia possono servire anche node separati o cluster distinti, oltre a RBAC, admission e policy di rete.

### Admission webhook e audit

Un **admission webhook** estende i controlli dell'API: quello *mutating* può modificare un oggetto prima della persistenza, quello *validating* può rifiutare richieste che non rispettano una policy. Serve quando le regole integrate non coprono un requisito specifico; un policy engine esterno è un'implementazione possibile, non una funzione automatica del cluster. Timeout e `failurePolicy` creano un trade-off: rifiutare su errore protegge il vincolo ma può bloccare deploy durante un guasto; ignorare l'errore mantiene disponibilità ma può ammettere oggetti non verificati.

L'**audit log** dell'API registra richieste e decisioni secondo una policy configurata, utile per ricostruire chi ha cambiato risorse o permessi. Non coincide con i log dei container né con `audit` di PSA, che annota violazioni nel flusso di ammissione. Configurare conservazione e accesso ai log senza esporre Secret o dati sensibili; webhook e audit aggiungono costi operativi e non sostituiscono controlli applicativi.
