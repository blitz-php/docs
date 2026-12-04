---
title: Ressources API
---

<a name="introduction"></a>
## Introduction

Lors de la création d'une API REST, vous devez souvent découpler la représentation interne de vos entités [Wolke ORM](/docs/{version}/wolke) (et de leurs relations) de la structure JSON renvoyée aux clients.

BlitzPHP propose pour cela deux classes dans `BlitzPHP\Utilities\Resources` :

- **`BlitzPHP\Utilities\Resources\Resource`** : transforme une entité (ou tout objet/tableau) en structure prête pour le JSON, en étendant `BlitzPHP\Utilities\Data\DataTransfertObject` et en utilisant le trait `ConditionallyLoadsAttributes`.
- **`BlitzPHP\Utilities\Resources\ResourceCollection`** : transforme une collection d'entités ou un paginateur (`LengthAwarePaginator`) en tableau ou JSON structuré avec enveloppe, métadonnées et pagination.

> **Note**  
> Pour découvrir l'architecture complète des API REST dans BlitzPHP (`RestController`, `ResourceController`, formatage et réponses standardisées), consultez également la documentation [API REST](/docs/{version}/rest).

<a name="creer-une-ressource"></a>
## Créer et utiliser une ressource (`Resource`)

Une classe ressource étend `BlitzPHP\Utilities\Resources\Resource`. Puisqu'elle hérite de `DataTransfertObject` et implémente `Arrayable`, `Jsonable` et `JsonSerializable`, vous disposez de deux approches complémentaires :

1. **Configuration déclarative via DTO** (`$fillable`, `$only`, `$except`, `$appends` et accesseurs `get<Nom>Attribute()`) pour exposer rapidement certains attributs.
2. **Surcharge de `toArray(): array`** (avec `$this->filter([...])`) pour construire explicitement le schéma JSON souhaité et exploiter toutes les méthodes conditionnelles (`whenLoaded()`, `whenCounted()`, etc.).

```php
<?php

namespace App\Resources;

use BlitzPHP\Utilities\Resources\Resource;

class ArticleResource extends Resource
{
    public function toArray(): array
    {
        $data = $this->filter([
            'id'             => $this->id,
            'title'          => $this->title,
            'slug'           => $this->slug,
            'published_at'   => $this->published_at,
            'author'         => $this->whenLoaded('author', fn ($author) => UserResource::make($author)),
            'tags'           => $this->whenLoaded('tags', fn ($tags) => TagResource::collection($tags)),
            'comments_count' => $this->whenCounted('comments'),
        ]);

        return $this->wrap ? [$this->wrap => $data] : $data;
    }
}
```

Instanciez ensuite votre ressource avec `new` ou `make()` :

```php
use App\Entities\Article;
use App\Resources\ArticleResource;

$article = Article::with(['author', 'tags'])->withCount('comments')->findOrFail($id);

return ArticleResource::make($article);
// ou : new ArticleResource($article)
```

Vous pouvez aussi inspecter ou manipuler une instance `Resource` grâce aux méthodes suivantes :

- **`getResource(): mixed`** : retourne l'objet d'origine (`$this->resource`) ou le tableau d'attributs.
- **`raw(): array`** : retourne le tableau brut `$this->attributes`.
- **`isCollection(): bool`** : indique si la ressource a été initialisée à partir d'une liste non associative ou d'un `LengthAwarePaginator`.
- **`relationLoaded(string $relation): bool`** : vérifie si une relation est présente dans `$this->attributes` ou déjà chargée sur `$this->resource`.
- **`only(...$keys)`** / **`except(...$keys)`** : héritées de `DataTransfertObject`, permettent de restreindre dynamiquement les attributs sérialisables.
- **Délégation (`ForwardsCalls`)** : tout appel de méthode inconnu sur la ressource est automatiquement relayé vers `$this->resource`.

> **Note**  
> Par défaut, `Resource` filtre les valeurs `null` lors de la préparation des données (`prepareData()`). Si vous souhaitez conserver les clés ayant la valeur `null`, définissez `protected bool $preserveNullValues = true;` sur votre classe ou appelez `->preserveNullValues()` sur l'instance.

<a name="collections-de-ressources"></a>
## Collections de ressources (`ResourceCollection`)

Pour transformer une collection Wolke (`BlitzPHP\Wolke\Collection`), une collection standard ou un tableau d'entités, utilisez `Resource::collection()` ou `Resource::fromCollection()`, qui retournent une instance de `BlitzPHP\Utilities\Resources\ResourceCollection` :

```php
use App\Entities\Article;
use App\Resources\ArticleResource;

$articles = Article::with('author')->where('published', true)->get();

return ArticleResource::collection($articles);
```

Vous pouvez également instancier directement `ResourceCollection` :

```php
use BlitzPHP\Utilities\Resources\ResourceCollection;

$collection = new ResourceCollection(ArticleResource::class, $articles);
```

Par défaut, `ResourceCollection::toArray()` encapsule les éléments sous la clé `'data'` :

```json
{
    "data": [
        { "id": 1, "title": "Découvrir BlitzPHP" },
        { "id": 2, "title": "Maîtriser Wolke ORM" }
    ]
}
```

Si vous souhaitez conserver les clés associatives ou numériques d'origine (par exemple après un `keyBy()`), appelez `->preserveKeys()` sur la collection de ressources (ou définissez `protected bool $preserveKeys = true;` sur la ressource).

Méthodes utilitaires sur `ResourceCollection` :

- **`collect(): Collection`** : retourne les données source sous forme de `BlitzPHP\Utilities\Iterable\Collection`.
- **`count(): int`** : retourne le nombre d'éléments.
- **`raw(): mixed`** : retourne les données brutes passées au constructeur.

<a name="pagination-avec-resourcecollection"></a>
## Pagination avec `ResourceCollection`

Lorsque vous passez un objet implémentant `BlitzPHP\Contracts\Pagination\LengthAwarePaginator` (par exemple le résultat de `Article::paginate()`) à `ArticleResource::collection($paginator)` (ou même à `new ArticleResource($paginator)`), les métadonnées de pagination sont automatiquement extraites via `Resource::extractPaginationData()` et placées sous la clé `pagination` :

```php
$paginator = Article::with('author')->paginate(15);

return ArticleResource::collection($paginator);
```

Structure JSON produite :

```json
{
    "data": [
        { "id": 1, "title": "Découvrir BlitzPHP" }
    ],
    "pagination": {
        "current_page": 1,
        "per_page": 15,
        "total": 42,
        "last_page": 3,
        "from": 1,
        "to": 15,
        "path": "https://example.com/api/articles",
        "first_page_url": "https://example.com/api/articles?page=1",
        "last_page_url": "https://example.com/api/articles?page=3",
        "next_page_url": "https://example.com/api/articles?page=2",
        "prev_page_url": null
    }
}
```

Vous pouvez personnaliser le format de la clé `pagination` en surchargeant la méthode statique `extractPaginationData(LengthAwarePaginator $paginator): array` dans votre classe ressource.

<a name="chargement-conditionnel-des-attributs"></a>
## Chargement conditionnel (`ConditionallyLoadsAttributes`)

Le trait `BlitzPHP\Utilities\Resources\ConditionallyLoadsAttributes` évite d'exposer des champs sensibles ou de déclencher des requêtes SQL N+1 inutiles en n'incluant certains attributs que lorsque les données correspondantes sont disponibles.

<a name="attributs-conditionnels"></a>
### Attributs et fusions conditionnelles

- **`when(bool $condition, mixed $value, mixed $default = null)`** : retourne `$value` (ou le résultat de la closure si `$value` est appelable) si `$condition` est vraie, sinon `$default`.
- **`unless(bool $condition, mixed $value, mixed $default = null)`** : inverse de `when()`.
- **`whenHas(string $attribute, mixed $value = null, mixed $default = null)`** : inclut l'attribut uniquement s'il existe dans `$this->attributes` ou via `$this->resource->getAttribute($attribute)`.
- **`whenNull($value, $default = null)`** / **`whenNotNull($value, $default = null)`** : inclut une valeur selon qu'elle soit `null` ou non.
- **`whenAppended(string $attribute, mixed $value = null, mixed $default = null)`** : inclut un attribut calculé uniquement s'il est présent dans `$this->appends` ou si `$this->resource->hasAppended($attribute)` vaut `true`.
- **`merge($value)`**, **`mergeWhen($condition, $value, $default = null)`**, **`mergeUnless($condition, $value, $default = null)`** : évalue des ensembles de données conditionnels.
- **`attributes(array $attributes)`** : extrait plusieurs attributs d'un coup depuis `$this->resource->getAttribute()` ou `$this->attributes`.

```php
$data = $this->filter([
    'id'         => $this->id,
    'name'       => $this->name,
    'secret_key' => $this->when($isOwner, fn () => $this->secret_key),
    'bio'        => $this->whenNotNull($this->bio),
    'nickname'   => $this->whenHas('nickname'),
]);
```

<a name="chargement-conditionnel-des-relations"></a>
### Relations (`whenLoaded`)

La méthode `whenLoaded()` n'inclut une relation que si celle-ci a déjà été chargée (via `with()` sur la requête ou `load()` sur l'entité), prévenant ainsi le problème de requêtes N+1 :

```php
// Retourne l'entité ou le tableau brut de la relation si chargée
'comments' => $this->whenLoaded('comments'),

// Ou transforme la relation chargée avec une autre ressource (et gère le cas null)
'author' => $this->whenLoaded('author', fn ($author) => UserResource::make($author)),
'tags'   => $this->whenLoaded('tags', fn ($tags) => TagResource::collection($tags)),
```

Si la relation n'a pas été chargée (et qu'aucune valeur `$default` n'est passée), la valeur retournée est `null`. Si vous souhaitez conserver la clé avec `null` uniquement lorsque la relation est chargée mais vide tout en l'omettant sinon, utilisez `preserveNullValues(false)` (comportement par défaut) ou passez une valeur par défaut explicite.

<a name="compteurs-agregats-et-existence"></a>
### Compteurs, agrégats et existence (`whenCounted`, `whenAggregated`, `whenExistsLoaded`)

Lorsque vous utilisez `withCount()`, `withSum()`, `withAvg()`, `withMin()`, `withMax()` ou `withExists()` avec [Wolke ORM](/docs/{version}/wolke-relations), utilisez les helpers dédiés pour n'exposer ces valeurs que si la requête les a effectivement chargées :

```php
// Requête Wolke :
$articles = Article::withCount('comments')
    ->withSum('donations', 'amount')
    ->withExists('bookmarks')
    ->get();
```

Dans `ArticleResource` :

```php
$data = $this->filter([
    'id'              => $this->id,
    'title'           => $this->title,
    // Cherche 'comments_count' dans $this->attributes
    'comments_count'  => $this->whenCounted('comments'),
    // Cherche 'donations_sum_amount' dans $this->attributes
    'total_donations' => $this->whenAggregated('donations', 'amount', 'sum'),
    // Cherche 'bookmarks_exists' dans $this->attributes
    'is_bookmarked'   => $this->whenExistsLoaded('bookmarks'),
]);
```

Chaque méthode accepte optionnellement un callback de transformation et une valeur par défaut :

```php
'comments_count' => $this->whenCounted('comments', fn (int $count) => $count, 0),
```

<a name="attributs-de-table-pivot"></a>
### Attributs de table pivot (`whenPivotLoaded`, `whenPivotLoadedAs`)

Pour les relations *plusieurs à plusieurs* (`belongsToMany`), incluez les colonnes de la table pivot uniquement lorsque la ressource a été chargée via cette relation :

```php
class RoleResource extends Resource
{
    public function toArray(): array
    {
        return $this->filter([
            'id'         => $this->id,
            'name'       => $this->name,
            // Vérifie l'accesseur 'pivot' et la table 'role_user'
            'expires_at' => $this->whenPivotLoaded('role_user', fn () => $this->attributes['pivot']->expires_at),
            // Avec un nom d'accesseur pivot personnalisé (->as('membership'))
            'joined_at'  => $this->whenPivotLoadedAs('membership', 'role_user', fn () => $this->attributes['membership']->created_at),
        ]);
    }
}
```

Les méthodes booléennes `hasPivotLoaded(string $table)` et `hasPivotLoadedAs(string $accessor, string $table)` sont également disponibles si vous avez besoin de tester la présence du pivot dans votre propre logique.

<a name="enveloppe-et-metadonnees"></a>
## Enveloppe et métadonnées

<a name="personnalisation-de-l-enveloppe"></a>
### Personnalisation de l'enveloppe (`$wrap`, `wrap()`)

- Sur une **`Resource`** unitaire, `$wrap` vaut `null` par défaut : `toArray()` retourne directement les attributs sans clé englobante. Vous pouvez définir `protected ?string $wrap = 'user';` dans votre classe ou appeler `->wrap('user')` sur l'instance (et `->wrap(null)` pour retirer l'enveloppe).
- Sur une **`ResourceCollection`**, les éléments sont enveloppés sous la clé `'data'` par défaut. Appelez `->wrap('articles')` pour remplacer `'data'` par une clé personnalisée :

```php
return ArticleResource::make($article)->wrap('article');
// { "article": { "id": 1, "title": "..." } }

return ArticleResource::collection($articles)->wrap('articles');
// { "articles": [ ... ] }
```

<a name="ajouter-des-metadonnees"></a>
### Ajouter des métadonnées (`with()`, `meta()`, `addMeta()`, `additional()`)

`Resource` et `ResourceCollection` proposent plusieurs méthodes fluides pour enrichir la réponse JSON finale (dont la structure suit le schéma `{ data|wrap, meta, pagination, ...additional }`) :

- **`with(array $data)`** et **`addMeta(array $data)`** : fusionnent des données dans la clé `'meta'`.
- **`meta(array $data)`** : remplace le contenu de la clé `'meta'`.
- **`additional(array $data)`** : fusionne des clés directement à la **racine** de la réponse JSON.

```php
return ArticleResource::collection($paginator)
    ->with(['api_version' => 'v2'])
    ->addMeta(['locale' => 'fr'])
    ->additional([
        'status'  => 'success',
        'message' => 'Liste des articles récupérée.',
    ]);
```

Structure JSON résultante :

```json
{
    "data": [ ... ],
    "meta": {
        "api_version": "v2",
        "locale": "fr"
    },
    "pagination": { ... },
    "status": "success",
    "message": "Liste des articles récupérée."
}
```
