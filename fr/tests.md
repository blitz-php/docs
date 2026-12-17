---
title: Tests unitaire
---

<a name="introduction"></a>
## Introduction

Contrairement aux frameworks PHP qui reposent sur PHPUnit, BlitzPHP s'appuie sur son package officiel **`blitz-php/spec`**, propulsé par **Kahlan** (`^6.1`) et **Mockery** (`^1.6`), pour l'écriture et l'exécution des tests unitaires et fonctionnels. Il offre :

- Une syntaxe BDD expressive et légère (`describe`, `context`, `it`, `expect`, `withEach`).
- Une API fluide façon Laravel pour les tests fonctionnels : **HTTP** (`http()`, `actingAs()`), **Base de données** (`database()`), **Console / Klinge** (`cli()`) et **Navigateur réel** (`browse()`).
- L'intégration native de **Mockery** (`mock()`, `spy()`, nettoyage automatique après chaque test) et des **Fakes** (`fakeMail()`, `fakeEvents()`, `fakeCache()`), ainsi que le contrôle du temps (`freezeTime()`, `travel()`, `travelBack()`).
- Des utilitaires prêts à l'emploi dans `BlitzPHP\Spec` (`MockCache`, `MockMailAdapter`, `MockRequest`, `ReflectionHelper`, `CliOutputHelper`, `NativeHeadersStack`).

<a name="installation-et-configuration"></a>
## Installation et configuration

Pour installer le package officiel de tests dans une application ou un package BlitzPHP :

```bash
composer require --dev blitz-php/spec
```

Les scripts Composer suivants et les commandes [Klinge](/docs/{version}/klinge-commandes) (enregistrées automatiquement dès que `blitz-php/spec` est installé) permettent d'exécuter et de générer vos tests :

```bash
# Exécuter toute la suite de tests via Klinge ou Composer
php klinge test
composer test

# Exécuter les tests avec le rapport de couverture détaillé
php klinge test --coverage=3
composer test:cov

# Générer un nouveau fichier de test
php klinge make:test UserController
php klinge make:test OrderService --unit --with-each
```

Vous pouvez également invoquer directement le binaire `vendor/bin/spec` :

```bash
# Exécuter un fichier de spécification précis
vendor/bin/spec --spec=spec/Feature/UserController.spec.php

# Filtrer par motif dans les descriptions
vendor/bin/spec --grep="DatabaseManager"

# Afficher tous les détails et désactiver les couleurs (utile en CI)
vendor/bin/spec --reporter=verbose --no-colors
```

<a name="structure-des-dossiers"></a>
### Structure des dossiers

Par convention, les tests sont placés dans le répertoire `spec/` à la racine du projet et portent le suffixe `.spec.php` :

```text
spec/
├── bootstrap.php
├── support/
│   └── ...
├── Controllers/
│   └── ArticleController.spec.php
├── Models/
│   └── User.spec.php
└── Utils.spec.php
```

<a name="configuration-spec"></a>
### Configuration (`app/Config/spec.php`)

Plutôt que d'écrire une configuration Kahlan complète, vous pouvez publier le fichier de configuration dédié via Klinge :

```bash
php klinge config:publish spec
```

Cette commande génère `app/Config/spec.php`. Sans ce fichier, `blitz-php/spec` applique automatiquement les valeurs par défaut adaptées au projet.

<div class="overflow-auto">

Clé | Description | Défaut
--- | ----------- | ------
`paths` | Dossiers ou fichiers de spécifications analysés par défaut (`--spec`) | `['spec']`
`src` | Dossiers de code source surveillés (interception JIT et couverture `--coverage`) | `['app']` (ou `['src']` pour un composant)
`bootstrap` | Script chargé avant les tests (`null` pour désactiver) | `'spec/bootstrap.php'`
`suites` | Suites nommées utilisables avec `php klinge test --testsuite=` | `['unit' => 'spec/Unit', 'feature' => 'spec/Feature']`
`reporter` | Reporter par défaut (`dot`, `verbose`, `tree`, `bar`, `tap`) | `'dot'`
`fail_fast` | Interrompt l'exécution dès le premier échec (`--ff=1`) | `true`
`build` | Closure recevant `\Kahlan\Cli\Kahlan` pour des réglages avancés (filtres, reporters...) | `null`

</div>

Exemple d'`app/Config/spec.php` avec dossiers sources personnalisés et closure `build` :

```php
<?php

use Kahlan\Cli\Kahlan;
use Kahlan\Filter\Filters;

return [
    'src'       => ['app', 'domain'],
    'fail_fast' => false,
    'suites'    => [
        'unit'    => 'spec/Unit',
        'feature' => 'spec/Feature',
        'ddd'     => 'domain/Tests',
    ],
    'build' => static function (Kahlan $kahlan): void {
        Filters::apply($kahlan, 'namespaces', function ($next) use ($kahlan) {
            $kahlan->autoloader()->addPsr4('Domain\\', __DIR__ . '/../../domain');

            return $next();
        });
    },
];
```

> **Ordre de priorité**  
> `blitz-php/spec` résout la configuration dans cet ordre :  
> `--config` explicite > `kahlan-config.php` > `spec-config.php` > `app/Config/spec.php` > défauts intégrés.  
> Un `kahlan-config.php` à la racine reste donc prioritaire comme échappatoire (utile pour les composants sans dossier `app/`).

<a name="fichier-bootstrap"></a>
### Le fichier `spec/bootstrap.php`

Le fichier `spec/bootstrap.php` prépare l'environnement d'exécution des tests avant le lancement des spécifications. Il définit notamment :

- L'environnement `ENVIRONMENT` à `'testing'` et `BLITZ_DEBUG` à `true`.
- Les constantes de chemins nécessaires (`HOME_PATH`, `VENDOR_PATH`, `SYST_PATH`, `TEST_PATH`, `SUPPORT_PATH`, `APPLICATION_PATH`, `WEBROOT`, `BASE_URL`).
- Le démarrage du framework en mode test via `BlitzPHP\Initializer\Boot::test($paths, __FILE__)` : cette méthode charge automatiquement les fonctions mockées (`MockCommon.php`), les helpers, l'autoloader PSR-4, le conteneur de services et le gestionnaire d'exceptions.
- Le chargement des routes de l'application (`service('routes')->loadRoutes()`).

<a name="ecrire-des-specifications"></a>
## Écrire des spécifications BDD avec Kahlan

Une suite de tests Kahlan s'organise autour de trois fonctions principales :

- **`describe(string $description, Closure $closure)`** : regroupe un ensemble de scénarios liés à une classe, une méthode ou un composant.
- **`context(string $description, Closure $closure)`** : sous-bloc optionnel de `describe` pour préciser un cas particulier ou un état initial (ex. `"quand l'utilisateur est authentifié"`).
- **`it(string $description, Closure $closure)`** : définit un cas de test unitaire contenant une ou plusieurs assertions `expect()`.

> **Note**  
> Vous pouvez préfixer `describe`, `context` ou `it` par `x` (`xdescribe`, `xcontext`, `xit`) pour ignorer temporairement un bloc, ou par `f` (`fdescribe`, `fcontext`, `fit`) pour n'exécuter que ce bloc lors de la mise au point.

<a name="cycle-de-vie-des-tests"></a>
### Hooks de cycle de vie

Kahlan met à disposition quatre hooks pour préparer et nettoyer l'état de vos tests :

- `beforeAll(Closure $closure)` : exécuté une seule fois avant tous les tests du bloc `describe`/`context`.
- `afterAll(Closure $closure)` : exécuté une seule fois après tous les tests du bloc.
- `beforeEach(Closure $closure)` : exécuté avant chaque `it()` du bloc (et de ses sous-blocs).
- `afterEach(Closure $closure)` : exécuté après chaque `it()`.

```php
<?php

use BlitzPHP\Database\Utils;
use function Kahlan\expect;

describe('Database / Utils', function () {
    it('détecte les fonctions SQL', function () {
        expect(Utils::isSqlFunction('COUNT'))->toBe(true);
        expect(Utils::isSqlFunction('NOW'))->toBe(true);
        expect(Utils::isSqlFunction('RANDOM'))->toBe(false);
    });

    it('extrait un opérateur depuis une colonne', function () {
        expect(Utils::extractOperatorFromColumn('id >'))->toBe(['id', '>']);
        expect(Utils::extractOperatorFromColumn('age'))->toBe(['age', '=']);
    });

    it('convertit les valeurs scalaires', function () {
        expect(Utils::castValue('123'))->toBe(123);
        expect(Utils::castValue('123.45'))->toBe(123.45);
        expect(Utils::castValue('true'))->toBe(true);
    });
});
```

<a name="data-providers-witheach"></a>
### Data Providers (`withEach`)

`blitz-php/spec` inclut `withEach()`, `fwithEach()` et `xwithEach()` pour paramétrer vos spécifications à partir d'un tableau, d'un itérateur, d'un générateur ou d'une closure (avec prise en charge des arguments nommés PHP 8+) :

```php
<?php

describe('Validation de longueurs', function (): void {
    withEach([
        'chaîne vide'   => ['', 0],
        'chaîne simple' => ['BlitzPHP', 8],
        'chaîne UTF-8'  => ['éàù', 3],
    ])->it('calcule la longueur de', function (string $value, int $expected): void {
        expect(mb_strlen($value))->toBe($expected);
    });
});
```

<a name="assertions-expect"></a>
### Assertions (`expect`)

La fonction `expect($actual)` retourne un objet sur lequel vous enchaînez des *matchers* (ou leur négation via `->not`) :

<div class="overflow-auto">

| Matcher | Description |
|---------|-------------|
| `->toBe($expected)` | Égalité stricte (`===`). |
| `->toEqual($expected)` | Égalité faible (`==`). |
| `->toBeNull()` | Vérifie que la valeur est `null`. |
| `->toBeTruthy()` / `->toBeFalsy()` | Vérifie la véracité booléenne. |
| `->toBeAnInstanceOf($class)` | Vérifie l'instance d'une classe ou interface. |
| `->toContain($item)` | Vérifie la présence d'un élément dans un tableau ou une sous-chaîne. |
| `->toContainKey($key)` | Vérifie la présence d'une clé dans un tableau. |
| `->toHaveLength($length)` | Vérifie la taille d'un tableau, d'une chaîne ou d'un objet `Countable`. |
| `->toMatch($pattern)` | Vérifie qu'une chaîne correspond à une expression régulière. |
| `->toThrow($exception)` | Vérifie qu'une closure lève une exception (ex. `expect(fn () => ...)->toThrow(new InvalidArgumentException())`). |

</div>

<a name="doublures-de-test"></a>
### Doublures de test (`allow` et `Double`)

Kahlan intègre un puissant système de doublures capable d'intercepter aussi bien des fonctions globales que des méthodes d'instance ou statiques :

```php
<?php

use BlitzPHP\Database\Connection\MySQL;
use BlitzPHP\Database\Connection\SQLite;
use BlitzPHP\Database\DatabaseManager;
use Kahlan\Plugin\Double;

describe('Database / DatabaseManager', function () {
    beforeEach(function () {
        $this->manager = new DatabaseManager();

        // Interception de la fonction globale config()
        allow('config')->toBeCalled()->with('database')->andReturn([
            'default' => [
                'driver'   => 'mysql',
                'hostname' => 'localhost',
                'database' => 'test',
                'username' => 'root',
                'password' => '',
                'prefix'   => '',
            ],
            'test' => [
                'driver'   => 'sqlite',
                'database' => ':memory:',
                'prefix'   => '',
            ],
        ]);
    });

    it('établit la connexion par défaut', function () {
        $connection = $this->manager->connection();

        expect($connection)->toBeAnInstanceOf(MySQL::class);
    });

    it('change de connexion par défaut', function () {
        $this->manager->setDefaultConnection('test');

        expect($this->manager->getDefaultConnection())->toBe('test');
        expect($this->manager->connection())->toBeAnInstanceOf(SQLite::class);
    });
});
```

Pour créer un mock ou un stub d'une classe ou interface avec `Double::instance()` :

```php
use App\Services\PaymentGateway;
use Kahlan\Plugin\Double;

it('vérifie l\'appel à la passerelle de paiement', function () {
    $gateway = Double::instance(['extends' => PaymentGateway::class]);

    allow($gateway)->toReceive('charge')->andReturn(true);

    expect($gateway)->toReceive('charge')->with(1500)->once();

    $result = $gateway->charge(1500);
    expect($result)->toBe(true);
});
```

<a name="helpers-et-mocks-blitzphp"></a>
## Helpers et Mocks fournis par BlitzPHP

BlitzPHP embarque plusieurs classes utilitaires et implémentations simulées dans `BlitzPHP\Spec`.

<a name="reflectionhelper"></a>
### `ReflectionHelper`

La classe `BlitzPHP\Spec\ReflectionHelper` facilite l'accès aux méthodes et propriétés `private` ou `protected` d'un objet ou d'une classe sans modifier sa visibilité dans le code de production :

<div class="overflow-auto">

| Méthode | Signature | Description |
|---------|-----------|-------------|
| `getPrivateMethodInvoker` | `(object\|string $obj, string $method): Closure` | Retourne une closure permettant d'invoquer une méthode privée ou protégée avec ses arguments. |
| `getAccessibleRefProperty` | `(object\|string $obj, string $property): ReflectionProperty` | Retourne un objet `ReflectionProperty` déjà rendu accessible. |
| `setPrivateProperty` | `(object\|string $obj, string $property, mixed $value): void` | Modifie la valeur d'une propriété privée/protégée (instance ou statique). |
| `getPrivateProperty` | `(object\|string $obj, string $property): mixed` | Lit la valeur d'une propriété privée/protégée (instance ou statique). |

</div>

```php
use BlitzPHP\Spec\ReflectionHelper;

it('teste une méthode et une propriété protégées', function () {
    $service = new MyService();

    ReflectionHelper::setPrivateProperty($service, 'secretKey', 'test-123');
    expect(ReflectionHelper::getPrivateProperty($service, 'secretKey'))->toBe('test-123');

    $invoker = ReflectionHelper::getPrivateMethodInvoker($service, 'computeToken');
    expect($invoker('payload'))->toBeString();
});
```

<a name="mockcommon"></a>
### `MockCommon` (`is_cli()` et `is_online()`)

Lors du démarrage via `Boot::test()`, BlitzPHP charge `BlitzPHP\Spec\Mock` (`MockCommon.php`) **avant** les fonctions communes du framework. Ce fichier fournit des versions mockables de `is_cli()` et `is_online()` :

- `is_cli(?bool $newReturn = null): bool` — Retourne `true` par défaut sous Kahlan. Passez `is_cli(false)` pour simuler un contexte HTTP web, puis restaurez `is_cli(true)` dans `afterEach()`.
- `is_online(?bool $newReturn = null): bool` — Retourne `false` par défaut. Passez `is_online(true)` pour simuler un serveur en ligne.

```php
describe('Comportement web vs CLI', function () {
    afterEach(function () {
        is_cli(true);
        is_online(false);
    });

    it('détecte un contexte web simulé', function () {
        is_cli(false);

        expect(is_cli())->toBe(false);
    });
});
```

<a name="mockcache"></a>
### `MockCache`

`BlitzPHP\Spec\Mock\MockCache` étend `BaseHandler` et implémente `BlitzPHP\Contracts\Cache\CacheInterface`. Il stocke toutes les entrées en mémoire vive et expose des méthodes d'assertion et de contrôle :

- Toutes les opérations standards du cache : `get()`, `set()`, `delete()`, `deleteMatching()`, `increment()`, `decrement()`, `clear()`, `clearGroup()`, `info()`, `getMetaData()`.
- `bypass(bool $bypass = true): self` : vide le cache et force tous les appels `set()` à échouer (`false`) afin de simuler un cache désactivé ou indisponible.
- Assertions intégrées :
  - `assertHas(string $key): void`
  - `assertHasValue(string $key, mixed $value = null): void`
  - `assertMissing(string $key): void`

```php
use BlitzPHP\Spec\Mock\MockCache;

it('met en cache le résultat du calcul', function () {
    $cache = new MockCache(['prefix' => 'test_']);

    $cache->set('user_1', ['name' => 'Alice'], 60);

    $cache->assertHas('user_1');
    $cache->assertHasValue('user_1', ['name' => 'Alice']);

    $cache->delete('user_1');
    $cache->assertMissing('user_1');
});
```

<a name="mockmailadapter"></a>
### `MockMailAdapter`

`BlitzPHP\Spec\Mock\MockMailAdapter` étend `BlitzPHP\Mail\Adapters\AbstractAdapter` et implémente l'ensemble des méthodes fluides d'envoi d'e-mails (`from()`, `to()`, `cc()`, `bcc()`, `subject()`, `message()`, `html()`, `text()`, `attach()`, `attachBinary()`, etc.) sans effectuer de connexion réseau. Sa méthode `send()` retourne systématiquement `true`.

<a name="mockrequest"></a>
### `MockRequest`

`BlitzPHP\Spec\Mock\MockRequest` étend `BlitzPHP\Http\Request` et permet de disposer d'une instance dédiée aux tests HTTP sans altérer le comportement de production.

<a name="clioutputhelper"></a>
### `CliOutputHelper`

La classe `BlitzPHP\Spec\CliOutputHelper` intercepte les flux `\STDOUT` et `\STDERR` à l'aide d'un filtre de flux PHP (`StreamInterceptor`) afin de capturer tout ce qui est affiché en console :

- `CliOutputHelper::setUpBeforeClass()` : enregistre et attache le filtre d'interception à `\STDOUT` et `\STDERR`.
- `CliOutputHelper::setUp()` : démarre la mise en tampon (`ob_start()`) et réinitialise le buffer.
- `CliOutputHelper::tearDown()` : nettoie le tampon courant (`ob_end_clean()`).
- `CliOutputHelper::tearDownAfterClass()` : nettoie le dossier temporaire utilisé.
- `CliOutputHelper::buffer()` : retourne la sortie capturée.

<a name="nativeheadersstack"></a>
### `NativeHeadersStack`

`BlitzPHP\Spec\Utilities\NativeHeadersStack` permet de simuler l'envoi d'en-têtes HTTP natifs PHP dans les tests sans déclencher d'erreur `"headers already sent"` en CLI :

- `NativeHeadersStack::reset()` : réinitialise `$headersSent = false` et `$headers = []` (à appeler dans `beforeEach()`).
- `NativeHeadersStack::push(string $header)` : ajoute un en-tête à la pile (ex. `'Content-Type: application/json'`).
- `NativeHeadersStack::has(string $header): bool` : vérifie qu'un en-tête exact a été enregistré.

<a name="tests-http-et-controleurs"></a>
## Tester les requêtes HTTP et les contrôleurs

Pour tester un contrôleur (classique ou [contrôleur REST](/docs/{version}/rest)), vous pouvez fabriquer une requête avec `BlitzPHP\Http\ServerRequestFactory` (ou `MockRequest`), initialiser le contrôleur via le helper `controller()` puis inspecter l'objet `ResponseInterface` retourné :

```php
<?php

use App\Controllers\Api\PhotoController;
use BlitzPHP\Http\Response;
use BlitzPHP\Http\ServerRequestFactory;
use BlitzPHP\Spec\Utilities\NativeHeadersStack;

describe('Controllers / PhotoController', function () {
    beforeEach(function () {
        NativeHeadersStack::reset();
        is_cli(false);
    });

    afterEach(function () {
        is_cli(true);
    });

    it('retourne la liste des photos en JSON avec un statut 200', function () {
        $factory = new ServerRequestFactory();
        $request = $factory->createServerRequest('GET', '/photos')
            ->withHeader('Accept', 'application/json');

        $response   = new Response();
        $controller = controller(PhotoController::class, $request, $response);

        $result = $controller->_remap('index');

        expect($result->getStatusCode())->toBe(200);
        expect($result->getHeaderLine('Content-Type'))->toContain('application/json');

        $payload = json_decode((string) $result->getBody(), true);
        expect($payload['status'])->toBe(true);
    });
});
```

Pour tester le routage d'une URL vers le bon contrôleur et la bonne méthode :

```php
use BlitzPHP\Http\ServerRequestFactory;
use BlitzPHP\Router\Router;

it('résout correctement les routes RESTful', function () {
    $routes = service('routes');
    $routes->resetRoutes();
    $routes->resource('photos', ['only' => ['index', 'show']]);

    $request = (new ServerRequestFactory())->createServerRequest('GET', '/photos/42');
    $router  = new Router($routes, $request);

    $controller = $router->handle('/photos/42');

    expect($controller)->toContain('PhotosController');
    expect($router->methodName())->toBe('show');
    expect($router->params())->toBe(['42']);
});
```

<a name="tests-commandes-klinge"></a>
## Tester les commandes Klinge

Pour tester une commande console [Klinge](/docs/{version}/klinge), combinez `CliOutputHelper` avec la fonction globale `command(string $command)` ou directement avec le service `BlitzPHP\Cli\Console\Console` :

```php
<?php

use BlitzPHP\Spec\CliOutputHelper;

describe('CLI / Commandes Klinge', function () {
    beforeAll(function () {
        CliOutputHelper::setUpBeforeClass();
    });

    beforeEach(function () {
        CliOutputHelper::setUp();
    });

    afterEach(function () {
        CliOutputHelper::tearDown();
    });

    afterAll(function () {
        CliOutputHelper::tearDownAfterClass();
    });

    it('exécute la commande about et capture la sortie', function () {
        command('about --no-header');

        $output = CliOutputHelper::buffer();

        expect($output)->toContain('BlitzPHP');
    });
});
```

> **Note**  
> Si vous souhaitez exécuter une commande sans capturer les flux `\STDOUT`/`\STDERR`, vous pouvez également utiliser `service(\BlitzPHP\Cli\Console\Console::class)->callSilent('ma:commande', $arguments, $options)` ou `callRawSilent('ma:commande arg1 --opt')`.

<a name="couverture-de-code"></a>
## Couverture de code

La mesure de couverture de code nécessite l'extension PHP **Xdebug** (avec `XDEBUG_MODE=coverage`) ou l'exécutable **phpdbg**.

```bash
# Via le script Composer (niveau de verbosité 3 + export Clover XML)
composer test:cov

# Ou directement avec blitz-php/spec / Klinge
php klinge test --coverage=3 --reporter=verbose --clover=scrutinizer.xml
XDEBUG_MODE=coverage vendor/bin/spec --coverage=3 --reporter=verbose --clover=scrutinizer.xml

# Avec phpdbg
phpdbg -qrr vendor/bin/spec --coverage=4
```

Les niveaux de `--coverage` vont de `1` (résumé global par projet) à `4` (détail ligne par ligne des portions non couvertes).

Vous pouvez exclure explicitement des blocs de code non testables ou dépendants d'un environnement spécifique à l'aide des annotations standards reconnues par Kahlan :

- `@codeCoverageIgnore` dans un bloc DocBlock de classe ou de méthode.
- `// @codeCoverageIgnoreStart` et `// @codeCoverageIgnoreEnd` autour d'un bloc d'instructions.
