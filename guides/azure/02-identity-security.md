# Identità, RBAC e sicurezza Azure

**Definizione:** la sicurezza Azure combina identità Microsoft Entra, autorizzazioni sulle risorse, controlli del servizio e verifiche nell'applicazione. Autenticare un workload non gli concede automaticamente accesso ai dati né autorizza gli utenti finali a usare ogni Todo.

## Indice

- [Identità e autorizzazione](#identità-e-autorizzazione)
- [Managed identity e segreti](#managed-identity-e-segreti)
- [Protezione e governance](#protezione-e-governance)

## Identità e autorizzazione

### Microsoft Entra ID, tenant e service principal

**Microsoft Entra ID** è il servizio di identità che autentica utenti e workload. Un **tenant** è l'istanza della directory di un'organizzazione; una subscription Azure vi è associata per le identità, ma ha un proprio scope di risorse. Una registrazione applicativa descrive l'applicazione; il **service principal** è la sua rappresentazione locale in un tenant e può ricevere autorizzazioni. Una managed identity crea un service principal gestito da Azure, senza che il team debba amministrarne le credenziali. [Application object e service principal](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals).

Autenticazione significa provare *chi* effettua la richiesta; autorizzazione significa decidere *quale operazione* può compiere. Per la gerarchia di tenant, subscription e resource group vedere [fondamenti Azure](01-fundamentals-governance.md#tenant-entra-management-group-subscription-e-resource-group).

### Azure RBAC, scope e least privilege

**Azure Role-Based Access Control (RBAC)** assegna a un *principal* (utente, gruppo, service principal o managed identity) un **ruolo**, cioè un insieme di permessi, a uno **scope**: management group, subscription, resource group o risorsa. L'assegnazione ai livelli superiori vale anche per i discendenti; un ruolo sulla subscription ha quindi un raggio d'azione maggiore dello stesso ruolo su un solo storage account. [Scope RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview).

Applicare **least privilege** scegliendo identità, azioni e scope minimi: per leggere un secret, concedere un ruolo dati di lettura sul vault opportuno, non un ruolo amministrativo sull'intera subscription. Rivedere le assegnazioni ereditate e i ruoli con wildcard, non solo il nome del ruolo. Una role assignment richiede un ruolo effettivamente assegnabile a quello scope; la definizione del ruolo e l'assegnazione sono oggetti diversi.

### Management plane, data plane e autorizzazione applicativa

| Livello | Operazione TodoList | Controllo pertinente |
| --- | --- | --- |
| **Management plane** ARM | Creare un vault o modificare una Container App. | Ruolo Azure con `Actions` sullo scope della risorsa. |
| **Data plane** del servizio | Leggere un secret o un blob. | Ruolo dati con `DataActions` se il servizio supporta Azure RBAC, oppure il modello di accesso del servizio. |
| **Applicazione** | Leggere o modificare un Todo di un utente. | Autenticazione dell'utente e controllo per oggetto nell'API. |

Un ruolo di management come `Contributor` non implica, in generale, il diritto di leggere dati tramite RBAC del servizio; verificare però il modello specifico, perché configurazioni legacy di Key Vault possono permettere escalation tramite access policy. I ruoli Azure non sostituiscono il controllo server-side su `GET /todos` o `PATCH /todos/{id}`. [Ruoli e `Actions`/`DataActions`](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions) · [Autorizzazione applicativa](../../topics/security/40-application-api-security.md#rischi-specifici-delle-api-e-autorizzazione-sugli-oggetti).

## Managed identity e segreti

### Identità system-assigned e user-assigned

Una **managed identity** permette a un workload Azure di ottenere da Entra ID token di accesso temporanei per servizi che supportano tale autenticazione, senza distribuire nel codice password o client secret. Il token è destinato a una risorsa specifica e il servizio di destinazione decide se autorizzare l'operazione; l'identity da sola non assegna ruoli. Usare SDK/credential della piattaforma per ottenere e rinnovare i token, evitando di salvarli o registrarli nei log. [Managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview).

| Tipo | Lifecycle e uso | Trade-off |
| --- | --- | --- |
| **System-assigned** | Nasce con una risorsa Azure, è usata solo da quella risorsa e viene rimossa con essa. | Semplice per una singola app; ricreare la risorsa cambia l'identità e richiede nuove assegnazioni. |
| **User-assigned** | È una risorsa indipendente, associabile a più workload. | Consente continuità fra risorse, ma amplia il possibile impatto di un'identità condivisa e richiede gestione esplicita. |

Scegliere in base a lifecycle e isolamento richiesti; non condividere una user-assigned identity fra workload con privilegi diversi solo per ridurre le assegnazioni.

### Azure Key Vault, secret reference e rotazione

**Azure Key Vault** custodisce secret, chiavi e certificati e controlla le operazioni sui relativi oggetti. Per il data plane supporta **Azure RBAC** e il modello legacy di **access policy**: verificare quale è configurato sul vault. Microsoft raccomanda RBAC; con access policy, chi può modificare il vault potrebbe concedersi accesso ai secret. Una managed identity che legge il secret richiede il permesso dati appropriato, distinto dal permesso di creare o aggiornare il vault. [Modelli di accesso Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-access-policy).

In **Azure Container Apps**, un secret può riferirsi a un secret di Key Vault usando una managed identity autorizzata. Una revisione può usare quel secret come variabile d'ambiente o mount secondo il caso; la sua lettura richiede proteggere anche i permessi di gestione di Container Apps, poiché alcune operazioni `listSecrets` restituiscono i valori. Una modifica a un secret dell'app non aggiorna automaticamente le revisioni attive: distribuire una nuova revisione o riavviare quella esistente. Per un riferimento Key Vault *senza versione*, Container Apps recupera le nuove versioni e riavvia le revisioni che lo usano come variabile d'ambiente; con URI versionato il valore resta fissato finché non si cambia riferimento. [Secret e Key Vault in Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets).

**Rotazione** significa creare e distribuire una nuova credenziale, verificare che i consumer la usino, poi revocare la precedente. Prevedere sovrapposizione quando il servizio lo consente e testare restart, connessioni e rollback; Key Vault protegge la distribuzione, non corregge da solo una credenziale compromessa o scaduta.

### ACR, database e confini delle credenziali

Per il **pull** di un'image privata da **Azure Container Registry (ACR)**, Container Apps può usare una managed identity con permesso di lettura appropriato sul registry, senza password amministrativa in configurazione. Il permesso per scaricare l'image è separato dai permessi che il codice dell'app usa a runtime. [Pull ACR con managed identity](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull).

Nel percorso TodoList di questa guida, **Azure Cosmos DB for MongoDB con modello a Request Unit (RU)** usa una **connection string MongoDB autenticata** e TLS. La managed identity dell'app può leggere quella stringa da Key Vault, ma ciò **non** significa che il data plane MongoDB RU accetti automaticamente un token Entra o un ruolo Azure dati. Verificare sempre l'autenticazione prevista dalla specifica API del database; custodire e ruotare la stringa e limitare accesso di rete e permessi sul database. [Connessione Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/connect-account) · [Storage e database Azure](05-storage-databases.md).

## Protezione e governance

### TLS, cifratura e WAF nel contesto Azure

**Transport Layer Security (TLS)** protegge i dati in transito verso gli endpoint che lo supportano: verificare sia browser → edge sia edge → origin e app → database, inclusa la validazione dei certificati. La cifratura **at rest** dei servizi Azure protegge lo storage, ma non autorizza i lettori, non sostituisce backup e non protegge dati già esposti dall'app. Per chiavi gestite dal cliente vedere il trade-off in [governance avanzata](#pim-federazione-cicd-e-accesso-cross-tenant). [Cifratura in Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/encryption-overview).

Un **Web Application Firewall (WAF)** su Azure Front Door può applicare regole personalizzate o gestite alle richieste HTTP(S) che passano dall'edge; la disponibilità delle regole dipende dal tier. Non protegge un origin raggiungibile direttamente, né conosce di per sé chi è autorizzato a modificare un Todo: limitare l'accesso all'origin e mantenere validazione e autorizzazione nell'API. Provare le regole e monitorare i falsi positivi. [WAF di Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview) · [Edge Azure](03-networking-edge.md).

### Microsoft Defender for Cloud, Azure Policy e audit

**Microsoft Defender for Cloud** valuta la *security posture* dell'ambiente e presenta raccomandazioni e finding da verificare e prioritizzare; alcune funzioni di rilevamento e priorità richiedono piani/licenze specifici. Un finding non prova da solo che una risorsa sia stata compromessa e uno score non sostituisce l'analisi del rischio. [Raccomandazioni Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/review-security-recommendations).

**Azure Policy** valuta conformità e può, secondo l'effetto, fare audit o negare modifiche alle risorse; **RBAC** decide quali azioni un principal può eseguire a uno scope. Nessuno dei due implementa la regola di business «questo utente possiede questo Todo». Gli effetti, le esclusioni e il livello di assegnazione delle Policy vanno controllati; `audit` segnala soltanto. Per il modello di governance vedere [fondamenti Azure](01-fundamentals-governance.md#azure-landing-zones-azure-policy-e-guardrail).

L'**Azure Activity Log** registra operazioni del *control plane* come modifiche a risorse e assegnazioni; non è un log completo di autenticazione e non registra le letture dati. I **resource log** del servizio, per esempio lettura di un secret, riguardano il *data plane* e richiedono diagnostic settings dove supportati. Aggiungere i log di sign-in Entra e quelli applicativi secondo le domande di audit, con retention e accessi definiti; non registrarvi token o secret. [Activity Log e resource log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log) · [Observability Azure](07-observability-reliability-cost.md).

### PIM, federazione CI/CD e accesso cross-tenant

**Microsoft Entra Privileged Identity Management (PIM)** rende ruoli privilegiati *eligible* e attivabili per un tempo limitato, anche con approvazione e audit. È utile per accessi amministrativi occasionali, non sostituisce least privilege e richiede licenze appropriate. [PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure).

La **workload identity federation** permette a una pipeline di Continuous Integration/Continuous Delivery (CI/CD), per esempio GitHub Actions, di scambiare un token dell'identity provider attendibile con un token Entra per un'app registration o una user-assigned managed identity. Evita un client secret statico in CI, ma la relazione di fiducia deve vincolare issuer, subject e audience al repository/workflow previsto e il principal deve ricevere solo i ruoli di deployment necessari. [Federazione dei workload](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation).

Le **customer-managed keys (CMK)** spostano al cliente controllo, accesso e rotazione delle chiavi di cifratura per i servizi che le supportano; servono quando un requisito normativo o contrattuale lo giustifica, introducendo dipendenza da Key Vault, procedure di recovery e rischio di indisponibilità se la chiave diventa inaccessibile. L'**accesso cross-tenant** richiede distinguere guest B2B, trust inbound/outbound e autorizzazioni Azure assegnate nel tenant di destinazione: una relazione fra tenant non concede da sola diritti sulle risorse. Aumenta governance e superficie di audit, quindi usarlo solo per collaborazione o gestione fra organizzazioni necessaria. [Cifratura at rest e CMK](https://learn.microsoft.com/en-us/azure/security/fundamentals/encryption-atrest) · [Accesso cross-tenant](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview) · [Sicurezza cloud generica](../../topics/security/41-infrastructure-cloud-security.md).
