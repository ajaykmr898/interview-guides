# Doctrine, schema e persistenza Symfony

Doctrine è un insieme di librerie per la persistenza: l'Object-Relational Mapper (ORM) mappa oggetti PHP su tabelle, mentre il Database Abstraction Layer (DBAL) offre connessioni, query SQL e astrazioni del driver. In Symfony 8.2 l'integrazione tramite DoctrineBundle è opzionale; né ORM né migration appartengono al kernel.

## Indice

- [Doctrine ORM e DBAL](#doctrine-orm-e-dbal)
- [Relazioni e schema](#relazioni-e-schema)
- [Query, consistenza e performance](#query-consistenza-e-performance)

## Doctrine ORM e DBAL

### Entity, mapping, repository ed EntityManager

**Entity e mapping:** un'entity è un oggetto di dominio la cui identità e proprietà sono associate a una tabella tramite metadati (di norma attributi PHP). Non coincide con una riga caricata in memoria: può avere relazioni non inizializzate o modifiche non ancora scritte. Non usarla automaticamente come risposta HTTP: forma e validazione dell'input/output spettano al [confine HTTP](02-routing-requests-validation.md#input-validator-e-serializer).

**Repository:** concentra query relative a una entity; `find($id)` restituisce l'entity o `null`, `findBy(...)` un array. Un repository non sostituisce un service applicativo per regole che coinvolgono più aggregate o sistemi, né rende ogni query una nuova astrazione obbligatoria.

**EntityManager:** gestisce identità, stato e persistenza delle entity per una unità di lavoro. Inietta `EntityManagerInterface`; DoctrineBundle configura connessione e servizi, mentre DBAL è utilizzabile anche senza il mapping ORM. Per query SQL mirate o operazioni massive, DBAL può essere più semplice dell'idratazione di entity.

```php
<?php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Product
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private string $name;

    public function __construct(string $name) { $this->name = $name; }
}
```

Gli attributi descrivono la mappatura, non creano la tabella da soli.

### Unit of Work, persist e flush

La **Unit of Work** tiene traccia delle entity gestite e delle modifiche da sincronizzare. `persist($entity)` registra una nuova entity per l'inserimento; non esegue subito SQL. `flush()` calcola e invia le operazioni pendenti: inserimenti, modifiche di entity già gestite e rimozioni programmate con `remove()`. Una entity caricata e gestita non richiede un nuovo `persist()` per aggiornare i suoi campi; senza `flush()` le modifiche non sono salvate.

```php
$product = new Product('Tazza');
$entityManager->persist($product);
$entityManager->flush();
```

L'**identity map** restituisce la stessa istanza gestita per la stessa identità nel medesimo EntityManager. Questo evita duplicati in memoria, ma può lasciare dati obsoleti rispetto a scritture esterne o query bulk. Query DQL/repository non sostituiscono automaticamente i valori già presenti nelle entity gestite; `clear()` le stacca tutte, perciò le modifiche non salvate vanno prima gestite.

## Relazioni e schema

### Associazioni, caricamento e N+1

| Associazione | Uso e limite principale |
| --- | --- |
| `ManyToOne` / `OneToMany` | Molti record verso uno; la chiave esterna sta normalmente sul lato `ManyToOne`, che è il lato proprietario. |
| `OneToOne` | Due entity collegate; il lato proprietario contiene la chiave esterna. |
| `ManyToMany` | Collezioni collegate tramite tabella di join; se il legame ha dati propri, modellarlo come entity. |

Doctrine sincronizza le modifiche dell'associazione dal **lato proprietario**; modificare solo la collezione inversa può non aggiornare la relazione nel database. Il caricamento **lazy** rinvia la query dell'associazione fino all'accesso; quello **eager** la richiede insieme alla entity, ma non garantisce sempre una singola query. Evitare `EAGER` indiscriminato.

Il problema **N+1** nasce quando una query carica N entity e l'accesso a ciascuna relazione esegue altre N query. Per una pagina che usa davvero la relazione, una fetch join esplicita può ridurre le query:

```php
$posts = $postRepository->createQueryBuilder('p')
    ->leftJoin('p.comments', 'c')->addSelect('c')
    ->getQuery()->getResult();
```

Qui `Post` ha una relazione `comments`: `addSelect('c')` ne idrata i dati. Una fetch join su collezioni moltiplica le righe SQL e aumenta memoria e costo di hydration; con paginazione su relazioni *to-many* occorre una strategia dedicata, non un semplice `LIMIT` sulla join.

### Migration e fixture

Una **migration** versiona la modifica dello schema. Con MakerBundle e Doctrine Migrations Bundle installati, `make:migration` genera una proposta dal mapping; va revisionata prima di eseguirla, soprattutto per `DROP`, conversioni e dati esistenti. `doctrine:migrations:migrate` applica le versioni pendenti e registra quelle eseguite.

```bash
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```

Il **rollback** può usare `doctrine:migrations:execute --down <version>` o la migrazione a una versione precedente, se il metodo `down()` è reversibile; una colonna eliminata non riporta automaticamente i dati. Inoltre alcune istruzioni DDL (Data Definition Language), per esempio in MySQL, non si annullano con un normale rollback: vedi [migrazioni MySQL](../../topics/databases/17-mysql.md#connessioni-sicurezza-e-migrazioni). Per modifiche distruttive servono strategia di migrazione dei dati e backup. Le **fixture**, disponibili con DoctrineFixturesBundle opzionale, creano dati riproducibili per test o seed controllato: non sono migration né un meccanismo per popolare automaticamente la produzione.

## Query, consistenza e performance

### QueryBuilder, DQL e DBAL

| Strumento | Cosa esprime e restituisce | Quando usarlo |
| --- | --- | --- |
| ORM QueryBuilder / Doctrine Query Language (DQL) | Query su entity e associazioni; `getQuery()->getResult()` idrata entity o risultati scalari secondo la selezione. | Letture che sfruttano mapping e relazioni. |
| DBAL QueryBuilder / SQL | Query sulle tabelle; `executeQuery()` restituisce un `Result` da cui leggere righe, `executeStatement()` il numero di righe interessate. | SQL specifico, aggregazioni o scritture massive senza entity. |

**Parametri:** legare i valori con placeholder e `setParameter()`/binding DBAL; concatenare input nella query espone a SQL injection. I parametri non sostituiscono identificatori dinamici come nomi di colonne: questi devono provenire da una lista consentita. DQL e ORM QueryBuilder non rendono gratuite query costose; verificare SQL generato e piano di esecuzione.

```php
$products = $productRepository->createQueryBuilder('p')
    ->where('p.name = :name')
    ->setParameter('name', $name)
    ->getQuery()->getResult();
```

Una `UPDATE`/`DELETE` bulk in DQL evita il normale ciclo delle entity: non sincronizza automaticamente l'identity map, non invoca i lifecycle event per ogni entity e può aggirare versioning e cascade ORM. Dopo un bulk update, ricaricare o liberare le entity interessate prima di riutilizzarle. Limitare i metodi repository a query coerenti col modello; per operazioni trasversali usare il confine applicativo opportuno.

### Transazioni, batch e profiling

`flush()` racchiude le proprie scritture in una transazione se non ne è già attiva una. Per un'invariante che comprende più operazioni o più `flush()`, usare una transazione esplicita, per esempio `EntityManager::wrapInTransaction()`: esegue il callback, fa `flush()` prima del commit e, se il callback o il flush fallisce, esegue rollback e chiude l'EntityManager. Dopo il fallimento non riusare le entity in memoria come se rappresentassero lo stato del database; serve un nuovo EntityManager o un nuovo ciclo di richiesta. Il rollback SQL non annulla le modifiche già fatte agli oggetti PHP. Isolamento, lock e concorrenza dipendono dal database: vedi [transazioni MySQL](../../topics/databases/17-mysql.md#transazioni-e-concorrenza).

Per diagnosticare lentezza, misurare numero e durata delle query nel profiler Symfony (in ambiente di sviluppo), controllare SQL e hydration, poi il piano di esecuzione. Paginare dataset grandi, scegliere solo colonne necessarie per letture scalari e verificare gli [indici](../../topics/databases/17-mysql.md#indici-e-piani-di-esecuzione); una fetch join può ridurre N+1 ma aumentare righe duplicate e memoria.

Per import massivi, eseguire `flush()` e `clear()` a blocchi limita la memoria della Unit of Work, ma `clear()` stacca le entity: riferimenti e modifiche successive vanno gestiti esplicitamente. Valutare DBAL per operazioni bulk semplici; attenzione a callback/event listener e altri side effect che il bulk SQL non esegue. I **lifecycle callback** sono metodi dell'entity, i **listener** sono oggetti separati: reagiscono agli eventi ORM (per esempio prima di persistere), ma possono nascondere lavoro o query; usarli per comportamento locale alla persistenza. Un **tipo DBAL custom** converte tra valore PHP e rappresentazione SQL quando i tipi standard non bastano; mantenerne prevedibili conversione e costo.
