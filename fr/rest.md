---
title: API REST
---

<a name="introduction"></a>
## Introduction

BlitzPHP fournit un ensemble complet d'outils pour concevoir, structurer et sécuriser des API RESTful modernes :

- **`RestController`** : un contrôleur dédié aux API qui gère automatiquement le cycle d'exécution, les restrictions de sécurité (HTTPS, AJAX, listes blanche/noire d'IP), la gestion centralisée des exceptions et le formatage des réponses (JSON, XML, CSV, JSONP, etc.).
- **`ResourceController`** et **`ResourcePresenter`** : des contrôleurs prêts à l'emploi suivant les conventions CRUD RESTful (pour une API ou pour une interface HTML).
- **Le routage RESTful** : les méthodes `$routes->resource()` et `$routes->presenter()` permettant de déclarer toutes les routes d'une ressource en une seule ligne.
- **Les API Resources** : les classes `Resource` et `ResourceCollection` pour transformer proprement vos modèles, entités et collections paginées en structures JSON cohérentes.

<a name="configuration"></a>
## Configuration de l'API REST

Le comportement par défaut de `RestController` (et de `ResourceController`) est piloté par le fichier de configuration `app/Config/rest.php`, accessible via `config('rest')`.

Voici les options disponibles dans `app/Config/rest.php` :

<div class="overflow-auto">

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `locale` | `string` | `config('app.locale', 'en')` | Langue utilisée pour les messages internes de l'API REST (`Rest.*`). |
| `force_https` | `bool` | `false` | Force l'utilisation du protocole HTTPS pour toutes les requêtes API. |
| `format` | `string` | `'json'` | Format de sortie par défaut (`'json'`, `'xml'`, `'csv'`, `'jsonp'`, `'php'`, `'serialized'`, `'array'`). |
| `strict` | `bool` | `true` | Si `true`, les erreurs renvoient le code HTTP réel (400, 401, 404, etc.). Si `false`, le statut HTTP `200` est toujours renvoyé et le code réel figure dans le corps de la réponse. |
| `field` | `array` | Voir ci-dessous | Noms des clés utilisées dans les réponses standardisées (`respondSuccess()` et `respondFail()`). |
| `ip_blacklist` | `array` | `[]` | Liste des adresses IP interdites d'accès à l'API. |
| `ip_whitelist` | `array` | `[]` | Liste des adresses IP autorisées (lorsqu'elle est non vide, `127.0.0.1` et `0.0.0.0` sont automatiquement ajoutées). |
| `ajax_only` | `bool` | `false` | Restreint l'accès aux seules requêtes AJAX (`X-Requested-With: XMLHttpRequest`). |

</div>

Exemple de configuration `app/Config/rest.php` :

```php
<?php

return [
    'locale'       => env('app.locale', 'fr'),
    'force_https'  => false,
    'format'       => 'json',
    'strict'       => true,
    'field'        => [
        'status'  => 'status',
        'message' => 'message',
        'code'    => 'code',
        'errors'  => 'errors',
        'result'  => 'result',
    ],
    'ip_blacklist' => [],
    'ip_whitelist' => [],
    'ajax_only'    => false,
];
```

> **Note**  
> Si vous définissez `field.status` ou `field.code` à une chaîne vide `''`, le champ correspondant est omis des réponses générées par `respondSuccess()` et `respondFail()`.

<a name="restcontroller"></a>
## RestController

La classe `BlitzPHP\Controllers\RestController` étend `BaseController` et utilise le trait `BlitzPHP\Traits\Http\ApiResponseTrait`. Elle constitue la base recommandée pour tout contrôleur d'API.

```php
<?php

namespace App\Controllers\Api;

use App\Entities\Article;
use BlitzPHP\Controllers\RestController;

class ArticlesController extends RestController
{
    public function index()
    {
        $articles = Article::all();

        return $this->respondOk('Liste des articles', $articles);
    }

    public function show(int $id)
    {
        $article = Article::find($id);

        if (! $article) {
            return $this->respondNotFound('Article introuvable.');
        }

        return $this->respondOk($article);
    }
}
```

<a name="cycle-d-execution"></a>
### Cycle d'exécution et gestion des exceptions

`RestController` implémente la méthode `_remap(string $method, array $params = [])`, appelée automatiquement par le routeur pour chaque requête :

1. **Vérification de la méthode** : si la méthode demandée n'existe pas dans le contrôleur, une réponse `501 Not Implemented` est retournée via `respondNotImplemented()`.
2. **Hook `before()`** : exécute `$this->before($method, $params)`. Si cette méthode retourne une instance de `Psr\Http\Message\ResponseInterface`, l'exécution s'arrête immédiatement et cette réponse est renvoyée.
3. **Validation de la requête (`validateRequest()`)** : vérifie successivement :
   - `ajax_only` (renvoie `406 Not Acceptable` si non AJAX),
   - `force_https` (renvoie `403 Forbidden` si non HTTPS),
   - `ip_blacklist` (renvoie `401 Unauthorized` si l'IP du client est sur liste noire),
   - `ip_whitelist` (renvoie `401 Unauthorized` si la liste blanche est non vide et que l'IP n'y figure pas).
4. **Exécution de l'action** : appelle la méthode du contrôleur via le [conteneur d'injection de dépendances](/docs/{version}/conteneur) (`service('container')->call([$this, $method], $params)`). Si la valeur retournée n'est pas déjà une `ResponseInterface`, elle est automatiquement enveloppée avec `$this->respond($returned)`.
5. **Hook `after()`** : exécute `$this->after($method, $params, $response)`.
6. **Gestion centralisée des exceptions (`handleException()`)** :
   - Si une `BlitzPHP\Exceptions\ValidationException` est levée, `RestController` renvoie automatiquement une réponse `400 Bad Request` contenant le message `'Validation failed'` et la liste des erreurs (`$ex->getErrors()->all()`).
   - Pour toute autre exception `Throwable` : en environnement de développement (`on_dev()`), une réponse `500 Internal Server Error` est retournée avec les détails (`type`, `message`, `code`, `file`, `line`) ; en production, une réponse `400 Bad Request` générique est renvoyée afin de ne pas divulguer d'informations sensibles.

<a name="configuration-fluide"></a>
### Configuration fluide par contrôleur

Vous pouvez surcharger la configuration globale `app/Config/rest.php` directement depuis votre contrôleur (par exemple dans `initialize()` ou dans `before()`) grâce aux méthodes fluides suivantes :

```php
<?php

namespace App\Controllers\Api;

use BlitzPHP\Controllers\RestController;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Log\LoggerInterface;

class SecureApiController extends RestController
{
    public function initialize(ServerRequestInterface $request, ResponseInterface $response, LoggerInterface $logger)
    {
        parent::initialize($request, $response, $logger);

        $this->requireHttps()
            ->ajaxOnly()
            ->returnFormat('json')
            ->ipWhitelist('192.168.1.10', '10.0.0.5')
            ->ipBlacklist('203.0.113.42');
    }
}
```

Méthodes disponibles :

- `ajaxOnly(): self` — Restreint l'accès aux requêtes AJAX uniquement.
- `requireHttps(): self` — Exige une connexion HTTPS.
- `returnFormat(string $format): self` — Définit le format de réponse (`'json'`, `'xml'`, `'csv'`, `'jsonp'`, `'php'`, `'serialized'`, `'array'` ou le type MIME correspondant).
- `ipBlacklist(string ...$ips): self` — Définit les adresses IP bloquées.
- `ipWhitelist(string ...$ips): self` — Définit les adresses IP autorisées.

<a name="hooks-before-et-after"></a>
### Hooks `before` et `after`

Les méthodes protégées `before()` et `after()` peuvent être surchargées pour exécuter du code avant ou après chaque action du contrôleur (vérification de jeton, journalisation, ajout d'en-têtes, négociation de format, etc.) :

```php
<?php

namespace App\Controllers\Api;

use BlitzPHP\Controllers\RestController;
use Psr\Http\Message\ResponseInterface;

class OrdersController extends RestController
{
    protected function before(string $method, array $params): ?ResponseInterface
    {
        if (! $this->request->hasHeader('X-Api-Key')) {
            return $this->respondUnauthorized('Clé API manquante.');
        }

        return null;
    }

    protected function after(string $method, array $params, ResponseInterface $response): void
    {
        $this->logger->info("API {$method} exécutée avec le statut " . $response->getStatusCode());
    }
}
```

<a name="envoi-de-reponses"></a>
### Envoi de réponses (`ApiResponseTrait`)

`RestController` expose trois méthodes fondamentales pour construire vos réponses HTTP :

- **`respond($data, ?int $status = StatusCode::OK): ResponseInterface`** : formate directement `$data` selon le format configuré et renvoie la réponse avec le code HTTP `$status`.
- **`respondSuccess(?string $message = 'Resultat', $result = null, ?int $status = StatusCode::OK): ResponseInterface`** : renvoie une structure de succès normalisée (`status: true`, `message`, `result`). Les objets présents dans `$result` (ou les tableaux d'objets) sont automatiquement convertis via `toArray()` ou `jsonSerialize()`.
- **`respondFail(?string $message = "Une erreur s'est produite", ?int $status = StatusCode::INTERNAL_ERROR, int|string|null $code = null, array $errors = []): ResponseInterface`** : renvoie une structure d'erreur normalisée (`status: false`, `message`, `code`, et `errors` si non vide).

En complément, le trait `BlitzPHP\Traits\Http\ApiResponseTrait` met à disposition des méthodes sémantiques prêtes à l'emploi :

<div class="overflow-auto">

| Méthode | Code HTTP par défaut | Clé `$codes` | Description |
|---------|----------------------|--------------|-------------|
| `respondOk($message, $result = null)` | `200` (`StatusCode::OK`) | `'ok'` | Requête réussie. |
| `respondCreated($message, $result = null)` | `201` (`StatusCode::CREATED`) | `'created'` | Nouvelle ressource créée. |
| `respondUpdated($message, $result = null)` | `200` (`StatusCode::OK`) | `'updated'` | Ressource mise à jour. |
| `respondDeleted($message, $result = null)` | `200` (`StatusCode::OK`) | `'deleted'` | Ressource supprimée. |
| `respondNoContent(string $message = 'No Content')` | `204` (`StatusCode::NO_CONTENT`) | `'no_content'` | Succès sans contenu significatif. |
| `respondBadRequest($message, $code = null, array $errors = [])` | `400` (`StatusCode::BAD_REQUEST`) | `'invalid_request'` | Requête invalide ou données incorrectes. |
| `respondUnauthorized($message, $code = null, array $errors = [])` | `401` (`StatusCode::UNAUTHORIZED`) | `'unauthorized'` | Authentification manquante ou invalide. |
| `respondForbidden($message, $code = null, array $errors = [])` | `403` (`StatusCode::FORBIDDEN`) | `'forbidden'` | Accès définitivement refusé. |
| `respondNotFound($message, $code = null, array $errors = [])` | `404` (`StatusCode::NOT_FOUND`) | `'resource_not_found'` | Ressource introuvable. |
| `respondMethodNotAllowed($message, $code = null, array $errors = [])` | `405` (`StatusCode::METHOD_NOT_ALLOWED`) | `'not_allowed'` | Méthode HTTP non autorisée. |
| `respondNotAcceptable($message, $code = null, array $errors = [])` | `406` (`StatusCode::NOT_ACCEPTABLE`) | `'not_acceptable'` | Requête non acceptable. |
| `respondConflict($message, $code = null, array $errors = [])` | `409` (`StatusCode::CONFLICT`) | `'conflict'` | Conflit (ex. ressource déjà existante). |
| `respondGone($message, $code = null, array $errors = [])` | `410` (`StatusCode::GONE`) | `'resource_gone'` | Ressource supprimée de façon permanente. |
| `respondPreconditionFailed($message, $code = null, array $errors = [])` | `412` (`StatusCode::PRECONDITION_FAILED`) | `'precondition_failed'` | Précondition échouée. |
| `respondPreconditionRequired($message, $code = null, array $errors = [])` | `428` (`StatusCode::PRECONDITION_REQUIRED`) | `'precondition_required'` | Précondition requise. |
| `respondTooManyRequests($message, $code = null, array $errors = [])` | `429` (`StatusCode::TOO_MANY_REQUESTS`) | `'too_many_requests'` | Trop de requêtes effectuées. |
| `respondInvalidToken($message, $code = null, array $errors = [])` | `498` (`StatusCode::INVALID_TOKEN`) | `'invalid_token'` | Jeton d'accès invalide. |
| `respondInternalError($message, $code = null, array $errors = [])` | `500` (`StatusCode::INTERNAL_ERROR`) | `'server_error'` | Erreur interne du serveur. |
| `respondNotImplemented($message, $code = null, array $errors = [])` | `501` (`StatusCode::NOT_IMPLEMENTED`) | `'not_implemented'` | Fonctionnalité non implémentée. |

</div>

#### Flexibilité des paramètres

Toutes les méthodes `respond*` acceptent indifféremment un message suivi de données, ou directement un tableau/objet de données en premier argument :

```php
// Avec un message et des données
return $this->respondCreated('Utilisateur créé avec succès', $user);

// En passant directement un tableau ou un objet Arrayable (le message par défaut 'Created' est utilisé)
return $this->respondCreated($user);

// Erreur avec code métier personnalisé et détails d'erreurs
return $this->respondBadRequest('Données invalides', 'ERR_VALIDATION', [
    'email' => ['L\'adresse email est déjà utilisée.'],
]);

// Erreur en passant directement le tableau d'erreurs en deuxième argument
return $this->respondBadRequest('Données invalides', [
    'email' => ['L\'adresse email est déjà utilisée.'],
]);
```

#### Personnalisation des codes HTTP (`$codes`)

Vous pouvez redéfinir les codes de statut associés aux méthodes d'API en surchargeant la propriété `$codes` dans votre contrôleur :

```php
use BlitzPHP\Contracts\Http\StatusCode;
use BlitzPHP\Controllers\RestController;

class CustomApiController extends RestController
{
    protected $codes = [
        'created'            => StatusCode::CREATED,
        'deleted'            => StatusCode::NO_CONTENT,
        'resource_not_found' => StatusCode::NOT_FOUND,
    ];
}
```

<a name="formatage-et-negociation-de-contenu"></a>
### Formatage et négociation de contenu

En interne, `RestController` s'appuie sur `BlitzPHP\Formatter\Formatter` pour convertir vos données vers le type MIME configuré :

<div class="overflow-auto">

| Format (`returnFormat`) | Type MIME | Formateur utilisé |
|-------------------------|-----------|-------------------|
| `'json'` | `application/json` | `BlitzPHP\Formatter\JsonFormatter` |
| `'xml'` | `application/xml` | `BlitzPHP\Formatter\XmlFormatter` |
| `'csv'` | `application/csv` | `BlitzPHP\Formatter\CsvFormatter` |
| `'array'` | `php/array` | `BlitzPHP\Formatter\ArrayFormatter` (réencodé en JSON pour la réponse HTTP) |
| `'jsonp'` | `application/javascript` | `JsonFormatter` avec paramètre de requête `?callback=...` |

</div>

Pour adapter automatiquement le format de réponse aux préférences exprimées par le client dans l'en-tête HTTP `Accept`, combinez `RestController` avec le service `Negotiator` (voir la page [Négociation de contenu](/docs/{version}/negociation)) :

```php
<?php

namespace App\Controllers\Api;

use BlitzPHP\Controllers\RestController;
use Psr\Http\Message\ResponseInterface;

class ProductsController extends RestController
{
    protected function before(string $method, array $params): ?ResponseInterface
    {
        $mime = $this->request->negotiate('media', [
            'application/json',
            'application/xml',
            'application/csv',
        ]);

        $this->returnFormat($mime);

        return null;
    }
}
```

> **Note**  
> Si le client envoie un paramètre GET `?callback=monCallback` (identifiant JavaScript valide) avec le format `json`, `JsonFormatter` enveloppe automatiquement la sortie JSON dans un appel JSONP et le `Content-Type` passe à `application/javascript`.

<a name="resourcecontroller-et-resourcepresenter"></a>
## ResourceController et ResourcePresenter

BlitzPHP propose deux contrôleurs spécialisés pour accélérer la création d'opérations CRUD standardisées.

<a name="resourcecontroller"></a>
### ResourceController

`BlitzPHP\Controllers\ResourceController` étend `RestController` et définit les 7 méthodes standards d'une API RESTful. Chaque méthode retourne par défaut `501 Not Implemented` tant que vous ne la surchargez pas.

Vous pouvez générer un `ResourceController` avec la commande [Klinge](/docs/{version}/klinge) :

```bash
php klinge make:controller Photo --restful
```

Ce contrôleur dispose de la propriété `$returnFormat` et de la méthode `setFormat(string $format = 'json')` (acceptant `'json'` ou `'xml'`) pour choisir le format de sortie de la ressource :

```php
<?php

namespace App\Controllers;

use App\Models\Photo;
use BlitzPHP\Controllers\ResourceController;

class PhotoController extends ResourceController
{
    protected string $returnFormat = 'json';

    /**
     * Liste toutes les photos (GET /photos)
     */
    public function index()
    {
        return $this->respondOk(Photo::all());
    }

    /**
     * Affiche une photo spécifique (GET /photos/{id})
     */
    public function show($id = null)
    {
        $photo = Photo::find($id);

        if (! $photo) {
            return $this->respondNotFound('Photo introuvable.');
        }

        return $this->respondOk($photo);
    }

    /**
     * Retourne un squelette avec les valeurs par défaut (GET /photos/new)
     */
    public function new()
    {
        return $this->respondOk(['title' => '', 'url' => '']);
    }

    /**
     * Crée une nouvelle photo (POST /photos)
     */
    public function create()
    {
        $data  = $this->validate(['title' => 'required|max:150', 'url' => 'required|url']);
        $photo = Photo::create($data->all());

        return $this->respondCreated('Photo créée', $photo);
    }

    /**
     * Retourne les champs modifiables d'une photo (GET /photos/{id}/edit)
     */
    public function edit($id = null)
    {
        $photo = Photo::find($id);

        if (! $photo) {
            return $this->respondNotFound('Photo introuvable.');
        }

        return $this->respondOk($photo->only('id', 'title', 'url'));
    }

    /**
     * Met à jour une photo existante (PUT/PATCH /photos/{id})
     */
    public function update($id = null)
    {
        $photo = Photo::find($id);

        if (! $photo) {
            return $this->respondNotFound('Photo introuvable.');
        }

        $data = $this->validate(['title' => 'sometimes|max:150', 'url' => 'sometimes|url']);
        $photo->update($data->all());

        return $this->respondUpdated('Photo mise à jour', $photo);
    }

    /**
     * Supprime une photo (DELETE /photos/{id})
     */
    public function delete($id = null)
    {
        $photo = Photo::find($id);

        if (! $photo) {
            return $this->respondNotFound('Photo introuvable.');
        }

        $photo->delete();

        return $this->respondDeleted('Photo supprimée');
    }
}
```

> **Note**  
> Vous pouvez également modifier le format dynamiquement à l'intérieur d'une méthode en appelant `$this->setFormat('xml')` ou `$this->returnFormat('csv')`.

<a name="resourcepresenter"></a>
### ResourcePresenter

`BlitzPHP\Controllers\ResourcePresenter` étend `ApplicationController` (et non `RestController`). Il est conçu pour présenter des vues HTML (formulaires de création, d'édition, de confirmation de suppression, etc.) associées à une ressource.

Pour générer un `ResourcePresenter` via Klinge :

```bash
php klinge make:controller Photo --restful=presenter
```

Il expose les 8 méthodes suivantes :

- `index()` : affiche la liste des ressources.
- `show($id = null)` : affiche une ressource spécifique.
- `new()` : affiche le formulaire de création d'une ressource.
- `create()` : traite la soumission du formulaire de création (`POST`).
- `edit($id = null)` : affiche le formulaire d'édition d'une ressource.
- `update($id = null)` : traite la soumission du formulaire de mise à jour (`POST`).
- `remove($id = null)` : affiche une vue de confirmation avant suppression.
- `delete($id = null)` : exécute la suppression de la ressource (`POST`).

<a name="routage-restful"></a>
## Routage RESTful

Plutôt que de déclarer manuellement chaque route CRUD dans `app/Config/routes.php`, `RouteCollection` (et la façade `Route`) propose les méthodes `resource()` et `presenter()`.

<a name="routes-resource"></a>
### Routes `resource()`

La méthode `$routes->resource('photos')` génère automatiquement les routes correspondant aux méthodes de `ResourceController` :

```php
$routes->resource('photos');
// Ou avec la façade :
Route::resource('photos');
```

<div class="overflow-auto">

| Verbe HTTP | Chemin | Action du contrôleur | Nom de la route | Usage |
|------------|--------|----------------------|-----------------|-------|
| `GET` | `/photos` | `Photos::index` | `photos.index` | Liste des ressources |
| `GET` | `/photos/new` | `Photos::new` | `photos.new` | Ressource vide / valeurs par défaut |
| `GET` | `/photos/{id}/edit` | `Photos::edit/$1` | `photos.edit` | Propriétés modifiables d'une ressource |
| `GET` | `/photos/{id}` | `Photos::show/$1` | `photos.show` | Détail d'une ressource |
| `POST` | `/photos` | `Photos::create` | `photos.create` | Création d'une ressource |
| `PUT` / `PATCH` | `/photos/{id}` | `Photos::update/$1` | `photos.update` | Mise à jour d'une ressource |
| `DELETE` | `/photos/{id}` | `Photos::delete/$1` | `photos.delete` | Suppression d'une ressource |

</div>

#### Options de `resource()`

Vous pouvez personnaliser les routes générées en passant un tableau d'options en second paramètre :

- **`only`** (`array|string`) : ne génère que les méthodes spécifiées (tableau ou chaîne séparée par des virgules).
- **`except`** (`array|string`) : exclut les méthodes spécifiées.
- **`controller`** (`string`) : utilise un nom de contrôleur différent du nom de la ressource.
- **`placeholder`** (`string`) : contrainte regex personnalisée pour l'identifiant (par défaut `(:any)` ou celle définie via `$routes->setDefaultConstraint()`).
- **`websafe`** (`bool|int`) : ajoute des routes `POST` de compatibilité pour les clients/formulaires ne supportant que `GET` et `POST` (`POST /photos/{id}/delete` vers `delete`, et `POST /photos/{id}` vers `update`).
- **`as`** / **`name`** (`string`) : préfixe personnalisé pour le nom des routes générées (ex. `api.photos.index`).
- Options classiques de route : `namespace`, `middlewares` / `middleware`, etc.

```php
// Exemple avec options
$routes->resource('photos', [
    'controller'  => 'Api\PhotoController',
    'placeholder' => '(:num)',
    'only'        => ['index', 'show', 'create', 'update', 'delete'],
    'websafe'     => true,
    'as'          => 'api.photos',
]);
```

<a name="routes-presenter"></a>
### Routes `presenter()`

La méthode `$routes->presenter('photos')` génère les routes adaptées à un `ResourcePresenter` (n'utilisant que `GET` et `POST`) :

```php
$routes->presenter('photos');
```

<div class="overflow-auto">

| Verbe HTTP | Chemin | Action du contrôleur | Nom de la route | Usage |
|------------|--------|----------------------|-----------------|-------|
| `GET` | `/photos` | `Photos::index` | `photos.index` | Liste des ressources |
| `GET` | `/photos/new` | `Photos::new` | `photos.new` | Formulaire de création |
| `POST` | `/photos/create` | `Photos::create` | `photos.create` | Enregistrement (via `/create`) |
| `POST` | `/photos` | `Photos::create` | `photos.store` | Enregistrement (via la racine) |
| `GET` | `/photos/show/{id}` | `Photos::show/$1` | `photos.view` | Affichage (via `/show/{id}`) |
| `GET` | `/photos/{id}` | `Photos::show/$1` | `photos.show` | Affichage (via `/{id}`) |
| `GET` | `/photos/edit/{id}` | `Photos::edit/$1` | `photos.edit` | Formulaire d'édition |
| `POST` | `/photos/update/{id}` | `Photos::update/$1` | `photos.update` | Traitement de la mise à jour |
| `GET` | `/photos/remove/{id}` | `Photos::remove/$1` | `photos.remove` | Formulaire de confirmation de suppression |
| `POST` | `/photos/delete/{id}` | `Photos::delete/$1` | `photos.delete` | Traitement de la suppression |

</div>

`presenter()` accepte les options `only`, `except`, `controller`, `placeholder`, `as`/`name` ainsi que les options standards de route.

Vous pouvez aussi combiner `resource()` avec `$routes->group()` pour versionner votre API et appliquer des middlewares communs :

```php
$routes->group('api/v1', ['namespace' => 'App\Controllers\Api\V1', 'middlewares' => ['cors', 'auth:api']], function ($routes) {
    $routes->resource('users', ['except' => ['new', 'edit'], 'placeholder' => '(:num)']);
    $routes->resource('articles', ['except' => ['new', 'edit']]);
});
```

<a name="api-resources"></a>
## API Resources (Transformation de données)

Lors de la construction d'une API REST, il est souvent nécessaire d'ajouter une couche de transformation entre vos entités/modèles (par exemple [Wolke ORM](/docs/{version}/wolke)) et les réponses JSON renvoyées aux clients. BlitzPHP fournit pour cela les classes `BlitzPHP\Utilities\Resources\Resource` et `BlitzPHP\Utilities\Resources\ResourceCollection`.

<a name="creer-une-ressource"></a>
### Créer une ressource

Une ressource API étend `BlitzPHP\Utilities\Resources\Resource` (qui étend elle-même `DataTransfertObject`). Elle permet de contrôler finement les champs exposés via `$fillable`, `$only`, `$except`, `$appends` et des accesseurs calculés (`getXxxAttribute()`), ou en redéfinissant `prepareData()` / `toArray()` :

```php
<?php

namespace App\Resources;

use BlitzPHP\Utilities\Resources\Resource;

class UserResource extends Resource
{
    /**
     * Attributs autorisés lors de la sérialisation
     */
    protected array $fillable = ['id', 'name', 'email', 'role', 'created_at'];

    /**
     * Propriétés calculées à inclure automatiquement
     */
    protected array $appends = ['full_label'];

    public function getFullLabelAttribute(): string
    {
        return $this->attributes['name'] . ' (' . $this->attributes['email'] . ')';
    }

    public function toArray(): array
    {
        $data = $this->filter([
            'id'         => $this->id,
            'name'       => $this->name,
            'email'      => $this->when($this->isAdmin(), $this->email),
            'full_label' => $this->full_label,
            'posts'      => $this->whenLoaded('posts', fn ($posts) => PostResource::collection($posts)),
            'posts_count'=> $this->whenCounted('posts'),
        ]);

        return $this->wrap ? [$this->wrap => $data] : $data;
    }

    private function isAdmin(): bool
    {
        return ($this->attributes['role'] ?? null) === 'admin';
    }
}
```

> **Note**  
> Pour plus de détails sur le fonctionnement de `DataTransfertObject` (`$fillable`, `$only`, `$except`, `$appends`, cast automatique des types), consultez le chapitre [Sérialisation](/docs/{version}/wolke-serialisation) ou la classe `BlitzPHP\Utilities\Data\DataTransfertObject`.

<a name="ressource-simple"></a>
### Ressource simple

Vous pouvez instancier une ressource avec `new` ou la méthode statique `make()` :

```php
$resource = new UserResource($user);
// ou
$resource = UserResource::make($user);
```

`Resource` implémente `Arrayable`, `Jsonable` et `JsonSerializable` : vous pouvez donc la retourner directement depuis un `RestController` (`return $this->respondOk($resource);`), appeler `$resource->toArray()`, `$resource->toJson()` ou `$resource->toPrettyJson()`.

Méthodes utilitaires sur une instance `Resource` :

- `getResource(): mixed` — Retourne l'objet ou le tableau sous-jacent d'origine.
- `raw(): array` — Retourne le tableau brut `$this->attributes`.
- `isCollection(): bool` — Indique si la ressource a été initialisée avec une liste d'éléments ou un paginateur.
- `relationLoaded(string $relation): bool` — Vérifie si une relation est présente ou déjà chargée sur l'entité sous-jacente.
- Tout appel de méthode inconnu sur la ressource est automatiquement transmis à l'objet `$this->resource` sous-jacent grâce au trait `ForwardsCalls`.

<a name="collections-de-ressources"></a>
### Collections de ressources

Pour transformer une liste d'éléments (tableau, `Collection` ou paginateur), utilisez `Resource::collection()` ou `Resource::fromCollection()` qui retournent une instance de `BlitzPHP\Utilities\Resources\ResourceCollection` :

```php
$users = User::all();

return $this->respondOk(UserResource::collection($users));
```

Vous pouvez également instancier `ResourceCollection` directement :

```php
use BlitzPHP\Utilities\Resources\ResourceCollection;

$collection = new ResourceCollection(UserResource::class, $users);
```

Par défaut, `ResourceCollection::toArray()` encapsule les éléments transformés sous la clé `'data'` :

```json
{
    "data": [
        { "id": 1, "name": "Alice" },
        { "id": 2, "name": "Bob" }
    ]
}
```

Méthodes disponibles sur `ResourceCollection` :

- `collect(): Collection` — Récupère les données brutes sous forme de `BlitzPHP\Utilities\Iterable\Collection`.
- `count(): int` — Retourne le nombre d'éléments.
- `raw(): mixed` — Retourne les données brutes initiales.

<a name="pagination-des-ressources"></a>
### Pagination des ressources

Lorsque vous transmettez une instance de `BlitzPHP\Contracts\Pagination\LengthAwarePaginator` à `Resource::collection()` (ou à `new Resource($paginator)`), les métadonnées de pagination sont extraites automatiquement et placées dans la clé `pagination` :

```php
$paginator = User::paginate(15);

return UserResource::collection($paginator);
```

Structure générée :

```json
{
    "data": [ ... ],
    "pagination": {
        "current_page": 1,
        "per_page": 15,
        "total": 42,
        "last_page": 3,
        "from": 1,
        "to": 15,
        "path": "/api/users",
        "first_page_url": "/api/users?page=1",
        "last_page_url": "/api/users?page=3",
        "next_page_url": "/api/users?page=2",
        "prev_page_url": null
    }
}
```

Vous pouvez personnaliser les champs de pagination extraits en surchargeant la méthode statique `extractPaginationData(LengthAwarePaginator $paginator): array` dans votre classe ressource.

<a name="enveloppe-et-metadonnees"></a>
### Enveloppe, métadonnées et options de sortie

`Resource` et `ResourceCollection` partagent les méthodes fluides suivantes pour enrichir ou modifier la structure JSON finale (`{ data|wrap, meta, pagination, ...additional }`) :

- **`wrap(?string $wrap)`** : définit le nom de la clé racine contenant les données (ex. `->wrap('user')` ou `->wrap('items')`).
- **`with(array $data)`** : ajoute des métadonnées fusionnées dans la clé `'meta'`.
- **`meta(array $data)`** / **`addMeta(array $data)`** : définit ou ajoute des métadonnées dans `'meta'`.
- **`additional(array $data)`** : ajoute des clés directement au niveau racine de la réponse.
- **`preserveNullValues(bool $preserve = true)`** : conserve les attributs ayant la valeur `null` (qui sont filtrés par défaut).
- **`preserveKeys(bool $preserve = true)`** : préserve les clés associatives ou numériques d'origine au lieu de réindexer les tableaux numériques.

```php
return UserResource::collection($users)
    ->wrap('users')
    ->meta(['version' => '1.0'])
    ->additional(['copyright' => 'BlitzPHP'])
    ->preserveKeys();
```

<a name="chargement-conditionnel-des-attributs"></a>
### Chargement conditionnel d'attributs (`ConditionallyLoadsAttributes`)

Le trait `BlitzPHP\Utilities\Resources\ConditionallyLoadsAttributes`, utilisé par `Resource`, fournit de nombreuses méthodes utilitaires pour n'inclure certains attributs ou relations que sous condition.

<div class="collection-method-list" markdown="1">

- [when](#method-when)
- [unless](#method-unless)
- [merge](#method-merge)
- [mergeWhen](#method-mergewhen)
- [mergeUnless](#method-mergeunless)
- [attributes](#method-attributes)
- [whenHas](#method-whenhas)
- [whenNull](#method-whennull)
- [whenNotNull](#method-whennotnull)
- [whenAppended](#method-whenappended)
- [whenLoaded](#method-whenloaded)
- [whenCounted](#method-whencounted)
- [whenAggregated](#method-whenaggregated)
- [whenExistsLoaded](#method-whenexistsloaded)
- [whenPivotLoaded](#method-whenpivotloaded)
- [whenPivotLoadedAs](#method-whenpivotloadedas)
- [hasPivotLoaded](#method-haspivotloaded)
- [hasPivotLoadedAs](#method-haspivotloadedas)

</div>

<a name="method-when"></a>
#### `when(bool $condition, mixed $value, mixed $default = null): mixed`

Retourne `$value` (ou le résultat de la closure si `$value` est appelable) lorsque `$condition` est `true`, sinon `$default` :

```php
'secret' => $this->when($user->isAdmin(), 'valeur-secrete'),
```

<a name="method-unless"></a>
#### `unless(bool $condition, mixed $value, mixed $default = null): mixed`

Inverse de `when()` : inclut `$value` uniquement si `$condition` est `false`.

<a name="method-merge"></a>
#### `merge(mixed $value): mixed`

Évalue et retourne un ensemble de données à fusionner.

<a name="method-mergewhen"></a>
#### `mergeWhen(bool $condition, mixed $value, mixed $default = null): mixed`

Évalue `$value` si `$condition` est vraie, sinon `$default` :

```php
$extra = $this->mergeWhen($this->isAdmin(), [
    'last_login_ip' => $this->last_login_ip,
    'notes'         => $this->notes,
]);
```

<a name="method-mergeunless"></a>
#### `mergeUnless(bool $condition, mixed $value, mixed $default = null): mixed`

Inverse de `mergeWhen()`.

<a name="method-attributes"></a>
#### `attributes(array $attributes): array`

Extrait un sous-ensemble d'attributs depuis `$this->resource->getAttribute(...)` ou `$this->attributes` :

```php
$base = $this->attributes(['id', 'name', 'email']);
```

<a name="method-whenhas"></a>
#### `whenHas(string $attribute, mixed $value = null, mixed $default = null): mixed`

Inclut un attribut uniquement s'il existe sur la ressource (via `$this->attributes` ou `$this->resource->getAttribute()`). Si un seul argument est passé, sa valeur directe est retournée ; sinon `$value` reçoit la valeur de l'attribut.

<a name="method-whennull"></a>
#### `whenNull(mixed $value, mixed $default = null): mixed`

Retourne `$value` (ou `$default`) uniquement lorsque `$value` vaut `null`.

<a name="method-whennotnull"></a>
#### `whenNotNull(mixed $value, mixed $default = null): mixed`

Inclut `$value` uniquement s'il n'est pas `null`.

<a name="method-whenappended"></a>
#### `whenAppended(string $attribute, mixed $value = null, mixed $default = null): mixed`

Inclut un accesseur s'il figure dans `$this->appends` ou si `$this->resource->hasAppended($attribute)` retourne `true`.

<a name="method-whenloaded"></a>
#### `whenLoaded(string $relationship, mixed $value = null, mixed $default = null): mixed`

Inclut une relation uniquement si elle a déjà été chargée (évite les requêtes N+1) :

```php
'author' => $this->whenLoaded('author', fn ($author) => UserResource::make($author)),
'tags'   => $this->whenLoaded('tags'),
```

<a name="method-whencounted"></a>
#### `whenCounted(string $relationship, mixed $value = null, mixed $default = null): mixed`

Inclut le compteur d'une relation (attribut `<relation_en_snake_case>_count`) s'il a été chargé :

```php
'comments_count' => $this->whenCounted('comments'),
```

<a name="method-whenaggregated"></a>
#### `whenAggregated(string $relationship, string $column, string $aggregate, mixed $value = null, mixed $default = null): mixed`

Inclut le résultat d'une agrégation sur une relation (attribut `<relation>_<aggregate>_<column>`) s'il est présent :

```php
'total_amount' => $this->whenAggregated('orders', 'amount', 'sum'),
```

<a name="method-whenexistsloaded"></a>
#### `whenExistsLoaded(string $relationship, mixed $value = null, mixed $default = null): mixed`

Inclut le booléen d'existence d'une relation (attribut `<relation_en_snake_case>_exists`) s'il a été chargé.

<a name="method-whenpivotloaded"></a>
#### `whenPivotLoaded(string $table, mixed $value, mixed $default = null): mixed`

Exécute `$value` si la table pivot `$table` est chargée sous l'accesseur `'pivot'` :

```php
'expires_at' => $this->whenPivotLoaded('role_user', fn () => $this->pivot->expires_at),
```

<a name="method-whenpivotloadedas"></a>
#### `whenPivotLoadedAs(string $accessor, string $table, mixed $value, mixed $default = null): mixed`

Identique à `whenPivotLoaded()`, mais en spécifiant un nom d'accesseur personnalisé à la place de `'pivot'`.

<a name="method-haspivotloaded"></a>
#### `hasPivotLoaded(string $table): bool`

Indique si la table pivot `$table` est chargée sur l'accesseur `'pivot'`.

<a name="method-haspivotloadedas"></a>
#### `hasPivotLoadedAs(string $accessor, string $table): bool`

Indique si la table pivot `$table` est chargée sur l'accesseur `$accessor`.
