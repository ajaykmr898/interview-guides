# VPC, networking ed edge AWS

Nell'ambiente Amazon Web Services (AWS), Amazon Virtual Private Cloud (**VPC**) è la rete virtuale configurabile in cui collocare risorse, definire subnet, routing e controlli del traffico. L'edge comprende servizi come Route 53 e CloudFront che indirizzano o servono le richieste prima dell'applicazione; per i concetti generici vedere il [capitolo di rete](../../topics/networking/38-networking-fundamentals-protocols-troubleshooting.md).

## Indice

- [VPC e connettività](#vpc-e-connettività)
- [Ingresso, bilanciamento ed edge](#ingresso-bilanciamento-ed-edge)
- [Topologie e trade-off](#topologie-e-trade-off)

## VPC e connettività

### CIDR, subnet per AZ e route table

Il blocco **CIDR (Classless Inter-Domain Routing)** della VPC delimita gli indirizzi disponibili; ogni subnet usa un intervallo non sovrapposto e appartiene a una sola **Availability Zone (AZ)**. Pianificare gli intervalli prima di collegare VPC o reti aziendali: sovrapposizioni rendono difficile o impossibile il routing diretto. Una **route table** associata alla subnet sceglie il prossimo hop per ogni destinazione; la route `local` del CIDR VPC permette il traffico interno, soggetto ai controlli di sicurezza. [VPC e subnet AWS](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html).

| Subnet IPv4, esempio | Route predefinita | Conseguenza |
| --- | --- | --- |
| **Pubblica** | `0.0.0.0/0 → Internet Gateway` | Una risorsa può comunicare direttamente con Internet solo se ha anche un indirizzo IPv4 pubblico e regole che lo permettono. |
| **Privata con egress** | `0.0.0.0/0 → NAT Gateway` | Le risorse usano indirizzi privati e possono avviare connessioni verso Internet; non ricevono richieste Internet non sollecitate tramite il NAT. |
| **Privata isolata** | Nessuna default route Internet | Raggiunge solo destinazioni previste da route locali o private, per esempio endpoint e collegamenti configurati. |

L'esempio usa IPv4; con IPv6 servono indirizzi, route e controlli appropriati e il NAT Gateway IPv4 non è la soluzione generale per l'egress IPv6. Per il calcolo dei prefissi vedere [indirizzamento e subnetting](../../topics/networking/37-ip-addressing-subnetting.md). La [guida Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) precisa che la sola route non assegna un IP pubblico.

### Internet Gateway, NAT Gateway e VPC endpoint

Un **Internet Gateway (IGW)** è il target della route verso Internet per subnet pubbliche. Un **NAT (Network Address Translation) Gateway pubblico** si trova in una subnet pubblica e permette l'egress IPv4 di subnet private tramite IGW: la route delle subnet private punta al NAT, non all'IGW. NAT non pubblica il task né sostituisce firewall e autorizzazione. Distribuire i NAT secondo le AZ e il requisito di disponibilità; un solo NAT crea una dipendenza zonale e il traffico fra AZ può avere un costo. [Comportamento NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html).

Un **VPC endpoint** offre un percorso privato verso servizi supportati, senza richiedere Internet Gateway o NAT per *quel* servizio. Il **gateway endpoint** per Amazon Simple Storage Service (S3) o DynamoDB aggiunge route alle route table selezionate; non usa AWS PrivateLink. Un **interface endpoint**, basato su PrivateLink, crea interfacce di rete private nelle subnet e richiede valutare DNS privato, Security Group, disponibilità per AZ e costo. Gli endpoint non forniscono egress Internet generale: se il workload scarica pacchetti da un registry esterno serve ancora una via d'uscita adeguata. [Gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) e [interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html).

**Percorso TodoList:** `browser → Application Load Balancer (ALB) pubblico → task privato`; l'ALB riceve tramite subnet pubbliche, mentre il task gli risponde senza IP pubblico. Per leggere DynamoDB, il task può usare un gateway endpoint associato alla sua route table; per un servizio esterno usa NAT se configurato. La route, il Security Group, la Network ACL e l'autorizzazione del servizio devono essere coerenti in entrambe le direzioni. L'[esempio end-to-end](08-todolist-end-to-end.md#subnet-multi-az-alb-pubblico-task-privati-e-vpc-endpoints) dettaglia la configurazione.

### Security Group vs Network ACL

| Controllo | Dove agisce | Regole e traffico di risposta | Uso tipico |
| --- | --- | --- | --- |
| **Security Group (SG)** | Interfaccia di rete della risorsa | Solo `allow`, valutate insieme; **stateful**, quindi la risposta a un flusso consentito è ammessa automaticamente. | Consentire HTTPS all'ALB e la porta applicativa ai task solo dal SG dell'ALB. |
| **Network Access Control List (NACL)** | Confine della subnet | `allow` e `deny` numerati, valutati in ordine; **stateless**, quindi richiede regole anche per il traffico di risposta, incluse porte effimere necessarie. | Guardrail aggiuntivo di subnet; regole troppo strette possono interrompere risposte e health check. |

Né SG né NACL sostituiscono le policy di [IAM](02-iam-security.md) o l'autorizzazione dei Todo. In diagnosi controllare prima route e SG di sorgente/destinazione, poi NACL e porte di ritorno; un timeout non indica necessariamente un servizio fermo. [Confronto ufficiale AWS](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html).

## Ingresso, bilanciamento ed edge

### Application Load Balancer vs Network Load Balancer

**Elastic Load Balancing** distribuisce traffico a target registrati e usa *health check* per selezionare quelli sani. Un **listener** riceve su protocollo/porta, una regola sceglie il **target group**, e il controllo di salute verifica i target secondo la configurazione: un check TCP riuscito non prova che l'API risponda correttamente a `GET /todos`.

| Scelta | Modello e caso d'uso | Limite o trade-off |
| --- | --- | --- |
| **Application Load Balancer (ALB)** | Livello applicativo: Hypertext Transfer Protocol (HTTP) e HTTPS; instrada per host, path o altre condizioni della richiesta. Adatto a servizi web con più route e health check HTTP. | Richiede configurare listener, regole e TLS; non è il bilanciatore generico per traffico non HTTP. |
| **Network Load Balancer (NLB)** | Livello di trasporto; adatto a protocolli come TCP/UDP e a esigenze di indirizzi IP statici per AZ. | Non offre routing HTTP per host/path come l'ALB; health check e gestione del client IP vanno valutati per protocollo e target. |

Entrambi possono essere **internet-facing** o interni, con target in più AZ. Un ALB pubblico davanti a task privati è una scelta comune per l'API Todo; un NLB serve quando sono i requisiti di trasporto o indirizzamento a determinarlo. [ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) e [NLB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html).

### Route 53, CloudFront e AWS Certificate Manager

| Servizio | Responsabilità nel percorso web |
| --- | --- |
| **Amazon Route 53** | Ospita la zona Domain Name System (DNS) e risponde con record, per esempio un **Alias** verso CloudFront o ALB. Non trasporta la richiesta HTTP e non è una cache di contenuto. |
| **Amazon CloudFront** | Content delivery network (CDN) globale: sceglie un origin, può servire contenuto dalla cache edge e applica behavior per path. Riduce latenza e carico dell'origin quando il contenuto è cacheabile. |
| **AWS Certificate Manager (ACM)** | Emette o importa e gestisce certificati TLS (Transport Layer Security) usati da servizi integrati; il certificato deve coprire il nome del dominio e va associato al punto che termina TLS. |

Per `app.example.com`, Route 53 può risolvere verso CloudFront, che serve gli asset statici da S3; per l'API, CloudFront può inoltrare verso ALB oppure il DNS può puntare direttamente all'ALB. Usare la cache edge per asset versionati o risposte condivisibili; per Todo personalizzati evitare una cache condivisa senza una cache key e regole di inoltro che includano l'identità rilevante. Un ALB resta utile per bilanciare e controllare i target anche se CloudFront è davanti: **CloudFront non rende automaticamente privato un ALB internet-facing**. [Route 53 Alias](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html); [cache behavior CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html).

Per un dominio custom su CloudFront, il certificato ACM per **viewer → CloudFront** deve trovarsi in `us-east-1`; un certificato ACM per il listener HTTPS dell'**ALB origin** va nella Region dell'ALB. Configurare e verificare separatamente TLS per browser → CloudFront e CloudFront → origin: HTTPS sul primo tratto non cifra automaticamente il secondo. [Requisiti certificati CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html). Per TLS e certificati in generale vedere [Networking](../../topics/networking/38-networking-fundamentals-protocols-troubleshooting.md#http-https-e-tls-nel-percorso-di-rete).

## Topologie e trade-off

### Multi-AZ, VPC peering e Transit Gateway

Distribuire ALB e target in più AZ riduce la dipendenza da una singola zona solo se anche dati, route ed egress restano disponibili. Una subnet è legata a una AZ; verificare target sani in ciascuna e non instradare tutto l'egress attraverso un unico NAT zonale. Multi-AZ non equivale a backup o recupero regionale: vedi [decisioni architetturali](01-architecture-well-architected.md#decisioni-architetturali).

**VPC peering** collega direttamente due VPC con route e controlli espliciti, anche fra account o Region, ma non offre routing transitivo: se A è collegata a B e B a C, A non raggiunge C passando per B. I CIDR sovrapposti impediscono il peering. **AWS Transit Gateway** è un hub gestito per collegare più VPC e reti ibride, con route table per segmentare i percorsi; riduce la maglia di peerings ma aggiunge gestione delle route, attachment e costi di traffico. Scegliere peering per pochi collegamenti diretti, Transit Gateway quando la topologia centralizzata lo giustifica. [Limiti del peering](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html); [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html).

### VPN vs Direct Connect, latenza e costi del traffico

**AWS Site-to-Site VPN (Virtual Private Network)** collega la rete aziendale a una VPC o a Transit Gateway con tunnel cifrati Internet Protocol Security (IPsec) su una connessione di rete esistente. È utile per attivazione relativamente rapida o come percorso di backup, ma latenza e throughput dipendono anche dal percorso sottostante. **AWS Direct Connect** usa una connessione dedicata presso una location/partner e interfacce virtuali verso AWS: può offrire un percorso più prevedibile per traffico ibrido sostenuto, con tempi di attivazione, apparati e costi maggiori. **Direct Connect non cifra il traffico di default**; se il requisito è cifratura in transito, usare opzioni supportate come VPN sopra Direct Connect o Media Access Control Security (MACsec) dove disponibile. [Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html); [Direct Connect e cifratura](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html).

Valutare insieme latenza, resilienza e costo totale: traffico fra AZ/Region, NAT, endpoint, Transit Gateway, Direct Connect, CloudFront e load balancer hanno modelli di costo diversi. Un collegamento privato non autorizza automaticamente l'accesso a una risorsa; servono ancora route, SG/NACL, policy e identità coerenti. Per una stima e il monitoraggio della spesa vedere [costi AWS](07-observability-reliability-cost.md#costi-e-ottimizzazione).
