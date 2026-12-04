---
title: Client HTTP
---

<a name="introduction"></a>
## Introduction

BlitzPHP propose un client HTTP officiel via le package `blitz-php/http-client`. Il fournit une API fluide et expressive construite au-dessus du client HTTP <a href="https://docs.guzzlephp.org/en/stable/" target="_blank">Guzzle</a>, vous permettant d'effectuer rapidement des requêtes HTTP sortantes pour communiquer avec d'autres services et API Web.

<a name="installation"></a>
## Installation

Installez le package officiel dans votre projet à l'aide de Composer :

```bash
composer require blitz-php/http-client
```

> **Note**  
> Le package `blitz-php/http-client` requiert PHP `>= 8.0` et installe automatiquement `guzzlehttp/guzzle` (`^7.5`) ainsi que `blitz-php/traits`.

<a name="effectuer-des-requetes"></a>
## Effectuer des requêtes

Vous pouvez utiliser le client HTTP de plusieurs manières dans votre application BlitzPHP :

- Via la façade `BlitzPHP\Facades\Http` (qui résout le service partagé `httpclient`) ;
- Via le helper `service('httpclient')` ou `single_service('httpclient')` ;
- Via la classe de services `\BlitzPHP\HttpClient\Config\Services::httpclient()` ;
- Ou en instanciant directement `BlitzPHP\HttpClient\Request`.

```php
use BlitzPHP\Facades\Http;

$response = Http::get('https://api.example.com/users');
```

Vous pouvez également passer par le conteneur de services :

```php
$client = service('httpclient');
$response = $client->get('https://api.example.com/users');

// Ou obtenir une nouvelle instance isolée avec une URL de base spécifique
$api = single_service('httpclient', 'https://api.example.com');
$response = $api->get('/users');
```

> **Note**  
> L'appel à `Http::...` ou `service('httpclient')` renvoie une **instance partagée** de `BlitzPHP\HttpClient\Request`. Si vous modifiez des options (comme l'URL de base ou des en-têtes) pour un appel ponctuel sur une instance partagée, ou si vous communiquez avec plusieurs API différentes, préférez `single_service('httpclient')` ou `\BlitzPHP\HttpClient\Config\Services::httpclient(shared: false)` afin d'éviter toute fuite d'options entre deux requêtes.

<a name="methodes-http"></a>
### Méthodes HTTP disponibles

La classe `BlitzPHP\HttpClient\Request` met à disposition des méthodes dédiées pour les principaux verbes HTTP :

```php
use BlitzPHP\Facades\Http;

$response = Http::get('https://example.com/posts');
$response = Http::head('https://example.com/posts');
$response = Http::post('https://example.com/posts', ['title' => 'Nouveau article']);
$response = Http::put('https://example.com/posts/1', ['title' => 'Article mis à jour']);
$response = Http::patch('https://example.com/posts/1', ['published' => true]);
$response = Http::delete('https://example.com/posts/1');
```

Pour envoyer une requête avec un verbe HTTP arbitraire ou des options Guzzle personnalisées, utilisez la méthode `send()` :

```php
$response = Http::send('OPTIONS', 'https://example.com/posts');
```

<a name="url-de-base"></a>
### Définir une URL de base

Vous pouvez définir une URL de base avec `baseUrl()` afin d'utiliser ensuite des chemins relatifs :

```php
$client = single_service('httpclient')->baseUrl('https://api.example.com/v1');

$users = $client->get('/users');
$post  = $client->post('/posts', ['title' => 'Bonjour']);
```

Si l'URL fournie à `get()`, `post()`, etc. commence déjà par `http://` ou `https://`, l'URL de base est ignorée pour cet appel.

<a name="donnees-de-requete"></a>
### Paramètres de requête (`GET` / `HEAD`)

Pour les requêtes `GET` et `HEAD`, vous pouvez passer un tableau associatif ou une chaîne de requête en second paramètre :

```php
$response = Http::get('https://example.com/search', [
    'q'    => 'blitzphp',
    'page' => 1,
]);

// Produit : https://example.com/search?q=blitzphp&page=1
```

<a name="envoi-de-donnees"></a>
## Envoi de données

<a name="requetes-json"></a>
### Requêtes JSON

Par défaut, `BlitzPHP\HttpClient\Request` envoie les données des requêtes `POST`, `PUT`, `PATCH` et `DELETE` au format JSON avec l'en-tête `Content-Type: application/json`. Vous pouvez également appeler explicitement `asJson()` :

```php
$response = Http::asJson()->post('https://example.com/users', [
    'name'  => 'Marie',
    'email' => 'marie@example.com',
]);
```

Les objets implémentant `BlitzPHP\Contracts\Support\Arrayable` ou `JsonSerializable` sont automatiquement convertis.

<a name="formulaires-url-encodes"></a>
### Formulaires (`application/x-www-form-urlencoded`)

Si vous devez envoyer des données encodées comme un formulaire HTML classique (`form_params`), utilisez `asForm()` :

```php
$response = Http::asForm()->post('https://example.com/login', [
    'email'    => 'marie@example.com',
    'password' => 'secret',
]);
```

<a name="corps-brut"></a>
### Corps brut (`withBody`)

Pour envoyer un corps brut (par exemple du XML ou du texte brut) avec un `Content-Type` spécifique, utilisez `withBody()` :

```php
$xml = '<user><name>Marie</name></user>';

$response = Http::withBody($xml, 'application/xml')
    ->post('https://example.com/users');
```

Vous pouvez aussi ajuster manuellement le format du corps avec `bodyFormat(string $format)` ou le type de contenu avec `contentType(string $contentType)`.

<a name="requetes-multipart-et-fichiers"></a>
### Requêtes multipart et envoi de fichiers

Pour téléverser des fichiers, utilisez `attach()`. Cette méthode passe automatiquement le format du corps en `multipart` (`asMultipart()`).

```php
$response = Http::attach(
    'attachment',
    file_get_contents(storage_path('app/rapport.pdf')),
    'rapport.pdf'
)->post('https://example.com/documents', [
    'title' => 'Rapport annuel',
]);
```

La signature complète de `attach()` est :

```php
attach(string|array $name, resource|string $contents = '', ?string $filename = null, array $headers = []): self
```

Vous pouvez joindre plusieurs fichiers en enchaînant `attach()`, ou en passant un tableau de fichiers :

```php
$response = Http::attach([
    ['avatar', fopen('/chemin/avatar.png', 'r'), 'avatar.png'],
    ['cv', fopen('/chemin/cv.pdf', 'r'), 'cv.pdf', ['Content-Type' => 'application/pdf']],
])->post('https://example.com/profile');
```

<a name="en-tetes-et-cookies"></a>
## En-têtes, User-Agent et cookies

<a name="en-tetes"></a>
### En-têtes HTTP

Ajoutez des en-têtes personnalisés à la requête avec `withHeaders()` :

```php
$response = Http::withHeaders([
    'X-Custom-Header' => 'valeur',
    'Accept-Language' => 'fr',
])->get('https://example.com/data');
```

Pour indiquer le type de réponse attendu via l'en-tête `Accept`, utilisez `accept()` ou son raccourci `acceptJson()` :

```php
$response = Http::acceptJson()->get('https://example.com/api/items');
// Équivalent à :
$response = Http::accept('application/json')->get('https://example.com/api/items');
```

Vous pouvez aussi définir l'en-tête `User-Agent` avec `withUserAgent()` :

```php
$response = Http::withUserAgent('MonApp/1.0')->get('https://example.com');
```

<a name="cookies"></a>
### Cookies

Pour joindre des cookies à votre requête sur un domaine donné, utilisez `withCookies()` :

```php
$response = Http::withCookies([
    'session_id' => 'abc123',
    'theme'      => 'dark',
], 'example.com')->get('https://example.com/dashboard');
```

<a name="authentification"></a>
## Authentification

Le client HTTP fournit plusieurs méthodes pratiques pour configurer l'authentification :

```php
// Jeton Bearer (Authorization: Bearer <token>)
$response = Http::withToken('mon-jeton-jwt')->get('https://api.example.com/me');

// Jeton avec un schéma personnalisé (ex. Authorization: Token <token>)
$response = Http::withToken('mon-jeton', 'Token')->get('https://api.example.com/me');

// Authentification HTTP Basic
$response = Http::withBasicAuth('utilisateur', 'mot-de-passe')->get('https://api.example.com/private');

// Authentification HTTP Digest
$response = Http::withDigestAuth('utilisateur', 'mot-de-passe')->get('https://api.example.com/digest');
```

<a name="delais-redirections-et-options"></a>
## Délais, redirections, TLS et options Guzzle

<a name="delais-d-attente"></a>
### Délais d'attente (`timeout` et `connectTimeout`)

Par défaut, le client HTTP configure un délai global de `30` secondes (`timeout`) et un délai de connexion de `10` secondes (`connect_timeout`). Vous pouvez les modifier par requête :

```php
$response = Http::connectTimeout(5)
    ->timeout(15)
    ->get('https://api.example.com/slow-endpoint');
```

<a name="nouvelles-tentatives"></a>
### Nouvelles tentatives automatiques (`retry`)

Vous pouvez demander au client de réessayer automatiquement une requête en cas d'échec de connexion ou de réponse non réussie (statut hors `2xx`) grâce à `retry()` :

```php
$response = Http::retry(3, 200)->get('https://api.example.com/unstable');
```

La méthode accepte jusqu'à quatre paramètres :

```php
retry(int $times, int $sleepMilliseconds = 0, ?callable $when = null, bool $throw = true): self
```

- `$times` : nombre total de tentatives ;
- `$sleepMilliseconds` : temps d'attente en millisecondes entre chaque tentative ;
- `$when` : closure optionnelle recevant `($exception, $request)` et retournant un booléen indiquant s'il faut réessayer ;
- `$throw` : indique s'il faut lever une `RequestException` lorsque toutes les tentatives ont échoué (`true` par défaut).

```php
use BlitzPHP\HttpClient\Request;
use BlitzPHP\HttpClient\RequestException;
use Exception;

$response = Http::retry(3, 500, function (Exception $exception, Request $request) {
    // Réessayer uniquement en cas d'erreur serveur 5xx ou d'erreur réseau
    return ! ($exception instanceof RequestException) || $exception->response->serverError();
}, throw: false)->get('https://api.example.com/data');
```

<a name="redirections-tls-et-telechargement"></a>
### Redirections, certificat TLS et téléchargement (`sink`)

```php
// Limiter le nombre maximal de redirections suivies
$response = Http::maxRedirects(3)->get('https://example.com');

// Désactiver le suivi des redirections
$response = Http::withoutRedirecting()->get('https://example.com');

// Désactiver la vérification des certificats TLS (uniquement en développement local !)
$response = Http::withoutVerifying()->get('https://local.test/api');

// Enregistrer directement le corps de la réponse dans un fichier ou une ressource
$response = Http::sink(storage_path('app/archive.zip'))
    ->get('https://example.com/archive.zip');
```

<a name="options-guzzle-personnalisees"></a>
### Options Guzzle personnalisées

Si vous avez besoin d'options Guzzle spécifiques (comme un proxy), utilisez `withOptions()` :

```php
$response = Http::withOptions([
    'proxy' => 'http://127.0.0.1:8080',
])->get('https://api.example.com/items');
```

Vous pouvez consulter les options configurées sur la requête en attente via `$request->getOptions()`, ou fournir un client / gestionnaire Guzzle personnalisé via `setClient(Client $client)` et `setHandler(callable $handler)`.

<a name="gestion-des-reponses"></a>
## Gestion des réponses

Chaque requête synchrone renvoie une instance de `BlitzPHP\HttpClient\Response`.

<a name="lire-le-corps-de-la-reponse"></a>
### Lire le corps de la réponse

```php
$response = Http::get('https://api.example.com/users/1');

// Corps brut sous forme de chaîne (ou via (string) $response)
$raw = $response->body();

// Tableau associatif décodé depuis JSON
$data = $response->json();

// Accès direct à une clé imbriquée (notation par points) avec valeur par défaut
$email = $response->json('data.email', 'inconnu@example.com');

// Objet stdClass décodé depuis JSON
$object = $response->object();

// Collection BlitzPHP (optionnellement sur une sous-clé JSON)
$users = $response->collect('data');

// Accès en lecture seule comme un tableau (ArrayAccess)
$name = $response['name'];
```

> **Attention**  
> L'accès en écriture ou suppression via la syntaxe tableau (`$response['key'] = ...` ou `unset($response['key'])`) lève une `LogicException`.

<a name="statut-en-tetes-et-metadonnees"></a>
### Statut, en-têtes et métadonnées

```php
$status   = $response->status();       // int (ex. 200, 404, 500)
$reason   = $response->reason();       // string (ex. "OK", "Not Found")
$header   = $response->header('Content-Type');
$headers  = $response->headers();
$cookies  = $response->cookies();      // \GuzzleHttp\Cookie\CookieJar
$uri      = $response->effectiveUri(); // ?\Psr\Http\Message\UriInterface
$stats    = $response->handlerStats(); // array
$psr      = $response->toPsrResponse();
```

Pour libérer explicitement les ressources du flux de la réponse, appelez `$response->close()`.

<a name="verifier-le-resultat"></a>
### Vérifier le statut de la réponse

La classe `Response` expose des méthodes expressives pour inspecter le code de statut (en plus des méthodes fournies par le trait `BlitzPHP\Traits\Http\DeterminesStatusCode`) :

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `$response->successful()` | `true` si le code HTTP est compris entre `200` et `299` |
| `$response->redirect()` | `true` si le code HTTP est compris entre `300` et `399` |
| `$response->clientError()` | `true` si le code HTTP est compris entre `400` et `499` |
| `$response->serverError()` | `true` si le code HTTP est `>= 500` |
| `$response->failed()` | `true` si `clientError()` ou `serverError()` vaut `true` (`>= 400`) |

</div>

<a name="gestion-des-erreurs-et-exceptions"></a>
### Gestion des erreurs et `RequestException`

Par défaut, le client HTTP ne lève pas d'exception sur les statuts `4xx` ou `5xx` (`http_errors => false`). Vous pouvez déclencher une `BlitzPHP\HttpClient\RequestException` explicitement sur la réponse ou directement lors de la construction de la requête :

```php
use BlitzPHP\Facades\Http;
use BlitzPHP\HttpClient\RequestException;
use BlitzPHP\HttpClient\Response;

// Déclencher une exception en cas d'erreur client ou serveur (4xx / 5xx)
$response = Http::get('https://api.example.com/users')->throw();

// Avec un callback exécuté avant de lever l'exception
$response = Http::get('https://api.example.com/users')
    ->throw(function (Response $response, RequestException $exception) {
        logger()->error('Erreur API : ' . $exception->getMessage());
    });

// Ou exécuter un callback sans lever d'exception
$response = Http::get('https://api.example.com/users')
    ->onError(function (Response $response) {
        // Traitement de l'erreur...
    });
```

Les variantes conditionnelles suivantes sont disponibles sur `Response` :

```php
$response->throwIf($condition, $callback);
$response->throwIfStatus(404);
$response->throwIfStatus(fn (int $status, Response $response) => $status === 429);
$response->throwUnlessStatus(200);
$response->throwIfClientError();
$response->throwIfServerError();

// Créer l'exception sans la lancer (retourne null si la réponse n'est pas en échec)
$exception = $response->toException();
```

Les méthodes `throw()`, `throwIf()` et `throwUnless()` peuvent également être chaînées directement sur `Request` avant d'appeler `get()`, `post()`, etc. :

```php
$data = Http::throw()->get('https://api.example.com/users')->json();

$data = Http::throwIf($strictMode)->post('https://api.example.com/users', $payload)->json();
```

L'exception `BlitzPHP\HttpClient\RequestException` expose la propriété publique `$exception->response` (instance de `Response`), ce qui vous permet d'inspecter le statut et le corps de la réponse en cas d'erreur :

```php
try {
    $response = Http::post('https://api.example.com/orders', $order)->throw();
} catch (RequestException $e) {
    $status = $e->response->status();
    $errors = $e->response->json();
}
```

<a name="requetes-asynchrones"></a>
## Requêtes asynchrones

Vous pouvez envoyer des requêtes de manière asynchrone grâce à `async()`. Lorsque ce mode est activé, `send()` (ainsi que `get()`, `post()`, etc.) renvoie une promesse `GuzzleHttp\Promise\PromiseInterface` que vous pouvez résoudre avec `->wait()` ou combiner en parallèle avec `GuzzleHttp\Promise\Utils::unwrap()`.

```php
use BlitzPHP\HttpClient\Response;
use GuzzleHttp\Promise\Utils;

$promise1 = single_service('httpclient')->async()->get('https://api.example.com/users');
$promise2 = single_service('httpclient')->async()->get('https://api.example.com/posts');

/** @var array{users: Response, posts: Response} $responses */
$responses = Utils::unwrap([
    'users' => $promise1,
    'posts' => $promise2,
]);

$users = $responses['users']->json();
$posts = $responses['posts']->json();
```

Vous pouvez aussi récupérer la dernière promesse créée sur une instance `Request` via `$request->getPromise()`.

<a name="callbacks-middlewares-et-evenements"></a>
## Callbacks, middlewares et événements

<a name="before-sending-et-request-manager"></a>
### Intercepter avant l'envoi (`beforeSending`) et `RequestManager`

La méthode `beforeSending(callable $callback)` enregistre un rappel exécuté juste avant l'envoi de la requête. Il reçoit trois arguments :

1. Une instance de `BlitzPHP\HttpClient\RequestManager` (enveloppant la `Psr\Http\Message\RequestInterface`) ;
2. Le tableau `$options` Guzzle ;
3. L'instance `BlitzPHP\HttpClient\Request`.

```php
use BlitzPHP\HttpClient\RequestManager;

$response = single_service('httpclient')
    ->beforeSending(function (RequestManager $request, array $options) {
        logger()->info('Requête sortante : ' . $request->method() . ' ' . $request->url());
    })
    ->get('https://api.example.com/ping');
```

La classe `RequestManager` offre des méthodes pratiques d'inspection :

- `method()` et `url()`
- `headers()`, `header(string $key)`, `hasHeader(string $key, mixed $value = null)`, `hasHeaders(array|string $headers)`
- `body()`, `data()`, `isForm()`, `isJson()`, `isMultipart()`, `hasFile(string $name, ?string $value = null, ?string $filename = null)`
- `toPsrRequest()` pour récupérer la requête PSR-7 sous-jacente

<a name="middlewares-guzzle"></a>
### Middlewares Guzzle

Vous pouvez ajouter des middlewares Guzzle personnalisés sur la pile `HandlerStack` via `withMiddleware(callable $middleware)` :

```php
use Psr\Http\Message\RequestInterface;

$response = single_service('httpclient')
    ->withMiddleware(function (callable $handler) {
        return function (RequestInterface $request, array $options) use ($handler) {
            $request = $request->withHeader('X-Trace-Id', uniqid('req_', true));

            return $handler($request, $options);
        };
    })
    ->get('https://api.example.com/orders');
```

<a name="evenements"></a>
### Événements déclenchés

Lorsque le service `httpclient` est résolu via BlitzPHP, le gestionnaire d'[événements](/docs/{version}/evenements) lui est automatiquement injecté. Le client émet les événements suivants :

- `http-client.response::receive` : déclenché à la réception d'une réponse, avec les paramètres `[$requestManager, $response]` ;
- `http-client.request::connectionFailled` : déclenché lorsqu'une `ConnectException` survient, avec le paramètre `[$requestManager]`.

<a name="conditions-macros-et-debogage"></a>
## Conditions, macros et débogage

<a name="conditions-et-macros"></a>
### Conditions et macros

`Request` utilise les traits `Conditionable` et `Macroable` (`Response` et `RequestManager` utilisent également `Macroable`).

```php
// Utilisation conditionnelle avec when() / unless()
$response = single_service('httpclient')
    ->when($token !== null, fn ($req) => $req->withToken($token))
    ->get('https://api.example.com/profile');

// Enregistrement d'une macro personnalisée sur Request
\BlitzPHP\HttpClient\Request::macro('github', function () {
    return $this->baseUrl('https://api.github.com')
        ->acceptJson()
        ->withUserAgent('BlitzPHP-App');
});

$repos = single_service('httpclient')->github()->get('/users/blitz-php/repos');
```

<a name="debogage"></a>
### Débogage avec `dump()` et `dd()`

Si le package `kint-php/kint` est installé (inclus dans `blitz-php/framework`), vous pouvez inspecter la requête juste avant son envoi avec `dump()` ou `dd()` :

```php
Http::dump()->post('https://api.example.com/test', ['foo' => 'bar']);

// Ou arrêter l'exécution immédiatement après l'affichage
Http::dd()->get('https://api.example.com/test');
```

<a name="tests-et-simulation"></a>
## Tests et simulation de requêtes (`stub`)

Lors de l'écriture de [tests unitaires](/docs/{version}/tests), vous pouvez intercepter les requêtes sortantes sans effectuer de véritables appels réseau grâce aux méthodes `stub()` et `preventStrayRequests()` de `Request`.

Lorsque votre callback `stub` retourne un tableau, `Request` le convertit automatiquement en une réponse HTTP `200` au format `application/json`. Vous pouvez également retourner directement une promesse Guzzle contenant une `GuzzleHttp\Psr7\Response`.

```php
use BlitzPHP\HttpClient\Request;
use BlitzPHP\HttpClient\RequestManager;
use GuzzleHttp\Promise\Create;
use GuzzleHttp\Psr7\Response as GuzzleResponse;

it('récupère un utilisateur depuis une API simulée', function () {
    $client = (new Request())
        ->preventStrayRequests()
        ->stub(function (RequestManager $request) {
            if ($request->url() === 'https://api.example.com/users/1') {
                return ['id' => 1, 'name' => 'Alice'];
            }

            return Create::promiseFor(new GuzzleResponse(404, [], '{"error":"Not found"}'));
        });

    $response = $client->get('https://api.example.com/users/1');

    expect($response->successful())->toBe(true);
    expect($response->json('name'))->toBe('Alice');
});
```

Si `preventStrayRequests()` est activé et qu'aucun `stub` ne retourne de réponse pour la requête émise, une `RuntimeException` est levée afin de garantir qu'aucune requête réelle ne s'échappe durant vos tests.
