# Fondamenti di cybersecurity

La cybersecurity protegge sistemi e dati da accessi, modifiche e interruzioni non autorizzate. Questo capitolo definisce principi e modelli comuni; per i controlli specifici vedere [sicurezza applicativa](40-application-api-security.md) e [sicurezza di infrastruttura](41-infrastructure-cloud-security.md).

## Indice

- [Principi e rischio](#principi-e-rischio)
- [Identità e controllo](#identità-e-controllo)
- [Crittografia e fiducia](#crittografia-e-fiducia)

## Principi e rischio

### Triade CIA: riservatezza, integrità e disponibilità

La triade **CIA (Confidentiality, Integrity, Availability)** descrive tre obiettivi da bilanciare per ogni **asset**, cioè dato, servizio o risorsa di valore. Non è un elenco di prodotti da installare: il controllo scelto dipende dall'asset e da chi può raggiungerlo.

| Obiettivo | Significato | Esempio di controllo e limite |
| --- | --- | --- |
| **Riservatezza** | Solo soggetti autorizzati possono leggere i dati. | Autorizzazione e cifratura riducono l'esposizione; non proteggono da un endpoint già compromesso. |
| **Integrità** | Modifiche non autorizzate o accidentali sono impedite o rilevate. | Controlli di accesso e firme aiutano; un backup da solo non impedisce la modifica. |
| **Disponibilità** | Servizio e dati restano utilizzabili nei tempi richiesti. | Ridondanza e restore riducono interruzioni; richiedono test e capacità operativa. |

### Minacce, vulnerabilità, rischio e threat modeling

Un **difetto** è un errore di progetto o implementazione; diventa **vulnerabilità** se può essere sfruttato per violare un obiettivo di sicurezza. Una **minaccia** è un evento o attore potenzialmente dannoso, non il difetto stesso. **Exploitability** indica quanto sia praticabile sfruttare la vulnerabilità; **likelihood** stima la probabilità dell'evento nel contesto. L'**impact** descrive le conseguenze per persone, dati e attività. Il **rischio** combina possibilità e impatto tenendo conto dei controlli esistenti: non esiste una formula numerica universalmente valida per ogni sistema. Per una valutazione strutturata vedi [NIST SP 800-30](https://csrc.nist.gov/pubs/sp/800/30/r1/final).

Il **threat modeling** parte da asset, attori, flussi di dati e **confini di fiducia**: punti in cui dati o richieste passano fra soggetti con privilegi diversi. Si individuano minacce plausibili, controlli e rischio residuo, poi si dà priorità in base a esposizione e impatto. È utile prima di introdurre un flusso o cambiare un confine, non solo dopo un incidente.

| Flusso TodoList | Asset e confine | Minaccia e impatto | Mitigazione da verificare |
| --- | --- | --- | --- |
| Browser → API `PATCH /todos/{id}` | Todo privati; input client → server | Un utente cambia l'ID e modifica il Todo altrui: perdita di integrità. | Autenticare la richiesta e autorizzare **quel Todo** sul server, indipendentemente dall'ID inviato. |
| API → database | Dati e credenziali; processo → archivio | Credenziali esposte o privilegi eccessivi consentono letture/modifiche estese. | Limitare i privilegi del processo e proteggere i segreti; osservare gli accessi anomali. |
| Client → API | Disponibilità del servizio | Richieste eccessive esauriscono risorse e rallentano gli utenti. | Limiti proporzionati, monitoraggio e capacità di recupero. |

L'esempio identifica ipotesi e controlli, non prova che il sistema sia sicuro. Per broken access control, input e sessioni vedi [Sicurezza applicativa](40-application-api-security.md#vulnerabilità-e-mitigazioni).

## Identità e controllo

### Autenticazione vs autorizzazione

| Controllo | Domanda | Decisione tipica |
| --- | --- | --- |
| **Autenticazione** | «Chi sta facendo la richiesta?» | Verifica credenziali o un'altra prova d'identità e associa la richiesta a un soggetto. |
| **Autorizzazione** | «Questo soggetto può eseguire questa azione su questa risorsa?» | Applica policy e ownership, anche dopo un'autenticazione riuscita. |

Un utente autenticato non è autorizzato automaticamente a leggere ogni Todo. Il controllo va applicato **sul lato affidabile**, per ogni azione e risorsa; nascondere un pulsante nel client non protegge l'API. Per protocolli di accesso, sessioni e token vedi [Identità applicativa](40-application-api-security.md#identità-sessioni-e-token).

### Least privilege, defense in depth e Zero Trust

**Least privilege** assegna a persone e processi solo i permessi necessari per il compito, per il tempo necessario. **Deny by default** nega l'operazione se nessuna regola la consente esplicitamente; le eccezioni vanno motivate e riesaminate. Una credenziale dell'API TodoList, per esempio, non dovrebbe avere privilegi amministrativi su tutto il database.

**Defense in depth** combina controlli indipendenti e fallibili: validazione, autorizzazione sulla risorsa, privilegi minimi, osservabilità e recupero riducono conseguenze diverse. Accumularli senza chiarire quale minaccia affrontano aumenta complessità senza garantire protezione.

**Zero Trust** evita la fiducia implicita basata soltanto su rete interna, proprietà del dispositivo o posizione. Identità e policy sono verificate per l'accesso alla risorsa, con privilegi minimi e rivalutazione del contesto quando cambia il rischio. Non è un prodotto, una VPN o l'abolizione di tutti i perimetri; si affianca ai controlli di rete. La definizione di riferimento è [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final).

## Crittografia e fiducia

### Encoding vs hashing vs cifratura

| Operazione | Si può invertire? | Scopo | Limite |
| --- | --- | --- | --- |
| **Encoding** (`Base64`, URL encoding) | Sì, senza segreto. | Rappresentare dati in un formato trasportabile. | Non protegge contenuto né integrità. |
| **Hashing crittografico** | Non si decodifica l'input dall'output. | Impronta per confronto o input di altri meccanismi. | Un hash semplice non autentica l'origine: un avversario può cambiare dato e hash. |
| **Cifratura** | Sì, con la chiave appropriata. | Riservatezza di dati a riposo o in transito. | Richiede gestione delle chiavi; per rilevare manomissioni serve un modo autenticato. |

Per l'integrità contro un avversario servono, secondo il caso, una **MAC (Message Authentication Code)** con chiave condivisa o una firma digitale; un digest SHA-256 isolato non basta. Per le password usare una **KDF (Key Derivation Function)** dedicata al password hashing, lenta e configurabile, con **salt casuale unico** per password. Il salt non è segreto e contrasta tabelle precalcolate; non sostituisce un costo adeguato né protegge password deboli da ogni tentativo offline. Un hash generico veloce non è adatto alla memorizzazione delle password. Vedi la [guida OWASP alla conservazione delle password](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

Esempio difensivo PHP, se il runtime supporta Argon2id:

```php
function creaHash(string $password): string {
    return password_hash($password, PASSWORD_ARGON2ID);
}
function verificaPassword(string $candidate, string $storedHash): bool {
    return password_verify($candidate, $storedHash);
}
```

`password_hash()` genera il salt e lo incorpora nell'hash insieme ad algoritmo e parametri; `password_verify()` restituisce `bool`. Scegliere costi compatibili con il carico e ricalibrare/aggiornare gli hash nel tempo. Per API, disponibilità di Argon2id e alternative vedi [sicurezza PHP](../php/21-php-runtime-ecosystem.md#password-sessioni-csrf-e-upload).

### Crittografia simmetrica e asimmetrica

| Approccio | Chiavi e uso | Vantaggio | Costo o limite |
| --- | --- | --- | --- |
| **Simmetrico** | Stessa chiave segreta condivisa per cifrare e decifrare; può supportare MAC. | Efficiente per molti dati. | Distribuire e custodire il segreto fra i partecipanti è difficile. |
| **Asimmetrico** | Coppia chiave pubblica/privata per firme, accordo di chiave e, quando appropriato, cifratura. | Permette verifica pubblica e scambio senza condividere prima una stessa chiave segreta. | Operazioni più costose; occorre autenticare la chiave pubblica e proteggere quella privata. |

I sistemi ibridi, come una comune connessione TLS con certificati, usano meccanismi asimmetrici per autenticazione e accordo di chiavi e crittografia simmetrica per il traffico. Una firma non è «cifrare con la chiave privata»: firma e cifratura hanno obiettivi e algoritmi distinti. La cifratura protegge la riservatezza, ma per integrità e autenticità scegliere una modalità autenticata e gestire nonce/chiavi secondo la libreria, senza inventare protocolli propri.

### Firme digitali, certificati e PKI

Una **firma digitale** è prodotta con una chiave privata e verificata con la corrispondente chiave pubblica; dà evidenza di origine e integrità del messaggio se chiave e algoritmo sono affidabili. Non rende il messaggio segreto e non impedisce da sola il replay. Una verifica matematica positiva non dice **a chi** appartenga la chiave: serve un legame attendibile con l'identità.

Un certificato **X.509** contiene una chiave pubblica e dati del soggetto; nella **PKI (Public Key Infrastructure)** il legame con l'identità è attestato da una **CA (Certification Authority)** tramite firma e catena di fiducia. La PKI comprende emissione e gestione dei certificati. Per un server TLS il client verifica catena fino a una radice fidata, nome atteso, validità temporale e, secondo contesto/meccanismi disponibili, stato di revoca. Un certificato non è semplicemente una chiave pubblica e una firma valida su un certificato non sostituisce la verifica del nome. Vedi [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280).

### TLS, gestione delle chiavi e limiti

**TLS (Transport Layer Security)** crea un canale con confidenzialità e integrità dei dati trasmessi e autenticazione del server; quella del client è opzionale. HTTPS applica TLS alla comunicazione HTTP. Un handshake riuscito non prova che il server sia privo di vulnerabilità, che il client sia autorizzato a una risorsa o che i dati siano protetti dopo essere arrivati a un endpoint compromesso. Per il percorso di rete e la configurazione vedi [Networking](../networking/38-networking-fundamentals-protocols-troubleshooting.md#http-https-e-tls-nel-percorso-di-rete) e [server web](../web-servers/31-apache-http-server-nginx.md#https-tls-e-header); per il protocollo vedi [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446).

La sicurezza dipende anche dal ciclo di vita delle chiavi: generazione affidabile, custodia, accesso minimo, **rotazione** e revoca in caso di compromissione. Revocare un certificato o una credenziale limita l'uso futuro solo se i sistemi interessati recepiscono la revoca; rotazioni mal coordinate possono interrompere il servizio. Pianificare backup/recupero delle chiavi necessarie a leggere dati cifrati, senza conservare copie accessibili agli stessi attori che si vuole escludere. Ogni controllo lascia un **rischio residuo**: scegliere priorità e verifiche rispetto ad asset e minacce del threat model, non a una lista universale di algoritmi.
