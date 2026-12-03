# Networking, DNS ed edge Azure

**Definizione:** il networking Azure collega client, edge, workload e servizi dati attraverso reti virtuali, Domain Name System (DNS) e ingress controllati. La scelta del percorso determina esposizione pubblica, latenza, disponibilità e costi; un indirizzo privato da solo non autorizza gli utenti dell'applicazione.

## Indice

- [Rete virtuale e connettività privata](#rete-virtuale-e-connettività-privata)
- [Azure DNS e Front Door](#azure-dns-e-front-door)
- [Bilanciamento, ingress e topologie](#bilanciamento-ingress-e-topologie)

## Rete virtuale e connettività privata

### VNet, subnet, NSG e route table

Una **Virtual Network (VNet)** di Azure è una rete privata regionale con uno spazio di indirizzi suddiviso in **subnet**. Le subnet ospitano risorse o integrazioni di servizi e consentono di applicare controlli diversi a frontend, workload e private endpoint; dimensionarle secondo i requisiti del servizio e della crescita. L'isolamento fra VNet non impedisce connessioni esplicitamente configurate. Per indirizzi e prefissi vedere [IP e subnetting](../../topics/networking/37-ip-addressing-subnetting.md); per routing generico [Networking](../../topics/networking/38-networking-fundamentals-protocols-troubleshooting.md).

Un **Network Security Group (NSG)** filtra traffico inbound e outbound per protocollo, indirizzi e porte mediante regole con priorità, associate a subnet o interfacce supportate. È *stateful*: il traffico di risposta a un flusso consentito non richiede una regola speculare. Controllare regole effettive e regole predefinite, oltre alle porte necessarie al servizio; un NSG non ispeziona il contenuto delle richieste web né concede accesso ai dati. Una **route table** associata a una subnet contiene *user-defined routes* (UDR) che possono indirizzare prefissi verso un'appliance/firewall o una destinazione prevista, modificando le route di sistema. Una route sceglie il prossimo hop; non è una regola di autorizzazione. [NSG](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) · [Routing e UDR](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview).

### NAT Gateway, egress e percorso della richiesta

**Egress** è il traffico in uscita dal workload. **Azure NAT Gateway** effettua Source Network Address Translation (SNAT) per l'accesso Internet delle subnet associate usando indirizzi Internet Protocol (IP) pubblici prevedibili; non pubblica un endpoint inbound e non filtra da solo le destinazioni come un firewall. È utile quando un servizio esterno richiede un IP sorgente autorizzato; non serve per raggiungere un private endpoint nella VNet. Per Azure Container Apps, UDR ed egress controllato tramite NAT Gateway sono supportati negli environment **workload profiles**, non in ogni tipo di environment. [NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview) · [Networking Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/networking).

Percorso esemplificativo della TodoList:

1. Il browser risolve `app.example.com`, apre una connessione Transport Layer Security (TLS) verso **Front Door** e richiede un asset Angular; Front Door lo serve dalla cache se valido, altrimenti dall'origin statico.
2. `GET /api/todos` arriva all'edge; la route dell'**Application Programming Interface (API)** inoltra la richiesta all'ingress della **Container App**, con cache disabilitata. L'API verifica l'utente e i suoi Todo: Front Door non sostituisce tale controllo.
3. La Container App risolve l'endpoint **Cosmos DB for MongoDB con modello a Request Unit (RU)** tramite Private DNS e raggiunge il private endpoint nella rete integrata, se quel percorso è stato configurato. Una chiamata Internet separata usa l'egress previsto, eventualmente NAT Gateway in un environment workload profiles.

Ingress ed egress sono flussi diversi: il front door pubblico non rende pubblica la connessione privata al database. Verificare anche DNS, route, NSG, TLS e permessi dati lungo l'intero percorso; il collegamento al database usa la [connection string prevista dalla guida](05-storage-databases.md), non un permesso ricavato dalla sola VNet.

### Private Endpoint, Private Link e Private DNS

Un **public endpoint** espone il servizio tramite un indirizzo pubblico, con accesso effettivo determinato anche da firewall e autenticazione. Un **private endpoint** assegna nella VNet un IP privato a un sottoservizio supportato; **Azure Private Link** porta il traffico verso quel servizio sulla rete Microsoft. L'endpoint deve essere approvato quando richiesto e il client deve risolvere il nome del servizio verso l'IP privato. Creare un endpoint privato **non disabilita automaticamente** l'accesso pubblico del servizio: controllare separatamente firewall e public network access. Per Storage, per esempio, `blob` e static website `web` sono sottorisorse distinte. L'applicazione di NSG/UDR alla subnet del private endpoint dipende dalle *network policies* configurate. [Private endpoint](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview/).

Una **zona Azure Private DNS** contiene record privati e va collegata alle VNet dei resolver che devono usarla. Se il client riceve un IP pubblico oppure `NXDOMAIN`, verificare record, collegamento della zona, resolver personalizzati e forwarding da reti peered/on-premises; il solo private endpoint non configura ogni client. Evitare di condividere ciecamente una zona con risorse diverse: nomi e record devono seguire lo scenario del servizio. [DNS dei private endpoint](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration).

## Azure DNS e Front Door

### Delega DNS, custom domain e certificati TLS

**Azure DNS** ospita zone DNS pubbliche; perché una zona diventi autorevole, il registrar deve delegarla ai name server assegnati. Non è obbligatorio usare Azure DNS per Front Door: i record possono restare presso un altro provider. Per la TodoList, `app.example.com` e, se si sceglie un host API separato, `api.example.com` possono puntare tramite un record **Canonical Name (CNAME)** all'endpoint Front Door assegnato; la configurazione del *custom domain* in Front Door richiede anche verifica della proprietà. [Delega Azure DNS](https://learn.microsoft.com/en-us/azure/dns/dns-domain-delegation) · [Custom domain Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-custom-domain).

Front Door termina **Transport Layer Security (TLS)** all'edge e può ristabilire HTTPS verso l'origin; controllare entrambi i tratti e l'host header/certificato attesi dall'origin. Per i certificati gestiti su Front Door Standard/Premium, il rinnovo automatico richiede un CNAME del dominio che punti **direttamente** all'endpoint Front Door: verificare DNS, validazione e scadenza, specialmente con catene CNAME indirette. [TLS end-to-end di Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/end-to-end-tls).

### Front Door Standard/Premium, origin e WAF

**Azure Front Door Standard/Premium** è un punto d'ingresso globale per Hypertext Transfer Protocol (HTTP) e HTTPS (HTTP su TLS) di livello applicativo (**Layer 7**). Una route abbina domini e percorsi a un *origin group*; gli **origin** sono i backend, per esempio static website e API. Health probe e priorità/pesi possono guidare il failover o la distribuzione, ma un origin sano alla probe può comunque restituire errori applicativi. Caching all'edge riduce richieste agli origin statici, con costo di invalidazione e rischio di contenuti obsoleti. [Scelta dei servizi di delivery](https://learn.microsoft.com/en-us/azure/networking/load-balancer-content-delivery/load-balancing-content-delivery-overview).

Un **Web Application Firewall (WAF)** associato al dominio filtra richieste HTTP secondo regole. Standard supporta regole personalizzate; Premium aggiunge set di regole gestite e la possibilità di connettere origin supportati tramite Private Link. Il WAF non sostituisce autorizzazione per Todo, validazione dell'input o protezione dell'origin. [WAF di Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview).

Un **origin pubblico** resta potenzialmente raggiungibile senza passare da Front Door: per i servizi che lo permettono, limitare l'accesso agli indirizzi backend di Front Door e verificare l'identificativo `X-Azure-FDID`, oppure usare un percorso privato supportato. Non fidarsi del solo header su un endpoint accessibile da qualunque client. Per un **origin privato**, Premium crea una connessione Private Link gestita da Front Door, distinta dal private endpoint che l'app usa verso il database; serve approvazione dell'origin e vanno verificati servizio, Region e tier supportati. [Sicurezza degli origin](https://learn.microsoft.com/en-us/azure/frontdoor/origin-security) · [Private Link di Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/private-link).

### Route statiche e API, cache e fallback SPA

| Percorso esterno | Origin | Cache e comportamento |
| --- | --- | --- |
| `app.example.com/assets/*` | Static website Angular | Cache per file versionati/hashati; verificare cache key e header dell'origin. |
| `app.example.com/api/*` | API Container Apps | **Cache disabilitata** anche per `GET`: la risposta può contenere dati dell'utente. |
| `app.example.com/*` | Static website Angular | Servire asset e pagine; gestire separatamente la navigazione client-side della Single-Page Application (SPA). |

La route `/api/*` deve avere precedenza rispetto al catch-all statico. Se il backend espone `GET /todos` ma il browser usa `/api/todos`, configurare esplicitamente *origin path* o rewrite del prefisso, oppure far esporre `/api/todos` all'API; non presumere che Front Door rimuova `/api`. Il **fallback SPA** verso `index.html` deve riguardare solo percorsi frontend e non trasformare `404` dell'API o di asset inesistenti in pagine HTML. Uno static website su Storage gestisce documento indice ed errore, ma il documento di errore non equivale automaticamente a una risposta `200` per deep link. [URL rewrite](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-url-rewrite) · [Static website Azure Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website).

Front Door rende cacheabili solo richieste `GET` quando la cache della route è abilitata; questo **non** rende sicuro attivarla su un'API autenticata. Separare le route e disabilitare la cache API, controllando query string, header e comportamento degli origin. Per l'esempio completo vedere [TodoList Azure](08-todolist-end-to-end.md). [Caching Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-caching).

## Bilanciamento, ingress e topologie

### Front Door vs Application Gateway vs Azure Load Balancer

| Servizio | Livello e ambito | Quando sceglierlo | Limite principale |
| --- | --- | --- | --- |
| **Azure Front Door** | Layer 7, globale, HTTP(S). | Edge, route per host/path, cache e failover fra origin/Region. | Non gestisce TCP/UDP generici; origin privato via Private Link richiede Premium. |
| **Azure Application Gateway** | Layer 7, regionale. | Reverse proxy o WAF regionale in una VNet, quando servono routing e controllo locale. | Non è un edge globale; aggiunge subnet, configurazione e costo. |
| **Azure Load Balancer** | Layer 4, regionale, TCP/UDP. | Distribuire connessioni a backend regionali senza logica HTTP. | Non sceglie in base a URL o header né termina TLS applicativo. |

Tutti richiedono probe/health appropriati: un controllo di porta o endpoint non verifica l'intero percorso fino ai dati. Scegliere il punto di terminazione TLS e l'eventuale nuovo tratto cifrato verso il backend; **Application Gateway non è obbligatorio davanti a Container Apps**, che fornisce già ingress. [Confronto Microsoft](https://learn.microsoft.com/en-us/azure/networking/load-balancer-content-delivery/load-balancing-content-delivery-overview).

### Ingress Container Apps, same-origin e CORS

In **Container Apps** la visibilità dell'app e quella dell'**environment** sono due controlli diversi. In un environment pubblico, un'app con ingress `external` è raggiungibile dall'esterno se public network access è abilitato. In un environment con *virtual IP* (VIP) interno, ingress `external` significa raggiungibile **dalla VNet** tramite l'ingress dell'environment, non da Internet. Ingress `internal` rende invece l'app direttamente raggiungibile dalle altre app dello stesso environment, non genericamente da tutta la VNet; una configurazione di routing a livello environment può introdurre eccezioni da valutare. [Ingress Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview).

Con `app.example.com/api/*` e frontend sullo stesso host, il browser usa la **same origin** e non richiede Cross-Origin Resource Sharing (**CORS**) per queste chiamate. Con frontend su `app.example.com` e API su `api.example.com`, l'API deve autorizzare l'origin del frontend, i metodi e gli header necessari, inclusa l'eventuale preflight; CORS è un controllo del browser, **non** autentica utenti né impedisce richieste da client non browser. Anche nella variante same-origin restano necessari TLS e autorizzazione server-side. Per HTTP/CORS generici vedere [fondamenti Web](../../topics/web/01-html-web.md#isolamento-e-sicurezza).

### Origin privati Premium e limiti di Private Link

Nel percorso privato **Front Door Premium → Container Apps**, Microsoft documenta un environment **workload profiles** integrato in una VNet con VIP interno, public network access disabilitato, private endpoint dell'environment e connessione Private Link approvata. L'app destinazione deve avere ingress esposto verso il confine dell'environment; il solo ingress `internal` fra app non riceve direttamente la richiesta dall'endpoint. Verificare anche la subnet del private endpoint, i requisiti della Region e i costi prima di scegliere questa topologia. [Container Apps e Front Door privato](https://learn.microsoft.com/en-us/azure/container-apps/front-door-custom-virtual-network-private-link).

La disponibilità di **Private Link** dipende dal tipo di origin e dalla Region della connessione gestita da Front Door. Per lo static website Storage serve la sottorisorsa **`web`**, non `blob`; un private endpoint verso `blob` non mette automaticamente al riparo l'endpoint statico. Approvazione, DNS e restrizione dell'accesso pubblico vanno verificati separatamente. Se l'origin resta pubblico per semplicità o costo, Front Door non ne impedisce da solo l'accesso diretto. [Static website con Private Link](https://learn.microsoft.com/en-us/azure/frontdoor/how-to-enable-private-link-storage-static-website).

### Peering, VPN, ExpressRoute e multi-region

Il **VNet peering** collega VNet tramite indirizzi privati sulla rete Microsoft, anche fra Region supportate, ma il peering diretto non è transitivo: una VNet A collegata a B e B collegata a C non dà automaticamente ad A un percorso verso C. Verificare route, DNS, accessi e costo del traffico. Una **Virtual Private Network (VPN) Gateway** usa un tunnel cifrato su rete pubblica per collegamenti ibridi; **ExpressRoute** usa una connessione privata tramite provider, con latenza più prevedibile e costo/gestione maggiori, ma non cifra il traffico a livello di rete per impostazione predefinita. [Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview) · [VPN ed ExpressRoute](https://learn.microsoft.com/en-us/azure/networking/design-guide/hybrid-connectivity).

Più Region possono ridurre alcuni rischi regionali o la latenza geografica, ma richiedono origin e dati disponibili, probe efficaci, strategia di failover e gestione della consistenza; aggiungono traffico inter-region e costi. Anche DNS privato e Private Link hanno scope e risoluzione da progettare per ciascun percorso: un client on-premises o in VNet peered può aver bisogno di forwarding verso il resolver corretto. Per obiettivi di recupero e responsabilità vedere [fondamenti Azure](01-fundamentals-governance.md#multi-region-requisiti-complessità-e-costi).
