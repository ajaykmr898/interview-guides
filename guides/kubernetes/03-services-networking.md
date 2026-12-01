# Servizi e networking Kubernetes

Il networking Kubernetes collega Pod e offre un'identità di rete stabile ai workload tramite i **Service**. La rete dei Pod, la risoluzione dei nomi e l'esposizione verso l'esterno sono livelli distinti: un Pod raggiungibile nel cluster non è automaticamente pubblico.

## Indice

- [Rete del cluster e discovery](#rete-del-cluster-e-discovery)
- [Esposizione dei servizi](#esposizione-dei-servizi)
- [Isolamento e diagnosi](#isolamento-e-diagnosi)

## Rete del cluster e discovery

### Rete dei Pod e CNI

Nel modello Kubernetes ogni Pod riceve un indirizzo IP (Internet Protocol) proprio nel cluster. I container dello stesso Pod condividono la rete e comunicano su `localhost`; Pod diversi usano i rispettivi indirizzi, anche se sono su node differenti. La rete del cluster deve permettere questa comunicazione senza traduzioni applicative, salvo segmentazione intenzionale. L'IP del Pod è effimero: alla [sostituzione del Pod](02-workloads-scheduling.md#pod-container-e-ciclo-di-vita) può cambiare.

La **CNI (Container Network Interface)** è l'interfaccia usata dal runtime per configurare la rete dei Pod; un plugin di rete ne implementa connettività e, se supportato, policy. Kubernetes definisce il modello, ma topologia, routing e dettagli operativi dipendono dall'implementazione. Per reti bridge e porte pubblicate di Docker vedere il [capitolo Docker](../../topics/devops/32-docker.md#volumi-bind-mount-e-reti): non sono equivalenti alle risorse di rete Kubernetes.

### Service, EndpointSlice e DNS

Un **Service** rappresenta un insieme logico di backend e offre un nome e, normalmente, un IP virtuale stabili per la vita dell'oggetto. Un `selector` abbina le label dei Pod nello stesso namespace; Kubernetes aggiorna gli **EndpointSlice** con gli indirizzi dei backend idonei mentre i Pod vengono creati, sostituiti o diventano non pronti. Il client parla al Service, non all'IP di una replica. Esistono anche Service senza selector, i cui endpoint vanno gestiti separatamente.

Il DNS (Domain Name System) del cluster risolve un Service, per esempio `api.team-a.svc.cluster.local`; il suffisso del cluster è configurabile. Nello stesso namespace basta spesso `api`, mentre fra namespace serve almeno un nome qualificato che li distingua. Il DNS restituisce l'indirizzo del Service ordinario, non garantisce che l'applicazione risponda: selector, endpoint, readiness e rete devono funzionare. Per [label e selector](01-cluster-architecture-api.md#namespace-label-selector-e-kubectl) vedere il capitolo sull'API.

## Esposizione dei servizi

### ClusterIP, NodePort e LoadBalancer

| Tipo di Service | Accesso | Limite principale |
| --- | --- | --- |
| `ClusterIP` | IP virtuale interno al cluster; è il tipo predefinito. | Non espone direttamente il servizio a client esterni. |
| `NodePort` | Porta allocata sui node, che inoltra verso gli endpoint del Service. | Esposizione e raggiungibilità dipendono da rete, firewall e indirizzi dei node. |
| `LoadBalancer` | Chiede a un'integrazione esterna di predisporre un bilanciatore. | Richiede provider/controller compatibile; provisioning e indirizzo sono asincroni e possono avere costi. |

I tipi non definiscono da soli un'applicazione HTTP (Hypertext Transfer Protocol) né le sue regole di routing. `NodePort` comprende anche un Service interno; `LoadBalancer` può usare un NodePort secondo l'implementazione. Un load balancer può essere pubblico o privato in base alla configurazione del provider: verificare la superficie esposta invece di dedurla dal nome del tipo.

Esempio minimo: i Pod **nello stesso namespace** devono avere la label `app: api` e ascoltare sulla porta 8080. Il tipo omesso è `ClusterIP`; `port` è la porta del Service, `targetPort` quella del backend.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports:
    - port: 80
      targetPort: 8080
```

### Ingress, Gateway API e controller

Un **Ingress** dichiara regole HTTP/HTTPS (Hypertext Transfer Protocol Secure) basate su host e percorso verso Service; non è un tipo di Service. Per applicarle serve un **Ingress controller**; per ricevere traffico esterno occorre renderlo raggiungibile, spesso tramite un Service `LoadBalancer` o `NodePort`. TLS (Transport Layer Security), certificati e comportamento preciso dipendono dal controller e dalla sua configurazione; per i concetti generici di [reverse proxy e TLS](../../topics/web-servers/31-apache-http-server-nginx.md#https-tls-e-header) vedere il capitolo web server.

L'API Ingress è stabile ma **congelata**, non rimossa: il progetto Kubernetes raccomanda **Gateway API** per nuovi casi che richiedono maggiore espressività. Gateway API è un add-on di custom resource: `GatewayClass` identifica l'implementazione, `Gateway` il punto di ingresso e `HTTPRoute` le regole verso i backend. Anche qui serve un **Gateway controller**; creare solo gli oggetti API non attiva un proxy. Capacità, TLS e supporto delle route vanno verificati nella specifica implementazione.

## Isolamento e diagnosi

### NetworkPolicy e limiti di isolamento

Una **NetworkPolicy** seleziona Pod e descrive traffico consentito in ingresso (*ingress*) e in uscita (*egress*) per indirizzi, label e porte. Se nessuna policy Kubernetes seleziona un Pod, ingress ed egress sono consentiti dal modello predefinito; quando un Pod è isolato in una direzione, le regole applicabili sono additive. Una connessione richiede che siano consentiti sia l'egress della sorgente sia l'ingress della destinazione, se entrambi sono soggetti a policy.

La risorsa API non filtra pacchetti da sola: serve un plugin di rete che implementi NetworkPolicy. La policy di base lavora sui flussi di livello rete/trasporto, non su URL, utenti o autorizzazione applicativa. Un Service non è un firewall e non rende privati i Pod che seleziona. Verificare anche la semantica del plugin per traffico da node, bilanciatori e connessioni già aperte; i confini di [sicurezza del cluster](05-security.md#confini-e-policy-del-cluster) sono trattati nel capitolo dedicato.

### Porte, selector, endpoint e connessioni

`port` è la porta su cui il Service riceve; `targetPort` è la porta verso il Pod e può essere un numero o un nome di porta dichiarato dal container. Se `targetPort` è omesso, usa il valore di `port`. La sola dichiarazione `containerPort` non avvia l'ascolto: l'app deve ascoltare sull'indirizzo e sulla porta corretti. `localhost` dentro un Pod indica quel Pod, non un Service o un altro Pod.

Per un Service che non risponde, seguire il percorso: controllare nome e namespace DNS, Service e mapping delle porte, corrispondenza fra selector e label, EndpointSlice e readiness, poi connessione diretta al Pod e NetworkPolicy. Un EndpointSlice senza backend pronti indica spesso selector o readiness; endpoint presenti ma connessione fallita spostano l'indagine su app, `targetPort`, plugin o policy. `kubectl describe service api` e `kubectl get endpointslices -l kubernetes.io/service-name=api` leggono configurazione ed endpoint nel namespace corrente; non provano da soli che il traffico arrivi all'app.

### Headless Service e service mesh

Un **headless Service** usa `clusterIP: None`: non ha IP virtuale né bilanciamento tramite proxy del Service. Con un selector, il DNS restituisce gli indirizzi dei Pod idonei, lasciando al client la scelta del backend; è utile per identità di replica, per esempio con StatefulSet, ma il client deve gestire cambiamenti e guasti degli endpoint.

Una **service mesh** aggiunge tramite componenti esterni funzioni come policy del traffico, mTLS (mutual TLS) e telemetria fra servizi. Può usare proxy nel Pod o altre integrazioni, con costi di latenza e gestione. Non è una funzionalità automatica di Service, Ingress o Gateway API e non sostituisce le NetworkPolicy per ogni confine di rete.
