---
title: Test HTTP
---

<a name="introduction"></a>
## Introduction

Tester la couche HTTP d'une application BlitzPHP consiste à vérifier le comportement de vos routes, de vos middlewares PSR-15, de vos contrôleurs, de la validation des entrées, des sessions/cookies et des réponses retournées (HTML, JSON, XML, redirections ou téléchargements).

En environnement de test (`Boot::test()`), BlitzPHP et **`blitz-php/spec`** fournissent des implémentations PSR-7 complètes (`BlitzPHP\Http\Request`, `BlitzPHP\Http\Response`, `BlitzPHP\Http\ServerRequestFactory`), un client fluide **`http()`** / **`actingAs()`** façon Laravel avec assertions sur `TestResponse`, ainsi que des utilitaires dédiés (`MockRequest`, `NativeHeadersStack`, `is_cli()`) pour exécuter vos tests HTTP directement en mémoire, sans serveur web.

<a name="client-http-fluide-blitzphp-spec"></a>
## Tester vos routes et contrôleurs avec `http()` et `actingAs()`

`blitz-php/spec` expose les helpers globaux `http()` et `actingAs()` pour simuler des requêtes HTTP complètes contre le `Dispatcher` de votre application (routage, middlewares, contrôleur et réponse) et enchaîner des assertions fluides sur `TestResponse` :

```php
<?php

use App\Entities\User;

describe('API / Articles', function (): void {
    it('liste les articles publiés en JSON', function (): void {
        http()
            ->getJson('/api/articles', ['page' => 1])
            ->assertOk()
            ->assertHeaderContains('Content-Type', 'application/json')
            ->assertJson(['status' => true])
            ->assertJsonStructure(['status', 'data' => ['*' => ['id', 'title']]]);
    });

    it('permet à un utilisateur authentifié de créer un article', function (): void {
        $user = new User(['id' => 1, 'email' => 'alice@example.com']);

        actingAs($user)
            ->postJson('/api/articles', ['title' => 'Nouveau', 'body' => 'Contenu'])
            ->assertCreated()
            ->assertJsonPath('data.title', 'Nouveau');
    });

    it('supporte aussi les matchers Kahlan dédiés', function (): void {
        $response = http()->get('/ancien-chemin');

        expect($response)->toHaveStatus(302);
        expect($response)->toRedirectTo('/nouveau-chemin');
    });
});
```

### Méthodes principales de `HttpTestClient`

<div class="overflow-auto">

| Méthode | Description |
|---------|-------------|
| `get()`, `post()`, `put()`, `patch()`, `delete()`, `options()`, `head()` | Envoie une requête HTTP standard vers l'URI cible. |
| `getJson()`, `postJson()`, `putJson()`, `patchJson()`, `deleteJson()` | Envoie une requête avec `Accept: application/json`, `Content-Type: application/json` et corps encodé JSON. |
| `actingAs(object $user, ?string $guard = null)` | Authentifie l'utilisateur via `auth($guard)->login($user)` (ou en session / attribut `user`). |
| `withoutMiddleware(array\|string\|null $mw = null)` | Marque les middlewares à contourner via l'attribut de requête `_without_middleware`. |
| `withHeader()`, `withHeaders()`, `flushHeaders()` | Ajoute ou réinitialise les en-têtes HTTP par défaut. |
| `withToken()`, `withBasicAuth()` | Ajoute l'en-tête `Authorization` (`Bearer` ou `Basic`). |
| `withCookie()`, `withCookies()`, `withSession()`, `withQuery()` | Pré-remplit les cookies, la session ou les paramètres GET. |
| `followingRedirects(int $max = 5)` | Suit automatiquement les redirections `3xx`. |

</div>

### Assertions disponibles sur `TestResponse`

- **Statuts** : `assertStatus($code)`, `assertOk()`, `assertCreated()`, `assertAccepted()`, `assertNoContent()`, `assertRedirect(?$uri)`, `assertRedirectToRoute($name, $params)`, `assertBadRequest()`, `assertUnauthorized()`, `assertForbidden()`, `assertNotFound()`, `assertUnprocessable()`, `assertSuccessful()`, `assertClientError()`, `assertServerError()`.
- **En-têtes, cookies & téléchargements** : `assertHeader($name, ?$val)`, `assertHeaderContains($name, $needle)`, `assertHeaderMissing($name)`, `assertCookie($name, ?$val)`, `assertCookieMissing($name)`, `assertDownload(?$filename)`.
- **Contenu & JSON** : `assertSee()`, `assertDontSee()`, `assertSeeInOrder()`, `assertExactContent()`, `assertJson(?$subset)`, `assertExactJson()`, `assertJsonPath($path, $expected)`, `assertJsonStructure()`, `assertJsonCount()`, `assertJsonMissing()`.
- **Session & debug** : `assertSessionHas($key, ?$val)`, `assertSessionMissing($key)`, `assertSessionHasErrors($keys)`, `assertSessionHasNoErrors()`, `dump()`, `dumpHeaders()`.
- **Matchers Kahlan enregistrés** : `toHaveStatus($code)`, `toBeJson()`, `toHaveHeader($name, ?$val)`, `toRedirectTo(?$uri)`, `toContainJson($subset)`, `toHaveJsonPath($path, $expected)`.

<a name="preparation-environnement-http"></a>
## Préparer un test HTTP bas niveau avec Kahlan

Lors de l'exécution sous Kahlan, `is_cli()` retourne `true` par défaut. Pour tester du code qui distingue les requêtes web de la ligne de commande, ainsi que pour éviter les erreurs liées à la pile d'en-têtes natifs PHP, réinitialisez `NativeHeadersStack` et basculez `is_cli()` dans vos hooks `beforeEach()` et `afterEach()` :

```php
<?php

use BlitzPHP\Spec\Utilities\NativeHeadersStack;

describe('Tests HTTP', function (): void {
    beforeEach(function (): void {
        NativeHeadersStack::reset();
        is_cli(false);
    });

    afterEach(function (): void {
        is_cli(true);
    });

    // Vos spécifications HTTP...
});
```

> **Note**  
> `NativeHeadersStack::reset()` remet à zéro `NativeHeadersStack::$headersSent = false` et `NativeHeadersStack::$headers = []`. Vous pouvez ainsi vérifier avec `NativeHeadersStack::has('Content-Type: application/json')` qu'un en-tête a bien été empilé sans déclencher d'erreur `"headers already sent"`.

<a name="construire-des-requetes"></a>
## Construire des requêtes (`ServerRequestFactory`, `Request` et `MockRequest`)

<a name="instancier-request-directement"></a>
### Instanciation directe de `Request` ou `MockRequest`

La classe `BlitzPHP\Http\Request` (ainsi que `BlitzPHP\Spec\Mock\MockRequest` qui en hérite) accepte un tableau d'options dans son constructeur pour simuler immédiatement les données POST, GET, cookies, fichiers ou variables serveur :

```php
<?php

use BlitzPHP\Http\Request;
use BlitzPHP\Spec\Mock\MockRequest;

use function Kahlan\expect;

describe('Http / Request', function (): void {
    it('lit les paramètres POST, GET et cookies', function (): void {
        $request = new Request([
            'query'   => ['page' => '2', 'sort' => 'asc'],
            'post'    => ['title' => 'Nouvel article', 'user' => ['name' => 'Alice']],
            'cookies' => ['theme' => 'dark'],
        ]);

        expect($request->query('page'))->toBe('2');
        expect($request->post('title'))->toBe('Nouvel article');
        expect($request->input('user.name'))->toBe('Alice');
        expect($request->cookie('theme'))->toBe('dark');
        expect($request->only('title', 'user'))->toHaveLength(2);
    });

    it('détecte les en-têtes et le jeton Bearer', function (): void {
        $request = (new MockRequest())
            ->withEnv('HTTP_AUTHORIZATION', 'Bearer secret-token-123')
            ->withEnv('HTTP_ACCEPT', 'application/json')
            ->withEnv('CONTENT_TYPE', 'application/json');

        expect($request->bearerToken())->toBe('secret-token-123');
        expect($request->isJson())->toBeTruthy();
        expect($request->wantsJson())->toBeTruthy();
        expect($request->acceptsJson())->toBeTruthy();
    });
});
```

Pour simuler une requête AJAX ou vérifier la négociation de contenu :

```php
$request = (new Request())
    ->withEnv('HTTP_X_REQUESTED_WITH', 'XMLHttpRequest')
    ->withEnv('HTTP_ACCEPT', 'application/json');

expect($request->ajax())->toBeTruthy();
expect($request->expectsJson())->toBeTruthy();
```

<a name="utiliser-serverrequestfactory"></a>
### Utiliser `ServerRequestFactory`

`BlitzPHP\Http\ServerRequestFactory` implémente `Psr\Http\Message\ServerRequestFactoryInterface` et offre deux méthodes complémentaires :

1. **`createServerRequest(string $method, string|UriInterface $uri, array $serverParams = [])`** : crée une requête PSR-7 brute avec méthode et URI explicites.
2. **`ServerRequestFactory::fromGlobals(?array $server, ?array $query, ?array $parsedBody, ?array $cookies, ?array $files)`** : simule une requête complète issue des superglobales PHP sans polluer `$_SERVER`, `$_GET`, `$_POST`, `$_COOKIE` ni `$_FILES`.

```php
<?php

use BlitzPHP\Http\ServerRequestFactory;

use function Kahlan\expect;

it('crée une requête GET via createServerRequest', function (): void {
    $factory = new ServerRequestFactory();
    $request = $factory->createServerRequest('GET', 'https://example.com/articles?page=3', [
        'REMOTE_ADDR' => '127.0.0.1',
    ]);

    expect($request->getMethod())->toBe('GET');
    expect($request->getPath())->toBe('/articles');
    expect($request->getRequestTarget())->toBe('/articles?page=3');
});

it('simule une requête PUT encodée en formulaire via fromGlobals', function (): void {
    $request = ServerRequestFactory::fromGlobals(
        server: [
            'REQUEST_METHOD' => 'PUT',
            'REQUEST_URI'    => '/articles/42',
            'CONTENT_TYPE'   => 'application/x-www-form-urlencoded; charset=UTF-8',
            'BLITZPHP_INPUT' => 'title=Titre+modifie&published=1',
        ],
        cookies: ['session' => 'xyz'],
    );

    expect($request->getMethod())->toBe('PUT');
    expect($request->getData('title'))->toBe('Titre modifie');
    expect($request->getCookie('session'))->toBe('xyz');
});
```

> **Note**  
> La clé serveur `BLITZPHP_INPUT` permet d'injecter facilement le corps brut d'une requête (`PUT`, `PATCH`, `DELETE` ou JSON) sans passer par le flux `php://input`. Vous pouvez également simuler la surcharge de méthode HTTP via `_method` dans `$parsedBody` ou l'en-tête `X-Http-Method-Override`.

<a name="tester-les-reponses"></a>
## Tester les réponses (`Response`)

La classe `BlitzPHP\Http\Response` est immuable conformément à PSR-7 : toutes les méthodes `with*` ainsi que les aides du trait `ResponseTrait` (`json()`, `xml()`, `view()`, `redirect()`, `cookie()`, `download()`, `noCache()`) retournent une nouvelle instance.

```php
<?php

use BlitzPHP\Http\Response;
use BlitzPHP\Session\Cookie\Cookie;

use function Kahlan\expect;

describe('Http / Response', function (): void {
    it('construit une réponse JSON avec le bon code HTTP', function (): void {
        $response = (new Response())->json([
            'status' => true,
            'data'   => ['id' => 1, 'name' => 'BlitzPHP'],
        ], 201);

        expect($response->getStatusCode())->toBe(201);
        expect($response->getHeaderLine('Content-Type'))->toContain('application/json');

        $payload = json_decode($response->content(), true);
        expect($payload['data']['name'])->toBe('BlitzPHP');
    });

    it('génère une redirection et des cookies', function (): void {
        $response = (new Response())
            ->cookie(new Cookie('remember', 'token-abc'))
            ->redirect('/dashboard');

        expect($response->getStatusCode())->toBe(302);
        expect($response->getHeaderLine('Location'))->toBe('/dashboard');
        expect($response->hasCookie('remember', 'token-abc'))->toBeTruthy();
    });

    it('rend une vue avec des données et un statut personnalisé', function (): void {
        $response = (new Response())->view('simple', ['testString' => 'Bonjour'], 201);

        expect($response->status())->toBe(201);
        expect($response->content())->toContain('Bonjour');
    });

    it('configure les en-têtes de téléchargement en flux', function (): void {
        $response = (new Response())->streamDownload('contenu csv', 'export.csv');

        expect($response->getHeaderLine('Content-Disposition'))
            ->toBe('attachment; filename="export.csv"');
        expect($response->content())->toBe('contenu csv');
    });
});
```

<a name="tester-le-routage"></a>
## Tester le routage (`Router` et `RouteCollection`)

Pour vérifier qu'une URI et une méthode HTTP correspondent au bon contrôleur, à la bonne action, aux bons paramètres et aux middlewares attendus, utilisez `single_service('routes')` et `single_service('router', $collection, $request)` :

```php
<?php

use BlitzPHP\Enums\Method;
use BlitzPHP\Exceptions\PageNotFoundException;
use BlitzPHP\Http\ServerRequestFactory;

use function Kahlan\expect;

describe('Routage', function (): void {
    beforeEach(function (): void {
        $this->collection = single_service('routes');
        $this->collection->resetRoutes();
        $this->collection->get('articles', 'App\Controllers\ArticleController::index');
        $this->collection->get('articles/(:num)', 'App\Controllers\ArticleController::show/$1');
        $this->collection->group('api', ['middleware' => 'api-auth'], static function ($routes): void {
            $routes->resource('photos', ['controller' => 'App\Controllers\Api\PhotoController']);
        });
    });

    it('résout une route paramétrée avec ses arguments', function (): void {
        $request = (new ServerRequestFactory())->createServerRequest('GET', '/articles/42');
        $router  = single_service('router', $this->collection, $request);

        $router->handle('articles/42');

        expect($router->controllerName())->toBe('App\Controllers\ArticleController');
        expect($router->methodName())->toBe('show');
        expect($router->params())->toBe(['42']);
    });

    it('résout une ressource groupée et ses middlewares', function (): void {
        $request = (new ServerRequestFactory())->createServerRequest('GET', '/api/photos');
        $router  = single_service('router', $this->collection, $request);

        $router->handle('api/photos');

        expect($router->controllerName())->toBe('App\Controllers\Api\PhotoController');
        expect($router->methodName())->toBe('index');
        expect($router->getMiddlewares())->toBe(['api-auth']);
    });

    it('lève PageNotFoundException sur une route inexistante', function (): void {
        $request = (new ServerRequestFactory())->createServerRequest('GET', '/introuvable');
        $router  = single_service('router', $this->collection, $request);

        expect(function () use ($router): void {
            $router->handle('introuvable');
        })->toThrow(new PageNotFoundException("Impossible de trouver une route pour 'GET: introuvable'."));
    });
});
```

Pour tester les routes déjà définies dans `app/Config/routes.php`, chargez-les avec `$this->collection->loadRoutes()` au lieu de `resetRoutes()`.

<a name="tester-les-middlewares"></a>
## Tester les middlewares (`MiddlewareQueue` et `MiddlewareRunner`)

Les middlewares BlitzPHP respectent le standard **PSR-15** (`Psr\Http\Server\MiddlewareInterface`). Vous pouvez les tester de deux manières : isolément via `process($request, $handler)`, ou en chaîne via `BlitzPHP\Http\MiddlewareQueue` et `BlitzPHP\Http\MiddlewareRunner`.

<a name="test-unitaire-d-un-middleware"></a>
### Test unitaire d'un middleware PSR-15

Fournissez une implémentation minimale de `Psr\Http\Server\RequestHandlerInterface` qui simule le contrôleur ou le middleware suivant :

```php
<?php

use BlitzPHP\Http\Response;
use BlitzPHP\Http\ServerRequestFactory;
use BlitzPHP\Middlewares\Cors;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\RequestHandlerInterface;

use function Kahlan\expect;

describe('Middleware / Cors', function (): void {
    it('ajoute les en-têtes CORS sur une requête valide', function (): void {
        $request = ServerRequestFactory::fromGlobals([
            'REQUEST_URI' => '/api/ping',
            'HTTP_ORIGIN' => 'http://localhost',
        ]);

        $handler = new class () implements RequestHandlerInterface {
            public function handle(ServerRequestInterface $request): ResponseInterface
            {
                return (new Response())->json(['pong' => true]);
            }
        };

        $middleware = new Cors([
            'allowedOrigins'      => ['http://localhost'],
            'supportsCredentials' => true,
        ]);

        $response = $middleware->process($request, $handler);

        expect($response->getStatusCode())->toBe(200);
        expect($response->getHeaderLine('Access-Control-Allow-Origin'))->toBe('http://localhost');
        expect($response->getHeaderLine('Access-Control-Allow-Credentials'))->toBe('true');
    });

    it('répond 204 aux requêtes preflight OPTIONS', function (): void {
        $request = ServerRequestFactory::fromGlobals([
            'REQUEST_METHOD'                 => 'OPTIONS',
            'REQUEST_URI'                    => '/api/ping',
            'HTTP_ORIGIN'                    => 'http://localhost',
            'Access-Control-Request-Method'  => 'POST',
            'Access-Control-Request-Headers' => 'Authorization, Content-Type',
        ]);

        $handler = new class () implements RequestHandlerInterface {
            public function handle(ServerRequestInterface $request): ResponseInterface
            {
                return new Response();
            }
        };

        $response = (new Cors(['allowedOrigins' => ['*'], 'allowedHeaders' => ['*']]))
            ->process($request, $handler);

        expect($response->getStatusCode())->toBe(204);
        expect($response->getHeaderLine('Access-Control-Allow-Headers'))->toBe('Authorization, Content-Type');
    });
});
```

<a name="tester-une-file-middleware"></a>
### Tester l'enchaînement avec `MiddlewareQueue` et `MiddlewareRunner`

```php
<?php

use BlitzPHP\Http\MiddlewareQueue;
use BlitzPHP\Http\MiddlewareRunner;
use BlitzPHP\Http\Response;

use function Kahlan\expect;

it('exécute la file de middlewares dans l\'ordre attendu', function (): void {
    $log   = [];
    $queue = new MiddlewareQueue(service('container'), [], service('request'), new Response());

    $first = function ($request, $handler) use (&$log) {
        $log[] = 'first';

        return $handler->handle($request);
    };

    $second = function ($request, $handler) use (&$log) {
        $log[] = 'second';

        return $handler->handle($request);
    };

    $queue->groups(['api' => [$second]])->add($first)->add('api');

    $response = (new MiddlewareRunner())->run($queue, service('request'));

    expect($response)->toBeAnInstanceOf(Response::class);
    expect($log)->toBe(['first', 'second']);
});
```

<a name="tester-les-controleurs-et-apis"></a>
## Tester les contrôleurs et APIs JSON / REST

<a name="tester-un-controleur-avec-helper"></a>
### Initialiser un contrôleur avec `controller()`

La fonction globale `controller(string $class, ?ServerRequestInterface $request = null, ?ResponseInterface $response = null)` résout le contrôleur via le [conteneur de dépendances](/docs/{version}/conteneur) et appelle automatiquement sa méthode `initialize($request, $response, $logger)`.

```php
<?php

use App\Controllers\ArticleController;
use BlitzPHP\Http\Response;
use BlitzPHP\Http\ServerRequestFactory;
use BlitzPHP\Spec\Utilities\NativeHeadersStack;

use function Kahlan\expect;

describe('Controllers / ArticleController', function (): void {
    beforeEach(function (): void {
        NativeHeadersStack::reset();
        is_cli(false);
    });

    afterEach(function (): void {
        is_cli(true);
    });

    it('affiche la page de création d\'article', function (): void {
        $request    = (new ServerRequestFactory())->createServerRequest('GET', '/articles/create');
        $response   = new Response();
        $controller = controller(ArticleController::class, $request, $response);

        $result = $controller->create();

        expect($result)->toBeAnInstanceOf(Response::class);
        expect($result->getStatusCode())->toBe(200);
    });
});
```

<a name="tester-un-restcontroller"></a>
### Tester un contrôleur API (`RestController` / `ResourceController`)

Pour les contrôleurs héritant de `BlitzPHP\Controllers\RestController` ou `BlitzPHP\Controllers\ResourceController`, invoquez `_remap($method, $params)` afin de traverser exactement le même cycle que le routeur (hooks `before()` / `after()`, `validateRequest()`, formatage JSON automatique et gestion centralisée des exceptions `ValidationException` / `Throwable`) :

```php
<?php

use App\Controllers\Api\PhotoController;
use BlitzPHP\Contracts\Http\StatusCode;
use BlitzPHP\Http\Response;
use BlitzPHP\Http\ServerRequestFactory;
use BlitzPHP\Spec\Utilities\NativeHeadersStack;

use function Kahlan\expect;

describe('Controllers / Api / PhotoController', function (): void {
    beforeEach(function (): void {
        NativeHeadersStack::reset();
        is_cli(false);
    });

    afterEach(function (): void {
        is_cli(true);
    });

    it('retourne la liste des photos en JSON avec un statut 200', function (): void {
        $request = (new ServerRequestFactory())
            ->createServerRequest('GET', '/api/photos')
            ->withHeader('Accept', 'application/json');

        $controller = controller(PhotoController::class, $request, new Response());
        $result     = $controller->_remap('index');

        expect($result->getStatusCode())->toBe(StatusCode::OK);
        expect($result->getHeaderLine('Content-Type'))->toContain('application/json');

        $payload = json_decode((string) $result->getBody(), true);
        expect($payload['status'])->toBe(true);
    });

    it('rejette les requêtes non AJAX si ajax_only est activé', function (): void {
        config()->set('rest.ajax_only', true);

        $request    = (new ServerRequestFactory())->createServerRequest('GET', '/api/photos');
        $controller = controller(PhotoController::class, $request, new Response());
        $result     = $controller->_remap('index');

        config()->set('rest.ajax_only', false);

        expect($result->getStatusCode())->toBe(StatusCode::NOT_ACCEPTABLE);
    });
});
```

<a name="tester-le-cycle-complet-avec-dispatcher"></a>
### Tester le cycle complet avec `Dispatcher`

Lorsque vous souhaitez tester de bout en bout la chaîne **Routage → Middlewares → Contrôleur → Réponse**, utilisez `BlitzPHP\Router\Dispatcher` avec `$returnResponse = true` :

```php
<?php

use BlitzPHP\Http\ServerRequestFactory;
use BlitzPHP\Router\Dispatcher;

use function Kahlan\expect;

it('dispatche une requête complète et retourne la réponse sans l\'émettre', function (): void {
    $request = ServerRequestFactory::fromGlobals([
        'REQUEST_METHOD' => 'GET',
        'REQUEST_URI'    => '/api/health',
        'HTTP_ACCEPT'    => 'application/json',
    ]);

    /** @var Dispatcher $dispatcher */
    $dispatcher = service('container')->make(Dispatcher::class);
    $dispatcher->setRequest($request);

    $response = $dispatcher->run(returnResponse: true);

    expect($response->getStatusCode())->toBe(200);
    expect($response->getHeaderLine('Content-Type'))->toContain('application/json');
});
```

<a name="tester-validation-sessions-cookies-uploads"></a>
## Tester la validation, les sessions, cookies et uploads

<a name="tester-la-validation"></a>
### Validation des données entrantes

La méthode `$request->validate()` retourne une instance de `Dimtrovich\Validation\ValidatedInput` lorsque les données sont valides, ou lève une `BlitzPHP\Exceptions\ValidationException` dans le cas contraire :

```php
<?php

use BlitzPHP\Exceptions\ValidationException;
use BlitzPHP\Http\Request;
use Dimtrovich\Validation\ValidatedInput;

use function Kahlan\expect;

describe('Validation de requête', function (): void {
    it('valide des données valides et retourne un ValidatedInput', function (): void {
        $request = new Request([
            'post' => [
                'user' => ['email' => 'alice@example.com'],
            ],
        ]);

        $validated = $request->validate([
            'user.email' => 'required|email',
        ]);

        expect($validated)->toBeAnInstanceOf(ValidatedInput::class);
        expect($validated['user']['email'])->toBe('alice@example.com');
    });

    it('lève une ValidationException si une règle échoue', function (): void {
        $request = new Request([
            'post' => ['email' => 'adresse-invalide'],
        ]);

        expect(fn (): ValidatedInput => $request->validate(['email' => 'required|email']))
            ->toThrow(new ValidationException());
    });
});
```

<a name="tester-sessions-et-flash"></a>
### Sessions et données flash (`old()`)

Pour tester un contrôleur ou une requête manipulant la session et les anciennes saisies (`old()`, `flash()`, `flashOnly()`, `flashExcept()`), associez le service `session()` à votre instance de `Request` :

```php
<?php

use BlitzPHP\Http\Request;

use function Kahlan\expect;

describe('Session et données flash', function (): void {
    beforeEach(function (): void {
        $this->session = session();
        $this->request = new Request(['post' => ['name' => 'Alice', 'password' => 'secret']]);
        $this->request->setSession($this->session);
    });

    afterEach(function (): void {
        $this->request->flush();
    });

    it('flashe uniquement les champs non sensibles', function (): void {
        $this->request->flashExcept('password');

        expect($this->request->old('name'))->toBe('Alice');
        expect($this->request->old('password'))->toBeNull();
    });
});
```

<a name="tester-les-uploads"></a>
### Envois de fichiers (uploads)

Vous pouvez simuler des fichiers téléchargés soit en construisant directement un `BlitzPHP\Filesystem\Files\UploadedFile` passé à `Request`, soit en passant un tableau structuré comme `$_FILES` à `ServerRequestFactory::fromGlobals()` :

```php
<?php

use BlitzPHP\Filesystem\Files\UploadedFile;
use BlitzPHP\Http\Request;
use BlitzPHP\Http\ServerRequestFactory;
use Psr\Http\Message\UploadedFileInterface;

use function Kahlan\expect;

describe('Uploads de fichiers', function (): void {
    it('détecte un UploadedFile injecté dans Request', function (): void {
        $tmpFile = tempnam(sys_get_temp_dir(), 'blitz_upload_');
        file_put_contents($tmpFile, 'contenu test');

        $uploaded = new UploadedFile($tmpFile, filesize($tmpFile), UPLOAD_ERR_OK, 'rapport.pdf', 'application/pdf');
        $request  = new Request(['files' => ['document' => $uploaded]]);

        expect($request->hasFile('document'))->toBeTruthy();
        expect($request->file('document')->getClientFilename())->toBe('rapport.pdf');
        expect($request->file('document')->getClientMediaType())->toBe('application/pdf');

        @unlink($tmpFile);
    });

    it('normalise un tableau $_FILES via ServerRequestFactory::fromGlobals', function (): void {
        $tmpFile = tempnam(sys_get_temp_dir(), 'blitz_img_');
        file_put_contents($tmpFile, 'fake-png');

        $request = ServerRequestFactory::fromGlobals(
            server: ['REQUEST_METHOD' => 'POST'],
            parsedBody: ['title' => 'Avatar'],
            files: [
                'avatar' => [
                    'tmp_name' => $tmpFile,
                    'error'    => UPLOAD_ERR_OK,
                    'name'     => 'avatar.png',
                    'type'     => 'image/png',
                    'size'     => filesize($tmpFile),
                ],
            ],
        );

        /** @var UploadedFileInterface $file */
        $file = $request->getData('avatar');

        expect($file)->toBeAnInstanceOf(UploadedFileInterface::class);
        expect($file->getClientFilename())->toBe('avatar.png');
        expect($file->getError())->toBe(UPLOAD_ERR_OK);

        @unlink($tmpFile);
    });
});
```
