# Vagrant

Vagrant automatizza la creazione e la gestione di ambienti di sviluppo descritti in un Vagrantfile. Usa un provider per avviare di solito una macchina virtuale (VM) da una box, ma può gestire anche container tramite il provider Docker. Per [VM e container](32-docker.md#container-vs-macchine-virtuali), [Terraform](34-terraform.md#confronti-e-trade-off) e [Ansible](35-ansible.md#playbook-e-riuso) vedere i capitoli dedicati.

## Indice

- [Modello e provider](#modello-e-provider)
- [Vagrantfile e ciclo di vita](#vagrantfile-e-ciclo-di-vita)
- [Rete, cartelle e provisioning](#rete-cartelle-e-provisioning)
- [Operatività e trade-off](#operatività-e-trade-off)

## Modello e provider

### Scopo e architettura: VM vs container

La **CLI (Command Line Interface)** di Vagrant legge il Vagrantfile, sceglie un provider, prepara la macchina, configura accesso e rete e avvia gli eventuali provisioner. Vagrant orchestra questi passaggi; **non è l'hypervisor**. La box è l'immagine iniziale del guest; il provider, per esempio VirtualBox o Hyper-V, crea e controlla la VM. Questo rende condivisibile la ricetta dell'ambiente senza distribuire manualmente una VM già modificata.

Una VM avvia un sistema operativo guest con il proprio kernel e richiede più risorse; un container Linux condivide il kernel dell'host Docker (o della VM che ospita Docker). La separazione e il costo cambiano, quindi scegliere Vagrant con VM quando servono un sistema guest completo o più VM da testare; per servizi locali in container valutare [Docker Compose](32-docker.md#docker-compose). Con il provider Docker, Vagrant gestisce container: il suo uso **non implica** sempre una VM.

### Box e provider: VirtualBox, Hyper-V e plugin

Una **box** contiene la base necessaria per creare una macchina ed è specifica per provider e architettura: una box VirtualBox non è automaticamente utilizzabile con Hyper-V. `config.vm.box` indica il nome di una box installata o di una sorgente remota supportata; `vagrant box list` mostra le box locali. L'installazione di una box non modifica una VM già creata e aggiornarla non aggiorna automaticamente i guest esistenti.

Vagrant include il supporto per **VirtualBox**, **Hyper-V** (su Windows) e **Docker**; l'hypervisor o il motore corrispondente deve comunque essere installato e utilizzabile. Provider ulteriori, per esempio VMware, sono disponibili tramite plugin con propri prerequisiti e formati di box. `vagrant up --provider=virtualbox` seleziona esplicitamente il provider alla creazione; verificare box e supporto della piattaforma prima del run. Non presumere che provider diversi offrano identiche reti, cartelle condivise o prestazioni.

## Vagrantfile e ciclo di vita

### Configurazione nel Vagrantfile

Il **Vagrantfile** è codice Ruby valutato sull'host: `Vagrant.configure("2")` usa la versione del formato di configurazione, non la versione installata di Vagrant. `config.vm.box` sceglie la box; `config.vm.network`, `config.vm.synced_folder` e `config.vm.provision` definiscono accesso, file e preparazione del guest. `config.vm.provider` aggiunge opzioni proprie del provider, come CPU e memoria, ma lega quella parte di configurazione al prodotto scelto. Trattare un Vagrantfile ricevuto da terzi come codice eseguibile sull'host.

Una modifica al file può richiedere `vagrant reload` per applicarsi alla VM esistente; cambiare la box di base, invece, non ricostruisce da solo un guest già avviato. Il Vagrantfile e gli script di provisioning vanno versionati e riveduti insieme, separando eventuali credenziali dall'artefatto condiviso.

### CLI: init, up, ssh, status, halt, reload e destroy

| Comando | Effetto principale | Da ricordare |
| --- | --- | --- |
| `vagrant init [box]` | Crea un Vagrantfile nella directory corrente. | Senza `--force` non sovrascrive un Vagrantfile esistente. |
| `vagrant up [nome]` | Crea/configura e avvia la macchina, oppure avvia quella già esistente. | Al primo `up` esegue anche i provisioner configurati. |
| `vagrant ssh [nome]` | Apre una shell via SSH (Secure Shell) in un guest che lo supporta. | In un ambiente multi-machine specificare la macchina se necessario. |
| `vagrant status [nome]` | Mostra lo stato delle macchine del progetto. | Non prova che l'applicazione nel guest sia sana. |
| `vagrant halt [nome]` | Spegne la macchina. | Conserva VM, disco e stato per il prossimo `up`. |
| `vagrant reload [nome]` | Riavvia e riapplica la configurazione della macchina. | Non riesegue normalmente i provisioner; usare `--provision` se serve. |
| `vagrant destroy [nome]` | Rimuove VM e risorse create per quella macchina. | Elimina i dati nel disco guest, ma lascia la box installata e i file condivisi sull'host. |

Il parametro `[nome]` individua una macchina definita con `config.vm.define`. `vagrant up --provider=...` forza il provider durante la creazione; per una macchina già avviata Vagrant conosce quello scelto. Prima di `destroy` verificare dati da conservare: `halt` è reversibile, `destroy` richiede una nuova creazione.

### Esempio Vagrantfile minimo

Richiede una box locale `base` già registrata per il provider scelto (per esempio con `vagrant box add --name base /percorso/base.box`); l'inoltro della porta presuppone che un servizio nel guest ascolti sulla 8080.

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "base"
  config.vm.network "forwarded_port", guest: 8080, host: 18080, host_ip: "127.0.0.1"
end
```

`vagrant up` avvia il guest dal box locale; la porta `18080` dell'host inoltra alla `8080` del guest solo su `127.0.0.1`. Il file non installa né avvia un'applicazione. Se manca la box compatibile, il provider o un servizio nel guest, l'ambiente o la porta non funzionano come previsto. Una box aggiunta da file `.box` diretto non riceve automaticamente aggiornamenti versionati dal registry.

## Rete, cartelle e provisioning

### Porte inoltrate, reti private e pubbliche

`forwarded_port` collega una porta **host** a una porta **guest**; serve a raggiungere un servizio della VM senza esporre tutta la rete guest. Con molti provider il bind host predefinito può coinvolgere tutte le interfacce: `host_ip: "127.0.0.1"` limita l'accesso al computer locale, come nell'esempio. Una porta host già occupata causa un conflitto da risolvere esplicitamente.

`private_network` assegna al guest un indirizzo raggiungibile dall'host e, a seconda del provider, dagli altri guest della rete privata; non significa automaticamente accesso da Internet. `public_network` collega più direttamente la VM alla rete esterna, spesso tramite bridge: visibilità e comportamento dipendono dal provider e dalla rete locale. Usarla solo dopo aver verificato firewall, servizi in ascolto e credenziali della box. Per i [concetti di rete Linux](../linux/29-linux-fundamentals.md#rete-e-diagnosi) vedere il capitolo dedicato.

### Synced folders e costi di I/O

Una **synced folder** rende una directory dell'host disponibile nel guest, per lavorare sui file locali con tool della VM. Per default la directory del progetto è montata in `/vagrant`; `config.vm.synced_folder "src", "/srv/app"` ne aggiunge una. Il path host relativo è risolto dalla directory del progetto, quello guest è assoluto. Permessi, symlink e latenza di I/O (Input/Output) cambiano fra provider e modalità di condivisione: compilazioni con molti file piccoli possono risultare lente. I file della directory host sopravvivono a `vagrant destroy`; non trattarla come un disco temporaneo del guest.

### Provisioning: shell, Ansible e lifecycle

Un **provisioner** prepara il guest dopo la creazione. `config.vm.provision "shell", path: "bootstrap.sh"` carica ed esegue uno script del progetto; è utile per un bootstrap breve, ma lo script deve gestire ripetizioni ed errori. Il provisioner `ansible` esegue `ansible-playbook` sull'**host** e richiede Ansible disponibile lì; `ansible_local` lo esegue nel **guest**, dove Ansible deve essere disponibile (Vagrant può tentare di installarlo). Entrambi richiedono un playbook; per task, idempotenza e inventory vedere [Ansible](35-ansible.md#playbook-e-riuso).

Per default i provisioner partono al primo `vagrant up` che crea la macchina, non a ogni riavvio. `vagrant provision` li riesegue su un guest attivo; `vagrant reload --provision` riavvia e poi riesegue il provisioning. Un semplice `reload` applica la configurazione Vagrant ma non rilancia normalmente gli script: distinguere un cambio di rete da un cambio di software da installare. Provisioner non idempotenti possono creare drift quando vengono rieseguiti.

### Ambienti multi-machine e riproducibilità

`config.vm.define "web"` e `config.vm.define "db"` definiscono due VM nello stesso Vagrantfile, ciascuna con box, rete e provisioning propri; `vagrant up` le avvia entrambe, mentre `vagrant ssh web` e `vagrant halt db` agiscono sulla macchina nominata. Per farle comunicare serve configurare una rete adeguata; il solo nome nel Vagrantfile non stabilisce automaticamente un servizio disponibile o la risoluzione dei nomi nel guest.

Un ambiente è riproducibile quando Vagrantfile, script, box e dipendenze esterne sono identificabili e recuperabili. Con un catalogo versionato `config.vm.box_version` può fissare la versione; con un file `.box` diretto usare una sorgente controllata e un checksum verificato. Anche con la stessa configurazione, differenze di provider, architettura, pacchetti scaricati durante il provisioning e risorse dell'host possono cambiare il risultato.

## Operatività e trade-off

### Plugin, provider e troubleshooting

I **plugin** estendono Vagrant con provider o altre integrazioni; `vagrant plugin list` mostra quelli installati. La configurazione in `config.vm.provider "virtualbox"` vale per quel provider e può impostare risorse o opzioni non portabili. Preferire configurazione comune quando basta; verificare versioni di plugin e hypervisor prima di attribuire un errore al Vagrantfile.

Per diagnosticare, partire da `vagrant status` e dall'errore del comando: box/provider o architettura incompatibili, virtualizzazione non disponibile, accesso SSH fallito, porta host occupata, mount non supportato e script di provisioning fallito hanno cause diverse. Controllare anche lo stato del provider e le risorse dell'host. CPU (Central Processing Unit), RAM (Random Access Memory) e disco di più VM possono saturare il computer; synced folders con molti file piccoli possono penalizzare l'I/O. Ridurre macchine o risorse non necessarie prima di aggiungere plugin o configurazioni complesse.

### Sicurezza e manutenzione delle box

Una box è software eseguibile: scegliere una fonte affidabile, verificare versione e integrità e aggiornare sistema guest, provider e plugin. Le box di sviluppo possono includere credenziali note: non esporre direttamente il guest con `public_network` o porte host su tutte le interfacce senza protezioni adeguate. Non inserire secret nel Vagrantfile o negli script versionati; proteggere anche le cartelle condivise, che danno al guest accesso a file dell'host.

Prima di `destroy` salvare i dati che risiedono solo nel disco guest; i file delle synced folders restano sull'host. Al 1 dicembre 2026, il [registry HCP (HashiCorp Cloud Platform) Vagrant](https://developer.hashicorp.com/vagrant/vagrant-cloud) non accetta nuove box e le distribuzioni esistenti sono previste solo fino al 31 dicembre 2026. Chi dipende da quelle box deve predisporre una sorgente alternativa; la CLI Vagrant continua a esistere indipendentemente dal registry.

### Vagrant vs Docker Compose vs Terraform

| Strumento | Uso tipico | Limite da ricordare |
| --- | --- | --- |
| **Vagrant** | Definire e avviare ambienti di sviluppo, spesso VM con sistema operativo guest completo. | Dipende da box, provider e risorse locali; non gestisce uno state infrastrutturale come Terraform. |
| **Docker Compose** | Avviare servizi container collegati in un progetto locale. | Non fornisce per ogni servizio un sistema operativo guest completo; il modello di rete e dati è quello dei container. |
| **Terraform** | Provisioning dichiarativo di risorse tramite provider, grafo e state. | Non configura da solo ogni dettaglio software del guest e richiede gestione dello state. |

I confini possono sovrapporsi: Vagrant ha un provider Docker, e una VM Vagrant può eseguire container o essere configurata con Ansible. La scelta dipende dal livello da riprodurre: VM locale, servizi container o risorse infrastrutturali. Per le differenze operative consultare [Docker Compose](32-docker.md#docker-compose), [Terraform](34-terraform.md#confronti-e-trade-off) e [Ansible](35-ansible.md#playbook-e-riuso).
