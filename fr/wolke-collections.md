---
title: Collections
---

<a name="introduction"></a>
## Introduction

Toutes les requêtes Wolke retournant plusieurs résultats (via `get()`, `all()`, `findMany()`, ou les relations *un à plusieurs* / *plusieurs à plusieurs*) renvoient une instance de `BlitzPHP\Wolke\Collection`.

Cette classe étend la collection utilitaire de base `BlitzPHP\Utilities\Iterable\Collection` et implémente `BlitzPHP\Contracts\Queue\QueueableCollection`. Vous disposez donc automatiquement de toutes les méthodes standard des collections (comme `filter()`, `each()`, `reduce()`, `sortBy()`, `groupBy()`, `pluck()`, etc.) ainsi que d'un ensemble de méthodes spécialement adaptées aux entités Wolke.

```php
use App\Entities\User;

$users = User::where('active', 1)->get();

foreach ($users as $user) {
    echo $user->name;
}
```

<a name="conversion-vers-une-collection-de-base"></a>
### Conversion vers une collection de base

Certaines opérations sur une collection Wolke retournent des valeurs qui ne sont plus des entités (identifiants, chaînes, tableaux imbriqués). Les méthodes suivantes de `BlitzPHP\Wolke\Collection` basculent automatiquement vers la collection de base `BlitzPHP\Utilities\Iterable\Collection` (`$this->toBase()`) :

- `collapse()`, `countBy()`, `flatten()`, `flip()`, `keys()`, `pad()`, `partition()`, `pluck()`, `zip()`.
- `map()` et `mapWithKeys()` lorsque le callback retourne au moins un élément qui n'est pas une instance de `BlitzPHP\Wolke\Model`.

```php
// Retourne une BlitzPHP\Utilities\Iterable\Collection de chaînes de caractères
$names = $users->map(fn (User $user) => $user->name);
```

<a name="collections-personnalisees"></a>
## Collections personnalisées (`#[CollectedBy]`)

Si vous souhaitez ajouter vos propres méthodes métier sur les collections retournées par une entité (grâce au trait `BlitzPHP\Wolke\HasCollection` inclus dans `Model`), créez une classe étendant `BlitzPHP\Wolke\Collection` :

```php
<?php

namespace App\Collections;

use BlitzPHP\Wolke\Collection;

class UserCollection extends Collection
{
    public function active(): static
    {
        return $this->filter(fn ($user) => $user->is_active);
    }
}
```

Associez ensuite cette collection à votre entité avec l'attribut PHP 8 `BlitzPHP\Wolke\Attributes\CollectedBy` (ou en définissant la propriété `protected static string $collectionClass = UserCollection::class;`, ou encore en surchargeant `newCollection()`) :

```php
<?php

namespace App\Entities;

use App\Collections\UserCollection;
use BlitzPHP\Wolke\Attributes\CollectedBy;
use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\HasCollection;

#[CollectedBy(UserCollection::class)]
class User extends Entity
{
    /** @use HasCollection<UserCollection> */
    use HasCollection;
}
```

Toutes les requêtes exécutées sur `User` retourneront désormais une instance de `App\Collections\UserCollection` :

```php
$activeUsers = User::all()->active();
```

<a name="index-des-methodes"></a>
## Index des méthodes spécifiques Wolke

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[append](#method-append)
[contains](#method-contains)
[diff](#method-diff)
[doesntContain](#method-doesnt-contain)
[except](#method-except)
[find](#method-find)
[findOrFail](#method-find-or-fail)
[fresh](#method-fresh)
[getDictionary](#method-get-dictionary)
[intersect](#method-intersect)
[load](#method-load)
[loadAggregate](#method-load-aggregate)
[loadAvg](#method-load-avg)
[loadCount](#method-load-count)
[loadExists](#method-load-exists)
[loadMax](#method-load-max)
[loadMin](#method-load-min)
[loadMissing](#method-load-missing)
[loadMorph](#method-load-morph)
[loadMorphCount](#method-load-morph-count)
[loadSum](#method-load-sum)
[makeHidden](#method-make-hidden)
[makeVisible](#method-make-visible)
[merge](#method-merge)
[mergeHidden](#method-merge-hidden)
[mergeVisible](#method-merge-visible)
[modelKeys](#method-model-keys)
[only](#method-only)
[setAppends](#method-set-appends)
[setHidden](#method-set-hidden)
[setVisible](#method-set-visible)
[toQuery](#method-to-query)
[unique](#method-unique)
[withoutAppends](#method-without-appends)
[withRelationshipAutoloading](#method-with-relationship-autoloading)

</div>

<a name="reference-des-methodes"></a>
## Référence des méthodes

<a name="method-append"></a>
#### `append(array|string $attributes): static`

Ajoute un ou plusieurs attributs calculés (`$appends`) à chaque entité de la collection pour la [sérialisation](/docs/{version}/wolke-serialisation) :

```php
$users->append('full_name');
$users->append(['full_name', 'is_admin'])->toArray();
```

<a name="method-contains"></a>
#### `contains($key, mixed $operator = null, mixed $value = null): bool`

Détermine si une clé primaire, une instance d'entité (comparée via `is()`) ou une condition correspond à un élément de la collection :

```php
$users->contains(1);
$users->contains($user);
$users->contains('email', 'alice@example.com');
```

<a name="method-diff"></a>
#### `diff($items): static`

Retourne toutes les entités présentes dans la collection courante mais absentes de la collection (ou du tableau) donnée, en comparant leurs clés primaires :

```php
$diff = $users->diff(User::whereIn('id', [1, 2, 3])->get());
```

<a name="method-doesnt-contain"></a>
#### `doesntContain($key, mixed $operator = null, mixed $value = null): bool`

Inverse de `contains()` : retourne `true` si aucune entité ne correspond à la clé, à l'instance ou au prédicat fourni :

```php
$users->doesntContain($bannedUser);
```

<a name="method-except"></a>
#### `except($keys): static`

Retourne toutes les entités de la collection sauf celles dont la clé primaire figure dans `$keys` :

```php
$users = $users->except([1, 2, 3]);
```

<a name="method-find"></a>
#### `find(mixed $key, mixed $default = null)`

Recherche une entité (ou plusieurs si `$key` est un tableau / `Arrayable`) dans la collection par sa clé primaire, ou par une instance `Model` :

```php
$user  = $users->find(1);
$group = $users->find([1, 2, 3]);
```

<a name="method-find-or-fail"></a>
#### `findOrFail(mixed $key)`

Identique à `find()`, mais lève une exception `BlitzPHP\Wolke\Exceptions\ModelNotFoundException` si l'une des clés recherchées est introuvable dans la collection :

```php
$user = $users->findOrFail(1);
```

<a name="method-fresh"></a>
#### `fresh(array|string $with = []): static`

Recharge une instance fraîche depuis la base de données pour chaque entité existante de la collection. Les éventuelles relations à recharger peuvent être passées en argument :

```php
$users = $users->fresh();
$users = $users->fresh(['comments', 'profile']);
```

<a name="method-get-dictionary"></a>
#### `getDictionary(ArrayAccess|iterable|null $items = null): array`

Retourne un tableau associatif indexé par la clé primaire de chaque entité de la collection :

```php
$dictionary = $users->getDictionary();
// [1 => User#1, 2 => User#2, ...]
```

<a name="method-intersect"></a>
#### `intersect($items): static`

Retourne uniquement les entités présentes à la fois dans la collection courante et dans la collection (ou le tableau) fournie, en comparant les clés primaires :

```php
$common = $users->intersect(User::where('role', 'editor')->get());
```

<a name="method-load"></a>
#### `load(array|string $relations): self`

Charge avec empressement (*eager load*) une ou plusieurs relations sur toutes les entités de la collection :

```php
$books->load(['author', 'publisher']);
$books->load(['author' => fn ($query) => $query->orderBy('name')]);
```

<a name="method-load-aggregate"></a>
#### `loadAggregate(array|string $relations, string $column, ?string $function = null): self`

Charge une valeur agrégée SQL (`count`, `sum`, `avg`, `min`, `max`, `exists`) sur une relation pour chaque entité déjà présente dans la collection :

```php
$posts->loadAggregate('payments', 'amount', 'sum');
```

<a name="method-load-avg"></a>
#### `loadAvg(array|string $relations, string $column): self`

Charge la moyenne d'une colonne liée pour toutes les entités de la collection (`{relation}_avg_{column}`) :

```php
$products->loadAvg('reviews', 'rating');
```

<a name="method-load-count"></a>
#### `loadCount(array|string $relations): self`

Charge le nombre de modèles liés (`{relation}_count`) pour toutes les entités de la collection :

```php
$posts->loadCount(['comments', 'likes']);
```

<a name="method-load-exists"></a>
#### `loadExists(array|string $relations): self`

Charge un indicateur booléen d'existence (`{relation}_exists`) pour toutes les entités de la collection :

```php
$users->loadExists('orders');
```

<a name="method-load-max"></a>
#### `loadMax(array|string $relations, string $column): self`

Charge la valeur maximale d'une colonne liée (`{relation}_max_{column}`) pour toutes les entités de la collection :

```php
$posts->loadMax('comments', 'likes');
```

<a name="method-load-min"></a>
#### `loadMin(array|string $relations, string $column): self`

Charge la valeur minimale d'une colonne liée (`{relation}_min_{column}`) pour toutes les entités de la collection :

```php
$products->loadMin('offers', 'price');
```

<a name="method-load-missing"></a>
#### `loadMissing(array|string $relations): self`

Charge avec empressement les relations (y compris imbriquées ou avec sélection de colonnes `relation:col1,col2`) **uniquement** sur les entités de la collection pour lesquelles la relation n'est pas encore chargée :

```php
$books->loadMissing('author.contacts');
```

<a name="method-load-morph"></a>
#### `loadMorph(string $relation, array $relations): self`

Charge avec empressement des relations spécifiques pour chaque type d'entité d'une [relation polymorphe](/docs/{version}/wolke-relations#relations-polymorphes) déjà chargée :

```php
$activities->loadMorph('subject', [
    Post::class  => ['author'],
    Order::class => ['items.product'],
]);
```

<a name="method-load-morph-count"></a>
#### `loadMorphCount(string $relation, array $relations): self`

Charge les compteurs de relations spécifiques pour chaque type d'une relation polymorphe :

```php
$activities->loadMorphCount('subject', [
    Post::class  => ['comments'],
    Photo::class => ['tags'],
]);
```

<a name="method-load-sum"></a>
#### `loadSum(array|string $relations, string $column): self`

Charge la somme d'une colonne liée (`{relation}_sum_{column}`) pour toutes les entités de la collection :

```php
$orders->loadSum('items', 'total');
```

<a name="method-make-hidden"></a>
#### `makeHidden(array|string $attributes): static`

Masque dynamiquement des attributs habituellement visibles lors de la conversion en tableau ou JSON sur toutes les entités de la collection :

```php
$users = $users->makeHidden(['address', 'phone_number']);
```

<a name="method-make-visible"></a>
#### `makeVisible(array|string $attributes): static`

Rend dynamiquement visibles des attributs listés dans `$hidden` sur toutes les entités de la collection :

```php
$users = $users->makeVisible(['api_token']);
```

<a name="method-merge"></a>
#### `merge($items): static`

Fusionne la collection courante avec les entités fournies, en remplaçant celles qui partagent la même clé primaire :

```php
$merged = $admins->merge($editors);
```

<a name="method-merge-hidden"></a>
#### `mergeHidden(array|string $attributes): static`

Fusionne les attributs fournis dans la liste `$hidden` de chaque entité de la collection.

<a name="method-merge-visible"></a>
#### `mergeVisible(array|string $attributes): static`

Fusionne les attributs fournis dans la liste `$visible` de chaque entité de la collection.

<a name="method-model-keys"></a>
#### `modelKeys(): array`

Retourne un tableau contenant les clés primaires de toutes les entités de la collection :

```php
$ids = $users->modelKeys(); // [1, 2, 3, 4]
```

<a name="method-only"></a>
#### `only($keys): static`

Retourne une nouvelle collection contenant uniquement les entités dont la clé primaire figure dans `$keys` :

```php
$subset = $users->only([1, 3, 5]);
```

<a name="method-set-appends"></a>
#### `setAppends(array $appends): static`

Remplace la liste `$appends` sur chaque entité de la collection.

<a name="method-set-hidden"></a>
#### `setHidden(array $hidden): static`

Remplace la liste `$hidden` sur chaque entité de la collection.

<a name="method-set-visible"></a>
#### `setVisible(array $visible): static`

Remplace la liste `$visible` sur chaque entité de la collection.

<a name="method-to-query"></a>
#### `toQuery(): Builder`

Retourne une instance de `BlitzPHP\Wolke\Builder` préfiltrée sur les clés primaires (`whereKey($this->modelKeys())`) des entités de la collection. Lève une `LogicException` si la collection est vide ou contient des types d'entités hétérogènes :

```php
$users = User::where('status', 'pending')->get();

$users->toQuery()->update(['status' => 'active']);
```

<a name="method-unique"></a>
#### `unique($key = null, bool $strict = false): static`

Sans argument, déduplique les entités de la collection selon leur clé primaire (en conservant l'indexation numérique). Avec un argument `$key` (nom d'attribut ou callback), délègue à la méthode parente :

```php
$uniqueUsers = $users->unique();
```

<a name="method-without-appends"></a>
#### `withoutAppends(): static`

Supprime tous les attributs ajoutés (`$appends = []`) sur chaque entité de la collection.

<a name="method-with-relationship-autoloading"></a>
#### `withRelationshipAutoloading(): static`

Active le chargement automatique des relations pour toutes les entités de la collection : dès qu'une relation non chargée est accédée sur un élément, Wolke charge automatiquement la chaîne de relations manquante sur l'ensemble des entités de la collection pour éviter toute requête N+1 :

```php
$posts = Post::all()->withRelationshipAutoloading();

foreach ($posts as $post) {
    echo $post->author->country->name; // Charge automatiquement author puis country par lots
}
```

<a name="mise-en-file-d-attente"></a>
### Sérialisation pour les files d'attente (`QueueableCollection`)

`BlitzPHP\Wolke\Collection` implémente `BlitzPHP\Contracts\Queue\QueueableCollection` et fournit :

- `getQueueableClass(): ?string` : retourne le nom de classe commun (lève `LogicException` si la collection mélange plusieurs types d'entités) ;
- `getQueueableIds(): array` : retourne les identifiants des entités ;
- `getQueueableRelations(): array` : retourne l'intersection des relations chargées sur toutes les entités ;
- `getQueueableConnection(): ?string` : retourne la connexion commune (lève `LogicException` si plusieurs connexions sont mélangées).

<a name="proxys-d-ordre-superieur"></a>
## Proxys d'ordre supérieur (`HigherOrderCollectionProxy`)

Les collections Wolke héritent de la prise en charge des **proxys d'ordre supérieur** de `BlitzPHP\Utilities\Iterable\Collection`. Lorsque vous appelez certaines méthodes comme `each`, `filter`, `map`, `reject`, `sortBy`, `every`, `first`, `contains`, `sum`, `avg`, `min`, `max`, `partition` ou `unique` **en tant que propriété** (sans parenthèses), la collection retourne un proxy qui applique automatiquement l'opération ou la méthode suivante sur chaque entité contenue :

```php
// Appelle $user->markAsVerified() sur chaque utilisateur de la collection
$users->each->markAsVerified();

// Appelle $user->update(['active' => false]) sur chaque utilisateur
$users->each->update(['active' => false]);

// Filtre selon la méthode ou propriété isActive()
$activeUsers = $users->filter->isActive();

// Calcule la somme de la propriété/accesseur votes
$totalVotes = $users->sum->votes;

// Transforme chaque entité en tableau
$arrays = $users->map->toArray();
```

C'est d'ailleurs ce mécanisme qu'utilise `BlitzPHP\Wolke\Collection` en interne pour des méthodes comme `makeHidden()`, `makeVisible()` ou `append()` (`$this->each->makeHidden($attributes)`).
