# Ansible

Ansible è uno strumento di automazione che esegue task sui managed nodes dal control node, normalmente senza installare un agent sui target. Questo capitolo riguarda il suo modello operativo; per [Linux](../linux/29-linux-fundamentals.md) e [Terraform](34-terraform.md#confronti-e-trade-off) vedere i capitoli dedicati.

## Indice

- [Modello di esecuzione](#modello-di-esecuzione)
- [Playbook e riuso](#playbook-e-riuso)
- [Sicurezza e operatività](#sicurezza-e-operatività)
- [Confronti e trade-off](#confronti-e-trade-off)

## Modello di esecuzione

### Control node, managed nodes, inventory e SSH

Il **control node** esegue Ansible e apre connessioni verso i **managed nodes** (host o dispositivi da gestire). L'architettura è *agentless*: sui target non serve un daemon Ansible permanente. Servono comunque accesso di rete, credenziali, permessi e i prerequisiti del modulo; molti moduli per host POSIX (Portable Operating System Interface) richiedono Python sul target. Su host POSIX Ansible usa normalmente SSH (Secure Shell); Windows e apparati di rete possono richiedere trasporti e moduli diversi.

L'**inventory** elenca host e gruppi, insieme a variabili di connessione come `ansible_host` e `ansible_user`. Può essere un file statico o una sorgente dinamica che scopre gli host tramite plugin o script. Un **host pattern** come `web` seleziona il gruppo omonimo, `all` tutti gli host dell'inventory; `--limit` restringe ulteriormente il target. Verificare sempre inventory e host selezionati prima di applicare modifiche: l'accesso SSH e `become` sono due autorizzazioni distinte.

### Moduli, stato desiderato e idempotenza

Un **modulo** svolge un'operazione sul target: `ansible.builtin.copy` gestisce contenuto e permessi di un file, `ansible.builtin.package` la presenza di un pacchetto, `ansible.builtin.service` lo stato di un servizio. Nei moduli di configurazione si dichiara lo **stato desiderato**, che viene confrontato con quello osservato. Il risultato di un task è tipicamente `ok` se già conforme, `changed` se è stata eseguita una modifica, `failed` se l'operazione non riesce; un host irraggiungibile è riportato separatamente come `unreachable`.

**Idempotenza** significa che ripetere il task con gli stessi input non produce ulteriori cambiamenti una volta raggiunto lo stato desiderato. Dipende da modulo, dati e condizioni esterne: un comando arbitrario eseguito con `ansible.builtin.command` non diventa idempotente solo perché si trova in un playbook. I moduli non garantiscono da soli la riuscita di un intero rollout; controllare i risultati ed evitare task che riportano `changed` a ogni run senza necessità.

## Playbook e riuso

### YAML: playbook, play, task e moduli

Un **playbook** è un file YAML (YAML Ain't Markup Language) con una lista ordinata di **play**. Ogni play associa `hosts` a una lista di **task**; ogni task invoca un modulo con argomenti e può avere condizioni, privilegi o notifiche. Di norma Ansible esegue un task sugli host selezionati prima di passare al successivo, con parallelismo limitato dai *forks*; l'ordine dichiarato dei task conta. Un nome completo come `ansible.builtin.copy` è un FQCN (Fully Qualified Collection Name) e rende esplicita la provenienza del modulo.

### Variabili, facts, template e handler

Le **variabili** parametrizzano host, play e ruoli: si possono definire nell'inventory (`group_vars`/`host_vars`), nel play o nel role. La precedenza non coincide sempre con l'ordine dei file: i `defaults` di un role sono facilmente sovrascritti, i `vars` del role hanno precedenza più alta, e `--extra-vars` prevale sulle altre variabili. Evitare di definire lo stesso valore in molti punti; controllare la precedenza prima di attribuire un risultato inatteso a un modulo.

I **facts** sono dati rilevati dai target, per esempio sistema operativo e interfacce; il play li raccoglie normalmente all'inizio tramite `gather_facts`, con un costo di connessione e tempo. Un **template** Jinja2 rende un file sul control node usando variabili e facts, poi `ansible.builtin.template` lo confronta e lo trasferisce al target. Un **handler** è un task eseguito quando un task che lo notifica con `notify` risulta `changed`: serve, per esempio, a ricaricare un servizio solo dopo una modifica. Notifiche ripetute dello stesso handler vengono raggruppate; normalmente l'handler parte dopo i task del play, salvo un `flush_handlers` esplicito, e un errore successivo sullo stesso host può impedirne l'esecuzione.

### Roles e collections

Un **role** raggruppa configurazione riusabile in directory convenzionali: `tasks/`, `defaults/`, `vars/`, `templates/`, `handlers/`. `defaults` espone valori facili da personalizzare; `vars` va riservato a valori meno sovrascrivibili. Conviene quando più playbook condividono comportamento, non per un singolo task. Una **collection** distribuisce moduli, plugin e anche ruoli sotto un namespace (`namespace.nome`); `ansible.builtin` fa parte di `ansible-core`, mentre contenuti esterni vanno installati e versionati separatamente. Controllare compatibilità della collection e usare FQCN per evitare collisioni fra nomi brevi.

### Esempi playbook

Esempio didattico per host POSIX nel gruppo `web` dell'inventory, con accesso SSH e Python disponibili: aggiorna il file solo se contenuto o permessi differiscono.

```yaml
- name: Configura file dimostrativo
  hosts: web
  tasks:
    - name: Scrive la configurazione
      ansible.builtin.copy:
        dest: /tmp/app.conf
        content: "modalita=demo\n"
        mode: "0644"
```

Alla prima esecuzione il task può risultare `changed`; se il file è già identico, il run successivo risulta `ok`. `content` crea il file direttamente, senza un template esterno.

Esempio per host Linux con Nginx installato, privilegi di escalation disponibili e un template Nginx valido in `templates/app.conf.j2` accanto al playbook:

```yaml
- name: Configura Nginx
  hosts: web
  become: true
  tasks:
    - name: Aggiorna il file di configurazione
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/nginx/conf.d/app.conf
        mode: "0644"
      notify: Ricarica Nginx
  handlers:
    - name: Ricarica Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

`template` applica le variabili al file e notifica l'handler solo quando il risultato cambia; il servizio viene ricaricato dopo i task. Il secondo run, senza variazioni, non lo ricarica. Il file di template e la configurazione Nginx vanno verificati prima del rollout: il playbook non installa il servizio né ne valida la sintassi.

## Sicurezza e operatività

### Ansible Vault, segreti e become

**Ansible Vault** cifra file e valori usati dai playbook, anche se versionati nel repository: `ansible-vault encrypt`/`edit`/`view` gestiscono file, `encrypt_string` cifra un singolo valore. Il run richiede la password o un'identità Vault. La cifratura protegge i dati *a riposo*, non garantisce che i valori decifrati restino invisibili durante l'esecuzione: output, diff, debug, plugin e log possono esporli. Usare `no_log: true` sui task sensibili, evitare `--diff` per file segreti e proteggere anche password Vault e artefatti del control node; valutare uno store esterno se il ciclo di vita dei segreti lo richiede. Le protezioni automatiche dell'output dipendono dalla versione di `ansible-core` e non sostituiscono queste misure.

`become: true` richiede la **privilege escalation** per i task che necessitano permessi elevati, spesso tramite `sudo` su Linux; non autentica la connessione iniziale. Applicarlo al singolo task o play che lo richiede e concedere il minimo privilegio praticabile. Per utenti e [permessi Linux](../linux/29-linux-fundamentals.md#identità-e-permessi) vedere il capitolo dedicato.

### CLI essenziale e check mode

La CLI (Command Line Interface) comprende comandi ad hoc e run di playbook. Con un inventory `inventory.yml`, gruppo `web` e playbook `site.yml`:

```bash
ansible-inventory -i inventory.yml --graph
ansible web -i inventory.yml -m ansible.builtin.ping
ansible-playbook -i inventory.yml site.yml --syntax-check
ansible-playbook -i inventory.yml site.yml --list-hosts
ansible-playbook -i inventory.yml site.yml --limit web --check --diff
ansible-playbook -i inventory.yml site.yml
```

`ansible` esegue un modulo *ad hoc*; `ansible.builtin.ping` restituisce `pong` se connessione e Python remoto funzionano, **non** invia pacchetti ICMP (Internet Control Message Protocol). `ansible-inventory --graph` mostra i gruppi, `--syntax-check` controlla la sintassi senza eseguire task, `--list-hosts` mostra la selezione. `--limit` restringe gli host; senza `--check`, `ansible-playbook` esegue le modifiche previste dal playbook.

`--check` prova a prevedere i cambiamenti senza applicarli, ma moduli senza supporto possono essere saltati e i task dipendenti da risultati precedenti possono dare una preview incompleta. `--diff` mostra differenze per i moduli che lo supportano e può rivelare segreti; non è una garanzia che il run reale riesca. Per operazioni sensibili, usare un ambiente di verifica e controllare il risultato reale dopo l'esecuzione.

### Errori e troubleshooting

Un task `failed` si è avviato ma ha restituito un errore; `unreachable` indica che la connessione al target non è riuscita. Di norma Ansible interrompe i task successivi **su quell'host**, continuando sugli altri. `ignore_errors` continua dopo un task fallito, ma non risolve host irraggiungibili o errori di sintassi: usarlo solo quando l'errore è atteso e documentato. Un `block` con `rescue` gestisce fallimenti dei task; `always` esegue la pulizia del blocco, ma gli host irraggiungibili e le definizioni invalide non attivano `rescue`/`always`.

Per diagnosticare: controllare inventory e host pattern, credenziali e trasporto, Python o runtime richiesto dal modulo, poi privilegi `become`; aumentare la verbosity con `-v` o `-vvv` solo proteggendo i log. Confrontare `--check --diff` e run effettivo, verificare `changed` inattesi e ricordare che un handler notificato può non partire se il play fallisce più tardi su quell'host. `--force-handlers` cambia questo comportamento, ma non ripristina la raggiungibilità.

### Scala, inventory dinamico e portabilità

Un **inventory dinamico** evita liste statiche per flotte che cambiano, ma aggiunge dipendenze da API (Application Programming Interface), credenziali e cache. `serial` divide gli host in batch per rollout graduali; `forks` controlla il parallelismo del control node. Aumentare i forks può accelerare un run ma caricare rete, controller e target; usare i **tags** per selezionare task non garantisce che ogni loro prerequisito venga eseguito. Versionare le collection usate e verificare la compatibilità dei moduli: Windows usa comunemente WinRM (Windows Remote Management) o PSRP (PowerShell Remoting Protocol) e moduli dedicati, mentre gli apparati di rete possono usare `network_cli`, `netconf` o `httpapi` invece del flusso POSIX via SSH.

## Confronti e trade-off

### Ansible vs Terraform: responsabilità e limiti

| Aspetto | Ansible | Terraform |
| --- | --- | --- |
| Modello | Esegue task ordinati e configura host o servizi tramite moduli. | Pianifica modifiche a risorse tramite grafo, provider e state. |
| Memoria dello stato | Rilegge il target durante il run; non mantiene di norma uno state centrale equivalente per il ciclo di vita delle risorse. | Mappa indirizzi di configurazione a oggetti reali nello state. |
| Uso frequente | Configuration management, deploy e procedure operative. | Provisioning e modifica controllata di infrastruttura. |
| Limite | Idempotenza e rollback dipendono dai task; esecuzione su molti host richiede controllo di batch e capacità. | Dipende da provider e state corretti; non esegue una riconciliazione continua. |

I confini non sono assoluti: Ansible può creare risorse cloud e Terraform può gestire alcune configurazioni. Spesso [Terraform](34-terraform.md#confronti-e-trade-off) prepara le risorse e Ansible configura i nodi; scegliere in base a ownership, stato da tracciare e operazioni da ripetere. Per la [pipeline di rilascio](../engineering/15-architecture-devops.md#pipeline-e-rilascio) vedere il capitolo generale.
