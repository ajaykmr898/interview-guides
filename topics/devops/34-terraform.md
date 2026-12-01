# Terraform

Terraform è uno strumento di Infrastructure as Code (IaC) che descrive risorse in configurazione dichiarativa e pianifica le modifiche necessarie tramite provider. Questo capitolo riguarda il suo modello e workflow; per [CI/CD generica](../engineering/15-architecture-devops.md#pipeline-e-rilascio) vedere il capitolo DevOps.

## Indice

- [Modello dichiarativo e HCL](#modello-dichiarativo-e-hcl)
- [Workflow e state](#workflow-e-state)
- [Riuso, ambienti e sicurezza](#riuso-ambienti-e-sicurezza)
- [Confronti e trade-off](#confronti-e-trade-off)

## Modello dichiarativo e HCL

### IaC, architettura Terraform e provider

**Infrastructure as Code (IaC)** versiona la definizione dell'infrastruttura e la sottopone a review come il codice applicativo. Terraform descrive lo **stato desiderato**; durante `plan` confronta configurazione, state e oggetti reali, poi durante `apply` invoca le API necessarie per riconciliarli. Non è un controller che corregge continuamente le modifiche esterne: il confronto avviene quando si esegue un nuovo run.

Il core Terraform legge i file, costruisce il grafo e coordina il workflow. I **provider** sono plugin separati che espongono tipi di risorsa e chiamano sistemi esterni; `required_providers` dichiara origine e versioni accettate, mentre un eventuale blocco `provider` configura endpoint o credenziali. Il risultato dipende anche dalle API e dai permessi del provider. Terraform gestisce gli oggetti rappresentati nella configurazione e nello state, non ogni parte dell'ambiente esterno.

### HCL: resource e data source

HCL (HashiCorp Configuration Language) usa blocchi, argomenti ed espressioni nei file `.tf`. Un blocco **`resource`** dichiara un oggetto di cui Terraform gestisce il ciclo di vita; un blocco **`data`** legge informazioni già esistenti senza assumere la gestione dell'oggetto letto. I data source vengono normalmente interrogati nel plan, ma una lettura può essere rinviata all'apply se i suoi argomenti dipendono da valori non ancora noti. Tipo e attributi disponibili sono definiti dal provider, non dalla sola sintassi HCL.

L'indirizzo `local_file.copia` identifica la risorsa dell'esempio; `data.local_file.sorgente.content` legge l'attributo del data source. Cambiare l'indirizzo nel codice senza gestire lo state può far apparire un oggetto da eliminare e uno da creare.

### Variabili, locals, output e vincoli di tipo

Una **`variable`** è un input del modulo: `type` vincola i valori (per esempio `string`, `number`, `bool`, collezioni e oggetti), `default` lo rende opzionale e `validation` può imporre regole aggiuntive. Un **`locals`** assegna un nome a un'espressione interna riusabile, referenziata con `local.nome`; non è un input dall'esterno. Un **`output`** espone un valore dal modulo root o da un child module, utile per consultazione e composizione, ma può finire nello state. Gli input si leggono con `var.nome`; i valori possono essere sconosciuti fino all'apply.

### Grafo delle dipendenze: riferimenti e depends_on

Terraform ricava una **dipendenza implicita** quando un'espressione usa un attributo di un'altra risorsa o di un data source, come `content = data.local_file.sorgente.content` nell'esempio. Il grafo determina l'ordine delle operazioni e permette di eseguire in parallelo quelle indipendenti; cicli di dipendenze rendono il piano invalido. `depends_on = [altra_risorsa]` esprime una dipendenza di comportamento che non emerge da un valore referenziato. Usarlo solo quando serve: dipendenze esplicite troppo ampie possono rendere il piano più conservativo e aumentare i valori «known after apply».

### Esempi HCL minimi

Esempio didattico con il provider `hashicorp/local`: richiede un file UTF-8 `input.txt` nella directory del modulo e crea `copia.txt`.

```hcl
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}
data "local_file" "sorgente" { filename = "${path.module}/input.txt" }
resource "local_file" "copia" {
  filename = "${path.module}/copia.txt"
  content  = data.local_file.sorgente.content
}
```

`terraform init` scarica il provider; `plan` richiede che `input.txt` esista e propone la creazione di `copia.txt`, mentre `apply` scrive il file. Il provider `local` è utile per vedere `data` vs `resource`, ma uno state condiviso tra macchine non rende condivisi i file locali: su un altro host la risorsa può risultare assente.

Esempio indipendente di input tipizzato, valore locale e output:

```hcl
variable "ambiente" {
  type    = string
  default = "dev"
}
locals { etichetta = "demo-${var.ambiente}" }
output "nome" { value = local.etichetta }
```

Nel secondo snippet `ambiente` può essere passato dall'esterno o usa `dev`; `etichetta` deriva dall'input e `nome` è un output. I due snippet sono indipendenti: non richiedono credenziali cloud e non descrivono un'infrastruttura di produzione.

## Workflow e state

### init, fmt, validate, plan, apply e destroy

| Comando | Effetto principale | Attenzione |
| --- | --- | --- |
| `terraform init` | Inizializza backend, installa moduli e provider; crea/aggiorna il lock file dei provider. | Ripetere dopo cambi a backend, provider o sorgenti dei moduli. |
| `terraform fmt` | Riscrive i file di configurazione nel formato canonico. | Controllare il diff prima di includerlo nel commit. |
| `terraform validate` | Controlla sintassi e coerenza interna dopo `init`. | Non verifica stato remoto, permessi o risultato del deploy. |
| `terraform plan` | Mostra le azioni proposte e, normalmente, legge lo stato remoto. | Non applica le azioni; una preview può diventare obsoleta. |
| `terraform apply` | Esegue le azioni del piano e aggiorna lo state. | Senza file di piano salvato ricalcola il piano e chiede conferma; gli errori possono lasciare cambi parziali. |
| `terraform destroy` | Pianifica ed esegue la rimozione degli oggetti gestiti nello state del workspace corrente. | Operazione distruttiva: verificare target, state e piano. |

`terraform plan -out=tfplan` salva un piano da approvare; `terraform apply tfplan` applica **quel** piano senza un nuovo prompt. Il file può contenere dati sensibili. Un `plan` senza `-out` è una valutazione speculativa: un successivo `apply` genera un nuovo piano, che può differire se sono cambiati configurazione, input o infrastruttura. Anche un piano salvato non sostituisce controllo degli accessi e coordinamento delle modifiche esterne.

### State locale e remoto, backend, locking e dati sensibili

Lo **state** associa gli indirizzi Terraform agli oggetti reali e conserva attributi necessari ai run successivi. Per default è un file locale `terraform.tfstate`; un **backend remoto** lo rende condivisibile e protegge dalla perdita del solo file di una workstation. La configurazione resta nei `.tf`: lo state non è un sostituto del codice né va modificato a mano. Backup e ripristino dello state vanno pianificati insieme alla protezione dei dati reali.

Il **locking** impedisce scritture concorrenti sullo stesso state solo se il backend lo supporta; Terraform blocca le operazioni che potrebbero scrivere quando non ottiene il lock. Non disabilitarlo per aggirare un conflitto senza prima risalire al run titolare. State, backup e piani salvati possono contenere password, token o altri attributi sensibili: servono accesso minimo, cifratura e retention adeguata. `sensitive = true` oscura valori nell'output normale, **non** li elimina automaticamente dallo state o dai plan file.

### Drift, import e piano delle modifiche

Il **drift** è una modifica reale fuori dal workflow Terraform. Il `plan` ordinario aggiorna in memoria la lettura degli oggetti remoti e può proporre di riportarli alla configurazione o sostituirli, secondo attributi e provider. `terraform plan -refresh-only` valuta invece l'aggiornamento dello state senza modificare gli oggetti; per mantenerlo occorre applicare quel piano. Valutare se adottare la modifica nel codice o correggerla nell'ambiente: aggiornare solo lo state non rende la configurazione coerente. Il plan resta una previsione, non una garanzia contro modifiche successive.

Per adottare una risorsa esistente, `terraform import` collega l'oggetto a un indirizzo nello state; da Terraform 1.5 un blocco `import` permette anche il flusso dichiarativo `plan`/`apply`. In entrambi i casi serve una configurazione `resource` coerente: l'import non garantisce che il successivo plan sia neutro. Un oggetto remoto dovrebbe avere un solo indirizzo di gestione; duplicarlo può produrre comportamenti inattesi.

### Lifecycle e cambiamenti sicuri

Il blocco **`lifecycle`** modifica il comportamento di una risorsa: `create_before_destroy` tenta di creare la sostituta prima di rimuovere la vecchia, ma richiede capacità e nomi compatibili; `prevent_destroy` rifiuta piani che distruggono la risorsa **finché la regola resta nella configurazione**; `ignore_changes` esclude attributi scelti dagli update pianificati, ma può nascondere drift importante. Non sono garanzie universali contro downtime o perdita di dati.

In produzione rivedere il piano per sostituzioni e distruzioni, verificare backup e dipendenze, applicare con credenziali limitate e osservare il risultato. Una modifica strutturale a risorse con stato richiede una strategia di migrazione, non un semplice `apply`; per la [pipeline di approvazione](33-jenkins-circleci.md#trigger-approvazioni-e-rollback) e i rollout Kubernetes vedere i capitoli dedicati.

## Riuso, ambienti e sicurezza

### Moduli, input/output e vincoli di versione

Il **root module** è la directory da cui si esegue Terraform; un **child module** raggruppa risorse riusabili richiamate con `module`, `source`, input e output. Può provenire da directory locale, registry o VCS (Version Control System). Un modulo dovrebbe esporre un contratto piccolo e nascondere dettagli interni, senza creare un wrapper per ogni singola risorsa.

`required_version` vincola la versione della CLI; `required_providers` identifica source e versioni ammesse dei plugin. Per moduli da registry `version` dichiara la versione accettata; per sorgenti Git si fissa una revisione tramite `ref`. Il file `.terraform.lock.hcl` registra le **versioni dei provider**, non quelle dei moduli remoti: versioni di modulo non fissate possono cambiare al prossimo `init -upgrade`. Includere il lock file nel repository e rivedere gli aggiornamenti di provider e moduli.

### Workspaces e separazione degli ambienti

I **CLI workspaces** mantengono state separati per la stessa configurazione nello stesso backend; `default` esiste inizialmente e `terraform workspace select` cambia quello attivo. Sono utili per istanze simili, per esempio ambienti temporanei, ma il nome selezionato diventa parte del contesto operativo: controllarlo prima di `plan`, `apply` o `destroy`.

Workspace diversi non sono un confine di credenziali o di controllo degli accessi e non separano automaticamente backend o configurazioni. Per produzione con permessi, ciclo di vita o policy differenti, valutare root module e state separati, riusando child module comuni. Evitare che la sola stringa `terraform.workspace` governi molte differenze critiche fra dev, staging e prod.

### Credenziali, segreti e pratiche di produzione

Fornire credenziali ai provider tramite identità e store approvati dall'ambiente di esecuzione, con privilegi minimi; non inserirle nei `.tf`, nei `.tfvars` versionati, nei log o negli argomenti visibili della CLI. Proteggere anche backend, file di piano e output: chi può leggere lo state può spesso leggere valori marcati `sensitive`. In Terraform compatibile, valori **ephemeral** (da 1.10) e argomenti **write-only** supportati dal provider (da 1.11) possono evitare la persistenza di alcuni secret in state e plan; `sensitive` da solo offre solo redazione dell'output.

Per cambiamenti su risorse durevoli, isolare gli accessi di apply, conservare backup, rivedere piani e versioni dei provider, e non usare `-auto-approve` come scorciatoia indiscriminata. Evitare che due pipeline agiscano sullo stesso state senza coordinamento: il lock previene scritture simultanee dove disponibile, ma non sostituisce review, separazione degli ambienti e test delle procedure di ripristino.

## Confronti e trade-off

### Terraform vs Ansible e altri approcci IaC

| Approccio | Punto forte | Limite da ricordare |
| --- | --- | --- |
| **Terraform** | Provisioning dichiarativo con state e grafo per creare, modificare e rimuovere risorse. | Dipende da provider e state corretti; non è un riconciliatore continuo né un gestore generale dell'applicazione. |
| **Ansible** | Automazione di task e configurazione di host tramite playbook, anche per deployment e provisioning. | L'ordine dei task è esplicito; non usa di norma uno state centrale equivalente per il ciclo di vita completo delle risorse. |
| **Template del provider o IaC in linguaggi generali** | Integrazione con un ecosistema o maggiore espressività del linguaggio. | Portabilità, tooling e modello di stato cambiano per prodotto; non sono equivalenti per il solo fatto di essere IaC. |

Terraform e Ansible possono coesistere: il primo prepara risorse, il secondo configura software o esegue task sugli host. Anche i moduli Ansible possono essere idempotenti e Ansible può creare risorse cloud; la distinzione utile è il modello operativo, non un'assoluta divisione delle capacità. Per CI/CD, Docker e Kubernetes restano i rispettivi [capitoli DevOps](../engineering/15-architecture-devops.md#pipeline-e-rilascio), [Docker](32-docker.md) e [Kubernetes](../../guides/kubernetes/06-delivery-operations-troubleshooting.md#manifest-e-rollout).
