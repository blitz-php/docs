---
title: Mocking
---

<a name="introduction"></a>
## Introduction

Lors de l'écriture de [tests unitaires](/docs/{version}/tests), il est fréquent de vouloir isoler le composant testé de ses dépendances externes : appels réseau HTTP, envoi d'e-mails, cache, file d'attente, horloge système, génération d'identifiants aléatoires ou encore fonctions globales PHP.

BlitzPHP combine la puissance du système de doublures natif de **Kahlan** (`allow()`, `Double::instance()`, `Double::classname()`, interception de fonctions globales) avec des utilitaires et implémentations simulées fournis directement par le framework et ses packages officiels :

- Les mocks officiels dans `BlitzPHP\Spec\Mock\*` (`MockCache`, `MockCommon`, `MockMailAdapter`, `MockRequest`) et `BlitzPHP\Spec\Utilities\NativeHeadersStack`.
- `BlitzPHP\Spec\ReflectionHelper` pour inspecter ou invoquer des membres `private` / `protected`.
- `Date::setTestNow()` et `Text::freezeUuids()` / `Text::createRandomStringsUsing()` pour rendre déterministes le temps et les valeurs aléatoires.
- `Http::stub()` / `Http::preventStrayRequests()` et `BlitzPHP\HttpClient\RequestManager` pour simuler les appels HTTP sortants.
- `BlitzPHP\Queue\Jobs\FakeJob` pour tester les traitements de files d'attente.
- `BlitzPHP\Vollmacht\Vollmacht::actingAs()` pour simuler un utilisateur authentifié par OAuth2 avec des scopes donnés.

<a name="doublures-kahlan"></a>
## Système de doublures Kahlan

Contrairement à PHPUnit, Kahlan embarque son propre moteur d'interception dynamique (*monkey patching* à la volée via son autoloader JIT) sans nécessiter de configuration supplémentaire.

> **Attention**  
> Pour que Kahlan puisse intercepter correctement les méthodes et fonctions, n'utilisez **jamais** `static function` pour vos closures `describe()`, `context()`, `it()`, `beforeEach()` ou `afterEach()`, et assurez-vous que les classes cibles ne soient pas préchargées avant le démarrage de Kahlan.

<a name="stubbing-avec-allow"></a>
### Intercepter des appels avec `allow()`

La fonction `allow($subject)` permet de définir un comportement simulé (stub) sur une instance, une classe (pour les méthodes statiques) ou une fonction globale :

```php
<?php

use App\Services\CurrencyConverter;

use function Kahlan\expect;

describe('Services / OrderCalculator', function () {
    it('calcule le total converti en euro', function () {
        $converter = new CurrencyConverter();

        // Remplace uniquement le retour de getRate('USD', 'EUR')
        allow($converter)->toReceive('getRate')->with('USD', 'EUR')->andReturn(0.92);

        $amount = $converter->convert(100, 'USD', 'EUR');

        expect($amount)->toBe(92.0);
    });
});
```

Méthodes de retour disponibles après `allow(...)` :

<div class="overflow-auto">

| Méthode | Description |
|---------|-------------|
| `->andReturn($value)` | Retourne systématiquement `$value`. |
| `->andReturnValues(array $values)` | Retourne successivement chaque élément de `$values` à chaque appel. |
| `->andRun(Closure $callback)` | Exécute la closure avec les arguments reçus et retourne son résultat. |
| `->andThrow(Throwable $e)` | Lève l'exception fournie lors de l'appel. |

</div>

Pour intercepter une **méthode statique**, passez le nom complet de la classe (`::class`) :

```php
allow(CurrencyConverter::class)->toReceive('::fetchLiveRate')->andReturn(1.08);
```

<a name="double-instance-et-classname"></a>
### Créer des doublures avec `Double::instance()` et `Double::classname()`

La classe `Kahlan\Plugin\Double` génère à la volée des objets ou des classes factices pouvant étendre une classe existante ou implémenter une interface :

```php
<?php

use App\Contracts\PaymentGatewayInterface;
use App\Services\MailerService;
use Kahlan\Plugin\Double;

use function Kahlan\expect;

describe('Doublures avec Double', function () {
    it('crée une instance implémentant une interface', function () {
        $gateway = Double::instance([
            'implements' => [PaymentGatewayInterface::class],
            'methods'    => ['charge', 'refund'],
        ]);

        allow($gateway)->toReceive('charge')->andReturn(true);

        expect($gateway->charge(2500))->toBe(true);
    });

    it('crée une instance étendant une classe avec arguments de constructeur', function () {
        $mailer = Double::instance([
            'extends' => MailerService::class,
            'args'    => ['smtp.exemple.com', 587],
        ]);

        allow($mailer)->toReceive('send')->andReturn(true);

        expect($mailer)->toBeAnInstanceOf(MailerService::class);
    });

    it('génère un nom de classe factice avec Double::classname()', function () {
        $fakeClass = Double::classname([
            'implements' => [PaymentGatewayInterface::class],
        ]);

        allow($fakeClass)->toReceive('::isAvailable')->andReturn(true);

        expect($fakeClass::isAvailable())->toBe(true);
    });
});
```

<a name="verifier-les-appels"></a>
### Vérifier les appels (`toBeCalled` et `toReceive`)

Pour vérifier qu'une méthode ou une fonction a effectivement été appelée (avec les bons arguments et le bon nombre de fois), combinez `expect()` avec `->toReceive()` ou `->toBeCalled()` :

```php
<?php

use App\Services\NotificationService;
use Kahlan\Plugin\Double;

use function Kahlan\expect;

it('envoie une notification exactement une fois avec les bons arguments', function () {
    $notifier = Double::instance(['extends' => NotificationService::class]);

    allow($notifier)->toReceive('notify')->andReturn(true);

    // Déclaration de l'attente AVANT l'exécution du code testé
    expect($notifier)->toReceive('notify')
        ->with('alice@exemple.com', 'Bienvenue')
        ->once();

    $notifier->notify('alice@exemple.com', 'Bienvenue');
});
```

Modificateurs de fréquence disponibles sur `->toReceive()` et `->toBeCalled()` :

- `->once()` : appelé exactement 1 fois.
- `->times(int $n)` : appelé exactement `$n` fois.
- `->never()` : jamais appelé (`expect($double)->not->toReceive('method')`).
- `->ordered` : vérifie l'ordre chronologique entre plusieurs attentes consécutives.

<a name="stub-fonctions-globales-php"></a>
### Stub de fonctions globales PHP

Kahlan permet également de remplacer le comportement des fonctions globales (natives PHP ou helpers BlitzPHP comme `config()`, `env()`, `time()`, `file_get_contents()`) à l'aide de `allow('nom_fonction')->toBeCalled()` :

```php
<?php

use BlitzPHP\Database\DatabaseManager;

use function Kahlan\expect;

describe('Interception de fonctions globales', function () {
    it('simule la fonction globale config()', function () {
        allow('config')->toBeCalled()->with('database')->andReturn([
            'default' => [
                'driver'   => 'sqlite',
                'database' => ':memory:',
                'prefix'   => '',
            ],
        ]);

        $manager = new DatabaseManager();
        expect($manager->connection()->getDriver())->toBe('sqlite');
    });

    it('simule une fonction PHP native dans un service', function () {
        allow('file_get_contents')
            ->toBeCalled()
            ->with('/tmp/license.key')
            ->andReturn('KEY-12345');

        expect(file_get_contents('/tmp/license.key'))->toBe('KEY-12345');
    });
});
```

> **Note**  
> Dans Kahlan, l'interception de fonctions natives PHP via `allow('fonction_php')` fonctionne lorsque la fonction est appelée depuis le code applicatif chargé par l'autoloader de Kahlan (et non directement pour les fonctions internes appelées en C par d'autres fonctions natives).

<a name="mocks-officiels-blitzphp"></a>
## Mocks officiels de `BlitzPHP\Spec\Mock`

BlitzPHP met à disposition dans `framework/src/Spec/Mock/` plusieurs classes et fonctions factices prêtes à l'emploi.

<a name="mockcache"></a>
### `MockCache`

La classe `BlitzPHP\Spec\Mock\MockCache` étend `BlitzPHP\Cache\Handlers\BaseHandler` et implémente `BlitzPHP\Contracts\Cache\CacheInterface`. Elle stocke toutes les valeurs en mémoire vive et intègre des méthodes dédiées aux tests.

```php
<?php

use BlitzPHP\Spec\Mock\MockCache;

describe('Cache avec MockCache', function () {
    beforeEach(function () {
        $this->cache = new MockCache(['prefix' => 'test_']);
    });

    it('stocke, vérifie et supprime des entrées en mémoire', function () {
        $this->cache->set('profile_42', ['name' => 'Alice'], 300);

        $this->cache->assertHas('profile_42');
        $this->cache->assertHasValue('profile_42', ['name' => 'Alice']);

        $this->cache->delete('profile_42');
        $this->cache->assertMissing('profile_42');
    });

    it('simule un cache indisponible avec bypass()', function () {
        $this->cache->set('existing_key', 'value');

        // Vide le cache et fait retourner false à tous les appels set()
        $this->cache->bypass(true);

        $this->cache->assertMissing('existing_key');
        expect($this->cache->set('new_key', 'value'))->toBe(false);
        $this->cache->assertMissing('new_key');

        // Réactive le cache
        $this->cache->bypass(false);
        expect($this->cache->set('new_key', 'value'))->toBe(true);
    });
});
```

Méthodes spécifiques aux tests sur `MockCache` :

<div class="overflow-auto">

| Méthode | Description |
|---------|-------------|
| `bypass(bool $bypass = true): self` | Vide le cache en mémoire et force `set()` à retourner `false` tant que `$bypass` vaut `true`. |
| `assertHas(string $key): void` | Vérifie avec `expect()` que la clé `$key` (préfixée) existe dans le cache (non `null`). |
| `assertHasValue(string $key, mixed $value = null): void` | Vérifie que `$key` existe et que sa valeur est strictement égale (`toBe`) à `$value`. |
| `assertMissing(string $key): void` | Vérifie que la clé `$key` n'existe pas dans le stockage interne `$cache`. |

</div>

`MockCache` implémente également l'ensemble des méthodes de `CacheInterface` : `get()`, `set()`, `delete()`, `deleteMatching()`, `increment()`, `decrement()`, `clear()`, `clearGroup()`, `info()` et `getMetaData()`.

Pour remplacer le service `cache` global le temps d'un test, vous pouvez utiliser `Services::injectMock('cache', $this->cache)` (et `Services::resetSingle('cache')` dans `afterEach()`).

<a name="mockcommon"></a>
### `MockCommon` (`is_cli()` et `is_online()`)

Lors de l'initialisation des tests via `Boot::test()`, BlitzPHP charge `framework/src/Spec/Mock/MockCommon.php` **avant** `framework/src/Helpers/common.php`. Ce fichier déclare des versions pilotables de deux fonctions fondamentales :

- `is_cli(?bool $newReturn = null): bool` : retourne `true` par défaut sous Kahlan. Appelez `is_cli(false)` pour simuler une requête HTTP web, puis `is_cli(true)` dans `afterEach()`.
- `is_online(?bool $newReturn = null): bool` : retourne `false` par défaut. Appelez `is_online(true)` pour tester le comportement du framework sur un serveur en ligne (par exemple l'affichage des vues d'erreur de production dans `ExceptionManager`).

```php
<?php

use function Kahlan\expect;

describe('Simulation du contexte avec MockCommon', function () {
    afterEach(function () {
        is_cli(true);
        is_online(false);
    });

    it('bascule temporairement en contexte web et en ligne', function () {
        is_cli(false);
        is_online(true);

        expect(is_cli())->toBe(false);
        expect(is_online())->toBe(true);
    });
});
```

<a name="mockmailadapter"></a>
### `MockMailAdapter`

La classe `BlitzPHP\Spec\Mock\MockMailAdapter` étend `BlitzPHP\Mail\Adapters\AbstractAdapter` et implémente toutes les méthodes fluides de construction et d'envoi d'e-mails sans aucune connexion SMTP ni appel à `mail()` :

- Configuration : `setHost()`, `setPort()`, `setUsername()`, `setPassword()`, `setProtocol()`, `setEncryption()`, `setTimeout()`, `setCharset()`, `setPriority()`, `setDebug()`, `init()`.
- Destinataires et contenu : `from()`, `to()`, `cc()`, `bcc()`, `replyTo()`, `subject()`, `message()`, `html()`, `text()`, `alt()`, `header()`.
- Pièces jointes et sécurité : `attach()`, `doAttach()`, `attachBinary()`, `embedded()`, `embeddedBinary()`, `dkim()`, `sign()`, `clear()`.
- Envoi : `send(): bool` retourne systématiquement `true`, et `lastId(): string` retourne `''`.

Combinez `MockMailAdapter` avec `expect()->toReceive()` de Kahlan pour vérifier qu'un service envoie bien les bons e-mails :

```php
<?php

use BlitzPHP\Spec\Mock\MockMailAdapter;

use function Kahlan\expect;

it('envoie un e-mail de bienvenue sans serveur SMTP', function () {
    $mailer = new MockMailAdapter();

    expect($mailer)->toReceive('to')->with('alice@exemple.com')->once();
    expect($mailer)->toReceive('subject')->with('Bienvenue sur BlitzPHP')->once();
    expect($mailer)->toReceive('send')->once();

    $sent = $mailer
        ->from('no-reply@exemple.com', 'MonApp')
        ->to('alice@exemple.com')
        ->subject('Bienvenue sur BlitzPHP')
        ->html('<p>Bonjour Alice !</p>')
        ->send();

    expect($sent)->toBe(true);
});
```

<a name="mockrequest-et-nativeheadersstack"></a>
### `MockRequest` et `NativeHeadersStack`

- **`BlitzPHP\Spec\Mock\MockRequest`** étend directement `BlitzPHP\Http\Request` et permet d'instancier une requête HTTP factice dédiée aux tests unitaires et fonctionnels (voir [Test HTTP](/docs/{version}/test-http)).
- **`BlitzPHP\Spec\Utilities\NativeHeadersStack`** intercepte l'enregistrement des en-têtes PHP natifs dans les tests CLI afin d'éviter l'erreur `"headers already sent"` :
  - `NativeHeadersStack::reset()` : réinitialise `$headersSent = false` et `$headers = []` (à appeler dans `beforeEach()`).
  - `NativeHeadersStack::push(string $header)` : empile un en-tête brut (ex. `'Location: /dashboard'`).
  - `NativeHeadersStack::has(string $header): bool` : vérifie qu'un en-tête exact a été émis.

<a name="reflectionhelper"></a>
## Accéder aux membres privés et protégés (`ReflectionHelper`)

Pour tester une méthode ou inspecter/modifier un état interne `private` ou `protected` sans compromettre l'encapsulation de votre classe, utilisez `BlitzPHP\Spec\ReflectionHelper`. Toutes ses méthodes acceptent soit une **instance d'objet**, soit un **nom de classe** (pour les membres `static`) :

<div class="overflow-auto">

| Méthode | Signature | Description |
|---------|-----------|-------------|
| `getPrivateMethodInvoker` | `(object\|string $obj, string $method): Closure` | Retourne une closure qui invoque la méthode privée/protégée avec les arguments passés. |
| `getAccessibleRefProperty` | `(object\|string $obj, string $property): ReflectionProperty` | Retourne une instance `ReflectionProperty` rendue accessible (`setAccessible(true)`). |
| `setPrivateProperty` | `(object\|string $obj, string $property, mixed $value): void` | Modifie la valeur d'une propriété privée/protégée (instance ou statique). |
| `getPrivateProperty` | `(object\|string $obj, string $property): mixed` | Lit la valeur d'une propriété privée/protégée (instance ou statique). |

</div>

```php
<?php

use App\Services\TokenGenerator;
use BlitzPHP\Spec\ReflectionHelper;

use function Kahlan\expect;

describe('ReflectionHelper', function () {
    it('lit, modifie et invoque des membres privés', function () {
        $generator = new TokenGenerator();

        // Modifier une propriété protégée ou privée
        ReflectionHelper::setPrivateProperty($generator, 'algo', 'sha256');
        expect(ReflectionHelper::getPrivateProperty($generator, 'algo'))->toBe('sha256');

        // Invoquer une méthode privée avec des arguments
        $sign = ReflectionHelper::getPrivateMethodInvoker($generator, 'signPayload');
        $signature = $sign('user_42', 3600);

        expect($signature)->toBeString();
    });

    it('manipule une propriété statique privée', function () {
        ReflectionHelper::setPrivateProperty(TokenGenerator::class, 'defaultTtl', 7200);

        expect(ReflectionHelper::getPrivateProperty(TokenGenerator::class, 'defaultTtl'))
            ->toBe(7200);
    });
});
```

> **Note**  
> Dans vos tests, BlitzPHP met également à disposition la fonction globale [`invade($objectOrClass)`](/docs/{version}/helpers-blitzphp) qui offre une syntaxe orientée objet concise (`invade($obj)->secretProp = 'val';` ou `invade($obj)->privateMethod($arg);`).

<a name="gel-du-temps-et-valeurs-aleatoires"></a>
## Gel du temps, des UUID et des chaînes aléatoires

<a name="gel-du-temps"></a>
### Geler l'horloge avec `Date::setTestNow()`

La classe `BlitzPHP\Utilities\DateTime\Date` permet de figer la date et l'heure courantes grâce à `Date::setTestNow()`. Tous les appels ultérieurs à `Date::now()`, `Date::today()`, `Date::tomorrow()`, `Date::yesterday()` et `new Date()` utiliseront cette horloge factice :

```php
<?php

use BlitzPHP\Utilities\DateTime\Date;

use function Kahlan\expect;

describe('Expiration des abonnements', function () {
    afterEach(function () {
        // Toujours réinitialiser l'horloge après chaque test
        Date::setTestNow();
    });

    it('détecte un abonnement expiré à une date précise', function () {
        Date::setTestNow('2026-06-15 10:30:00', 'Europe/Paris', 'fr_FR');

        expect(Date::now()->toDateTimeString())->toBe('2026-06-15 10:30:00');
        expect(Date::tomorrow()->toDateString())->toBe('2026-06-16');

        // Avancer le temps de 10 jours
        Date::setTestNow(Date::now()->addDays(10));
        expect(Date::now()->toDateString())->toBe('2026-06-25');
    });
});
```

Signature complète :

```php
Date::setTestNow(
    DateTimeInterface|string|null $datetime = null,
    DateTimeZone|string|null $timezone = null,
    ?string $locale = null
): void
```

<a name="gel-des-uuid-ulid-et-chaines"></a>
### Geler les UUID, ULID et chaînes aléatoires (`Text`)

La classe `BlitzPHP\Utilities\String\Text` fournit des méthodes dédiées aux tests pour contrôler la génération d'UUID, d'ULID et de chaînes aléatoires :

<div class="overflow-auto">

| Méthode | Rôle |
|---------|------|
| `Text::freezeUuids(?Closure $callback = null): string` | Fige l'UUID retourné par `Text::uuid()` / `Text::orderedUuid()` (et le restaure automatiquement si `$callback` est fourni). |
| `Text::createUuidsUsing(?callable $factory = null): void` | Définit une fabrique personnalisée pour les UUID. |
| `Text::createUuidsNormally(): void` | Restaure la génération normale d'UUID. |
| `Text::freezeUlids(?Closure $callback = null): string` | Fige l'ULID retourné par `Text::ulid()` (et le restaure après `$callback`). |
| `Text::createUlidsUsing(?callable $factory = null): void` | Définit une fabrique personnalisée pour les ULID. |
| `Text::createUlidsNormally(): void` | Restaure la génération normale d'ULID. |
| `Text::createRandomStringsUsing(?callable $factory = null): void` | Définit une fabrique personnalisée pour `Text::random()`. |
| `Text::createRandomStringsUsingSequence(array $sequence): void` | Définit une séquence ordonnée de valeurs retournées par `Text::random()`. |
| `Text::createRandomStringsNormally(): void` | Restaure le comportement normal de `Text::random()`. |

</div>

```php
<?php

use BlitzPHP\Utilities\String\Text;

use function Kahlan\expect;

describe('Génération déterministe avec Text', function () {
    afterEach(function () {
        Text::createUuidsNormally();
        Text::createRandomStringsNormally();
    });

    it('fige les UUID pendant l\'exécution d\'un test', function () {
        $uuid = Text::freezeUuids();

        expect((string) Text::uuid())->toBe($uuid);
        expect((string) Text::uuid())->toBe($uuid);
    });

    it('fige les UUID le temps d\'une closure uniquement', function () {
        $frozen = Text::freezeUuids(function (string $uuid) {
            expect((string) Text::uuid())->toBe($uuid);
        });

        // En dehors de la closure, la génération normale est restaurée
        expect((string) Text::uuid())->not->toBe($frozen);
    });

    it('contrôle les chaînes générées par Text::random()', function () {
        Text::createRandomStringsUsing(fn (int $length) => str_repeat('x', $length));

        expect(Text::random(8))->toBe('xxxxxxxx');

        // Ou avec une séquence prévisible
        Text::createRandomStringsUsingSequence(['token-1', 'token-2']);

        expect(Text::random(7))->toBe('token-1');
        expect(Text::random(7))->toBe('token-2');
    });
});
```

<a name="simuler-le-client-http"></a>
## Simulation du client HTTP (`Http::stub()` et `preventStrayRequests()`)

Le package `blitz-php/http-client` (accessible via la façade `BlitzPHP\Facades\Http` ou `BlitzPHP\HttpClient\Request`) permet d'intercepter toutes les requêtes HTTP sortantes sans effectuer de véritable appel réseau.

Deux méthodes clés pilotent cette simulation :

- `stub(callable $callback): self` : enregistre une fonction de rappel recevant une instance de `BlitzPHP\HttpClient\RequestManager` (et le tableau `$options` Guzzle).
  - Si le callback retourne un **tableau**, il est automatiquement converti en réponse HTTP `200` avec `Content-Type: application/json`.
  - Si le callback retourne une **promesse Guzzle** (`GuzzleHttp\Promise\Create::promiseFor(new \GuzzleHttp\Psr7\Response(...))`), celle-ci est utilisée telle quelle (utile pour simuler des codes `404`, `422`, `500` ou des en-têtes personnalisés).
  - Si le callback retourne `null`, le client passe au handler suivant (ou échoue si `preventStrayRequests()` est actif).
- `preventStrayRequests(bool $prevent = true): self` : lève une `RuntimeException` (`Attempted request to [<url>] without a matching fake.`) dès qu'une requête n'est pas interceptée par un stub.

```php
<?php

use BlitzPHP\Facades\Http;
use BlitzPHP\HttpClient\Request;
use BlitzPHP\HttpClient\RequestManager;
use GuzzleHttp\Promise\Create;
use GuzzleHttp\Psr7\Response as GuzzleResponse;

use function Kahlan\expect;

describe('Client HTTP simulé', function () {
    it('simule des réponses JSON et des erreurs HTTP', function () {
        $client = (new Request())
            ->preventStrayRequests()
            ->stub(function (RequestManager $request, array $options) {
                if ($request->method() === 'POST'
                    && $request->url() === 'https://api.paiement.test/charges'
                    && $request->isJson()
                    && ($request['amount'] ?? 0) === 5000
                ) {
                    return ['id' => 'ch_123', 'status' => 'succeeded'];
                }

                if ($request->url() === 'https://api.paiement.test/unauthorized') {
                    return Create::promiseFor(
                        new GuzzleResponse(401, ['Content-Type' => 'application/json'], '{"error":"Invalid token"}')
                    );
                }

                return null;
            });

        $charge = $client->withToken('sk_test_123')->post('https://api.paiement.test/charges', [
            'amount' => 5000,
        ]);

        expect($charge->successful())->toBe(true);
        expect($charge->json('status'))->toBe('succeeded');

        $error = $client->get('https://api.paiement.test/unauthorized');
        expect($error->status())->toBe(401);
    });

    it('bloque toute requête non stubbée quand preventStrayRequests() est actif', function () {
        Http::preventStrayRequests()->stub(fn () => null);

        expect(fn () => Http::get('https://service-externe.test/ping'))
            ->toThrow(new RuntimeException());
    });
});
```

Méthodes d'inspection exposées par `BlitzPHP\HttpClient\RequestManager` dans le callback `stub` :

<div class="overflow-auto">

| Méthode | Description |
|---------|-------------|
| `method(): string` | Verbe HTTP de la requête (`GET`, `POST`, etc.). |
| `url(): string` | URL complète ciblée par la requête. |
| `headers()` / `header(string $key)` | Liste complète des en-têtes ou valeurs d'un en-tête donné. |
| `hasHeader(string $key, mixed $value = null): bool` | Vérifie la présence d'un en-tête (et éventuellement de sa ou ses valeurs). |
| `hasHeaders(array\|string $headers): bool` | Vérifie la présence simultanée de plusieurs en-têtes. |
| `body(): string` | Corps brut de la requête. |
| `data(): array` | Paramètres décodés (formulaire ou JSON), également accessibles via `$request['cle']`. |
| `isForm()` / `isJson()` / `isMultipart()` | Indique le format du corps de la requête. |
| `hasFile(string $name, ?string $value = null, ?string $filename = null): bool` | Vérifie si un fichier multipart donné a été joint. |
| `toPsrRequest(): RequestInterface` | Retourne la requête PSR-7 sous-jacente. |

</div>

<a name="jobs-factices-fakejob"></a>
## Jobs factices (`FakeJob`)

Pour tester un traitement de file d'attente ou un middleware de job dans `blitz-php/queue` sans démarrer de worker ni de backend Redis/Database, utilisez `BlitzPHP\Queue\Jobs\FakeJob` (`components/queue/src/Jobs/FakeJob.php`).

`FakeJob` étend `BlitzPHP\Queue\Jobs\Job` et implémente `BlitzPHP\Contracts\Queue\Job`. Il expose des propriétés publiques et des méthodes enregistrant toutes les interactions du handler avec la file :

- **Propriétés publiques** :
  - `$releaseDelay` : délai passé à `release($delay)`.
  - `$attempts` (`int`, `1` par défaut) : nombre de tentatives retourné par `attempts()`.
  - `$failedWith` (`?Throwable`) : exception passée à `fail($e)`.
- **Méthodes** :
  - `getJobId(): string` : génère un UUID via `Text::uuid()`.
  - `getRawBody(): string` : retourne `''`.
  - `delete(): void` : marque le job comme supprimé (`isDeleted()` passe à `true`).
  - `release(DateInterval|DateTimeInterface|int $delay = 0): void` : marque le job comme relâché (`isReleased()` passe à `true`) et mémorise `$releaseDelay`.
  - `fail(?Throwable $e = null): void` : marque le job comme échoué (`hasFailed()` passe à `true`) et mémorise `$failedWith`.

```php
<?php

use App\Jobs\ProcessInvoiceJob;
use BlitzPHP\Queue\Jobs\FakeJob;

use function Kahlan\expect;

describe('Queue / ProcessInvoiceJob', function () {
    it('relâche le job avec un délai de 60 secondes si l\'API est indisponible', function () {
        $fakeJob = new FakeJob();
        $fakeJob->attempts = 1;

        $jobHandler = new ProcessInvoiceJob(invoiceId: 42);
        $jobHandler->setJob($fakeJob);

        // Supposons que handle() appelle $this->release(60) en cas d'erreur temporaire
        $jobHandler->release(60);

        expect($fakeJob->isReleased())->toBe(true);
        expect($fakeJob->releaseDelay)->toBe(60);
        expect($fakeJob->isDeleted())->toBe(false);
        expect($fakeJob->hasFailed())->toBe(false);
    });

    it('marque le job en échec avec l\'exception capturée', function () {
        $fakeJob = new FakeJob();
        $fakeJob->attempts = 3;

        $error = new RuntimeException('Facture introuvable');
        $fakeJob->fail($error);

        expect($fakeJob->hasFailed())->toBe(true);
        expect($fakeJob->failedWith)->toBe($error);
    });
});
```

<a name="authentification-oauth2-simulee-vollmacht"></a>
## Authentification OAuth2 simulée (`Vollmacht::actingAs()`)

Si votre application utilise le serveur OAuth2 [Vollmacht](/docs/{version}/vollmacht) (`blitz-php/vollmacht`), vous n'avez pas besoin de générer de clés RSA ni d'émettre de véritables jetons JWT en base de données pour tester vos routes protégées par `'auth:vollmacht'`.

La méthode statique `BlitzPHP\Vollmacht\Vollmacht::actingAs()` simule immédiatement un utilisateur authentifié avec les scopes et le client de votre choix :

```php
Vollmacht::actingAs(
    OAuthenticatable $user,
    array $scopes = [],
    ?Client $client = null
): OAuthenticatable
```

En interne, `Vollmacht::actingAs()` :
1. Crée une instance de `BlitzPHP\Vollmacht\AccessToken` contenant `oauth_client_id`, `oauth_user_id` et `oauth_scopes`.
2. Attache ce jeton à l'utilisateur via `$user->withAccessToken($token)`.
3. Connecte l'utilisateur sur le garde Schild `'vollmacht'` via `auth('vollmacht')->login($user)`.

```php
<?php

use App\Entities\User;
use BlitzPHP\Vollmacht\Entities\Client;
use BlitzPHP\Vollmacht\Vollmacht;

use function Kahlan\expect;

describe('API protégée par Vollmacht', function () {
    it('autorise un utilisateur disposant du scope requis', function () {
        $user   = new User(['id' => 1, 'email' => 'alice@exemple.com']);
        $client = new Client(['id' => '9d4e8f12-0000-4000-8000-000000000001']);

        Vollmacht::actingAs($user, ['orders:read', 'orders:write'], $client);

        expect(auth('vollmacht')->loggedIn())->toBe(true);
        expect(auth('vollmacht')->user()->tokenCan('orders:write'))->toBe(true);
        expect(auth('vollmacht')->user()->tokenCant('admin:delete'))->toBe(true);
        expect(auth('vollmacht')->user()->currentAccessToken()->getAttribute('oauth_client_id'))
            ->toBe('9d4e8f12-0000-4000-8000-000000000001');
    });
});
```

> **Note**  
> `Vollmacht` ne fournit pas de méthode `actingAsClient()` pour les routes machine-à-machine protégées par `EnsureClientIsResourceOwner`. Pour tester ce flux, demandez un vrai jeton `client_credentials` sur `POST /oauth/token` dans un test d'intégration, ou utilisez `Double::instance()` / `allow()` sur `League\OAuth2\Server\ResourceServer`.

<a name="mockery-fakes-et-temps-blitz-spec"></a>
## Mockery, Fakes et voyage dans le temps (`blitz-php/spec`)

En plus des doublures natives de Kahlan, **`blitz-php/spec`** embarque **Mockery** (`mock()`, `spy()`, `MockeryBridge::swap()`, nettoyage automatique via `Mockery::close()` en `afterEach`), des **Fakes** légers (`fakeMail()`, `fakeEvents()`, `fakeCache()`) et un contrôle complet de l'horloge (`freezeTime()`, `travel()`, `travelBack()`).

### Mockery (`mock()`, `spy()` et `MockeryBridge::swap()`)

```php
<?php

use App\Contracts\PaymentGatewayInterface;
use BlitzPHP\Spec\Mocking\MockeryBridge;

describe('Paiement avec Mockery', function (): void {
    it('vérifie les appels et remplace un service du conteneur', function (): void {
        $gateway = mock(PaymentGatewayInterface::class);
        $gateway->shouldReceive('charge')->once()->with(1500)->andReturn(true);

        MockeryBridge::swap(PaymentGatewayInterface::class, $gateway);

        expect($gateway->charge(1500))->toBe(true);
        // Mockery::close() est exécuté automatiquement après chaque it()
    });
});
```

### Fakes (`fakeMail()`, `fakeEvents()`, `fakeCache()`)

```php
<?php

describe('Fakes intégrés', function (): void {
    it('espionne les événements et le cache sans effet de bord', function (): void {
        $events = fakeEvents();
        service('event')->emit('order.paid', null, ['id' => 42]);

        $events
            ->assertDispatched('order.paid')
            ->assertDispatchedTimes('order.paid', 1)
            ->assertNotDispatched('order.cancelled');

        $cache = fakeCache();
        $cache->set('invoice_42', true);
        $cache->assertHasValue('invoice_42', true);
    });
});
```

### Contrôle du temps (`freezeTime()`, `travel()`, `travelBack()`)

`freezeTime()` et `travel()` synchronisent automatiquement `BlitzPHP\Utilities\DateTime\Date::setTestNow()` (lorsqu'il est disponible) et restaurent l'horloge automatiquement après chaque test :

```php
<?php

use BlitzPHP\Spec\Time\TimeTraveler;

describe('Gestion du temps', function (): void {
    it('avance et gèle le temps librement', function (): void {
        freezeTime('2026-01-01 09:00:00');
        travel(5)->days();

        expect(TimeTraveler::now()->format('Y-m-d'))->toBe('2026-01-06');

        travelBack();
    });
});
```
