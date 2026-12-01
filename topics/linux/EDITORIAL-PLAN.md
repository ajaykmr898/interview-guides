# Piano editoriale — Linux e Bash

Requisiti dei due capitoli di questa directory. Seguire le regole comuni in [AGENTS.md](../../AGENTS.md). Tutte le voci **Da coprire** sono obbligatorie; P0/P1/P2 determinano la profondità, non l'esclusione.

## Ambito e confini

- Distinguere Linux (kernel, filesystem e strumenti della distribuzione) da Bash (shell e linguaggio di scripting). Segnalare dove comandi, opzioni e gestione dei servizi dipendono dalla distribuzione: systemd è comune, non universale. Verificare sintassi e comportamento nella [documentazione Bash](https://www.gnu.org/software/bash/manual/bash.html), nei [manuali GNU Coreutils](https://www.gnu.org/software/coreutils/manual/) e nella [documentazione systemd](https://www.freedesktop.org/software/systemd/man/latest/).
- Qui trattare operatività di sistema e shell. Per CI/CD, container, rilascio, segreti e observability generica rinviare a [Architettura e DevOps](../engineering/15-architecture-devops.md); non duplicarne definizioni e procedure.
- Preferire comandi di ispezione e snippet brevi, dichiarando le precondizioni prima di esempi che modificano file, permessi o servizi. Nessun esercizio o catalogo esaustivo di opzioni.

## `29-linux-fundamentals.md` — Fondamenti di Linux

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Sistema e filesystem:** kernel, user space e distribuzione nel solo ruolo essenziale; gerarchia di directory, percorsi assoluti/relativi, inode, hard link vs symlink, mount e filesystem. Comandi di ispezione come `pwd`, `ls`, `stat`, `df` e `du`, con output e limiti principali.
- **P0 — Identità e accesso:** utenti, gruppi, UID/GID, ownership, permessi `rwx` per file e directory, `chmod`, `chown`, `umask` e `sudo`; differenza fra identità effettiva e autorizzazione, principio del minimo privilegio.
- **P0 — Processi:** PID/PPID, foreground/background, segnali, exit status e processi zombie nel loro ruolo essenziale; ispezione con `ps`/`top`, terminazione con `kill` e limiti del segnale forzato.
- **P1 — Servizi e log:** unit e stati systemd, `systemctl` per stato e avvio, `journalctl` per diagnosi; distinguere enable da start e riconoscere sistemi privi di systemd.
- **P1 — Rete e troubleshooting:** interfacce, IP, porte, socket in ascolto e DNS; comandi di osservazione come `ip`, `ss`, `getent` e `curl`, distinguendo errore di risoluzione, connessione e applicazione. CPU, memoria, disco, processi e log come percorso di diagnosi; leggere prima di intervenire.
- **P2 — Accessi e guasti specialistici:** ACL, setuid/setgid/sticky bit, spazio esaurito vs inode esauriti, OOM e permessi di directory solo nella misura utile a spiegare sintomi comuni; collegare ai concetti P0.

**Confronti/snippet per il completamento:** hard link vs symlink, permessi file vs directory, `sudo` vs cambio di utente, `start` vs `enable`, processo vs servizio, disco pieno vs inode esauriti. Esempi brevi e non distruttivi di ispezione di percorsi, permessi, processi, servizi e porte; verificare i comandi su Linux prima di indicare output atteso.

## `30-bash-commands-scripting.md` — Comandi Bash e scripting

**Da coprire (P0/P1/P2 obbligatori):**
- **P0 — Comandi e composizione:** shell built-in vs programma esterno; comandi essenziali di navigazione e file (`pwd`, `cd`, `ls`, `cp`, `mv`, `rm`, `mkdir`), `help`/`man`. Pipe, standard input/output/error, `>`/`>>`/`<`/`2>`, exit status, `&&` e `||`; evitare esempi di sovrascrittura involontaria.
- **P0 — Variabili ed espansioni:** assegnazione, ambiente/`export`, parametri posizionali, sostituzione di comando, glob, word splitting e quoting; distinguere `"$var"` da `$var` e motivare `printf` rispetto a `echo` quando serve output prevedibile.
- **P0 — Controllo di flusso:** test `[[ ]]` e `[ ]` nel loro contesto, `if`/`case`, `for`/`while`, funzioni e `return`/`exit`; spiegare status e condizioni senza trattare Bash come linguaggio POSIX universale.
- **P1 — Testo e ricerca:** `grep`, `sed`, `awk`, `cut`, `sort`/`uniq` e `wc` per filtri e aggregazioni semplici; `find` con predicati, `xargs` e alternative sicure per nomi con spazi/newline (`-print0`/`-0` o `-exec`). Esempi minimi con input noto.
- **P1 — Script affidabili:** shebang, input/argomenti, errori, diagnostica su stderr, `read -r`, pulizia con `trap` e test su casi vuoti. Spiegare cosa fanno `set -e`, `set -u` e `pipefail` e perché non sostituiscono la gestione esplicita degli errori.
- **P2 — Limiti e portabilità:** subshell nelle pipeline, process substitution solo dove utile, differenza Bash vs POSIX `sh`, dipendenze da GNU/BSD e rischi di quoting, glob e comandi distruttivi; collegare alle regole P0.

**Confronti/snippet per il completamento:** pipe vs redirezione, stdout vs stderr, `&&` vs `;`, `"$@"` vs `"$*"`, `[[ ]]` vs `[ ]`, Bash vs `sh`. Esempi corti e validi di pipeline, elaborazione testo, variabili quotate, condizione/ciclo e `trap`; niente esercizi.
