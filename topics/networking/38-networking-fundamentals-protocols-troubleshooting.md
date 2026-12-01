# Fondamenti, protocolli e troubleshooting di rete

Il networking descrive come host e servizi scambiano dati attraverso link, reti e protocolli. Questo capitolo collega i modelli ai percorsi reali e alla diagnosi; per [prefissi e subnetting](37-ip-addressing-subnetting.md) vedere il capitolo precedente.

## Indice

- [Modelli e trasporto](#modelli-e-trasporto)
- [Servizi e instradamento](#servizi-e-instradamento)
- [Filtraggio e sicurezza](#filtraggio-e-sicurezza)
- [Troubleshooting](#troubleshooting)

## Modelli e trasporto

### OSI e TCP/IP: livelli e limiti del modello

**OSI (Open Systems Interconnection)** è un modello concettuale a sette livelli; lo stack **TCP/IP (Transmission Control Protocol/Internet Protocol)** descrive più direttamente la suite usata nelle reti IP. I livelli aiutano a localizzare un guasto, ma protocolli e implementazioni reali non seguono sempre una corrispondenza uno a uno.

| Livello OSI | Funzione tipica | Livello TCP/IP indicativo |
| --- | --- | --- |
| 7 Applicazione | Protocolli applicativi, per esempio HTTP e DNS | Applicazione |
| 6 Presentazione | Codifica e rappresentazione dei dati | Applicazione |
| 5 Sessione | Gestione del dialogo | Applicazione |
| 4 Trasporto | Comunicazione tra processi, porte | Trasporto |
| 3 Rete | Indirizzamento e inoltro fra reti | Internet |
| 2 Collegamento | Frame e comunicazione sul link | Link |
| 1 Fisico | Segnali e mezzo trasmissivo | Link |

**IP** trasporta datagrammi tra reti e seleziona il percorso tramite router, senza garantire consegna o ordine. TCP e UDP forniscono servizi di trasporto ai processi sopra IP. Il mapping OSI↔TCP/IP è orientativo: per esempio, cifratura TLS e formati applicativi non costituiscono necessariamente livelli separati nello stack Internet.

### TCP vs UDP, porte e socket

| Trasporto | Comportamento | Quando è utile | Limite |
| --- | --- | --- | --- |
| **TCP** | Connessione, byte stream affidabile e ordinato; ritrasmissione e controllo del flusso. | Quando l'applicazione vuole uno stream con consegna ordinata, per esempio HTTP/1.1 o HTTP/2. | Non conserva i confini dei messaggi applicativi; guasti o congestione aumentano latenza. |
| **UDP (User Datagram Protocol)** | Datagrammi indipendenti, senza garanzia intrinseca di consegna, ordine o assenza di duplicati. | Query DNS comuni, voce in tempo reale, trasporti costruiti sopra UDP come QUIC. | Affidabilità, controllo della congestione o ordinamento vanno aggiunti dal protocollo superiore se necessari. |

Una **porta** è un identificatore di trasporto a 16 bit (`0`–`65535`, con `0` riservata); da sola non identifica un host. Un **endpoint** combina almeno indirizzo IP, protocollo di trasporto e porta. Un **socket** è l'oggetto/astrazione del sistema operativo con cui un processo usa un endpoint; una connessione TCP distingue anche il peer remoto, mentre un socket UDP può essere usato senza connessione. Per separare flussi TCP contemporanei contano protocollo, IP e porta locali e IP e porta remoti. L'affidabilità TCP riguarda la consegna ordinata dei byte allo stack remoto, non la conferma che l'applicazione li abbia elaborati. [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) e [RFC 768](https://www.rfc-editor.org/rfc/rfc768) specificano i due trasporti.

## Servizi e instradamento

### DNS e DHCP

| Servizio | Cosa fornisce | Limite da ricordare |
| --- | --- | --- |
| **DNS (Domain Name System)** | Risolve nomi tramite record, per esempio `A` per IPv4 e `AAAA` per IPv6; resolver ricorsivi possono interrogare server autorevoli e usare cache. | Un nome risolto non prova che host, porta o applicazione siano raggiungibili. |
| **DHCP (Dynamic Host Configuration Protocol)** | Assegna configurazione IPv4, spesso indirizzo, mask, gateway e resolver DNS, con un lease rinnovabile. | La configurazione ricevuta non prova che la route o il servizio remoto funzionino. |

Il **TTL (Time To Live)** di un record DNS regola la durata ordinaria della cache; dopo un cambio possono quindi coesistere risposte vecchie e nuove per un periodo. Alcuni resolver possono servire risposte stale oltre il TTL in condizioni previste dalla [RFC 8767](https://www.rfc-editor.org/rfc/rfc8767). Cache locali, file `hosts` e resolver diversi possono far divergere il risultato visto dall'applicazione da una singola query DNS. In DHCPv4 la sequenza comune Discover → Offer → Request → Acknowledge negozia l'assegnazione; non è una verifica di connettività end-to-end. Per DNS e DHCP vedi [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) e [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131).

### ARP, ICMP e Neighbor Discovery IPv6

| Meccanismo | Ruolo | Ambito |
| --- | --- | --- |
| **ARP (Address Resolution Protocol)** | Associa un indirizzo IPv4 all'indirizzo di link del vicino, per esempio un MAC su Ethernet. | Link locale: per una destinazione remota si risolve il **next hop**, non il MAC del server remoto. |
| **ICMP (Internet Control Message Protocol)** | Segnala errori di rete e supporta diagnosi, per esempio Echo Reply e Time Exceeded. | Messaggi IP; un firewall può filtrarli senza interrompere necessariamente il servizio applicativo. |
| **Neighbor Discovery IPv6** | Usa ICMPv6 per risolvere vicini, scoprire router/prefissi e verificare la raggiungibilità locale. | IPv6; svolge anche funzioni che in IPv4 usano ARP, ma non è ARP trasportato su IPv6. |

ARP e Neighbor Discovery non sostituiscono DNS: risolvono il vicino sul link, non il nome del servizio. ICMP non è un trasporto a porte come TCP/UDP e non tutti i suoi messaggi sono semplici «ping». Il funzionamento di Neighbor Discovery è descritto in [RFC 4861](https://www.rfc-editor.org/rfc/rfc4861).

### Route table, default gateway e NAT/PAT

La **route table** associa prefissi di destinazione a un'interfaccia e, se necessario, a un **next hop**. Una subnet direttamente connessa si raggiunge sul link; per una rete esterna si usa una route verso un router. Vince il **longest-prefix match**: una `/24` prevale su una `/16`; la **default route** `0.0.0.0/0` si usa quando non corrisponde una route più specifica. Per il calcolo dei prefissi vedi [Indirizzamento IP](37-ip-addressing-subnetting.md#esempi-e-suddivisione).

```text
10.20.30.0/24  dev eth0
default        via 10.20.30.1 dev eth0
```

Con questa tabella schematica, `10.20.30.8` è sul link locale; per `198.51.100.10` si invia il pacchetto al gateway `10.20.30.1`. Il gateway non «appartiene» a ogni indirizzo fuori subnet: è la route selezionata che decide il next hop.

**NAT (Network Address Translation)** modifica gli indirizzi IP attraversando un confine di rete. **PAT (Port Address Translation)**, spesso chiamato NAPT, modifica anche le porte e consente a più flussi interni di condividere un indirizzo esterno. Esempio schematico con indirizzi di documentazione: `10.20.30.8:51000 → 198.51.100.10:443` può uscire come `203.0.113.5:40001 → 198.51.100.10:443`; lo stato della traduzione permette di associare la risposta al flusso interno. Non è una garanzia di connettività in ingresso né, da solo, un firewall. [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022) descrive NAT e NAPT.

## Filtraggio e sicurezza

### Firewall, packet filtering e connection tracking

Un **firewall** applica una policy al traffico; il **packet filtering** usa criteri come direzione, IP, protocollo e porta. In catene valutate sequenzialmente contano l'ordine delle regole e la policy di default quando nessuna regola corrisponde. Le regole di rete non sostituiscono l'autorizzazione applicativa.

| Filtraggio | Decisione | Trade-off |
| --- | --- | --- |
| **Stateless** | Valuta ciascun pacchetto rispetto alle regole, senza ricordare il flusso. | Semplice, ma le risposte richiedono regole esplicite e meno contesto. |
| **Stateful** | Usa **connection tracking** per distinguere flussi nuovi e traffico di ritorno associato. | Agevola policy di ritorno, ma usa stato, timeout e risorse; UDP non diventa una connessione affidabile. |

Una policy `default deny` è adatta quando si conoscono i flussi necessari, ma va verificata per non bloccare DNS, risposte o messaggi ICMP utili, specialmente per Path MTU Discovery. L'effetto concreto dipende da hook, ordine delle catene e configurazione del sistema.

### iptables e nftables su Linux

Su Linux **Netfilter** offre hook per filtraggio e NAT. `iptables` è l'interfaccia storica per regole IPv4 (`ip6tables` per IPv6); **nftables** usa il framework `nf_tables` e l'interfaccia `nft`, con set e mappe per regole più compatte. Alcune distribuzioni forniscono `iptables-nft`: accetta sintassi `iptables` ma configura il backend nftables. Perciò il nome del comando non basta a dedurre il backend attivo; verificare la variante installata prima di diagnosticare il ruleset. Evitare di modificare alla cieca regole legacy e nft sullo stesso host. Per comandi e servizi Linux vedi [Rete e diagnosi](../linux/29-linux-fundamentals.md#rete-e-diagnosi); per reti dei container vedi [Docker](../devops/32-docker.md#volumi-bind-mount-e-reti). La [documentazione Netfilter](https://wiki.nftables.org/wiki-nftables/index.php/Moving_from_iptables_to_nftables) descrive la compatibilità.

### HTTP, HTTPS e TLS nel percorso di rete

**HTTP (Hypertext Transfer Protocol)** è un protocollo applicativo: HTTP/1.1 e HTTP/2 usano normalmente TCP. **HTTPS** protegge HTTP con **TLS (Transport Layer Security)**; prima di una risposta applicativa servono risoluzione del nome, percorso verso l'endpoint, connessione e handshake TLS con verifica del certificato e del nome. Un errore DNS, un timeout di rete, una porta rifiutata, un certificato non valido e uno status HTTP indicano fasi diverse. Per semantica e status vedi [API HTTP](../api/16-restful-apis.md#contratto-http-delle-risorse); per certificati e configurazione vedi [HTTPS/TLS](../web-servers/31-apache-http-server-nginx.md#https-tls-e-header).

**HTTP/3** mantiene la semantica HTTP ma usa **QUIC su UDP**, non TCP; QUIC integra TLS per la protezione del trasporto. Un filtro che blocca UDP può quindi impedire HTTP/3 pur lasciando disponibile una versione HTTP su TCP. [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114) definisce HTTP/3.

## Troubleshooting

### Metodo di diagnosi per livelli

Procedere dal sintomo osservato, senza assumere che «la rete» sia un unico componente: **DNS → route/interfaccia → porta e processo → TLS → applicazione**. Ogni controllo prova un confine diverso; la riuscita di uno non prova quelli successivi. La tabella usa sintassi tipica Linux; le opzioni e la disponibilità dei comandi possono variare.

| Comando | Segnale utile | Limite |
| --- | --- | --- |
| `dig nome A` / `nslookup nome` | Risposta del resolver DNS interrogato. | Non verifica route, porta o la risoluzione esatta usata da ogni applicazione. |
| `ip address` / `ip route get IP` | Indirizzo locale e route selezionata dal kernel. | Una route presente non prova che il next hop o il server risponda. |
| `ping -c 2 IP` | Echo Reply ICMP e tempo di andata e ritorno. | ICMP può essere filtrato o de-prioritizzato. |
| `traceroute IP` | Hop che rispondono a probe con TTL/hop limit crescente. | Hop silenti o percorso di ritorno differente non localizzano da soli il guasto. |
| `ss -ltn` | Socket TCP locali in ascolto e porte. | Non mostra se un firewall o un servizio remoto consentono l'accesso. |
| `curl -v https://nome/` | Connessione, handshake TLS e risposta HTTP, quando raggiunti. | L'esito dipende anche da proxy, certificati e comportamento applicativo. |

**Esempio schematico:** su una rete interna, `dig +short api.example.test A` restituisce `10.20.30.8`; `ip route get 10.20.30.8` sceglie `via 10.20.30.1 dev eth0`. Se `curl -v --connect-timeout 3 https://api.example.test/` riporta `Connection refused` su `:443`, il nome e la route sono plausibili ma non è stata stabilita una connessione TCP: controllare listener con `ss -ltn` **sul server** e policy firewall. Il risultato non indica un errore del certificato o un `500` HTTP, perché TLS e HTTP non sono ancora iniziati.

Per sintomi intermittenti, annotare indirizzo risolto, ora, sorgente e destinazione, porta e protocollo: servono a distinguere cache DNS, route, NAT e bilanciamento.

### ping e traceroute

`ping` invia Echo Request ICMP e interpreta Echo Reply; se non arriva risposta, verificare anche con una richiesta al servizio reale. Un firewall può bloccare ICMP mentre TCP/HTTPS funziona. `traceroute` invia probe con **TTL IP (Time To Live)** crescente in IPv4 o hop limit in IPv6 e sfrutta i messaggi Time Exceeded dei router; il tipo di probe può essere UDP, ICMP o TCP secondo implementazione/opzioni. Un `*` indica assenza di risposta a quel probe, non necessariamente interruzione del traffico oltre l'hop. Il TTL IP che limita gli hop è distinto dal TTL di cache DNS.

### dig e nslookup

`dig example.org A` interroga il DNS per un record IPv4; `dig example.org AAAA` per IPv6. `nslookup example.org` è un controllo rapido disponibile su molti sistemi. Se la risposta è `NXDOMAIN`, il nome non esiste secondo il resolver interrogato; un timeout indica invece che non è arrivata una risposta utile in tempo. Confrontare resolver e TTL prima di attribuire a un servizio un guasto DNS. Una query positiva non prova la raggiungibilità dell'indirizzo restituito.

### ip, ss e curl

`ip address` mostra indirizzi e stato delle interfacce; `ip route` o `ip route get <destinazione>` mostra route e next hop scelti. `ss -ltn` elenca socket TCP in ascolto; controllare se il servizio è legato solo a `127.0.0.1` o anche all'indirizzo atteso, ma l'assenza del listener non spiega da sola un timeout su un altro host. `curl -v https://example.org/` distingue, tramite i messaggi di connessione, verifica TLS e risposta HTTP, fino a quale fase si arriva. Non disabilitare la verifica dei certificati per «far passare» la diagnosi: l'errore TLS è proprio il segnale da interpretare.

**Limiti operativi:** la **MTU (Maximum Transmission Unit)** limita la dimensione dei pacchetti sul link; la **Path MTU (PMTU)** è la minima lungo il percorso. In IPv4 possono verificarsi frammentazione o scarto secondo i flag e la rete; i router IPv6 non frammentano i pacchetti e segnalano dimensioni eccessive con ICMPv6 Packet Too Big. Se i messaggi necessari alla PMTU discovery sono filtrati, piccole richieste possono riuscire mentre trasferimenti grandi si bloccano: confrontare dimensioni, ICMP e percorso, senza attribuire subito il problema a HTTP. Vedi [RFC 8201](https://www.rfc-editor.org/rfc/rfc8201).

Una cache DNS con risposta non aggiornata indirizza verso un endpoint diverso; uno stato NAT/PAT scaduto o porte esterne esaurite può produrre timeout intermittenti sotto carico. Un percorso di ritorno asimmetrico o una policy firewall stateful può far scartare risposte che non corrispondono allo stato atteso. Correlare log e contatori del dispositivo coinvolto con IP, porte e orario prima di concludere che il servizio applicativo sia guasto.
