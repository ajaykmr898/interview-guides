# PHP Advanced

PHP avanzato riguarda contratti tra oggetti, riuso controllato e funzionalità moderne del linguaggio. Il capitolo distingue ciò che PHP verifica a runtime da ciò che gli strumenti possono inferire prima dell'esecuzione.

## Indice

- [Classi e modello a oggetti](#classi-e-modello-a-oggetti)
- [Interfacce e traits](#interfacce-e-traits)
- [Namespace e risoluzione dei nomi](#namespace-e-risoluzione-dei-nomi)
- [Attributes ed enum](#attributes-ed-enum)
- [Tipi e funzionalità moderne](#tipi-e-funzionalità-moderne)
- [Analisi statica](#analisi-statica)

## Classi e modello a oggetti

### Visibilità, proprietà, metodi e costruttori

Una **classe** definisce stato (proprietà) e comportamento (metodi); `new` crea un oggetto, cioè un'istanza con il proprio stato. `$this` indica l'istanza corrente nei metodi non statici; proprietà e metodi `static` appartengono invece alla classe e si accedono con `::`.

- `public` espone un membro ai chiamanti, `protected` alla classe e alle sottoclassi, `private` alla classe che lo dichiara. L'assenza di un modificatore di visibilità rende il membro pubblico: dichiarare esplicitamente il contratto pubblico.
- `__construct()` inizializza l'oggetto. Le proprietà tipizzate senza valore iniziale restano non inizializzate: leggerle prima dell'assegnazione genera `Error`. Il tipo limita i valori assegnabili, non sostituisce la validazione del dominio.

```php
<?php
class Contatore
{
    private int $valore = 0;

    public function incrementa(): void { ++$this->valore; }
    public function valore(): int { return $this->valore; }
}
```

### Ereditarietà, classi astratte, final e composizione

Con `extends`, una sottoclasse eredita membri accessibili e può fare **overriding** dei metodi non `final`. Una classe `abstract` non è istanziabile e può imporre metodi da implementare; `final` su una classe impedisce sottoclassi, su un metodo impedisce l'override. Un override deve rispettare visibilità e firma: il tipo del parametro può essere più ampio (*contravarianza*), quello di ritorno più specifico (*covarianza*); non si può restringere la visibilità.

| Scelta | Quando usarla | Limite |
| --- | --- | --- |
| Ereditarietà | Esiste una relazione *è un* e la sottoclasse rispetta il contratto osservabile della base. | Accoppia la sottoclasse ai dettagli e alle modifiche della base. |
| Composizione | Un oggetto delega una responsabilità a un altro, ricevuto per esempio nel costruttore. | Richiede delega esplicita, ma consente di sostituire la collaborazione. |

Il contratto pubblico include anche risultati, errori e comportamento atteso: una firma compatibile da sola non rende una sottoclasse sostituibile. Preferire composizione quando serve solo riusare un'implementazione.

## Interfacce e traits

### Contratti e sostituibilità

Un'**interfaccia** dichiara operazioni che una classe deve fornire; `implements` consente di soddisfare più interfacce. I chiamanti possono dipendere dall'interfaccia e usare implementazioni diverse, purché queste rispettino anche la semantica promessa. Una classe astratta può invece condividere stato e implementazione, ma PHP consente una sola classe base.

| Costrutto | Offre | Non offre |
| --- | --- | --- |
| Interfaccia | Contratto di tipo e implementazioni multiple. | Implementazione dei metodi. |
| Classe astratta | Contratto parziale, stato e comportamento condiviso. | Ereditarietà multipla di classi. |
| Trait | Riuso orizzontale di metodi e proprietà. | Un tipo sostituibile da usare come parametro. |

```php
<?php
interface Etichettatore { public function etichetta(string $nome): string; }
class EtichettaTraParentesi implements Etichettatore
{
    public function etichetta(string $nome): string { return '[' . $nome . ']'; }
}
function descrivi(Etichettatore $formato, string $nome): string { return $formato->etichetta($nome); }
```

Il chiamante dipende dal contratto `Etichettatore`, non dalla classe concreta: può ricevere un'altra implementazione senza cambiare la propria firma.

### Riuso dei traits e conflitti tra metodi

Un **trait** inserisce metodi e proprietà nelle classi che lo usano; evita duplicazione quando il comportamento è condiviso, ma non stabilisce un contratto pubblico come un'interfaccia. Se due trait forniscono lo stesso metodo, la classe deve scegliere con `insteadof`; `as` aggiunge un alias o cambia la visibilità senza rinominare il metodo originale. Proprietà omonime incompatibili provocano un errore.

```php
<?php
trait FormatoBreve { public function etichetta(): string { return 'breve'; } }
trait FormatoLungo { public function etichetta(): string { return 'lungo'; } }
class Report
{
    use FormatoBreve, FormatoLungo {
        FormatoBreve::etichetta insteadof FormatoLungo;
        FormatoLungo::etichetta as etichettaLunga;
    }
}
```

## Namespace e risoluzione dei nomi

### Namespace, use, alias e nomi fully qualified

`namespace` qualifica classi, interfacce, trait, enum, funzioni e costanti per evitare collisioni. `use` importa un nome per il file corrente; `as` crea un alias. Un nome **fully qualified** inizia con `\` e parte dalla radice, mentre un nome non importato viene risolto rispetto al namespace corrente (le funzioni e le costanti non qualificate possono ricadere su quelle globali).

```php
<?php
namespace App\Report;

use DateTimeImmutable as Data;

$oggi = new Data();                  // DateTimeImmutable globale importata
$errore = new \RuntimeException();  // nome fully qualified
```

Il namespace identifica il simbolo; da solo non carica il file. La convenzione PHP Standards Recommendation 4 ([PSR-4 e autoloading](21-php-runtime-ecosystem.md#composer-e-autoloading)) collega prefissi di namespace e percorsi dei file.

## Attributes ed enum

### Attributes e Reflection

Gli **attributes** (PHP 8.0+) sono metadata strutturati associati a dichiarazioni, per esempio classi o metodi. La Reflection API li legge con `getAttributes()`; `newInstance()` istanzia l'attribute e ne verifica gli argomenti. La sola presenza di `#[...]` non applica alcun comportamento: una libreria deve leggerlo e agire. Sono utili per configurazioni dichiarative, ma rendono il flusso meno esplicito e possono aggiungere costo di introspezione.

```php
<?php
#[Attribute(Attribute::TARGET_CLASS)]
class Etichetta { public function __construct(public string $testo) {} }
#[Etichetta('esportabile')]
class ReportEsportabile {}
$attributi = (new ReflectionClass(ReportEsportabile::class))->getAttributes(Etichetta::class);
$testo = $attributi[0]->newInstance()->testo;
```

**Reflection** permette anche di ispezionare tipi e membri a runtime: utile in librerie, serializer e strumenti, ma da limitare dove la conoscenza dinamica serve davvero. Nomi e firme scoperti dinamicamente possono rendere più difficile tracciare dipendenze e fare refactoring; gli attributes sono un caso d'uso mirato.

### Enum pure e backed

Un'**enum** (PHP 8.1+) rappresenta un insieme chiuso di casi. Una enum *pure* contiene `case` senza valore scalare; una *backed* associa a ogni caso un `int` o una `string` univoca, leggibile tramite `->value`. Su una backed enum, `from()` restituisce il caso o lancia `ValueError`; `tryFrom()` restituisce il caso o `null`, utile per input esterni da validare. `cases()` elenca i casi.

```php
<?php
enum Stato { case Bozza; case Pubblicato; }
enum Priorita: string { case Alta = 'alta'; case Bassa = 'bassa'; }
$priorita = Priorita::tryFrom('alta'); // Priorita::Alta
$valore = $priorita?->value;           // 'alta'
```

| Enum | Costanti |
| --- | --- |
| Tipo dedicato: il parametro accetta solo i casi dichiarati; utile per stati e opzioni di dominio. | Valori scalari: leggeri e compatibili con API esistenti, ma il tipo `string`/`int` ammette anche valori estranei. |

La conversione da input esterno e la serializzazione richiedono una scelta esplicita; se i casi richiedono stato variabile o identità propria, valutare classi invece di un'enum.

## Tipi e funzionalità moderne

### Union, intersection, nullable, mixed, never e readonly

Le dichiarazioni native sono verificate da PHP a runtime e una violazione produce `TypeError`. `?T` equivale a `T|null`; `A|B` accetta uno dei tipi (PHP 8.0+), `A&B` richiede che l'oggetto soddisfi entrambi i tipi di classe/interfaccia (PHP 8.1+). `mixed` ammette qualsiasi valore, incluso `null`: esprime un confine ancora da restringere, non una garanzia utile sui contenuti.

- `never` (PHP 8.1+) è solo un tipo di ritorno: la funzione non termina normalmente, per esempio perché lancia un'eccezione o chiama `exit()`.
- `static` come tipo di ritorno (PHP 8.0+) vincola il risultato alla classe effettiva dell'istanza o della chiamata statica, utile per metodi fluenti ereditati; è più specifico di `self`.
- Una proprietà `readonly` (PHP 8.1+) può essere inizializzata e poi non riassegnata; una classe `readonly` (PHP 8.2+) applica il vincolo alle proprietà dichiarate. Non rende immutabile l'oggetto contenuto in una proprietà.

```php
<?php
interface Identificato { public function id(): string; }
function descrivi(Identificato&Stringable $oggetto): string { return (string) $oggetto; }
function interrompi(string $motivo): never { throw new RuntimeException($motivo); }
```

Gli override devono mantenere tipi compatibili con il contratto della base: parametri più ampi e ritorni più specifici sono ammessi, il contrario può rompere i chiamanti. Per coercizione e `strict_types` vedi [PHP Core](19-php-core.md#tipi-e-conversioni).

### Match, nullsafe, first-class callable e promoted properties

| Costrutto | Comportamento e uso | Differenza/limite |
| --- | --- | --- |
| `match` (PHP 8.0+) | Espressione che restituisce il valore del ramo; confronta con `===`. | `switch` usa confronto debole e può proseguire nei rami successivi senza `break`. Senza ramo corrispondente né `default`, `match` lancia `UnhandledMatchError`. |
| `?->` (PHP 8.0+) | Interrompe una catena di accessi e restituisce `null` quando il ricevente è `null`. | Non nasconde eccezioni dei metodi né gestisce altri valori falsy. |
| `funzione(...)` (PHP 8.1+) | Crea una `Closure` da un callable, mantenendo lo scope di creazione. | Alternativa a stringhe/array callable o `Closure::fromCallable()`; `...` qui non passa argomenti. |
| Promoted properties (PHP 8.0+) | Un parametro del costruttore con modificatore dichiara e inizializza una proprietà. | Riduce il boilerplate, ma un costruttore con troppe dipendenze resta difficile da leggere. |

```php
<?php
$stato = 'aperto';
$etichetta = match ($stato) { 'aperto' => 'In corso', 'chiuso' => 'Finito', default => 'Sconosciuto' };
$lunghezza = strlen(...); // Closure
class Messaggio { public function __construct(public readonly string $testo) {} }
```

## Analisi statica

### Tipi nativi, PHPDoc e limiti runtime

I **tipi nativi** vincolano parametri, ritorni e proprietà durante l'esecuzione; non descrivono, per esempio, il tipo degli elementi di un `array`. **PHPDoc** è una convenzione di commenti interpretata da ambienti di sviluppo integrati (IDE) e analizzatori: può descrivere liste, generics e *array shapes*, ma PHP non la verifica a runtime. Preferire il tipo nativo quando esiste e aggiungere PHPDoc per precisione non esprimibile nella firma.

```php
<?php
/** @param array{nome: string, eta: int} $persona */
function presenta(array $persona): string
{
    return $persona['nome'] . ' (' . $persona['eta'] . ')';
}
```

La firma controlla solo che `$persona` sia un array; gli accessi a `nome` ed `eta` richiedono dati già validati al confine. Per la [validazione degli input](21-php-runtime-ecosystem.md#sicurezza-applicativa) vedi il capitolo runtime.

### PHPStan, Psalm, baseline e livelli di rigore

**PHPStan** e **Psalm** sono analizzatori statici esterni: esaminano codice e PHPDoc senza eseguire l'applicazione, rilevando possibili errori di tipo e percorsi non sicuri prima del runtime. Livelli di rigore maggiori segnalano più problemi ma richiedono annotazioni e correzioni più precise. Una **baseline** registra problemi esistenti per consentire di introdurre l'analisi gradualmente e mantenere visibili quelli nuovi; va ridotta nel tempo, non usata per nascondere regressioni.

I falsi positivi possono nascere da codice dinamico, Reflection o informazioni incomplete sulle librerie. Prima di sopprimere un avviso, aggiungere tipi o stub corretti e verificare il comportamento. L'analisi statica non prova che gli input esterni siano validi né sostituisce test ed esecuzione.
