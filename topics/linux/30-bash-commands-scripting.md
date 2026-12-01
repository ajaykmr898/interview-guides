# Comandi Bash e scripting

Bash (Bourne Again Shell) è una shell che esegue comandi e un linguaggio per comporli in script. I suoi costrutti non coincidono sempre con quelli della shell POSIX `sh`.

Per utenti, processi e servizi del sistema vedere [Fondamenti di Linux](29-linux-fundamentals.md).

## Indice

- [Comandi e composizione](#comandi-e-composizione)
- [Elaborazione del testo](#elaborazione-del-testo)
- [Linguaggio Bash](#linguaggio-bash)
- [Script robusti](#script-robusti)

## Comandi e composizione

### Navigazione, file e help

Un *builtin* è eseguito dalla shell stessa: `cd` deve cambiare la directory del processo Bash, mentre un programma esterno non potrebbe cambiare quella della shell chiamante. `pwd` e `printf` possono essere builtin; `type nome` rivela come Bash risolverà un comando, inclusi alias e funzioni. `help cd` documenta i builtin, `man ls` la pagina di manuale di un programma, se installata.

| Comando | Uso essenziale |
| --- | --- |
| `pwd`, `cd` | Mostrare e cambiare la directory corrente. |
| `ls` | Elencare le voci di una directory; non usarne l'output per analizzare nomi di file. |
| `cp`, `mv` | Copiare oppure spostare/rinominare file; una destinazione esistente può essere sovrascritta. |
| `mkdir`, `rm` | Creare directory oppure rimuovere file; verificare percorso e opzioni prima della rimozione. |

Quotare i percorsi con spazi e usare `--` dove supportato quando un nome può iniziare con `-`. Prima di operazioni distruttive, controllare i percorsi e l'eventuale destinazione esistente.

### Pipe, redirezioni ed exit status

Ogni processo ha standard input (stdin, descrittore 0), standard output (stdout, 1) e standard error (stderr, 2). Una pipe `|` collega stdout del comando a sinistra a stdin di quello a destra; stderr resta separato. Le redirezioni agiscono invece su file o descrittori: `<` legge da file, `>` crea o *tronca* l'output, `>>` aggiunge in coda, `2>` redirige gli errori. Anche l'ordine di `2>&1` rispetto a `>` cambia la destinazione finale: usarlo solo quando serve unire i due flussi.

Una pipeline minima, senza file di input, produce `1:ERROR timeout`:

```bash
printf '%s\n' 'ERROR timeout' 'INFO ok' | grep -n 'ERROR'
```

Ogni comando restituisce uno *exit status*: `0` indica successo, un valore diverso da zero ha significato specifico del comando; `grep`, per esempio, restituisce `1` quando non trova corrispondenze. `$?` contiene lo status dell'ultimo comando. Una pipeline restituisce normalmente lo status dell'ultimo comando, non di tutti i suoi componenti; `pipefail` cambia questa regola. `a && b` esegue `b` solo se `a` riesce, `a || b` solo se `a` fallisce, mentre `a; b` esegue entrambi indipendentemente dallo status di `a`.

## Elaborazione del testo

### grep, sed, awk e sort

Questi strumenti trasformano stream di testo, spesso senza creare file intermedi. Il formato dell'input conta: separare campi sul solo spazio non equivale ad analizzare dati strutturati.

| Strumento | Impiego e limite principale |
| --- | --- |
| `grep` | Filtra righe che corrispondono a un pattern; `-F` cerca testo letterale anziché un'espressione regolare. Nessuna corrispondenza dà status `1`. |
| `sed` | Applica trasformazioni riga per riga, per esempio `sed 's/old/new/'`; senza il flag `g` sostituisce solo la prima occorrenza per riga. |
| `awk` | Elabora record e campi; `awk '{print $1}'` stampa il primo campo secondo il separatore configurato. |
| `cut` | Estrae campi da righe con delimitatore semplice, per esempio `cut -d: -f1`. |
| `sort`, `uniq` | Ordina righe e comprime ripetizioni **adiacenti**; ordinare prima se si vogliono contare valori uguali ovunque nell'input. |
| `wc` | Conta righe, parole o byte; `wc -l` conta i terminatori di riga, quindi una riga finale senza newline non viene contata. |

Con input noto, la pipeline seguente conta le occorrenze di ciascuna riga:

```bash
printf '%s\n' b a b | sort | uniq -c
```

### find, xargs e nomi con spazi

`find` attraversa le directory e seleziona voci con predicati come `-type f` e `-name '*.log'`. Il glob è quotato perché lo interpreti `find`, non Bash nella directory corrente. `-exec ... {} +` passa i percorsi trovati come argomenti, in gruppi, senza dividerli su spazi o newline:

```bash
find . -type f -name '*.log' -exec grep -n 'ERROR' -- {} +
```

`xargs` costruisce invocazioni a partire da stdin, ma la separazione predefinita su spazi e newline corrompe nomi arbitrari. Per i nomi di file usare `find ... -print0 | xargs -0 ...`; gestire esplicitamente il caso senza risultati, perché il comportamento di `xargs` varia tra implementazioni. Per una singola ricerca, `-exec ... {} +` evita quella dipendenza.

## Linguaggio Bash

### Variabili, quoting ed espansioni

`name=valore` assegna una variabile della shell, senza spazi attorno a `=`; `export name` la rende disponibile nell'ambiente dei processi figli. Uno script riceve argomenti in `$1`, `$2`, ecc.; `$#` ne conta il numero. `"$@"` conserva ogni argomento come parola distinta, inclusi quelli vuoti; `"$*"` li unisce in una sola parola usando il primo carattere di `IFS` (Internal Field Separator).

`$(comando)` sostituisce il comando con il suo stdout, eliminando i newline finali. Un glob come `*.log` espande i nomi corrispondenti; se non ne trova, Bash lo lascia letterale con le impostazioni predefinite. Fuori dalle virgolette, espansioni di variabili e sostituzioni di comando possono subire *word splitting* e poi globbing: `"$var"` conserva un singolo argomento anche se contiene spazi o caratteri `*`, mentre `$var` può produrne zero o molti. `'$var'` è invece testo letterale.

```bash
name='due parole'
printf '<%s>\n' "$name"
```

`printf` usa un formato esplicito ed è più prevedibile di `echo`, il cui trattamento di opzioni come `-n` e delle sequenze con backslash varia fra implementazioni.

### Condizioni, cicli e funzioni

`if` e `while` valutano lo *status* di un comando, non un valore booleano restituito come testo. `[[ ... ]]` è un costrutto Bash con regole proprie per pattern e quoting; `[ ... ]` è il comando `test` nella forma con parentesi e richiede spazi e quoting accurato, per esempio `[ -f "$path" ]`. Usare `[[ -f $path ]]` quando lo script richiede Bash; usare `[ -f "$path" ]` per compatibilità con `sh`. `case` sceglie un ramo in base a pattern e si presta a opzioni con pochi valori attesi.

`for` itera su una lista di parole; `while` ripete finché il comando di condizione ha status `0`. Le funzioni raggruppano comandi e condividono le variabili della shell, salvo quelle dichiarate `local`; `return n` termina una funzione con status `n`, mentre `exit n` termina lo script. Per restituire dati, usare stdout o assegnare una variabile: lo status non è una stringa di risultato.

Un ciclo con espansione quotata:

```bash
for name in 'api' 'worker'; do
  printf 'servizio: %s\n' "$name"
done
```

## Script robusti

### Errori, trap e pulizia

Lo shebang `#!/usr/bin/env bash` sceglie Bash tramite `env` quando lo script è eseguito direttamente; `bash script.sh` ignora lo shebang. Validare numero e contenuto degli argomenti prima dell'uso, soprattutto con `set -u`; un messaggio diagnostico va su stderr e l'errore deve avere status non zero. `IFS= read -r` conserva spazi iniziali e backslash. In uno script Bash, questo esempio richiede un file leggibile come unico argomento, accetta un file vuoto ed elabora anche l'ultima riga senza newline:

```bash
[[ $# -eq 1 && -f $1 && -r $1 ]] || { printf 'file richiesto\n' >&2; exit 2; }
while IFS= read -r line || [[ -n $line ]]; do
  printf '%s\n' "$line"
done < "$1"
```

`trap` registra una pulizia al termine dello script. Qui `mktemp` crea il file prima di registrare la rimozione; `--` impedisce che il percorso sia interpretato come opzione:

```bash
#!/usr/bin/env bash
tmp=$(mktemp) || exit 1
trap 'rm -f -- "$tmp"' EXIT
printf 'dato\n' > "$tmp"
```

`set -e` tenta di terminare lo script dopo uno status non zero, ma ha eccezioni in condizioni `if`/`while`, liste `&&`/`||` e pipeline; non è una gestione universale degli errori. `set -u` segnala espansioni di variabili non impostate (usare, se previsto, `${var:-default}`). `set -o pipefail` fa fallire una pipeline se fallisce un suo componente, restituendo lo status dell'ultimo componente fallito da destra. Queste opzioni aiutano a rilevare problemi; controllare esplicitamente errori attesi, risultati vuoti e operazioni che richiedono pulizia.

### Portabilità e sicurezza

Uno script dichiarato `#!/bin/sh` deve usare costrutti POSIX (Portable Operating System Interface) per essere portabile; `[[ ... ]]`, array, `pipefail` e *process substitution* `<(comando)` sono estensioni Bash. La process substitution espone l'output di un comando come un percorso leggibile: è utile per alimentare un ciclo senza pipe, ma la disponibilità dipende dal sistema e lo status del produttore richiede attenzione.

Di norma Bash esegue i componenti di una pipeline in subshell: una variabile modificata nel ciclo a destra di `|` può non cambiare nella shell chiamante. L'opzione Bash `lastpipe`, se abilitata senza job control, può cambiare il comportamento dell'ultimo componente. Per conservare le modifiche, alimentare il ciclo con una redirezione o, quando appropriato, con `<(comando)`.

Opzioni e output degli strumenti possono differire tra GNU e BSD (Berkeley Software Distribution): verificare sul sistema di destinazione prima di usare opzioni non standard. Quotare le espansioni, evitare di analizzare `ls`, non usare `eval` su input non fidato e verificare bersaglio e glob prima di `rm` o sovrascritture. Per permessi e operazioni di sistema vedere [Fondamenti di Linux](29-linux-fundamentals.md); per CI/CD e segreti vedere [Architettura e DevOps](../engineering/15-architecture-devops.md).
