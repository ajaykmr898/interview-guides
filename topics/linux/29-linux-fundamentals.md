# Fondamenti di Linux

Linux è il kernel che gestisce processi, memoria, filesystem e rete; una distribuzione aggiunge strumenti, librerie e servizi in user space. I comandi qui usati sono comuni sulle distribuzioni GNU/Linux, ma opzioni e gestione dei servizi possono variare. Per pipe e scripting vedere [Bash](30-bash-commands-scripting.md); per pipeline di rilascio, container e deployment vedere [Architettura e DevOps](../engineering/15-architecture-devops.md#container-e-deployment).

## Indice

- [Sistema e filesystem](#sistema-e-filesystem)
- [Identità e permessi](#identità-e-permessi)
- [Processi e servizi](#processi-e-servizi)
- [Rete e diagnosi](#rete-e-diagnosi)

## Sistema e filesystem

### Percorsi, filesystem e mount

La gerarchia parte da `/`: un percorso assoluto inizia dalla radice, uno relativo dalla directory corrente; `.` e `..` indicano rispettivamente directory corrente e padre. `/etc` contiene configurazioni di sistema, `/home` le home degli utenti, `/var` dati variabili come log, `/usr` programmi e librerie distribuiti, `/tmp` file temporanei. `/proc` e `/sys` espongono informazioni del kernel come filesystem virtuali: non sono normali directory di dati persistenti.

Un *filesystem* organizza file e directory su storage o come vista virtuale. Un *mount* collega un filesystem a un punto della gerarchia; il percorso non rivela da solo il dispositivo sottostante. Montare sopra una directory ne nasconde temporaneamente il contenuto precedente. `findmnt` mostra i mount, mentre `df` misura lo spazio del filesystem montato; non confondere mount, directory e partizione.

### File, link e metadati

Un *inode* conserva metadati come tipo, proprietario, permessi, dimensione e riferimenti ai dati; il nome del file è una voce della directory che punta all'inode. `stat` mostra questi metadati; `ls -l` riassume tipo, permessi, link, proprietario, gruppo, dimensione e data, ma non è una misura completa dell'accesso effettivo.

| Collegamento | Cosa riferisce | Limite principale |
| --- | --- | --- |
| Hard link | Lo stesso inode del file originale. | Non attraversa filesystem; normalmente non si crea verso directory. |
| Symlink | Un percorso memorizzato in un inode distinto. | Può attraversare filesystem, ma diventa *dangling* se il percorso destinazione scompare. |

Rimuovere un nome non libera i dati finché restano altri hard link o processi che tengono aperto il file. Un symlink non impedisce la rimozione della destinazione.

Comandi di sola lettura per orientarsi:

```bash
pwd
ls -ld .
stat .
```

`pwd` stampa il percorso corrente, `ls -ld .` mostra la directory stessa anziché il suo contenuto, `stat .` ne espone inode e altri metadati. I comandi falliscono se il percorso non esiste o mancano i permessi necessari.

`df -h .` mostra spazio usato e disponibile nel filesystem che contiene `.`; `du -sh .` stima lo spazio occupato dalla gerarchia sotto `.`. I valori non devono coincidere: `df` include altri file dello stesso filesystem e spazio di file cancellati ma ancora aperti; `du` dipende dai file attraversabili e può richiedere tempo.

## Identità e permessi

### Utenti, gruppi e sudo

Ogni processo ha identificatori numerici di utente (**UID**, User ID) e gruppo (**GID**, Group ID), più gruppi supplementari. `id` mostra gli identificatori della sessione; i nomi possono provenire da sorgenti diverse dai soli file locali. Il kernel valuta le credenziali effettive del processo per autorizzare l'accesso, non il testo del nome utente; per alcuni controlli sui file Linux usa identificatori filesystem normalmente allineati a quelli effettivi.

`sudo` esegue un comando come un altro utente secondo una policy, spesso con privilegi amministrativi; `su` cambia l'identità della sessione o avvia una shell dell'altro utente. Non sono sinonimi né `sudo` concede automaticamente ogni azione. Dare il privilegio minimo necessario e controllare chi può leggere o modificare la policy.

### Permessi, ownership e ACL

Ogni file ha un proprietario, un gruppo e tre classi di permessi: proprietario, gruppo e altri. `r`, `w` e `x` significano cose diverse per file e directory:

| Oggetto | `r` | `w` | `x` |
| --- | --- | --- | --- |
| File | Leggere il contenuto. | Modificare il contenuto. | Eseguire il file, se il formato è eseguibile. |
| Directory | Elencare i nomi. | Aggiungere, rimuovere o rinominare voci, di norma con `x`. | Attraversare la directory e risolvere nomi al suo interno. |

Perciò un file può essere leggibile ma irraggiungibile senza `x` su una directory del percorso; la sua cancellazione dipende soprattutto dai permessi sulla directory padre, non da `w` sul file. `chmod` modifica i bit di permesso, con notazione simbolica o ottale; `chown` cambia proprietario/gruppo dove autorizzato. `umask` toglie permessi al momento della creazione, non corregge file esistenti; una ACL predefinita della directory può influire sul risultato. Prima di cambiare permessi, verificare proprietario e directory del percorso.

Una **ACL** (Access Control List) aggiunge regole per utenti o gruppi specifici; la *mask* può limitarne i permessi effettivi, quindi i soli bit mostrati da `ls -l` possono non spiegare l'accesso. `getfacl`, se disponibile, aiuta a ispezionarla. Fra i bit speciali, *setuid* su un eseguibile può cambiare l'UID effettivo all'avvio, *setgid* su una directory favorisce l'eredità del gruppo, e lo *sticky bit* limita chi può eliminare o rinominare voci in una directory condivisa. Mount e policy di sicurezza possono imporre ulteriori restrizioni.

## Processi e servizi

### Processi, segnali e job

Un *processo* è un'istanza in esecuzione con un **PID** (Process ID); il **PPID** (Parent Process ID) identifica il processo padre. Una shell può gestire *job* in foreground o background, ma un job può contenere più processi. `ps` fornisce uno snapshot, `top` aggiorna interattivamente l'uso di CPU (Central Processing Unit) e memoria; lo stato osservato può cambiare subito dopo la lettura.

```bash
ps -eo pid,ppid,stat,comm
ps -p 1 -o pid,ppid,stat,comm
```

L'output mostra identificativi, stato e nome del comando; il PID 1 è il processo iniziale dell'ambiente osservato, che può differire fra host e container. Un comando terminato restituisce uno *exit status*: zero convenzionalmente indica successo, un valore non zero errore o altro esito definito dal comando.

`kill` invia un segnale a un PID, non cancella istantaneamente il processo. `SIGTERM` richiede una terminazione gestibile; `SIGKILL` non può essere intercettato e impedisce la pulizia applicativa, quindi usarlo solo quando necessario. Un processo *zombie* è già terminato: il padre non ne ha ancora raccolto lo stato con una chiamata di wait; inviare altri segnali allo zombie non risolve la causa.

### systemd, unit e journal

Un *servizio* è un'applicazione gestita nel tempo, spesso tramite una *unit* systemd di tipo `.service`; unit `.socket` e `.timer` possono attivare lavoro. `systemctl status` mostra stato e messaggi recenti; `start` avvia ora, `enable` prepara l'avvio tramite dipendenze/target futuri ma non avvia la unit corrente. `--now` combina l'abilitazione con l'avvio. `active`, `inactive` e `failed` descrivono lo stato di runtime; `enabled` descrive invece la configurazione di avvio.

Su una distribuzione che usa systemd, questi comandi ispezionano unit fallite e log del boot corrente:

```bash
systemctl --failed
journalctl -b -p err -n 20
```

`journalctl -u nome.service` restringe il journal a una unit; `-b` seleziona il boot. Accesso ai log e conservazione fra reboot dipendono da permessi e configurazione. Alcune distribuzioni o ambienti minimi non usano systemd: in quel caso `systemctl` e `journalctl` non sono il percorso corretto di diagnosi.

## Rete e diagnosi

### Interfacce, porte e DNS

Un'interfaccia ha uno o più indirizzi **IP** (Internet Protocol); una route decide dove inviare i pacchetti. Una porta identifica un endpoint di trasporto, e un socket in ascolto locale non prova che un client remoto possa raggiungerlo: firewall, binding dell'indirizzo e percorso di rete possono impedirlo. **DNS** (Domain Name System) risolve nomi, ma sul sistema locale la risoluzione può passare anche da file e altri servizi configurati.

```bash
ip address show
ip route show
ss -ltn
```

`ip` mostra indirizzi e route; `ss -ltn` elenca socket TCP (Transmission Control Protocol) in ascolto con porte numeriche. `getent ahosts nome.example` interroga la risoluzione configurata sul sistema; `curl -I` invia una richiesta HEAD a un endpoint web per osservare la risposta. Con `curl` un codice HTTP (Hypertext Transfer Protocol) di errore non rende necessariamente non zero lo status del comando: usare `--fail` quando uno script deve trattare 4xx/5xx come fallimenti, ricordando che anche questa opzione ha eccezioni.

| Sintomo | Primo controllo |
| --- | --- |
| Nome non risolto | `getent` e configurazione della risoluzione. |
| Connessione rifiutata o in timeout | Socket in ascolto, indirizzo di bind, route e filtri di rete. |
| Risposta HTTP di errore | Servizio, log applicativi e codice di stato; la connessione può funzionare. |

### Risorse, log e troubleshooting

Partire dal sintomo e circoscrivere host, processo, servizio e momento del guasto. `top`/`ps` mostrano carico e processi, `free -h` la memoria; `df -h` controlla i blocchi disponibili e `df -i` gli inode disponibili. Se il filesystem è pieno ma `du` non spiega l'uso, considerare file cancellati ancora aperti, mount diversi e spazio riservato. Su sistemi systemd, `journalctl -u` e `journalctl -k -b` aiutano a distinguere errori del servizio e messaggi del kernel.

```bash
df -h .
df -i .
du -sh .
```

L'**OOM** (Out of Memory) si verifica quando la memoria disponibile non basta e il kernel può terminare un processo per recuperarla; cercare il relativo evento nei log del kernel prima di attribuire il crash all'applicazione. Un `No space left on device` può invece derivare da blocchi **o** inode esauriti. Questi controlli sono osservativi: prima di riavviare servizi, cancellare file o cambiare permessi, identificare la causa e l'impatto dell'intervento.
