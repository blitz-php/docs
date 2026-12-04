---
title: Relations
---

<a name="introduction"></a>
## Introduction

Les tables d'une base de données relationnelle sont souvent liées entre elles (un utilisateur possède plusieurs articles, un article appartient à un auteur, une commande contient plusieurs produits, etc.).

Dans Wolke, les relations sont définies comme des **méthodes** sur vos classes d'entités. Parce qu'elles retournent des instances étendant `BlitzPHP\Wolke\Relations\Relation`, elles agissent aussi comme des [constructeurs de requêtes](/docs/{version}/wolke#contraintes-supplementaires) : vous pouvez chaîner n'importe quelle contrainte sur la méthode de relation avant d'exécuter la requête, ou accéder au nom de la relation comme une propriété dynamique pour obtenir le résultat hydraté.

```php
// Accès sous forme de propriété dynamique (chargement paresseux si non encore chargée)
$posts = $user->posts;

// Accès sous forme de méthode pour filtrer la requête
$publishedPosts = $user->posts()->where('published', true)->get();
```

<a name="types-de-relations"></a>
## Types de relations

<a name="un-a-un"></a>
### Un à un (`HasOne` / `BelongsTo`)

Une relation **un à un** associe une entité à exactement une autre entité (par exemple, un `User` possède un `Phone`). Définissez la méthode `phone()` sur l'entité `User` à l'aide de `hasOne()` (qui retourne une instance de `BlitzPHP\Wolke\Relations\HasOne`) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\Relations\HasOne;

class User extends Entity
{
    /**
     * Récupère le téléphone associé à l'utilisateur.
     */
    public function phone(): HasOne
    {
        return $this->hasOne(Phone::class);
    }
}
```

Par convention, Wolke suppose que la table `phones` contient une colonne de clé étrangère `user_id` faisant référence à la colonne `id` de la table `users`. Vous pouvez surcharger ces clés en second et troisième arguments :

```php
return $this->hasOne(Phone::class, 'foreign_key', 'local_key');
```

<a name="un-a-un-inverse"></a>
#### Définir l'inverse de la relation (`BelongsTo`)

Depuis l'entité `Phone`, définissez la relation inverse vers `User` avec `belongsTo()` (qui retourne une instance de `BlitzPHP\Wolke\Relations\BelongsTo`) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\Relations\BelongsTo;

class Phone extends Entity
{
    /**
     * Récupère l'utilisateur propriétaire du téléphone.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

Wolke déduit le nom de la clé étrangère à partir du nom de la méthode de relation suffixé par `_` et du nom de la clé primaire du modèle lié (ici `user_id`). Vous pouvez personnaliser la clé étrangère et la clé propriétaire :

```php
return $this->belongsTo(User::class, 'foreign_key', 'owner_key');
```

<a name="un-a-plusieurs"></a>
### Un à plusieurs (`HasMany` / `BelongsTo`)

Une relation **un à plusieurs** permet à une entité parente de posséder un nombre quelconque d'entités enfants (par exemple, un `Post` possède plusieurs `Comment`). Utilisez `hasMany()` (instance de `BlitzPHP\Wolke\Relations\HasMany`) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\Relations\HasMany;

class Post extends Entity
{
    /**
     * Récupère les commentaires de l'article.
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class);
    }
}
```

La relation inverse sur `Comment` utilise également `belongsTo()` :

```php
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class);
}
```

> **Note**  
> Vous pouvez convertir dynamiquement une relation `HasMany` en `HasOne` en appelant la méthode `one()` : `$post->comments()->one()->latestOfMany()`.

<a name="has-one-of-many"></a>
### Has One of Many (`CanBeOneOfMany`)

Lorsqu'une entité possède plusieurs enregistrements liés mais que vous souhaitez récupérer un seul modèle selon un critère d'agrégation (le plus récent, le plus ancien, le montant maximal, etc.), utilisez le trait `BlitzPHP\Wolke\Relations\Concerns\CanBeOneOfMany` intégré dans `HasOne`, `HasOneThrough` et `MorphOne` :

```php
// Récupère la dernière commande (plus grand `id`)
public function latestOrder(): HasOne
{
    return $this->hasOne(Order::class)->latestOfMany();
}

// Récupère la première commande (plus petit `id`)
public function oldestOrder(): HasOne
{
    return $this->hasOne(Order::class)->oldestOfMany();
}

// Récupère la commande au prix le plus élevé
public function largestOrder(): HasOne
{
    return $this->hasOne(Order::class)->ofMany('price', 'MAX');
}
```

Vous pouvez aussi passer plusieurs colonnes de départage ou une closure de contrainte à `ofMany()` :

```php
public function latestPublishedPost(): HasOne
{
    return $this->hasOne(Post::class)->ofMany([
        'published_at' => 'MAX',
        'id'           => 'MAX',
    ], function ($query) {
        $query->where('published_at', '<', date('Y-m-d H:i:s'));
    });
}
```

<a name="has-one-through-et-has-many-through"></a>
### Has One Through et Has Many Through

Les relations **through** (`BlitzPHP\Wolke\Relations\HasOneThrough` et `BlitzPHP\Wolke\Relations\HasManyThrough`) permettent d'accéder à des entités distantes via une entité intermédiaire. Par exemple, un `Project` possède plusieurs `Deployment` à travers `Environment` :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\Relations\HasManyThrough;

class Project extends Entity
{
    /**
     * Récupère tous les déploiements du projet.
     */
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(Deployment::class, Environment::class);
    }
}
```

Signature complète pour personnaliser toutes les clés :

```php
return $this->hasManyThrough(
    Deployment::class,
    Environment::class,
    'project_id',     // Clé étrangère sur la table environments
    'environment_id', // Clé étrangère sur la table deployments
    'id',             // Clé locale sur la table projects
    'id'              // Clé locale sur la table environments
);
```

De la même manière, `hasOneThrough()` relie une entité à une seule entité distante à travers un modèle intermédiaire (ex: un `Mechanic` accède au `Owner` à travers `Car`).

<a name="syntaxe-fluide-through"></a>
#### Syntaxe fluide avec `through()` (`PendingHasThroughRelationship`)

Si les relations intermédiaires existent déjà sur vos entités, vous pouvez les réutiliser grâce à `through()` (retournant `BlitzPHP\Wolke\PendingHasThroughRelationship`) ou aux méthodes dynamiques `through*()` :

```php
public function deployments(): HasManyThrough
{
    return $this->through('environments')->has('deployments');

    // Ou via l'appel magique dynamique :
    // return $this->throughEnvironments()->hasDeployments();
}
```

> **Note**  
> Si le modèle intermédiaire utilise `SoftDeletes`, les enregistrements intermédiaires supprimés de façon douce sont exclus par défaut. Appelez `->withTrashedParents()` sur la relation pour les inclure.

<a name="plusieurs-a-plusieurs"></a>
### Plusieurs à plusieurs (`BelongsToMany`)

Une relation **plusieurs à plusieurs** relie deux entités via une table intermédiaire (pivot). Par exemple, un `User` possède plusieurs `Role`, et un `Role` appartient à plusieurs `User`.

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\Relations\BelongsToMany;

class User extends Entity
{
    /**
     * Les rôles attribués à l'utilisateur.
     */
    public function roles(): BelongsToMany
    {
        return $this->belongsToMany(Role::class);
    }
}
```

Par convention, Wolke détermine le nom de la table pivot en classant alphabétiquement les noms des deux modèles en *snake_case* au singulier séparés par un tiret bas (`role_user`). Vous pouvez personnaliser la table et les clés :

```php
return $this->belongsToMany(
    Role::class,
    'user_roles',     // Table pivot
    'user_id',        // Clé étrangère du modèle courant dans le pivot
    'role_id',        // Clé étrangère du modèle lié dans le pivot
    'id',             // Clé parente sur users
    'id'              // Clé liée sur roles
);
```

<a name="recuperer-les-colonnes-pivot"></a>
#### Récupérer et filtrer les colonnes de la table pivot

Chaque modèle récupéré via `belongsToMany` reçoit automatiquement un attribut `pivot` contenant les clés étrangères :

```php
foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}
```

Pour récupérer des colonnes supplémentaires ou activer les horodatages sur la table pivot :

```php
return $this->belongsToMany(Role::class)
    ->withPivot('active', 'assigned_by')
    ->withTimestamps();
```

Pour renommer l'accesseur `pivot` (par exemple en `subscription`) :

```php
return $this->belongsToMany(Podcast::class)
    ->as('subscription')
    ->withTimestamps();
```

Vous pouvez également filtrer et trier les résultats en fonction des colonnes de la table pivot grâce aux méthodes dédiées de `BelongsToMany` :

- `wherePivot()`, `orWherePivot()` ;
- `wherePivotIn()`, `orWherePivotIn()`, `wherePivotNotIn()`, `orWherePivotNotIn()` ;
- `wherePivotNull()`, `orWherePivotNull()`, `wherePivotNotNull()`, `orWherePivotNotNull()` ;
- `wherePivotBetween()`, `orWherePivotBetween()`, `wherePivotNotBetween()`, `orWherePivotNotBetween()` ;
- `orderByPivot()`, `orderByPivotDesc()` ;
- `withPivotValue('is_primary', 1)` (filtre et définit automatiquement la valeur lors de l'attachement).

<a name="modeles-pivot-personnalises"></a>
#### Modèles pivot personnalisés (`Pivot` et `MorphPivot`)

Pour ajouter des casts, des mutateurs ou des événements à une table intermédiaire, créez une entité pivot étendant `BlitzPHP\Wolke\Relations\Pivot` (ou `MorphPivot` pour les relations polymorphes) à l'aide de Klinge :

```shell
php klinge make:entity RoleUser --pivot
# Ou pour un pivot polymorphe :
php klinge make:entity Taggable --morph-pivot
```

Associez ensuite ce modèle pivot personnalisé avec `using()` :

```php
return $this->belongsToMany(Role::class)
    ->using(RoleUser::class)
    ->withPivot('expires_at');
```

<a name="relations-polymorphes"></a>
### Relations polymorphes

Une relation polymorphe permet à une entité enfant d'appartenir à plusieurs types d'entités parentes sur une seule association.

<a name="un-a-un-polymorphe"></a>
#### Un à un polymorphe (`MorphOne` / `MorphTo`)

Par exemple, un `Post` et un `User` peuvent tous deux posséder une `Image` via la relation `imageable` (colonnes `imageable_id` et `imageable_type` sur la table `images`) :

```php
// App\Entities\Image
class Image extends Entity
{
    public function imageable(): MorphTo
    {
        return $this->morphTo();
    }
}

// App\Entities\Post et App\Entities\User
public function image(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable');
}
```

<a name="un-a-plusieurs-polymorphe"></a>
#### Un à plusieurs polymorphe (`MorphMany` / `MorphTo`)

Un `Post` et une `Video` peuvent tous deux posséder plusieurs `Comment` via `commentable` :

```php
// App\Entities\Comment
class Comment extends Entity
{
    public function commentable(): MorphTo
    {
        return $this->morphTo();
    }
}

// App\Entities\Post et App\Entities\Video
public function comments(): MorphMany
{
    return $this->morphMany(Comment::class, 'commentable');
}
```

> **Note**  
> Comme `HasMany`, `MorphMany` dispose d'une méthode `one()` qui convertit la relation en `MorphOne`, et `MorphOne` supporte `ofMany()`, `latestOfMany()` et `oldestOfMany()`.

<a name="plusieurs-a-plusieurs-polymorphe"></a>
#### Plusieurs à plusieurs polymorphe (`MorphToMany`)

Si des `Post` et des `Video` partagent une même table `tags` via la table pivot `taggables` (`tag_id`, `taggable_id`, `taggable_type`) :

```php
// App\Entities\Post et App\Entities\Video
public function tags(): MorphToMany
{
    return $this->morphToMany(Tag::class, 'taggable');
}

// App\Entities\Tag (relations inverses)
public function posts(): MorphToMany
{
    return $this->morphedByMany(Post::class, 'taggable');
}

public function videos(): MorphToMany
{
    return $this->morphedByMany(Video::class, 'taggable');
}
```

<a name="types-polymorphes-personnalises"></a>
#### Types polymorphes personnalisés (`morphMap` et `enforceMorphMap`)

Par défaut, Wolke stocke le nom complet de la classe (ex: `App\Entities\Post`) dans la colonne `*_type`. Pour découpler votre base de données de l'arborescence de vos classes PHP, enregistrez une table de correspondance avec `Relation::morphMap()` ou imposez-la strictement avec `Relation::enforceMorphMap()` :

```php
use App\Entities\Post;
use App\Entities\Video;
use BlitzPHP\Wolke\Relations\Relation;

Relation::enforceMorphMap([
    'post'  => Post::class,
    'video' => Video::class,
]);
```

Si `Relation::enforceMorphMap()` (ou `Relation::requireMorphMap()`) est actif et qu'une entité non mappée tente d'utiliser une relation polymorphe, Wolke lève une `BlitzPHP\Wolke\Exceptions\ClassMorphViolationException`.

<a name="relations-dynamiques"></a>
### Relations dynamiques (`resolveRelationUsing`)

Vous pouvez ajouter des relations à une entité à l'exécution (utile dans les packages ou modules) grâce à `resolveRelationUsing()` :

```php
use App\Entities\Order;
use App\Entities\User;

User::resolveRelationUsing('orders', function (User $user) {
    return $user->hasMany(Order::class);
});
```

<a name="modeles-par-defaut"></a>
### Modèles par défaut (`withDefault`)

Les relations `belongsTo`, `hasOne`, `hasOneThrough` et `morphOne` utilisent le trait `BlitzPHP\Wolke\Relations\Concerns\SupportsDefaultModels`. Vous pouvez retourner une entité par défaut au lieu de `null` lorsqu'aucun modèle lié n'existe :

```php
public function author(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault([
        'name' => 'Auteur invité',
    ]);
}
```

`withDefault()` accepte `true` (retourne une instance vide), un tableau d'attributs, ou une closure recevant `($instance, $parent)`.

<a name="relations-inverses-chaperone"></a>
### Relations inverses automatiques (`chaperone` / `inverse`)

Sur les relations `HasOne`, `HasMany`, `MorphOne` et `MorphMany` (trait `SupportsInverseRelations`), vous pouvez appeler `chaperone()` (ou son alias `inverse()`) pour hydrater automatiquement la relation inverse sur chaque modèle enfant avec l'instance parente déjà en mémoire, évitant ainsi des requêtes répétées vers le parent :

```php
public function posts(): HasMany
{
    return $this->hasMany(Post::class)->chaperone();
}
```

Lorsque vous accédez à `$post->user` après avoir parcouru `$user->posts`, aucune requête SQL supplémentaire n'est exécutée. Vous pouvez désactiver ce comportement pour une requête spécifique via `->withoutChaperone()` (ou `->withoutInverse()`).

<a name="requetes-sur-les-relations"></a>
## Requêtes sur les relations

<a name="verification-d-existence"></a>
### Vérification d'existence (`has`, `whereHas`, `doesntHave`)

Le trait `BlitzPHP\Wolke\Concerns\QueriesRelationships` fournit de nombreuses méthodes sur `Builder` pour filtrer vos entités selon leurs relations :

```php
// Articles ayant au moins 1 commentaire
$posts = Post::has('comments')->get();

// Articles ayant au moins 3 commentaires
$posts = Post::has('comments', '>=', 3)->get();

// Relations imbriquées (avec notation par points)
$posts = Post::has('comments.votes')->get();

// Filtrer les relations via une closure
$posts = Post::whereHas('comments', function ($query) {
    $query->where('content', 'like', '%code%');
})->get();

// Filtrer ET charger avec empressement avec la même contrainte
$posts = Post::withWhereHas('comments', function ($query) {
    $query->where('approved', true);
})->get();
```

Pour rechercher les entités **sans** relation correspondante :

```php
$posts = Post::doesntHave('comments')->get();

$posts = Post::whereDoesntHave('comments', function ($query) {
    $query->where('banned', 1);
})->get();
```

Des variantes `orHas()`, `orWhereHas()`, `orDoesntHave()` et `orWhereDoesntHave()` sont également disponibles, ainsi que des raccourcis pour une condition simple sur colonne :

```php
$posts = Post::whereRelation('comments', 'is_approved', true)->get();
$posts = Post::withWhereRelation('comments', 'is_approved', true)->get();
$posts = Post::whereDoesntHaveRelation('comments', 'is_spam', true)->get();
```

<a name="requetes-inverses-simplifiees"></a>
### Requêtes inverses simplifiées (`whereBelongsTo`, `whereAttachedTo`)

```php
// Articles appartenant à un utilisateur (ou à une collection d'utilisateurs)
$posts = Post::whereBelongsTo($user)->get();
$posts = Post::whereBelongsTo($users, 'author')->get();

// Utilisateurs attachés à un ou plusieurs rôles (relation BelongsToMany)
$users = User::whereAttachedTo($role)->get();
```

<a name="requetes-polymorphes"></a>
### Requêtes sur les relations polymorphes

Pour interroger les relations `MorphTo`, utilisez `hasMorph()`, `whereHasMorph()`, `doesntHaveMorph()`, `whereDoesntHaveMorph()`, `whereMorphRelation()`, `whereMorphedTo()` et `whereNotMorphedTo()` :

```php
use App\Entities\Comment;
use App\Entities\Post;
use App\Entities\Video;

// Commentaires liés à un Post ou une Video contenant un mot-clé
$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function ($query, string $type) {
        $column = $type === Post::class ? 'title' : 'name';
        $query->where($column, 'like', '%BlitzPHP%');
    }
)->get();

// Utiliser '*' pour tous les types polymorphes présents en base
$comments = Comment::whereHasMorph('commentable', '*', function ($query) {
    $query->where('published', true);
})->get();

// Commentaires liés directement à une instance donnée
$comments = Comment::whereMorphedTo('commentable', $post)->get();
```

<a name="comptage-et-agregation"></a>
### Comptage et agrégation de modèles liés

Sans charger les modèles liés en mémoire, vous pouvez ajouter des sous-requêtes de comptage ou d'agrégation à vos entités grâce à `withCount()`, `withMin()`, `withMax()`, `withSum()`, `withAvg()`, `withExists()` et `withAggregate()` :

```php
$posts = Post::withCount('comments')->get();

foreach ($posts as $post) {
    echo $post->comments_count;
}
```

Vous pouvez passer plusieurs relations, des closures de contrainte, ou des alias avec `as` :

```php
$posts = Post::withCount([
    'votes',
    'comments as active_comments_count' => fn ($query) => $query->where('approved', true),
])->get();

// Agrégations sur colonnes
$posts = Post::withSum('payments', 'amount')
    ->withMax('comments', 'likes')
    ->withExists('featuredImage')
    ->get();
```

Si l'entité (ou une [Collection Wolke](/docs/{version}/wolke-collections)) est déjà chargée, utilisez les équivalents différés : `loadCount()`, `loadSum()`, `loadAvg()`, `loadMin()`, `loadMax()`, `loadExists()`, `loadAggregate()`, ainsi que `loadMorphCount()`, `loadMorphSum()`, `loadMorphAvg()`, `loadMorphMin()` et `loadMorphMax()`.

<a name="chargement-empresse"></a>
## Chargement empressé (Eager Loading)

Lorsque vous accédez à une relation comme propriété (`$book->author`) dans une boucle sur plusieurs entités, Wolke exécute par défaut une requête SQL à chaque itération : c'est le problème des **requêtes N+1**.

<a name="resoudre-le-probleme-n-plus-1"></a>
### Résoudre le problème N+1 avec `with()`

Utilisez `with()` pour précharger les relations en une seule requête supplémentaire :

```php
$books = Book::with('author')->get();

foreach ($books as $book) {
    echo $book->author->name;
}
```

Vous pouvez charger plusieurs relations, des relations imbriquées ou ne sélectionner que certaines colonnes (en veillant à toujours inclure la clé primaire et les clés étrangères nécessaires) :

```php
// Plusieurs relations et relations imbriquées
$books = Book::with(['author.contacts', 'publisher'])->get();

// Sélection spécifique de colonnes
$books = Book::with('author:id,name')->get();
```

Vous pouvez aussi définir des relations à charger systématiquement sur une entité via les propriétés `$with` et `$withCount`, puis les modifier ponctuellement avec `without()`, `withOnly()`, `withoutEagerLoad()` ou `withoutEagerLoads()`.

<a name="contraintes-de-chargement-empresse"></a>
### Contraintes de chargement empressé

```php
$users = User::with(['posts' => function ($query) {
    $query->where('title', 'like', '%first%')->orderBy('created_at', 'desc');
}])->get();
```

<a name="chargement-empresse-differe"></a>
### Chargement empressé différé (`load`, `loadMissing`, `loadMorph`)

Si vous possédez déjà une entité ou une collection, chargez des relations après coup :

```php
// Charge les relations
$book->load('author', 'publisher');

// Charge uniquement si la relation n'est pas déjà chargée
$book->loadMissing('author');

// Charge des relations spécifiques selon le type d'une relation polymorphe
$comments->loadMorph('commentable', [
    Post::class  => ['author'],
    Video::class => ['category'],
]);
```

<a name="chargement-automatique-et-prevention-n-plus-1"></a>
### Chargement automatique et prévention du chargement paresseux

Wolke offre deux approches pour éliminer définitivement les problèmes N+1 :

1. **Empêcher le chargement paresseux** (idéal en développement pour détecter les oublis de `with()`) :

```php
use BlitzPHP\Wolke\Model;

Model::preventLazyLoading(! on_prod());
```

Lorsqu'une relation non chargée est accédée sur un modèle récupéré, Wolke lève une `BlitzPHP\Wolke\Exceptions\LazyLoadingViolationException` (ou exécute le callback défini avec `Model::handleLazyLoadingViolationUsing(...)`).

2. **Chargement empressé automatique** (charge automatiquement la relation pour toute la collection dès le premier accès) :

```php
Model::automaticallyEagerLoadRelationships();

// Ou sur une collection/entité précise :
$users = User::all()->withRelationshipAutoloading();
```

<a name="insertion-et-mise-a-jour-de-modeles-lies"></a>
## Insertion et mise à jour de modèles liés

<a name="methodes-save-et-create"></a>
### Méthodes `save()` et `create()`

Sur les relations `HasOne`, `HasMany`, `MorphOne`, `MorphMany`, `BelongsToMany` et `MorphToMany`, utilisez `save()`, `saveMany()`, `create()`, `createMany()` (ainsi que leurs variantes `*Quietly()`, `forceCreate()`, `make()` et `makeMany()`) :

```php
$comment = new Comment(['message' => 'Super article !']);

$post = Post::find(1);
$post->comments()->save($comment);

// Ou directement via un tableau d'attributs :
$post->comments()->create([
    'message' => 'Un autre commentaire.',
]);

// Plusieurs enregistrements d'un coup :
$post->comments()->createMany([
    ['message' => 'Premier commentaire'],
    ['message' => 'Deuxième commentaire'],
]);
```

Pour sauvegarder récursivement une entité **et** toutes ses relations modifiées en mémoire, appelez `$user->push()` (ou `pushQuietly()`).

<a name="relations-belongs-to"></a>
### Relations `BelongsTo` et `MorphTo` (`associate` / `dissociate`)

```php
$account = Account::find(10);

$user->account()->associate($account);
$user->save();

// Détacher la relation (met la clé étrangère à null)
$user->account()->dissociate();
$user->save();
```

<a name="tables-intermediaires-pivot"></a>
### Gestion des tables intermédiaires (`InteractsWithPivotTable`)

Sur les relations `BelongsToMany` et `MorphToMany`, le trait `BlitzPHP\Wolke\Relations\Concerns\InteractsWithPivotTable` fournit toutes les méthodes pour gérer les liens dans la table pivot :

<a name="attacher-et-detacher"></a>
#### Attacher et détacher (`attach` / `detach`)

```php
$user = User::find(1);

// Attacher un rôle (avec colonnes pivot optionnelles)
$user->roles()->attach($roleId);
$user->roles()->attach($roleId, ['expires' => $expires]);

// Attacher plusieurs rôles avec leurs attributs pivot respectifs
$user->roles()->attach([
    1 => ['expires' => $expires],
    2 => ['expires' => $expires],
]);

// Détacher un ou plusieurs rôles
$user->roles()->detach($roleId);
$user->roles()->detach([1, 2, 3]);

// Détacher tous les rôles
$user->roles()->detach();
```

<a name="synchroniser-et-basculer"></a>
#### Synchroniser et basculer (`sync`, `syncWithoutDetaching`, `toggle`)

```php
// Ne conserve que les IDs fournis (détache les autres)
$changes = $user->roles()->sync([1, 2, 3]);
// Retourne ['attached' => [...], 'detached' => [...], 'updated' => [...]]

// Synchroniser avec des attributs pivot individuels
$user->roles()->sync([1 => ['expires' => true], 2]);

// Synchroniser sans détacher les rôles existants
$user->roles()->syncWithoutDetaching([1, 2, 3]);

// Synchroniser en appliquant les mêmes valeurs pivot à tous les IDs
$user->roles()->syncWithPivotValues([1, 2, 3], ['active' => true]);

// Basculer : attache les absents, détache les présents
$user->roles()->toggle([1, 2, 3]);
```

<a name="mettre-a-jour-une-ligne-pivot"></a>
#### Mettre à jour une ligne pivot existante (`updateExistingPivot`)

```php
$user->roles()->updateExistingPivot($roleId, [
    'active' => false,
]);
```

<a name="toucher-les-horodatages-parents"></a>
### Toucher les horodatages parents (`$touches`)

Lorsqu'une entité enfant est modifiée ou supprimée, vous pouvez automatiquement mettre à jour la colonne `updated_at` de ses entités parentes en listant les noms des relations dans `$touches` :

```php
class Comment extends Entity
{
    protected array $touches = ['post'];

    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

Pour désactiver temporairement cette propagation, utilisez `Model::withoutTouching(fn () => ...)` ou `Model::withoutTouchingOn([Comment::class], fn () => ...)`.
