# PHP Core

PHP (PHP: Hypertext Preprocessor) è un linguaggio di scripting usato soprattutto per applicazioni web. Questo capitolo raccoglie i meccanismi del linguaggio necessari per leggere, scrivere e spiegare codice PHP in un colloquio.

## Indice

- [Sintassi e file PHP](#sintassi-e-file-php)
- [Tipi e conversioni](#tipi-e-conversioni)
- [Array e iterazione](#array-e-iterazione)
- [Funzioni e scope](#funzioni-e-scope)
- [Errori ed eccezioni](#errori-ed-eccezioni)

## Sintassi e file PHP

### Tag, istruzioni, variabili e costanti

`<?php` apre il codice PHP; `?>` lo chiude e il contenuto esterno viene emesso come testo, per esempio HTML (HyperText Markup Language). Nei file che contengono solo PHP si omette di norma il tag finale per evitare output accidentale. `<?= espressione ?>` è la forma breve di `echo`; le istruzioni terminano con `;` e i commenti usano `//`, `#` o `/* ... */`.

Le variabili iniziano con `$` e il nome distingue maiuscole e minuscole. `const` e `define()` creano costanti senza `$`; `define()` è una chiamata eseguita a runtime. Usare costanti per valori condivisi e nomi chiari, evitando variabili globali implicite.

```php
<?php
const SALUTO = 'Ciao';
$nome = 'Ada';
echo SALUTO . ', ' . $nome; // Ciao, Ada
```

### Stringhe, operatori e inclusione dei file

Le stringhe tra apici singoli non interpolano variabili; quelle tra doppi apici interpolano variabili e sequenze come `\n`. `.` concatena stringhe. Gli operatori `&&`/`||` combinano condizioni; `??` sceglie il valore a destra se quello a sinistra manca o è `null`, mentre `?:` usa il valore a destra per qualunque valore falsy.

| Costrutto | Comportamento se il file manca | Uso |
| --- | --- | --- |
| `include` | Emette un warning e restituisce `false`; l'esecuzione può continuare. | File facoltativo, con fallimento gestito. |
| `require` | In PHP 8+ emette un warning e lancia `Error` se non trova il file. | File indispensabile all'esecuzione. |

Entrambi valutano subito il file nel punto di chiamata e ne ereditano lo scope; le varianti `_once` evitano una seconda inclusione. Per i path locali preferire `__DIR__` a dipendere dalla directory corrente. L'[autoloading delle classi](21-php-runtime-ecosystem.md#composer-e-autoloading) risolve invece i file quando si usa un simbolo e non sostituisce l'inclusione di configurazioni o script generici.

### Superglobali e input della richiesta

`$_GET`, `$_POST`, `$_COOKIE`, `$_SERVER` e `$GLOBALS` sono array superglobali accessibili anche dentro le funzioni senza `global`; `$_SESSION` contiene dati della sessione dopo l'avvio della sessione. I valori provenienti dalla richiesta non sono affidabili: verificare presenza, forma e autorizzazione prima dell'uso. Per validazione, output e sessioni vedi [sicurezza PHP](21-php-runtime-ecosystem.md#sicurezza-applicativa).

## Tipi e conversioni

### Tipi scalari, null e dichiarazioni di tipo

PHP è dinamicamente tipizzato: il valore ha un tipo a runtime e una variabile può ricevere valori di tipi diversi. I tipi scalari principali sono `int`, `float`, `string` e `bool`; `null` rappresenta l'assenza di valore. `array` e `object` sono tipi composti; `resource` rappresenta un handle gestito da un'estensione e non è utilizzabile come dichiarazione di tipo. Un `float` non rappresenta esattamente ogni numero decimale.

Le dichiarazioni su parametri e ritorni fanno verificare i valori a PHP durante chiamata e ritorno; una violazione produce `TypeError`. `?T` ammette `T` oppure `null`; senza dichiarazione non c'è questa verifica. Per union e altri [tipi moderni](20-php-advanced.md#tipi-e-funzionalità-moderne) vedi il capitolo avanzato.

```php
<?php
function doppio(int $numero): int {
    return $numero * 2;
}
echo doppio(3); // 6
```

### Coercizione, strict_types e confronti

Senza `declare(strict_types=1)`, PHP può convertire valori scalari compatibili con il tipo dichiarato. La modalità strict vale **per file**: per gli argomenti scalari conta il file che effettua la chiamata, non quello che definisce la funzione; per il valore restituito conta il file della definizione. In modalità strict una discrepanza genera `TypeError`, salvo che un `int` è accettato per un parametro `float`. Le chiamate effettuate internamente da funzioni native non seguono necessariamente la dichiarazione strict del chiamante.

```php
<?php
declare(strict_types=1);
function quadrato(int $n): int { return $n * $n; }
echo quadrato(4);    // 16
// quadrato('4') lancia TypeError in questo file.
```

| Confronto | Regola | Esempio |
| --- | --- | --- |
| `==` | Confronta dopo le conversioni previste dal linguaggio. | `1 == '1'` è `true`. |
| `===` | Richiede stesso tipo e stesso valore. | `1 === '1'` è `false`. |

I valori `false`, `0`, `0.0`, `''`, `'0'`, `[]` e `null` sono falsy; la stringa `'false'` è truthy. Preferire `===`/`!==` quando il tipo è parte del contratto: in PHP 8+ `0 == 'testo'` è `false`, mentre nelle versioni precedenti alla 8 era `true`. Non usare truthiness per distinguere `0` da un valore assente.

## Array e iterazione

### Liste, mappe e chiavi

In PHP `array` è una **mappa ordinata**: lo stesso tipo rappresenta liste con indici interi e mappe associative con chiavi stringa. Le chiavi possono essere solo `int` o `string`; alcune chiavi vengono convertite, per esempio `'8'` diventa `8` e `true` diventa `1`, perciò valori diversi possono sovrascriversi. `[]` aggiunge un elemento con la prossima chiave intera disponibile; non garantisce di riempire un eventuale buco.

```php
<?php
$nomi = ['Ada', 'Lin'];
$utente = ['id' => 7, 'nome' => 'Ada'];
$utente['attivo'] = true;
echo $utente['nome']; // Ada
```

`isset($a['x'])` è `false` sia per chiave assente sia per valore `null`; `array_key_exists('x', $a)` distingue la presenza della chiave. Leggere una chiave assente direttamente emette un warning nelle versioni PHP 8+. Una mappa PHP non è un oggetto con proprietà: accesso, copia e iterazione seguono regole diverse.

### Accesso, mutazione, copia e foreach

`foreach ($a as $chiave => $valore)` percorre gli elementi nell'ordine della mappa; la forma senza chiave legge solo i valori. Di default `$valore` è assegnato per valore. Una copia di array usa **copy-on-write**: `$b = $a` condivide i dati finché una delle due variabili modifica l'array; l'assegnazione ordinaria non crea un alias come `&`. Elementi che sono riferimenti od oggetti condivisi richiedono attenzione separata.

`count()` conta gli elementi; `array_map()` trasforma i valori e, con un solo array, conserva le chiavi. `array_filter()` seleziona elementi conservando le chiavi: se serve una lista con indici consecutivi, applicare `array_values()`. Per `in_array()` usare il terzo argomento `true` quando il confronto deve essere stretto.

```php
<?php
$numeri = [2, 3, 4];
$pari = array_filter($numeri, fn(int $n): bool => $n % 2 === 0);
$lista = array_values($pari); // [2, 4]
foreach ($lista as $numero) { echo $numero; }
```

`foreach` accetta anche oggetti iterabili, ma un oggetto non diventa per questo un array. Evitare `foreach` per riferimento senza necessità: dopo il ciclo la variabile può restare legata all'ultimo elemento, a meno di `unset()`.

## Funzioni e scope

### Parametri, ritorni, unpacking, callback e named arguments

Una funzione dichiara parametri, eventuali valori di default e un tipo di ritorno; `return` consegna il valore al chiamante. Un default viene usato quando l'argomento è omesso. Senza `return` il risultato è `null`, salvo che la dichiarazione del ritorno imponga un altro contratto. I parametri sono passati per valore per default; `&$parametro` permette alla funzione di modificare la variabile del chiamante, ma rende gli effetti meno locali.

`...$valori` raccoglie argomenti variabili in un array; `...$array` nella chiamata li espande. I **named arguments** (PHP 8+) associano i valori ai nomi dei parametri, consentendo di saltare default intermedi, ma rendono quei nomi parte dell'interfaccia usata dai chiamanti: rinominarli può rompere il codice. Una callback è una funzione passata a un'altra funzione, per esempio ad `array_map()`; evitare callback con effetti collaterali quando serve solo trasformare dati.

```php
<?php
function totale(int ...$valori): int { return array_sum($valori); }
$importi = [2, 3];
echo totale(...$importi); // 5
```

```php
<?php
function etichetta(string $nome, string $inizio = '[', string $fine = ']'): string {
    return $inizio . $nome . $fine;
}
echo etichetta('Ada', fine: ')'); // [Ada)
```

### Scope, riferimenti, closure e funzioni freccia

Le variabili create fuori da una funzione hanno scope globale, quelle dentro una funzione scope locale. `global $x` o `$GLOBALS['x']` accedono allo stato globale, ma dipendenze esplicite tramite parametri rendono il codice più verificabile. Una variabile locale `static` conserva il valore fra chiamate alla stessa funzione nell'esecuzione corrente; non equivale a una variabile globale.

Una **closure** è una funzione anonima che può catturare variabili esterne con `use ($x)` per valore o `use (&$x)` per riferimento. Una **arrow function** `fn(...) => espressione` cattura automaticamente per valore ed è adatta a una trasformazione breve; per più istruzioni o mutazione deliberata usare una closure esplicita.

```php
<?php
$incremento = 2;
$somma = fn(int $n): int => $n + $incremento;
$contatore = 0;
$avanza = function () use (&$contatore): int { return ++$contatore; };
echo $somma(3), ' ', $avanza(); // 5 1
```

Gli array passati per valore seguono copy-on-write; gli oggetti, pur passati per valore, mantengono un handle alla stessa istanza, quindi una mutazione delle proprietà è osservabile dal chiamante. `&` crea invece un alias della variabile stessa: usarlo solo quando il contratto richiede di modificare l'argomento.

## Errori ed eccezioni

### Throwable, Exception, Error e warning

`Throwable` è l'interfaccia comune dei valori lanciabili. `Exception` rappresenta fallimenti gestibili dell'operazione; `Error` raccoglie errori del runtime o di programmazione, come `TypeError`. Catturare il tipo specifico permette una risposta mirata; `catch (Throwable)` è utile al confine dell'applicazione per registrare un guasto, non per fingere che ogni operazione sia riuscita.

I warning e gli altri **diagnostic errors** seguono `error_reporting` e, di norma, non entrano in `catch`; alcuni errori terminano invece lo script. `set_error_handler()` può convertire certi diagnostici in `ErrorException`, ma non tutti. Evitare `@` per nascondere fallimenti: il [runtime PHP](21-php-runtime-ecosystem.md#testing-e-diagnostica) tratta log e configurazione.

### Throw, try/catch/finally e cleanup

`throw` interrompe il flusso e risale lo stack finché trova un `catch` compatibile. Se nessuno cattura il `Throwable`, lo script termina dopo l'eventuale handler globale. `finally` viene eseguito quando si esce dal `try`/`catch`, anche se si propaga un'eccezione: è il posto per rilasciare risorse acquisite, non per cancellare l'errore.

```php
<?php
function dividi(int $a, int $b): int {
    if ($b === 0) throw new InvalidArgumentException('Divisore nullo');
    return intdiv($a, $b);
}
try { echo dividi(8, 0); }
catch (InvalidArgumentException $e) { error_log($e->getMessage()); }
```

Per una risorsa acquisita, `finally` esegue il cleanup anche se il `try` lancia un'eccezione:

```php
<?php
$stream = fopen('php://memory', 'w+');
if ($stream === false) throw new RuntimeException('Apertura fallita');
try {
    if (fwrite($stream, 'ok') !== 2) throw new RuntimeException('Scrittura incompleta');
} finally {
    fclose($stream);
}
```

Il chiamante deve decidere se recuperare, trasformare o rilanciare l'eccezione. Se si apre un file o una transazione, chiuderlo o eseguire rollback nel percorso di errore; le [transazioni di PHP Data Objects (PDO)](21-php-runtime-ecosystem.md#pdo-e-accesso-ai-dati) hanno responsabilità ulteriori rispetto al semplice `finally`.
