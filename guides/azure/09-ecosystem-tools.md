# Ecosistema, strumenti e convenzioni Azure

L'**ecosistema Azure** comprende interfacce operative, Software Development Kit (SDK), Infrastructure as Code (IaC) e pipeline per distribuire e gestire applicazioni. La scelta dipende da chi esegue l'operazione, quanto deve essere ripetibile e quale stato deve essere revisionato. **Documentazione e disponibilità ricontrollate il 2026-12-03.**

## Indice

- [Accesso e automazione](#accesso-e-automazione)
- [Infrastructure as Code Azure](#infrastructure-as-code-azure)
- [Pipeline, test e convenzioni](#pipeline-test-e-convenzioni)

## Accesso e automazione

### Azure portal, CLI e SDK: casi d'uso

L'[Azure portal](https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-overview) è l'interfaccia web per ispezionare risorse, metriche, log e permessi e fare interventi puntuali. Una modifica manuale in produzione può creare *drift* rispetto all'IaC: riportarla nella configurazione versionata. L'[Azure Command-Line Interface (CLI)](https://learn.microsoft.com/en-us/cli/azure/) invoca le API Azure da terminale ed è utile per query, script e operazioni ripetibili; un exit code positivo indica la riuscita del comando, non necessariamente la salute finale dell'app. Gli [Azure SDK](https://learn.microsoft.com/en-us/azure/developer/intro/connect-to-azure-services) sono librerie per chiamare servizi dal codice: il client gestisce autenticazione e convenzioni API del linguaggio, ma permessi, errori e retry dipendono dal servizio specifico.

| Strumento ufficiale | Uso tipico | Limite da ricordare |
| --- | --- | --- |
| Portal | Ispezione e diagnosi, interventi occasionali. | Click manuali poco ripetibili e soggetti a drift. |
| CLI `az` | Script e verifiche su risorse e deployment. | Contesto di subscription e parsing dell'output da controllare; non sostituisce test applicativi. |
| SDK | Accesso a Blob, Key Vault o altri servizi nel runtime. | Versionare i package e verificare contratti, errori, paginazione e retry del client scelto. |
| `azd` | Provisioning e deploy di un progetto applicativo con configurazione condivisa. | Richiede un progetto `azure.yaml`/`infra`; non è una libreria da usare nelle richieste runtime. |

Per esempio, un'app Node.js **ospitata in Azure** può leggere un secret con `SecretClient` e la propria managed identity. Il codice assume `KEY_VAULT_URL` configurato e permesso **secrets/get** sull'identità effettiva:

```javascript
import { ManagedIdentityCredential } from '@azure/identity';
import { SecretClient } from '@azure/keyvault-secrets';
const url = process.env.KEY_VAULT_URL;
if (!url) throw new Error('URL del vault assente');
const vault = new SecretClient(url, new ManagedIdentityCredential());
const secret = await vault.getSecret('mongo-uri');
if (!secret.value) throw new Error('Secret privo di valore');
```

`getSecret()` restituisce una `Promise<KeyVaultSecret>`; una mancanza di permessi, un secret assente o un problema di rete causano un rifiuto della Promise da gestire al confine applicativo. Non loggare `secret.value`. Per la [TodoList su Container Apps](08-todolist-end-to-end.md#managed-identity-acr-key-vault-e-autorizzazione-dati) si può usare invece una **Key Vault secret reference** della piattaforma, evitando una chiamata SDK nel codice. [API `SecretClient.getSecret`](https://learn.microsoft.com/en-us/javascript/api/%40azure/keyvault-secrets/secretclient).

### Azure Developer CLI e workflow applicativo

L'[Azure Developer CLI (`azd`)](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/) usa `azure.yaml` per mappare i servizi del progetto alle risorse definite in `infra/`. `azd provision` prepara l'infrastruttura, `azd deploy` confeziona e distribuisce l'app, `azd up` esegue entrambi; non usare `up` come semplice comando di lettura. `azd env` mantiene contesti nominati, con subscription, Region e output locali per ciascun ambiente. La scelta dell'ambiente influenza i comandi successivi e va controllata prima di una modifica. [Comandi `azd`](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/azd-commands), [ambienti](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/work-with-environments).

```bash
azd auth login
azd env list
azd provision --environment dev
azd deploy --environment dev
```

Le ultime due righe modificano risorse nell'ambiente `dev`; sono un **workflow di esempio**, non comandi eseguiti per questa guida. `azd auth login` e `az login` configurano i rispettivi strumenti: controllare il contesto di entrambi se si alternano. `azd` può orchestrare IaC e deploy applicativo, ma la review del template, dei ruoli e dell'image resta necessaria. Non versionare file locali con secret o output sensibili. Per lo stesso flusso con comandi `az`, ACR e Container Apps vedere [delivery TodoList](08-todolist-end-to-end.md#delivery-operazioni-e-alternative).

### Tenant, subscription, identità e credenziali

Un **tenant** Microsoft Entra è il confine della directory delle identità; una **subscription** è lo scope di fatturazione e risorse selezionato per i comandi Azure. Il profilo/configurazione locale della CLI conserva il contesto di accesso, ma non è un'identità né un ruolo Azure. Il login autentica un utente o workload, mentre Azure Role-Based Access Control (RBAC) autorizza operazioni a uno scope. Un contesto CLI selezionato non concede permessi ulteriori: verificare tenant e subscription prima di applicare IaC. [Identità e RBAC](02-identity-security.md#identità-e-autorizzazione).

```bash
az login --tenant "$TENANT_ID"
az account set --subscription "$SUBSCRIPTION_ID"
az account show --query '{tenant:tenantId, subscription:id, name:name}' --output json
```

`az login` qui è interattivo; `account set` cambia la subscription attiva e `account show` restituisce un oggetto JSON con tenant, ID e nome della subscription selezionata. Sostituire le variabili con ID reali dell'ambiente. [CLI `az account`](https://learn.microsoft.com/en-us/cli/azure/account), [login CLI](https://learn.microsoft.com/en-us/cli/azure/reference-index).

In locale usare un'identità personale con sessione temporanea; nel workload Azure usare una **managed identity** e nel CI una federazione OpenID Connect (OIDC) con ruoli minimi. `DefaultAzureCredential` prova più sorgenti di token e agevola lo sviluppo, ma in produzione una credenziale esplicita, per esempio `ManagedIdentityCredential`, rende più prevedibile l'identità usata. Un token per ARM non equivale a permesso data plane né all'autorizzazione dell'utente sui Todo. [Pratiche Azure Identity per JavaScript](https://learn.microsoft.com/en-us/azure/developer/javascript/sdk/authentication/best-practices), [confini delle credenziali](02-identity-security.md#management-plane-data-plane-e-autorizzazione-applicativa).

## Infrastructure as Code Azure

### ARM e template: deployment e what-if

**Azure Resource Manager (ARM)** è il control plane che riceve richieste di creazione e modifica delle risorse Azure. Un **template ARM** JSON dichiara parametri, risorse, dipendenze e output per uno scope (resource group, subscription e altri scope supportati); ARM coordina il deployment attraverso i resource provider. Il deployment predefinito è *incremental*: una risorsa esistente dichiarata viene riconciliata, mentre quelle non dichiarate restano; proprietà omesse della risorsa dichiarata possono però tornare ai default. La modalità *complete* è sconsigliata per le eliminazioni: valutare [deployment stacks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks) dove occorre gestirle. [Template ARM](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/), [modalità](https://learn.microsoft.com/en-us/azure/azure-resource-manager/deployment-modes).

`what-if` confronta il template con le risorse attuali e **prevede** Create/Modify/Delete senza applicare modifiche; risultati possono includere rumore o cambi non risolti e non garantiscono l'esito del deploy. Per un file `main.bicep` valido e un resource group già esistente:

```bash
az deployment group what-if --resource-group "$RG" --template-file main.bicep
az deployment group create --resource-group "$RG" --template-file main.bicep
```

La prima riga restituisce una preview, la seconda avvia il deployment e restituisce il risultato del deployment; usarla solo dopo review di scope, sostituzioni, permessi, costi e output sensibili. Le autorizzazioni richieste per `what-if` dipendono dal livello di validazione e possono essere vicine a quelle del deployment. Un deployment riuscito non prova che l'API risponda né conserva automaticamente i dati cancellati. [What-if Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if).

### Bicep: sintesi ARM e riuso

[Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) è il linguaggio dichiarativo Microsoft per descrivere risorse Azure con sintassi più compatta dei template ARM JSON. **Compila in JSON ARM**, che ARM distribuisce: non ha un motore di deployment né uno state file separato. Parametri, riferimenti simbolici, output e moduli consentono riuso; un riferimento a una risorsa genera le dipendenze necessarie, mentre le API version dei resource provider restano da scegliere e verificare. [Moduli Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/modules).

```bash
az bicep build --file main.bicep
```

Il comando genera `main.json` nella stessa directory: controllare diagnostiche e template prodotto quando cambiano versioni o moduli. Il comando `az deployment group create --template-file main.bicep` può compilare Bicep automaticamente. Per un frammento di risorsa Azure concreto vedere [ACR nella TodoList](08-todolist-end-to-end.md#azure-cli-bicepterraform-e-pipeline-cicd). [Bicep CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-cli).

### Bicep/ARM vs Terraform: state e trade-off

| Scelta | Modello e review | Quando conviene / limite |
| --- | --- | --- |
| ARM JSON | Template Azure nativo; `what-if` e history dei deployment. | Utile per template generati o integrazione diretta ARM; JSON verboso. |
| Bicep | Sintassi e moduli → template ARM; stesso `what-if`. | Naturale per risorse Azure e API version recenti; non orchestra provider esterni come Terraform. |
| [Terraform](../../topics/devops/34-terraform.md#workflow-e-state) | Provider `azurerm`/altri, `plan`/`apply`, **state** e locking da gestire. | Utile con più provider e moduli già adottati; provider, backend e state richiedono manutenzione. |

Il **resource provider Azure** espone tipi/API ad ARM; il **provider Terraform** è un plugin che traduce il modello Terraform in chiamate ai servizi. Bicep/ARM usa lo stato attuale consultato da Azure per il deployment, mentre Terraform mantiene una mappa delle risorse in uno state da proteggere e sincronizzare. Entrambi possono mostrare una preview, ma `what-if` e `plan` non sono garanzie di successo. Dare a ogni risorsa **un solo proprietario IaC** per evitare drift e aggiornamenti concorrenti. Lo state/deployment **non è un backup dei dati**: rollback di codice o template richiede compatibilità schema e un piano di restore separato. [Provider AzureRM](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs), [state Terraform](../../topics/devops/34-terraform.md#state-locale-e-remoto-backend-locking-e-dati-sensibili).

## Pipeline, test e convenzioni

### GitHub Actions vs Azure DevOps Pipelines

Entrambe le opzioni eseguono build, test e deploy dichiarati in YAML; scegliere secondo repository, controlli organizzativi e competenze, non per presunta differenza di sicurezza intrinseca.

| Pipeline | Accesso ad Azure | Scelta e limite |
| --- | --- | --- |
| [GitHub Actions](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) | `azure/login` con OIDC e federated credential su app Entra o user-assigned managed identity. | Utile se sorgenti e review sono su GitHub; limitare trigger, environment e permessi del token. |
| [Azure DevOps Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure?view=azure-devops) | Azure Resource Manager service connection con **workload identity federation**. | Integra Azure Repos, approvazioni e service connections; autorizzare la connessione solo alle pipeline necessarie e verificare il supporto dei task. |

**Azure Boards** gestisce work item per feature, bug e task, con stato, responsabile, cronologia e collegamenti a codice e pull request; tipi e workflow dipendono dal processo configurato dal progetto. Quando il team lo usa, aggiornare stato, blocchi e verifiche in base al lavoro effettivo e collegare le modifiche pertinenti, senza trattare una pipeline riuscita come prova che il work item sia completo. [Work item e processi Azure Boards](https://learn.microsoft.com/en-us/azure/devops/boards/work-items/about-work-items?view=azure-devops).

La federazione scambia un token del runner per un token Entra di durata limitata; l'identità risultante necessita comunque di Azure RBAC allo scope minimo. Separare il principal di deployment dall'identità dell'app e dai suoi permessi su Key Vault/ACR. Evitare secret persistenti nel repository, nei log e nell'image; anche gli ID non segreti vanno legati all'ambiente corretto. [Service connection federata](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/configure-workload-identity?view=azure-devops), [federazione CI/CD](02-identity-security.md#pim-federazione-cicd-e-accesso-cross-tenant).

### Lint, review, rollback e ambienti

Una pipeline per la [TodoList](08-todolist-end-to-end.md#azure-cli-bicepterraform-e-pipeline-cicd) segue **lint/test → preview IaC → review → build → push image per digest → deploy → integration/smoke test**. Per Bicep eseguire `az bicep lint --file main.bicep`, `az bicep build` e `what-if`; per Terraform `fmt`, `validate` e `plan`, con state remoto protetto. Lint e build controllano sintassi/contratti statici; la preview richiede l'ambiente Azure e va letta per eliminazioni, sostituzioni, RBAC, networking e costi. Versionare artefatti, template, dipendenze e parametri non sensibili; trattare output e plan come potenzialmente sensibili. [Workflow Terraform](../../topics/devops/34-terraform.md#init-fmt-validate-plan-apply-e-destroy).

Usare subscription o resource group distinti per `dev`, `staging` e `prod`, con identità e parametri espliciti. Promuovere lo **stesso digest** dopo verifica anziché ricostruire una image diversa per produzione. Per rollback applicativo conservare la revision precedente; per IaC revisionare un template precedente e valutare gli effetti sui dati. Tornare indietro non ripristina automaticamente dati, secret ruotati o cambiamenti esterni: migrazioni compatibili e backup verificato restano parte del piano. Le modifiche manuali d'emergenza vanno riconciliate con l'IaC.

### Tool ufficiali, community e limiti dei test locali

| Opzione e provenienza | Uso e limite |
| --- | --- |
| [Azure Storage Explorer](https://learn.microsoft.com/en-us/azure/storage/storage-explorer/vs-azure-tools-storage-manage-with-storage-explorer) — Microsoft | Ispezionare Blob/Queue/Table con interfaccia grafica; usa permessi del servizio e una modifica manuale può creare drift. |
| [Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite) — Microsoft, open source | Emula localmente Blob, Queue e Table per test mirati; copertura e comportamento non coincidono con Storage reale. |
| [Provider Terraform AzureRM](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) — pubblicato da HashiCorp, sviluppato con Microsoft | Gestisce risorse Azure via Terraform; richiede compatibilità fra versione del provider, API disponibili e state. |

Prima di adottare un tool esterno controllare **maintainer, attività, compatibilità, licenza, modello di sicurezza e limiti** della versione scelta; non assumere che un pacchetto community abbia supporto Microsoft solo perché usa API Azure. Azurite non riproduce RBAC, rete privata, Front Door, Container Apps o Cosmos DB for MongoDB RU della TodoList. Eseguire unit test locali, integration test in un ambiente Azure isolato per i servizi gestiti e smoke test dopo il deploy; l'emulazione non prova quote, latenza o failure mode del cloud. **Ultima verifica delle opzioni: 2026-12-03.**
