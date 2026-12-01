# Indirizzamento IP e subnetting

L'indirizzamento IP (Internet Protocol) identifica interfacce e reti; il subnetting divide un prefisso in blocchi più piccoli per assegnazione e routing. Questo capitolo tratta calcolo e notazione degli indirizzi, mentre [protocolli e diagnosi](38-networking-fundamentals-protocols-troubleshooting.md) sono nel capitolo successivo.

## Indice

- [Indirizzi IPv4 e intervalli](#indirizzi-ipv4-e-intervalli)
- [CIDR e calcolo delle sottoreti](#cidr-e-calcolo-delle-sottoreti)
- [Esempi e suddivisione](#esempi-e-suddivisione)
- [IPv6 essenziale](#ipv6-essenziale)

## Indirizzi IPv4 e intervalli

### Bit, ottetti e notazione decimale

Un indirizzo **IPv4** contiene 32 bit in quattro **ottetti** da 8 bit. Ogni ottetto si scrive in decimale da `0` a `255`, separato da punti: `192.168.10.77` corrisponde a `11000000.10101000.00001010.01001101` in binario. Il prefisso identifica i bit di rete; i bit rimanenti distinguono gli indirizzi nel blocco. L'indirizzo è assegnato a un'interfaccia, mentre la notazione con prefisso descrive anche la rete cui appartiene.

### Indirizzi pubblici, privati e special-use

Un indirizzo **globalmente instradabile** può essere annunciato su Internet; ciò non garantisce che l'host sia raggiungibile, perché contano anche assegnazione, route e filtri. Un indirizzo **privato** RFC 1918 è destinato alle reti interne e non è instradato nell'Internet pubblico. «Non privato» non significa necessariamente «pubblico»: il [registro IANA special-use](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml) distingue, fra gli altri, loopback, link-local, spazi condivisi e indirizzi di documentazione.

### RFC 1918, loopback e link-local

I tre blocchi [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) sono:

| Blocco privato | Intervallo incluso | Uso tipico |
| --- | --- | --- |
| `10.0.0.0/8` | `10.0.0.0`–`10.255.255.255` | Reti interne estese |
| `172.16.0.0/12` | `172.16.0.0`–`172.31.255.255` | Reti interne |
| `192.168.0.0/16` | `192.168.0.0`–`192.168.255.255` | LAN domestiche o aziendali |

`127.0.0.0/8` è **loopback**: il traffico resta sull'host. `169.254.0.0/16` è **link-local**: serve alla comunicazione sul link locale e non è inoltrato dai router. Nessuno dei due è un blocco privato RFC 1918. Anche `100.64.0.0/10` (shared address space), `192.0.2.0/24` (documentazione) e `240.0.0.0/4` (riservato) hanno scopi distinti; non vanno classificati come normali indirizzi pubblici.

## CIDR e calcolo delle sottoreti

### Prefissi, subnet mask e formula degli indirizzi

**CIDR (Classless Inter-Domain Routing)** scrive `indirizzo/prefisso`: `/26` significa 26 bit iniziali di rete e 6 bit residui. La **subnet mask** ha i bit di rete a `1` contigui da sinistra e i bit host a `0`; `/26` è `255.255.255.192`. L'operazione bit a bit `indirizzo AND mask` produce il network address. La vecchia appartenenza a una «classe» dell'indirizzo non determina il prefisso CIDR effettivo.

Il numero di **indirizzi totali** in un blocco IPv4 è `2^(32 - prefisso)`. Con `/26` risultano `2^6 = 64` indirizzi. La formula non indica quanti host siano assegnabili: nelle subnet ordinarie si sottraggono network e broadcast. Quando la mask interessa un ottetto, la dimensione del blocco in quell'ottetto è `256 - valore_della_mask` (per `/26`, `256 - 192 = 64`).

### Tabella di riferimento da /8 a /32

La tabella conta gli **indirizzi totali**, non gli host utilizzabili; `/31` e `/32` richiedono l'interpretazione spiegata sotto.

| Prefisso | Subnet mask | Indirizzi totali |
| --- | --- | ---: |
| `/8` | `255.0.0.0` | 16.777.216 |
| `/9` | `255.128.0.0` | 8.388.608 |
| `/10` | `255.192.0.0` | 4.194.304 |
| `/11` | `255.224.0.0` | 2.097.152 |
| `/12` | `255.240.0.0` | 1.048.576 |
| `/13` | `255.248.0.0` | 524.288 |
| `/14` | `255.252.0.0` | 262.144 |
| `/15` | `255.254.0.0` | 131.072 |
| `/16` | `255.255.0.0` | 65.536 |
| `/17` | `255.255.128.0` | 32.768 |
| `/18` | `255.255.192.0` | 16.384 |
| `/19` | `255.255.224.0` | 8.192 |
| `/20` | `255.255.240.0` | 4.096 |
| `/21` | `255.255.248.0` | 2.048 |
| `/22` | `255.255.252.0` | 1.024 |
| `/23` | `255.255.254.0` | 512 |
| `/24` | `255.255.255.0` | 256 |
| `/25` | `255.255.255.128` | 128 |
| `/26` | `255.255.255.192` | 64 |
| `/27` | `255.255.255.224` | 32 |
| `/28` | `255.255.255.240` | 16 |
| `/29` | `255.255.255.248` | 8 |
| `/30` | `255.255.255.252` | 4 |
| `/31` | `255.255.255.254` | 2 |
| `/32` | `255.255.255.255` | 1 |

### Network, broadcast e intervallo degli host

In una subnet IPv4 ordinaria, il **network address** ha tutti i bit host a `0` e identifica il blocco; il **directed broadcast** ha tutti i bit host a `1` e indirizza la subnet. Primo e ultimo host assegnabile sono rispettivamente `network + 1` e `broadcast - 1`. Per esempio, `192.168.10.64/26` contiene 64 indirizzi da `.64` a `.127`, ma solo `.65`–`.126` sono host ordinari: 62 in totale. Il broadcast diretto può essere disabilitato dai router; qui serve soprattutto a determinare il limite del blocco.

### Casi speciali /31 e /32

Su un collegamento **point-to-point**, [RFC 3021](https://www.rfc-editor.org/rfc/rfc3021) permette di assegnare entrambi gli indirizzi di una `/31` ai due estremi: non si riservano network e broadcast diretto come in una subnet ordinaria. Per esempio, `192.0.2.0/31` comprende `.0` e `.1`, entrambi utilizzabili su quel tipo di link. La regola non va estesa automaticamente alle reti multiaccesso.

Una `/32` rappresenta un singolo indirizzo IPv4, spesso una **host route** o l'indirizzo di una singola interfaccia. Non ha un intervallo tradizionale di primo/ultimo host né un broadcast della subnet; applicare meccanicamente «totale meno due» darebbe un risultato errato.

## Esempi e suddivisione

### Calcoli svolti: 192.168.10.77/26 e 10.20.30.40/20

**`192.168.10.77/26`**

1. `/26` lascia 6 bit host: `2^6 = 64` indirizzi totali. La mask è `255.255.255.192`; nell'ultimo ottetto il blocco avanza di `256 - 192 = 64`: `.0`, `.64`, `.128`, `.192`.
2. `77` è nel blocco `.64`–`.127`. In binario, `77 = 01001101`; `01001101 AND 11000000 = 01000000 = 64`.
3. Network `192.168.10.64/26`; broadcast `192.168.10.127`; host da `192.168.10.65` a `192.168.10.126` (**62 assegnabili**).

**`10.20.30.40/20`**

1. `/20` lascia 12 bit host: `2^12 = 4.096` indirizzi totali. La mask è `255.255.240.0`; nel terzo ottetto il blocco avanza di `256 - 240 = 16`: `0`, `16`, `32`…
2. Il terzo ottetto `30` cade nel blocco `16`–`31`: `30 = 00011110`; `00011110 AND 11110000 = 00010000 = 16`. Il quarto ottetto appartiene interamente alla porzione host.
3. Network `10.20.16.0/20`; broadcast `10.20.31.255`; host da `10.20.16.1` a `10.20.31.254` (**4.094 assegnabili**).

### Suddivisione, VLSM e routing

Dividere `192.168.10.0/24` in due `/25` produce `192.168.10.0/25` (`.0`–`.127`) e `192.168.10.128/25` (`.128`–`.255`): stessi indirizzi totali del `/24`, senza sovrapposizioni. **VLSM (Variable Length Subnet Mask)** usa prefissi diversi per esigenze diverse. Si assegnano prima i blocchi più grandi e si allineano gli inizi alla dimensione del blocco:

| Host richiesti | Blocco assegnato | Host ordinari disponibili | Capacità inutilizzata |
| ---: | --- | ---: | ---: |
| 100 | `192.168.10.0/25` | 126 | 26 |
| 50 | `192.168.10.128/26` | 62 | 12 |
| 20 | `192.168.10.192/27` | 30 | 10 |

I blocchi non si sovrappongono; `192.168.10.224/27` resta libero. La capacità inutilizzata è calcolata sugli host assegnabili dei blocchi già allocati, non sugli indirizzi ancora liberi nel `/24`.

Nel routing, una destinazione che corrisponde a più route usa il **longest-prefix match**: una `/24` prevale su una `/16`; la **default route** `/0` è scelta se non ne esiste una più specifica. Prefissi contigui possono essere aggregati (per esempio due `/25` adiacenti in un `/24`) solo se next hop e policy lo consentono. Assegnare gli stessi indirizzi a subnet distinte crea conflitti; suddivisioni eccessive aumentano route e gestione. Il prefisso dell'interfaccia identifica la subnet direttamente connessa; per altre reti la route table può scegliere un **gateway** come next hop. Per route, NAT e diagnostica vedi [Fondamenti di rete](38-networking-fundamentals-protocols-troubleshooting.md#servizi-e-instradamento).

## IPv6 essenziale

### Notazione a 128 bit e prefissi

IPv6 usa indirizzi a **128 bit**, scritti come otto gruppi di 16 bit esadecimali separati da `:`. Si possono omettere gli zeri iniziali di un gruppo e comprimere **una sola sequenza** di gruppi zero con `::`: `2001:db8:0:1:0:0:0:5` diventa `2001:db8:0:1::5`. `/n` indica i primi `n` bit di prefisso, per esempio `2001:db8:0:1::/64`; `2001:db8::/32` è riservato alla documentazione. Le subnet `/64` sono comuni sulle reti host, ma non ogni prefisso IPv6 deve essere `/64`.

### Unicast, link-local e differenze da IPv4

Un indirizzo **global unicast** identifica un'interfaccia nell'ambito dell'instradamento globale; un indirizzo **link-local** `fe80::/10` vale su un solo link e non è inoltrato dai router. `::1/128` è loopback. IPv6 usa anche multicast e anycast, ma **non** ha il broadcast IPv4: le funzioni di broadcast sono coperte da multicast. [Neighbor Discovery](38-networking-fundamentals-protocols-troubleshooting.md#arp-icmp-e-neighbor-discovery-ipv6), basato su ICMPv6, svolge fra l'altro la risoluzione dei vicini che in IPv4 usa ARP (Address Resolution Protocol). Non si sottraggono automaticamente due indirizzi per subnet come nel calcolo degli host IPv4: le regole di assegnazione e gli indirizzi speciali sono diversi. Per la notazione e le categorie vedi [RFC 4291](https://www.rfc-editor.org/rfc/rfc4291).
