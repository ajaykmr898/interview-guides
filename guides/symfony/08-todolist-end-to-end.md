# Esempio TodoList end-to-end Symfony

Questa TodoList è un esempio end-to-end di API REST (Representational State Transfer) JSON (JavaScript Object Notation): route Symfony, DTO di input, Validator e Doctrine ORM attraversano lo stesso contratto osservabile. DoctrineBundle, ORM, Migrations, Validator e Serializer sono dipendenze da installare, non funzioni del kernel minimo.

## Indice

- [Modello e contratto REST](#modello-e-contratto-rest)
- [Struttura e responsabilità Symfony](#struttura-e-responsabilità-symfony)
- [Flusso CRUD ed errori](#flusso-crud-ed-errori)
- [Test rappresentativo](#test-rappresentativo)

## Modello e contratto REST

### Todo, identificatore stringa ed endpoint

`Todo { id: string, title: string, completed: boolean }` è la rappresentazione pubblica. L'ID è una stringa esadecimale di 32 caratteri generata dal server; resta stringa nella colonna, nel path e nel JSON. Il contratto condiviso è in [AGENTS.md](../../AGENTS.md#scope-and-ownership):

| Richiesta | Successo | Regola |
| --- | --- | --- |
| `GET /todos` | `200 Todo[]` | Restituisce `[]` se non ci sono record. |
| `POST /todos` con `{ "title": string }` | `201 Todo` | Trim del titolo non vuoto; `completed=false`. |
| `PATCH /todos/{id}` con `{ "title"?, "completed"? }` | `200 Todo` | Almeno un campo; modifica solo quelli presenti. |
| `DELETE /todos/{id}` | `204` senza body | Rimuove il record. |

Input invalido produce `400`, ID inesistente `404`, errori inattesi `5xx` senza dettagli interni. Per la semantica generale di metodi e status vedere il [contratto REST](../../topics/api/16-restful-apis.md#contratto-http-delle-risorse).

## Struttura e responsabilità Symfony

### Route, controller, DTO e Validator

File minimi: `src/Controller/TodoController.php` dichiara le route e orchestra richieste e risposte; `src/Dto/TodoInput.php` descrive i campi validabili; `src/Entity/Todo.php` è il modello persistito; `migrations/Version*.php` crea la tabella; `tests/Controller/TodoControllerTest.php` verifica il contratto. Il controller usa il repository già fornito da Doctrine tramite `EntityManagerInterface::getRepository(Todo::class)`: una classe repository personalizzata o un service applicativo non aggiungerebbero valore a questo CRUD.

Il DTO (Data Transfer Object) conserva `mixed` al confine per lasciare che Validator segnali tipi errati prima dell'assegnazione all'entity. I gruppi `title` e `completed` permettono a `PATCH` di validare solo i campi presenti; `Sequentially` interrompe i controlli dopo il primo errore di tipo, così `Length` non riceve un array.

```php
<?php
namespace App\Dto;

use Symfony\Component\Validator\Constraints as Assert;

final class TodoInput
{
    #[Assert\Sequentially([new Assert\NotNull(), new Assert\Type('string'), new Assert\NotBlank(), new Assert\Length(max: 255)], groups: ['title'])]
    public mixed $title = null;

    #[Assert\Sequentially([new Assert\NotNull(), new Assert\Type('bool')], groups: ['completed'])]
    public mixed $completed = null;
}
```

Il trim avviene prima della validazione soltanto se `title` è una stringa; `NotBlank` respinge quindi anche spazi soltanto. `Type('bool')` respinge `0`, `1` e stringhe, accettando solo i booleani JSON `true`/`false`. `POST` seleziona sempre il gruppo `title` e non ammette `completed`; `PATCH` sceglie i gruppi dalle chiavi effettivamente inviate.

### Entity Doctrine e migration

L'entity usa proprietà pubbliche per rendere breve l'esempio; la risposta HTTP è comunque costruita esplicitamente, senza serializzare l'entity. `random_bytes(16)` produce l'ID esadecimale, e il valore PHP iniziale di `completed` è `false`:

```php
<?php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Todo
{
    #[ORM\Id, ORM\Column(length: 32)]
    public string $id;
    #[ORM\Column(length: 255)]
    public string $title;
    #[ORM\Column]
    public bool $completed = false;

    public function __construct(string $title)
    {
        $this->id = bin2hex(random_bytes(16));
        $this->title = $title;
    }
}
```

Con Doctrine Migrations Bundle e MakerBundle installati, `php bin/console make:migration` genera `migrations/Version*.php` dal mapping. Revisionare la migration: tabella `todo`, `id` stringa di 32 caratteri come chiave primaria, `title` fino a 255 caratteri e `completed` booleano non nullo. `php bin/console doctrine:migrations:migrate` applica lo schema; i metadati ORM da soli non creano la tabella. Per Unit of Work e migration vedere [Doctrine Symfony](03-doctrine-database.md#unit-of-work-persist-e-flush) e [schema](03-doctrine-database.md#migration-e-fixture).

## Flusso CRUD ed errori

### GET, POST, PATCH e DELETE

Le route con `format: 'json'` e Serializer installato fanno trattare anche le eccezioni HTTP come risposte JSON. `Request::toArray()` decodifica il body o lancia `JsonException`; il controller rifiuta chiavi inattese, applica Validator e mappa gli errori di input a `BadRequestHttpException` (`400`). `find()` restituisce `Todo` o `null`; gli aggiornamenti di entity gestite richiedono `flush()` ma non un secondo `persist()`.

```php
<?php
namespace App\Controller;

use App\Dto\TodoInput;
use App\Entity\Todo;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\HttpFoundation\{JsonResponse, Request, Response};
use Symfony\Component\HttpFoundation\Exception\JsonException;
use Symfony\Component\HttpKernel\Exception\{BadRequestHttpException, NotFoundHttpException};
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Validator\Validator\ValidatorInterface;

#[Route('/todos', format: 'json')]
final class TodoController
{
    public function __construct(private EntityManagerInterface $em, private ValidatorInterface $validator) {}

    #[Route('', methods: ['GET'])]
    public function index(): JsonResponse
    {
        $todos = $this->em->getRepository(Todo::class)->findAll();
        return new JsonResponse(array_map(self::view(...), $todos));
    }

    #[Route('', methods: ['POST'])]
    public function store(Request $request): JsonResponse
    {
        $input = $this->input($request, ['title']);
        $todo = new Todo($input->title);
        $this->em->persist($todo);
        $this->em->flush();
        return new JsonResponse(self::view($todo), Response::HTTP_CREATED);
    }

    #[Route('/{id}', methods: ['PATCH'])]
    public function update(string $id, Request $request): JsonResponse
    {
        $todo = $this->find($id);
        $input = $this->input($request, ['title', 'completed'], true);
        $data = $request->toArray();
        if (array_key_exists('title', $data)) $todo->title = $input->title;
        if (array_key_exists('completed', $data)) $todo->completed = $input->completed;
        $this->em->flush();
        return new JsonResponse(self::view($todo));
    }

    #[Route('/{id}', methods: ['DELETE'])]
    public function destroy(string $id): Response
    {
        $this->em->remove($this->find($id));
        $this->em->flush();
        return new Response(status: Response::HTTP_NO_CONTENT);
    }

    private function find(string $id): Todo
    {
        return $this->em->getRepository(Todo::class)->find($id)
            ?? throw new NotFoundHttpException('Todo non trovato.');
    }

    private function input(Request $request, array $allowed, bool $patch = false): TodoInput
    {
        try { $data = $request->toArray(); }
        catch (JsonException $e) { throw new BadRequestHttpException('JSON non valido.', $e); }
        if (array_diff(array_keys($data), $allowed) || ($patch && !$data)) {
            throw new BadRequestHttpException('Campi non validi.');
        }
        $input = new TodoInput();
        foreach ($data as $key => $value) {
            $input->$key = $key === 'title' && is_string($value) ? trim($value) : $value;
        }
        $groups = $patch ? array_keys($data) : ['title'];
        if (count($this->validator->validate($input, null, $groups)) > 0) {
            throw new BadRequestHttpException('Input non valido.');
        }
        return $input;
    }

    private static function view(Todo $todo): array
    {
        return ['id' => $todo->id, 'title' => $todo->title, 'completed' => $todo->completed];
    }
}
```

`GET` legge il repository e restituisce un array anche quando è vuoto. `POST` salva un nuovo Todo con `completed=false`; `PATCH` modifica solo i campi inviati e restituisce lo stato aggiornato; `DELETE` esegue `remove()`/`flush()` e restituisce `204` senza body. Per liste grandi serve paginazione, ma cambierebbe il contratto `Todo[]` e va concordata esplicitamente.

### Validazione, 400, 404 e fallimenti server

`POST` senza `title`, titolo vuoto dopo trim, tipo errato, body JSON non valido o campi extra producono `400`; `PATCH` senza campi, con `title: null` o con `completed` non booleano produce `400`. La presenza del campo è verificata con `array_key_exists()`: `false` è un valore valido e non equivale a campo assente. L'ID sconosciuto produce `404` prima della modifica o cancellazione; un ID malformato resta semplicemente non trovato.

Le eccezioni `BadRequestHttpException` e `NotFoundHttpException` hanno rispettivamente status `400` e `404`; con Serializer installato, `format: 'json'` chiede a Symfony una rappresentazione JSON dell'errore, la cui struttura dipende dal renderer configurato. Eccezioni inattese di database o runtime restano `5xx`: in produzione usare `APP_DEBUG=0`, log interni e un body non divulgativo. Se l'API richiede una forma d'errore identica per ogni status, centralizzare la trasformazione in un listener `kernel.exception` e testarla; non intercettare indiscriminatamente le eccezioni nel controller. Per validazione e pipeline vedere [richieste Symfony](02-routing-requests-validation.md#risposte-errori-e-pipeline-http).

L'ID casuale non è un permesso: in un'app con utenti, filtrare la query e verificare l'accesso prima della modifica; vedi [autorizzazione](04-security-authentication.md#autorizzazione). L'ID qui è esadecimale, non un UUID (Universally Unique Identifier); usare `symfony/uid` solo se serve quel formato. Una singola scrittura e un solo `flush()` non richiedono una transazione o un service aggiuntivo; introdurli per invarianti che coinvolgono più operazioni o sistemi. La generazione casuale riduce il rischio di collisioni, ma non sostituisce il vincolo di unicità del database.

## Test rappresentativo

### WebTestCase con database controllato

`WebTestCase` usa un client HTTP simulato, mentre Doctrine verifica lo stato realmente persistito. Preparare uno schema di test e un database dedicato, svuotato o ripristinato prima di ogni test; l'esempio cancella i Todo di quel database prima di eseguire il flusso. In esecuzione parallela ogni processo deve avere un database isolato.

```php
<?php
namespace App\Tests\Controller;

use App\Entity\Todo;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

final class TodoControllerTest extends WebTestCase
{
    public function testCrudAndErrors(): void
    {
        $client = static::createClient();
        $em = static::getContainer()->get(EntityManagerInterface::class);
        $em->createQuery('DELETE FROM App\Entity\Todo t')->execute();
        $client->request('POST', '/todos', server: ['CONTENT_TYPE' => 'application/json'], content: '{"title":"  Ripassare  "}');
        self::assertResponseStatusCodeSame(201);
        $todo = json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR);
        self::assertSame('Ripassare', $todo['title']);
        self::assertFalse($todo['completed']);
        self::assertIsString($todo['id']);
        $id = $todo['id'];
        $em->clear();
        self::assertSame('Ripassare', $em->getRepository(Todo::class)->find($id)->title);

        $client->request('GET', '/todos');
        self::assertResponseStatusCodeSame(200);
        self::assertSame($id, json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR)[0]['id']);
        $client->request('PATCH', "/todos/$id", server: ['CONTENT_TYPE' => 'application/json'], content: '{"completed":true}');
        self::assertResponseStatusCodeSame(200);
        self::assertTrue(json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR)['completed']);
        $updatedEm = static::getContainer()->get(EntityManagerInterface::class);
        $updatedEm->clear();
        self::assertTrue($updatedEm->getRepository(Todo::class)->find($id)->completed);
        $client->request('PATCH', "/todos/$id", server: ['CONTENT_TYPE' => 'application/json'], content: '{"completed":false}');
        self::assertResponseStatusCodeSame(200);
        self::assertFalse(json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR)['completed']);
        $client->request('PATCH', "/todos/$id", server: ['CONTENT_TYPE' => 'application/json'], content: '{}');
        self::assertResponseStatusCodeSame(400);
        $client->request('PATCH', "/todos/$id", server: ['CONTENT_TYPE' => 'application/json'], content: '{"completed":1}');
        self::assertResponseStatusCodeSame(400);
        $client->request('DELETE', "/todos/$id");
        self::assertResponseStatusCodeSame(204);
        self::assertSame('', $client->getResponse()->getContent());
        $deletedEm = static::getContainer()->get(EntityManagerInterface::class);
        $deletedEm->clear();
        self::assertNull($deletedEm->getRepository(Todo::class)->find($id));

        $client->request('POST', '/todos', server: ['CONTENT_TYPE' => 'application/json'], content: '{"title":"   "}');
        self::assertResponseStatusCodeSame(400);
        self::assertIsArray(json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR));
        $client->request('PATCH', "/todos/$id", server: ['CONTENT_TYPE' => 'application/json'], content: '{"completed":true}');
        self::assertResponseStatusCodeSame(404);
        self::assertIsArray(json_decode($client->getResponse()->getContent(), true, flags: JSON_THROW_ON_ERROR));
    }
}
```

Il `PATCH` finale verifica `404` su ID già eliminato: il lookup precede la validazione del body. I `PATCH` invalidi usano invece un ID esistente, così verificano il `400` dell'input. I test controllano status, JSON e persistenza senza dipendere dalla classe del repository o dall'ordine delle chiamate interne; vedere [test Symfony](07-testing-deployment.md#test-symfony).
