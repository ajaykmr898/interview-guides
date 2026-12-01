# Sicurezza di infrastruttura e cloud

La sicurezza di infrastruttura e cloud governa accesso, configurazione e monitoraggio delle risorse che eseguono le applicazioni. Per il comportamento dei [protocolli di rete](../networking/38-networking-fundamentals-protocols-troubleshooting.md) e le vulnerabilità [applicative](40-application-api-security.md) vedere i capitoli dedicati.

## Indice

- [Rete e perimetro](#rete-e-perimetro)
- [Identità e piattaforme](#identità-e-piattaforme)
- [Hardening e risposta](#hardening-e-risposta)
- [Cloud e trade-off](#cloud-e-trade-off)

## Rete e perimetro

### Segmentazione, firewall e regole ingress/egress

La **segmentazione** separa sistemi e flussi secondo la loro funzione e fiducia: se un workload è compromesso, riduce le destinazioni raggiungibili e quindi il movimento laterale e il *blast radius*. Una regola **ingress** limita il traffico in entrata verso una risorsa; una regola **egress** limita le destinazioni che quella risorsa può contattare. Applicare **default deny** dove i flussi necessari sono conosciuti, verificando anche DNS, monitoraggio e traffico di risposta prima dell'attivazione. La policy di rete non autorizza da sola l'utente a operare sui dati.

Esempio di regole logiche per un'API Todo, da tradurre nel firewall della piattaforma:

| Sorgente | Destinazione | Traffico consentito |
| --- | --- | --- |
| Reverse proxy | API Todo | TCP 443 |
| API Todo | Database Todo | TCP 5432 |
| API Todo | Resolver DNS | UDP/TCP 53, se necessario |

Negare gli altri flussi **dopo** aver verificato dipendenze e percorsi effettivi. Porte e destinazioni dell'esempio sono ipotesi, non un modello universale. Per packet filtering, stato delle connessioni e routing vedi [Networking](../networking/38-networking-fundamentals-protocols-troubleshooting.md#filtraggio-e-sicurezza).

### WAF, IDS/IPS e VPN: ruoli e limiti

| Controllo | Cosa osserva o decide | Limite principale |
| --- | --- | --- |
| **Firewall di rete** | Consente o blocca flussi in base a IP, protocollo, porta e, se stateful, stato della connessione. | Non conosce necessariamente l'utente o la regola di business di una richiesta HTTP. |
| **WAF (Web Application Firewall)** | Ispeziona richieste HTTP e può bloccare pattern applicativi noti. | Non corregge una vulnerabilità nel codice né conosce sempre l'autorizzazione per oggetto. |
| **IDS (Intrusion Detection System)** | Rileva attività sospette e genera segnali/alert. | Non blocca il traffico da solo; richiede triage e può produrre falsi positivi. |
| **IPS (Intrusion Prevention System)** | Rileva e blocca traffico nel percorso in cui è installato. | Può interrompere traffico legittimo; visibilità e regole vanno tarate e monitorate. |

Una **VPN (Virtual Private Network)** protegge un tunnel verso una rete o servizio e può limitare l'esposizione pubblica. Chi entra nel tunnel non diventa automaticamente autorizzato a ogni risorsa: servono identità, policy e segmentazione anche all'interno. La visibilità di WAF e IDS/IPS dipende dal punto di installazione e dall'eventuale terminazione TLS. Per [autorizzazione applicativa](40-application-api-security.md#broken-access-control-e-controlli-server-side) vedere il capitolo dedicato.

## Identità e piattaforme

### IAM, accessi e gestione dei segreti

**IAM (Identity and Access Management)** gestisce identità, ruoli e policy per l'accesso a risorse di piattaforma. Distinguere le **identità umane**, che richiedono accesso personale e autenticazione forte, dalle **identità dei workload**, che dovrebbero usare credenziali temporanee legate al servizio invece di chiavi condivise a lunga durata. Applicare *least privilege* per azione, risorsa e, quando supportato, condizione; rivedere e rimuovere permessi inutilizzati. Prevedere accesso amministrativo eccezionale tracciato e limitato nel tempo.

| Controllo | Decisione | Esempio |
| --- | --- | --- |
| IAM della piattaforma | Il workload può leggere un archivio cloud? | Ruolo `report-reader`: sola lettura dell'archivio report autorizzato. |
| Autorizzazione applicativa | Questo utente può leggere **questo** Todo? | Verifica server-side di proprietario e azione per ogni richiesta. |

Nell'esempio il ruolo non deve poter scrivere, cancellare o leggere altri archivi; l'ID del workload deve essere autenticato dalla piattaforma. Una policy IAM permissiva può esporre risorse cloud, mentre una policy corretta non sostituisce il controllo [per oggetto nell'API](40-application-api-security.md#rischi-specifici-delle-api-e-autorizzazione-sugli-oggetti). Per accessi umani e workload, la [guida IAM ufficiale](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) raccomanda credenziali temporanee e revisioni dei privilegi.

Un **secret manager** custodisce credenziali e chiavi, controlla chi può leggerle e ne supporta distribuzione e rotazione; non impedisce all'app autorizzata di divulgarle. Evitare secret in codice, immagini, manifest pubblicati e log. Le variabili d'ambiente possono essere visibili a processi e strumenti di ispezione; la cifratura a riposo protegge lo storage, non un processo già compromesso. Pianificare rotazione, revoca e recupero dopo un leak, verificando che i consumer ricevano il nuovo valore senza interrompere il servizio.

### Sicurezza di container e Kubernetes

Per i **container**, preferire image da fonti attendibili, basi aggiornate, versioni o digest controllati, scansioni delle vulnerabilità e verifica di firma/provenienza quando disponibili. Uno scanner può non rilevare un difetto e fissare un digest non aggiorna automaticamente l'image. Eseguire i processi con privilegi minimi, evitare accesso non necessario all'host e usare i meccanismi di isolamento del runtime; i container condividono il kernel dell'host, quindi l'isolamento ha limiti diversi da una VM. Vedi [Docker: isolamento e supply chain](../devops/32-docker.md#isolamento-privilegi-e-supply-chain).

In **Kubernetes**, la **ServiceAccount** identifica il workload verso l'API del cluster; **RBAC (Role-Based Access Control)** limita verbi e risorse accessibili, ma non autorizza gli utenti all'interno dell'applicazione. Il **SecurityContext** imposta restrizioni del processo/container; **Pod Security Admission** può imporre standard di sicurezza dei Pod al momento dell'ammissione. Le **NetworkPolicy** limitano ingress/egress dei Pod solo se il plugin **CNI (Container Network Interface)** le applica: senza policy i flussi sono generalmente permessi; una policy non sostituisce RBAC. Vedi [sicurezza dei workload](../../guides/kubernetes/05-security.md#sicurezza-dei-workload) e [policy di rete](../../guides/kubernetes/05-security.md#namespace-quota-e-networkpolicy).

Proteggere i **Secret Kubernetes** con accesso minimo, cifratura a riposo configurata e mount solo nei container necessari: i valori Base64 non sono cifratura e i Secret in `etcd` non sono cifrati per impostazione predefinita. Il controllo dei Secret e la [documentazione ufficiale](https://kubernetes.io/docs/concepts/configuration/secret/) chiariscono questo limite; non inserirli in repository o log.

## Hardening e risposta

### Vulnerability management, patching e configurazione

Il **vulnerability management** parte da un inventario di asset, versioni, dipendenze ed esposizione; valuta le vulnerabilità rispetto a raggiungibilità, privilegi, impatto e mitigazioni già presenti. Un punteggio isolato non determina da solo l'ordine degli interventi. Applicare patch a OS, runtime e componenti gestiti dal team, verificare compatibilità e predisporre rollback; quando non è possibile aggiornare subito, ridurre l'esposizione e registrare il rischio residuo.

L'**hardening** riduce funzionalità e privilegi superflui: disabilitare servizi e account inutilizzati, proteggere interfacce di amministrazione, applicare configurazioni ripetibili e controllare le deviazioni fra ambienti. La configurazione sicura richiede verifica dopo il rilascio: un template corretto non prova che la risorsa reale sia privata. In cloud controllare in particolare storage pubblico, endpoint esposti, regole ingress/egress e permessi amministrativi; correlare configurazione attuale, cronologia delle modifiche e audit trail prima di attribuire la causa.

### Logging, monitoring e incident response

Centralizzare **log** di accesso amministrativo, cambi di policy, eventi dei workload e segnali di rete con timestamp coerenti e retention definita per esigenze operative e normative. Il **monitoring** usa metriche e log per rilevare anomalie; gli **alert** devono avere soglie, destinatario e procedura di triage. Proteggere accesso e integrità dei log ed escludere password, token e dati sensibili non necessari. La raccolta da sola non equivale a rilevazione o risposta.

Esempio di risposta a un alert «archivio report divenuto pubblico»:

1. **Rilevare e analizzare:** confermare la configurazione, l'orario, l'identità che l'ha modificata e l'eventuale accesso ai dati nei log.
2. **Contenere:** rimuovere l'accesso pubblico, preservare evidenze e limitare le credenziali potenzialmente coinvolte.
3. **Recuperare e apprendere:** verificare dati e servizio, ruotare credenziali se esposte, correggere la causa e testare l'alert contro una nuova deviazione.

L'**incident response** coordina persone, decisioni e verifiche da rilevazione a recupero; preparazione ed esercitazioni devono precedere l'incidente. Il percorso sopra è operativo, non una sequenza rigida di fasi: [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) integra risposta e recupero nella gestione continuativa del rischio.

### Backup, restore e resilienza

Un **backup** è una copia recuperabile di dati/configurazioni; serve alla disponibilità e al recupero, ma non impedisce compromissione o perdita già avvenuta. Definire **RPO (Recovery Point Objective)**, massimo intervallo tollerato fra l'ultimo punto recuperabile e l'interruzione, e **RTO (Recovery Time Objective)**, tempo massimo accettabile per ripristinare il servizio: frequenza delle copie e procedura di restore devono soddisfarli. I backup devono comprendere anche la configurazione e le chiavi indispensabili a leggere dati cifrati, senza esporre queste ultime insieme alle copie.

Provare periodicamente il **restore** in un ambiente isolato e controllare integrità, permessi e funzionamento applicativo, non solo il successo del job di copia. Copie immutabili o offline, con credenziali separate, riducono la possibilità che un attaccante cancelli anche i backup; introducono costi e possono rallentare correzioni o cancellazioni legittime. Un restore non dimostra che i dati recuperati siano integri se la copia è successiva alla compromissione. La [guida CISA sul ransomware](https://www.cisa.gov/sites/default/files/2023-10/StopRansomware-Guide-508C-v3_1.pdf) raccomanda copie offline e test regolari.

## Cloud e trade-off

### Shared responsibility per IaaS, PaaS e SaaS

Nella **shared responsibility** il provider protegge l'infrastruttura **del** cloud; il cliente governa identità, configurazione, dati e workload **nel** cloud secondo il servizio scelto. La ripartizione non è identica per tutte le offerte: verificare contratto e documentazione del servizio. Una risorsa «gestita» non implica che accessi, backup, regioni o cifratura siano già configurati secondo le esigenze del cliente.

| Modello | In genere gestisce il provider | Rimane in genere al cliente |
| --- | --- | --- |
| **IaaS (Infrastructure as a Service)** | Datacenter, hardware, hypervisor e infrastruttura di base. | Guest OS, patch del guest, applicazioni, dati, identità e regole di rete configurabili. |
| **PaaS (Platform as a Service)** | Infrastruttura e parte di OS/runtime gestiti. | Codice, dati, utenti, configurazione del servizio e permessi. |
| **SaaS (Software as a Service)** | Applicazione ospitata e piattaforma sottostante. | Utenti, accessi, dati caricati, condivisione e impostazioni disponibili. |

Questa è una mappa orientativa, non un trasferimento automatico di responsabilità: la [shared responsibility AWS](https://aws.amazon.com/compliance/shared-responsibility-model/) mostra come i compiti del cliente varino con il servizio. Scegliere una regione richiede comunque verificare dove il servizio conserva dati, repliche e log; attivare cifratura richiede gestire accessi e chiavi secondo il rischio.

### Configurazione cloud, detection e costi dei controlli

Per diagnosticare un'esposizione cloud, partire da **risorsa e permessi effettivi**: è pubblica per policy dello storage, regola di rete, credenziale amministrativa o link di condivisione? Verificare audit trail e cambi recenti, poi correggere la policy e controllare chi ha avuto accesso. Limitare l'**egress** dei workload verso destinazioni necessarie riduce l'accesso a servizi non previsti, ma può interrompere aggiornamenti, DNS o integrazioni se i flussi non sono inventariati. WAF e IDS/IPS producono segnali o filtri complementari: non prevengono una vulnerabilità logica nel codice.

**Detection runtime** osserva comportamenti di processi, container e rete durante l'esecuzione; può segnalare attività sfuggite ai controlli statici, ma produce falsi positivi e richiede una risposta. **Policy as code** rende verificabili le regole di configurazione prima e dopo il rilascio; non prova che ogni risorsa reale sia conforme senza controlli continui. Segmentazione, raccolta log, alert e test di ripristino consumano tempo e risorse: scegliere granularità e soglie in base agli asset e al [threat model](39-cybersecurity-fundamentals.md#minacce-vulnerabilità-rischio-e-threat-modeling), misurando anche ritardi, falsi positivi e impatto operativo. Rotazione delle chiavi e simulazioni di restore/incident response vanno programmate insieme ai consumer e ai responsabili del servizio, altrimenti il controllo può causare indisponibilità.
