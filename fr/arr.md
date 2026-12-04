---
title: Arr
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\Iterable\Arr` fournit un ensemble complet de méthodes statiques pour manipuler, interroger, transformer, filtrer et trier les tableaux PHP de manière expressive et fluide.

Elle prend notamment en charge :
- La **notation par points** (`dot notation`) pour accéder à des tableaux multidimensionnels imbriqués (`get`, `set`, `has`, `forget`, `dot`, `undot`, etc.).
- Des **accès typés** sécurisés (`string`, `integer`, `float`, `boolean`, `array`).
- Des **expressions de chemin avancées** issues de CakePHP Hash (`{n}`, `{s}`, filtres d'attributs `[id>=2]`) pour `extract`, `check`, `combine`, `insert`, `remove` et `format`.
- L'extensibilité via le trait `Macroable`.

```php
use BlitzPHP\Utilities\Iterable\Arr;

$user = [
    'profile' => [
        'name' => 'Alice',
        'roles' => ['admin', 'editor'],
    ],
];

$name = Arr::get($user, 'profile.name'); // 'Alice'
```

<a name="index-des-methodes"></a>
## Index des méthodes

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

[accessible](#method-accessible)
[add](#method-add)
[array](#method-array)
[arrayable](#method-arrayable)
[boolean](#method-boolean)
[check](#method-check)
[collapse](#method-collapse)
[combine](#method-combine)
[contains](#method-contains)
[countRecursive](#method-count-recursive)
[crossJoin](#method-cross-join)
[diffRecursive](#method-diff-recursive)
[dimensions](#method-dimensions)
[divide](#method-divide)
[dot](#method-dot)
[every](#method-every)
[except](#method-except)
[exists](#method-exists)
[expand](#method-expand)
[extract](#method-extract)
[filter](#method-filter)
[first](#method-first)
[flatten](#method-flatten)
[flattenSeparator](#method-flatten-separator)
[float](#method-float)
[forget](#method-forget)
[format](#method-format)
[from](#method-from)
[get](#method-get)
[getRecursive](#method-get-recursive)
[has](#method-has)
[hasAll](#method-has-all)
[hasAny](#method-has-any)
[insert](#method-insert)
[integer](#method-integer)
[isAssoc](#method-is-assoc)
[isList](#method-is-list)
[join](#method-join)
[keyBy](#method-key-by)
[last](#method-last)
[macro](#method-macro)
[map](#method-map)
[mapSpread](#method-map-spread)
[mapWithKeys](#method-map-with-keys)
[maxDimensions](#method-max-dimensions)
[merge](#method-merge)
[numeric](#method-numeric)
[only](#method-only)
[partition](#method-partition)
[pluck](#method-pluck)
[prepend](#method-prepend)
[prependKeysWith](#method-prepend-keys-with)
[pull](#method-pull)
[push](#method-push)
[query](#method-query)
[random](#method-random)
[reject](#method-reject)
[remove](#method-remove)
[select](#method-select)
[set](#method-set)
[setRecursive](#method-set-recursive)
[shuffle](#method-shuffle)
[sole](#method-sole)
[some](#method-some)
[sort](#method-sort)
[sortDesc](#method-sort-desc)
[sortField](#method-sort-field)
[sortRecursive](#method-sort-recursive)
[sortRecursiveDesc](#method-sort-recursive-desc)
[string](#method-string)
[take](#method-take)
[toCssClasses](#method-to-css-classes)
[toCssStyles](#method-to-css-styles)
[toString](#method-to-string)
[undot](#method-undot)
[where](#method-where)
[whereNotNull](#method-where-not-null)
[wrap](#method-wrap)

</div>

<a name="constantes"></a>
## Constantes

La classe `Arr` expose deux constantes pour définir le sens de tri avec [`sortField()`](#method-sort-field) :

- `Arr::SORT_ASC` (`1`) : tri par ordre croissant.
- `Arr::SORT_DESC` (`2`) : tri par ordre décroissant.

<a name="reference-des-methodes"></a>
## Référence des méthodes

<a name="method-accessible"></a>
#### `Arr::accessible(mixed $value): bool`

Détermine si la valeur donnée est accessible comme un tableau (c'est-à-dire un `array` natif ou une instance implémentant `ArrayAccess`) :

```php
$isAccessible = Arr::accessible(['a' => 1, 'b' => 2]); // true
$isAccessible = Arr::accessible(collect([1, 2]));      // true
$isAccessible = Arr::accessible('abc');                // false
```

<a name="method-add"></a>
#### `Arr::add(array $array, float|int|string $key, mixed $value): array`

Ajoute une paire clé/valeur à un tableau en utilisant la notation « point » uniquement si la clé n'existe pas encore ou si sa valeur actuelle est `null` :

```php
$array = Arr::add(['name' => 'Bureau'], 'price', 100);
// ['name' => 'Bureau', 'price' => 100]

$array = Arr::add(['name' => 'Bureau', 'price' => null], 'price', 100);
// ['name' => 'Bureau', 'price' => 100]
```

<a name="method-array"></a>
#### `Arr::array(array|ArrayAccess $array, int|string|null $key, ?array $default = null): array`

Récupère une valeur de type `array` depuis un tableau en utilisant la notation « point ». Lève une `InvalidArgumentException` si la valeur trouvée (ou par défaut) n'est pas un tableau :

```php
$data = ['filters' => ['status' => ['active', 'pending']]];

$statuses = Arr::array($data, 'filters.status'); // ['active', 'pending']
```

<a name="method-arrayable"></a>
#### `Arr::arrayable(mixed $value): bool`

Détermine si une valeur peut être convertie en tableau (`array`, `Arrayable`, `Traversable`, `Jsonable` ou `JsonSerializable`) :

```php
Arr::arrayable(['a' => 1]);       // true
Arr::arrayable(collect([1, 2]));  // true
Arr::arrayable(123);              // false
```

<a name="method-boolean"></a>
#### `Arr::boolean(array|ArrayAccess $array, int|string|null $key, ?bool $default = null): bool`

Récupère une valeur booléenne depuis un tableau en utilisant la notation « point ». Lève une `InvalidArgumentException` si la valeur obtenue n'est pas de type `bool` :

```php
$config = ['app' => ['debug' => true]];

$debug = Arr::boolean($config, 'app.debug'); // true
```

<a name="method-check"></a>
#### `Arr::check(array $data, string $path): bool`

Teste si un chemin (utilisant la même syntaxe avancée que [`Arr::extract()`](#method-extract)) correspond à au moins un élément dans `$data` :

```php
$users = [
    ['User' => ['id' => 1, 'name' => 'Alice']],
    ['User' => ['id' => 2, 'name' => 'Bob']],
];

Arr::check($users, '{n}.User[id>=2]'); // true
Arr::check($users, '{n}.User[id>5]');  // false
```

<a name="method-collapse"></a>
#### `Arr::collapse(iterable $array): array`

Réduit un tableau de tableaux (ou de `Collection`) en un seul tableau plat d'un niveau :

```php
$array = Arr::collapse([[1, 2, 3], [4, 5, 6], [7, 8, 9]]);
// [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

<a name="method-combine"></a>
#### `Arr::combine(array $data, string $keyPath, ?string $valuePath = null, ?string $groupPath = null): array`

Construit un tableau associatif en extrayant les clés via `$keyPath`, les valeurs via `$valuePath` (optionnel ; si omis, toutes les valeurs valent `null`) et en regroupant éventuellement les entrées par `$groupPath` :

```php
$records = [
    ['User' => ['id' => 1, 'name' => 'Alice', 'role' => 'admin']],
    ['User' => ['id' => 2, 'name' => 'Bob', 'role' => 'user']],
    ['User' => ['id' => 3, 'name' => 'Charlie', 'role' => 'admin']],
];

$byId = Arr::combine($records, '{n}.User.id', '{n}.User.name');
// [1 => 'Alice', 2 => 'Bob', 3 => 'Charlie']

$grouped = Arr::combine($records, '{n}.User.id', '{n}.User.name', '{n}.User.role');
// [
//     'admin' => [1 => 'Alice', 3 => 'Charlie'],
//     'user'  => [2 => 'Bob'],
// ]
```

<a name="method-contains"></a>
#### `Arr::contains(array $data, array $needle): bool`

Détermine si le tableau `$data` contient exactement toutes les clés et valeurs (de manière récursive) présentes dans `$needle` :

```php
$a = ['a' => 1, 'b' => ['c' => 2, 'd' => 3]];

Arr::contains($a, ['b' => ['c' => 2]]); // true
Arr::contains($a, ['b' => ['c' => 9]]); // false
```

<a name="method-count-recursive"></a>
#### `Arr::countRecursive(array $array, int $counter = 0): int`

Compte récursivement toutes les clés présentes dans un tableau multidimensionnel (y compris les clés intermédiaires) :

```php
$data = ['a' => ['b' => 1, 'c' => 2], 'd' => 3];

$totalKeys = Arr::countRecursive($data); // 4
```

<a name="method-cross-join"></a>
#### `Arr::crossJoin(iterable ...$arrays): array`

Effectue le produit cartésien des tableaux fournis et retourne toutes les combinaisons possibles :

```php
$matrix = Arr::crossJoin([1, 2], ['a', 'b']);
// [
//     [1, 'a'],
//     [1, 'b'],
//     [2, 'a'],
//     [2, 'b'],
// ]
```

<a name="method-diff-recursive"></a>
#### `Arr::diffRecursive(array $original, array $compareWith): array`

Compare récursivement deux tableaux associatifs et retourne les clés/valeurs présentes dans `$original` qui sont absentes de `$compareWith` :

```php
$original = ['fr' => ['hello' => 'Bonjour', 'bye' => 'Au revoir']];
$compare  = ['fr' => ['hello' => 'Bonjour']];

$diff = Arr::diffRecursive($original, $compare);
// ['fr' => ['bye' => 'Au revoir']]
```

<a name="method-dimensions"></a>
#### `Arr::dimensions(array $data): int`

Compte le nombre de dimensions du tableau en suivant son premier élément. Retourne `0` si le tableau est vide :

```php
Arr::dimensions([]);                   // 0
Arr::dimensions([1, 2, 3]);            // 1
Arr::dimensions([[1, 2], [3, 4]]);     // 2
```

<a name="method-divide"></a>
#### `Arr::divide(array $array): array`

Divise un tableau en deux tableaux : le premier contenant les clés et le second contenant les valeurs :

```php
[$keys, $values] = Arr::divide(['name' => 'Bureau', 'price' => 100]);
// $keys   : ['name', 'price']
// $values : ['Bureau', 100]
```

<a name="method-dot"></a>
#### `Arr::dot(iterable $array, string $prepend = ''): array`

Aplatit un tableau multidimensionnel en un tableau à un seul niveau dont les clés utilisent la notation « point » :

```php
$array = ['products' => ['desk' => ['price' => 100]]];

$flattened = Arr::dot($array);
// ['products.desk.price' => 100]

$prefixed = Arr::dot($array, 'shop.');
// ['shop.products.desk.price' => 100]
```

<a name="method-every"></a>
#### `Arr::every(iterable $array, callable $callback): bool`

Détermine si tous les éléments du tableau satisfont le test de vérité défini par `$callback($value, $key)` :

```php
$allStrings = Arr::every(['a', 'b', 'c'], fn ($value) => is_string($value)); // true
```

<a name="method-except"></a>
#### `Arr::except(array $array, array|float|int|string $keys): array`

Retourne tous les éléments du tableau sauf ceux correspondant aux clés spécifiées (supporte la notation « point ») :

```php
$array = ['name' => 'Bureau', 'price' => 100, 'meta' => ['secret' => true]];

$filtered = Arr::except($array, ['price', 'meta.secret']);
// ['name' => 'Bureau', 'meta' => []]
```

<a name="method-exists"></a>
#### `Arr::exists(array|ArrayAccess|Enumerable $array, float|int|string $key): bool`

Détermine si la clé donnée existe au premier niveau du tableau ou de la collection :

```php
$array = ['name' => 'Alice', 'age' => 30];

Arr::exists($array, 'name');   // true
Arr::exists($array, 'salary'); // false
```

<a name="method-expand"></a>
#### `Arr::expand(array $data, string $separator = '.'): array`

Développe un tableau aplati avec un séparateur (tel que produit par [`Arr::flattenSeparator()`](#method-flatten-separator)) en un tableau imbriqué multidimensionnel :

```php
$flat = ['0.User.name' => 'Alice', '0.User.role' => 'admin'];

$expanded = Arr::expand($flat);
// [0 => ['User' => ['name' => 'Alice', 'role' => 'admin']]]
```

<a name="method-extract"></a>
#### `Arr::extract(array $data, string $path): array`

Extrait des valeurs d'un tableau en utilisant une syntaxe de chemin séparée par des points pouvant inclure des motifs et des filtres d'attributs :
- `{n}` : toute clé numérique.
- `{s}` : toute clé de type chaîne.
- `=`, `!=`, `>`, `<`, `>=`, `<=` : comparaison d'attributs (ex. `[id>=2]`).
- `=/.../` : correspondance par expression régulière (ex. `[username=/^paul/]`).

```php
$users = [
    ['User' => ['id' => 1, 'username' => 'alice']],
    ['User' => ['id' => 2, 'username' => 'pauline']],
    ['User' => ['id' => 3, 'username' => 'paul']],
];

$names = Arr::extract($users, '{n}.User.username');
// ['alice', 'pauline', 'paul']

$pauls = Arr::extract($users, '{n}.User[username=/^paul/]');
// [['id' => 2, 'username' => 'pauline'], ['id' => 3, 'username' => 'paul']]
```

<a name="method-filter"></a>
#### `Arr::filter(array $data, callable $callback = [self::class, '_filter']): array`

Filtre récursivement un tableau multidimensionnel. Par défaut, supprime toutes les valeurs vides tout en conservant `0` et `'0'` :

```php
$data = ['a' => 0, 'b' => '', 'c' => ['d' => null, 'e' => 'ok']];

$clean = Arr::filter($data);
// ['a' => 0, 'c' => ['e' => 'ok']]
```

<a name="method-first"></a>
#### `Arr::first(iterable $array, ?callable $callback = null, mixed $default = null): mixed`

Retourne le premier élément du tableau passant le test de vérité donné. Si aucun callback n'est fourni, retourne le premier élément du tableau (ou `$default` si vide) :

```php
$array = [100, 200, 300];

$first = Arr::first($array, fn ($value) => $value >= 150); // 200
$none  = Arr::first($array, fn ($value) => $value > 500, 0); // 0
```

<a name="method-flatten"></a>
#### `Arr::flatten(iterable $array, float|int $depth = INF): array`

Aplatit un tableau multidimensionnel en un seul niveau (ou jusqu'à la profondeur `$depth` indiquée) sans conserver les clés :

```php
$array = ['name' => 'Joe', 'languages' => ['PHP', 'Ruby']];

$flattened = Arr::flatten($array);
// ['Joe', 'PHP', 'Ruby']
```

<a name="method-flatten-separator"></a>
#### `Arr::flattenSeparator(array $data, string $separator = '.'): array`

Réduit un tableau multidimensionnel en une seule dimension en utilisant `$separator` pour construire les clés :

```php
$data = [['Foo' => ['Bar' => 'Far']]];

$flat = Arr::flattenSeparator($data, '.');
// ['0.Foo.Bar' => 'Far']
```

<a name="method-float"></a>
#### `Arr::float(array|ArrayAccess $array, int|string|null $key, ?float $default = null): float`

Récupère une valeur flottante (`float`) depuis un tableau en utilisant la notation « point ». Lève une `InvalidArgumentException` si la valeur n'est pas un `float` :

```php
$product = ['metrics' => ['rating' => 4.8]];

$rating = Arr::float($product, 'metrics.rating'); // 4.8
```

<a name="method-forget"></a>
#### `Arr::forget(array &$array, array|float|int|string $keys): void`

Supprime une ou plusieurs clés (par référence) d'un tableau profondément imbriqué à l'aide de la notation « point » :

```php
$array = ['products' => ['desk' => ['price' => 100, 'stock' => 5]]];

Arr::forget($array, 'products.desk.price');
// ['products' => ['desk' => ['stock' => 5]]]
```

<a name="method-format"></a>
#### `Arr::format(array $data, array $paths, string $format): ?array`

Extrait plusieurs séries de valeurs via des chemins `Arr::extract()` et les formate avec `vsprintf()` selon `$format` :

```php
$users = [
    ['User' => ['id' => 1, 'name' => 'Alice']],
    ['User' => ['id' => 2, 'name' => 'Bob']],
];

$labels = Arr::format($users, ['{n}.User.id', '{n}.User.name'], '#%s : %s');
// ['#1 : Alice', '#2 : Bob']
```

<a name="method-from"></a>
#### `Arr::from(mixed $items): array`

Convertit divers types (`array`, `Enumerable`, `Arrayable`, `WeakMap`, `Traversable`, `Jsonable`, `JsonSerializable` ou `object`) en tableau PHP. Lève une `InvalidArgumentException` si une valeur scalaire est fournie :

```php
$array = Arr::from(collect(['a' => 1, 'b' => 2])); // ['a' => 1, 'b' => 2]
```

<a name="method-get"></a>
#### `Arr::get(array|ArrayAccess $array, array|int|string|null $key, mixed $default = null): mixed`

Récupère une valeur d'un tableau profondément imbriqué en utilisant la notation « point » (ou un tableau de segments de chemin). Retourne `$default` si la clé n'existe pas :

```php
$array = ['products' => ['desk' => ['price' => 100]]];

$price    = Arr::get($array, 'products.desk.price');        // 100
$discount = Arr::get($array, 'products.desk.discount', 0);  // 0
```

> **Note**  
> La méthode `Arr::dataGet()` existe également mais est dépréciée depuis la version 1.9 : utilisez `BlitzPHP\Utilities\Helpers::dataGet()` à la place.

<a name="method-get-recursive"></a>
#### `Arr::getRecursive(?array $data, ?string $key = null): mixed`

Récupère récursivement une valeur d'un tableau à l'aide de la notation « point ». Retourne `null` si le tableau est vide ou si la clé n'est pas trouvée :

```php
$value = Arr::getRecursive(['a' => ['b' => ['c' => 42]]], 'a.b.c'); // 42
```

<a name="method-has"></a>
#### `Arr::has(array|ArrayAccess $array, array|string $keys): bool`

Vérifie si une ou plusieurs clés (toutes) existent dans le tableau en utilisant la notation « point » :

```php
$array = ['product' => ['name' => 'Bureau', 'price' => 100]];

Arr::has($array, 'product.name');                    // true
Arr::has($array, ['product.name', 'product.stock']); // false
```

<a name="method-has-all"></a>
#### `Arr::hasAll(array|ArrayAccess $array, array|string $keys): bool`

Détermine si toutes les clés spécifiées existent dans le tableau en utilisant la notation « point » :

```php
Arr::hasAll(['a' => ['b' => 1, 'c' => 2]], ['a.b', 'a.c']); // true
```

<a name="method-has-any"></a>
#### `Arr::hasAny(array|ArrayAccess $array, array|string $keys): bool`

Détermine si au moins l'une des clés spécifiées existe dans le tableau en utilisant la notation « point » :

```php
Arr::hasAny(['a' => ['b' => 1]], ['a.b', 'a.z']); // true
```

<a name="method-insert"></a>
#### `Arr::insert(array $data, string $path, mixed $values = null): array`

Insère `$values` dans `$data` à l'emplacement défini par `$path`. Supporte les jokers `{n}`, `{s}` et les filtres d'attributs :

```php
$users = [
    ['User' => ['id' => 1, 'name' => 'Alice']],
    ['User' => ['id' => 2, 'name' => 'Bob']],
];

$updated = Arr::insert($users, '{n}.User.active', true);
```

<a name="method-integer"></a>
#### `Arr::integer(array|ArrayAccess $array, int|string|null $key, ?int $default = null): int`

Récupère un entier (`int`) depuis un tableau en utilisant la notation « point ». Lève une `InvalidArgumentException` si la valeur obtenue n'est pas un entier :

```php
$page = Arr::integer(['pagination' => ['page' => 2]], 'pagination.page'); // 2
```

<a name="method-is-assoc"></a>
#### `Arr::isAssoc(array $array): bool`

Détermine si un tableau est associatif (c'est-à-dire s'il ne s'agit pas d'une liste séquentielle indexée à partir de `0`) :

```php
Arr::isAssoc(['foo' => 'bar']); // true
Arr::isAssoc([1, 2, 3]);        // false
```

<a name="method-is-list"></a>
#### `Arr::isList(array $array): bool`

Détermine si un tableau est une liste (clés entières séquentielles commençant à `0`) :

```php
Arr::isList(['foo', 'bar', 'baz']); // true
Arr::isList([1 => 'a', 2 => 'b']);  // false
```

<a name="method-join"></a>
#### `Arr::join(array $array, string $glue, string $finalGlue = ''): string`

Joint les éléments du tableau avec `$glue`, en utilisant éventuellement une colle différente `$finalGlue` pour le dernier élément :

```php
$list = Arr::join(['Tailwind', 'Alpine', 'BlitzPHP'], ', ', ' et ');
// 'Tailwind, Alpine et BlitzPHP'
```

<a name="method-key-by"></a>
#### `Arr::keyBy(array $array, array|callable|string $keyBy): array`

Indexe un tableau par la valeur d'un champ donné (notation « point ») ou via un callback :

```php
$users = [
    ['id' => 10, 'name' => 'Alice'],
    ['id' => 20, 'name' => 'Bob'],
];

$byId = Arr::keyBy($users, 'id');
// [10 => ['id' => 10, 'name' => 'Alice'], 20 => ['id' => 20, 'name' => 'Bob']]
```

<a name="method-last"></a>
#### `Arr::last(iterable $array, ?callable $callback = null, mixed $default = null): mixed`

Retourne le dernier élément du tableau passant le test de vérité donné (ou le dernier élément tout court si aucun callback n'est passé) :

```php
$last = Arr::last([100, 200, 300, 110], fn ($value) => $value >= 150); // 300
```

<a name="method-macro"></a>
#### `Arr::macro(string $name, callable|object $macro): void`

Enregistre une méthode statique personnalisée sur la classe `Arr` grâce au trait `Macroable` :

```php
Arr::macro('sumBy', fn (array $array, string $key) => array_sum(Arr::pluck($array, $key)));

$total = Arr::sumBy([['price' => 10], ['price' => 25]], 'price'); // 35
```

<a name="method-map"></a>
#### `Arr::map(array $array, callable $callback): array`

Exécute `$callback($value, $key)` (ou `$callback($value)`) sur chaque élément du tableau tout en préservant les clés :

```php
$upper = Arr::map(['first' => 'alice', 'last' => 'dupont'], fn ($value) => strtoupper($value));
// ['first' => 'ALICE', 'last' => 'DUPONT']
```

<a name="method-map-spread"></a>
#### `Arr::mapSpread(array $array, callable $callback): array`

Exécute un callback sur chaque sous-tableau en dépaquetant ses valeurs comme arguments (suivis de la clé) :

```php
$pairs = [[1, 2], [3, 4]];

$sums = Arr::mapSpread($pairs, fn ($a, $b) => $a + $b);
// [3, 7]
```

<a name="method-map-with-keys"></a>
#### `Arr::mapWithKeys(array $array, callable $callback): array`

Transforme un tableau en appelant `$callback($value, $key)` qui doit retourner un tableau associatif `[$nouvelleCle => $nouvelleValeur]` :

```php
$users = [
    ['name' => 'Alice', 'email' => 'alice@example.com'],
    ['name' => 'Bob', 'email' => 'bob@example.com'],
];

$emails = Arr::mapWithKeys($users, fn ($user) => [$user['email'] => $user['name']]);
// ['alice@example.com' => 'Alice', 'bob@example.com' => 'Bob']
```

<a name="method-max-dimensions"></a>
#### `Arr::maxDimensions(array $data): int`

Calcule la profondeur maximale parmi tous les éléments d'un tableau potentiellement irrégulier :

```php
$data = [1, [2, [3, 4]], 5];

Arr::maxDimensions($data); // 3
```

<a name="method-merge"></a>
#### `Arr::merge(array $data, mixed $merge, mixed ...$others): array`

Fusionne récursivement les tableaux pour les clés contenant des tableaux, mais remplace les valeurs scalaires (contrairement à `array_merge_recursive()`). Accepte un nombre variable d'arguments :

```php
$a = ['app' => ['name' => 'Blitz', 'debug' => false], 'items' => [1]];
$b = ['app' => ['debug' => true], 'items' => [2]];

$merged = Arr::merge($a, $b);
// ['app' => ['name' => 'Blitz', 'debug' => true], 'items' => [1, 2]]
```

<a name="method-numeric"></a>
#### `Arr::numeric(array $data): bool`

Vérifie si toutes les valeurs du tableau sont numériques (`is_numeric`) :

```php
Arr::numeric([1, '2', 3.5]); // true
Arr::numeric([1, 'abc']);    // false
```

<a name="method-only"></a>
#### `Arr::only(array $array, array|string $keys): array`

Retourne un sous-ensemble du tableau ne contenant que les clés spécifiées :

```php
$array = ['name' => 'Bureau', 'price' => 100, 'orders' => 10];

$subset = Arr::only($array, ['name', 'price']);
// ['name' => 'Bureau', 'price' => 100]
```

<a name="method-partition"></a>
#### `Arr::partition(iterable $array, callable $callback): array`

Sépare un tableau en deux tableaux `[succès, échecs]` selon le résultat booléen de `$callback($value, $key)` :

```php
[$adults, $minors] = Arr::partition([12, 25, 17, 30], fn ($age) => $age >= 18);
// $adults : [1 => 25, 3 => 30]
// $minors : [0 => 12, 2 => 17]
```

<a name="method-pluck"></a>
#### `Arr::pluck(iterable $array, array|Closure|int|string|null $value, array|Closure|string|null $key = null): array`

Extrait toutes les valeurs associées à une clé (ou un chemin en notation « point » ou une `Closure`). Un troisième argument optionnel permet d'indexer le résultat par une autre clé :

```php
$users = [
    ['id' => 1, 'profile' => ['name' => 'Alice']],
    ['id' => 2, 'profile' => ['name' => 'Bob']],
];

$names = Arr::pluck($users, 'profile.name', 'id');
// [1 => 'Alice', 2 => 'Bob']
```

<a name="method-prepend"></a>
#### `Arr::prepend(array $array, mixed $value, int|string|null $key = null): array`

Ajoute un élément au début d'un tableau, avec une clé optionnelle :

```php
$array = Arr::prepend(['one', 'two'], 'zero');
// ['zero', 'one', 'two']

$assoc = Arr::prepend(['price' => 100], 'Bureau', 'name');
// ['name' => 'Bureau', 'price' => 100]
```

<a name="method-prepend-keys-with"></a>
#### `Arr::prependKeysWith(array $array, string $prependWith): array`

Préfixe toutes les clés d'un tableau associatif avec la chaîne donnée :

```php
$prefixed = Arr::prependKeysWith(['name' => 'Alice', 'age' => 30], 'user_');
// ['user_name' => 'Alice', 'user_age' => 30]
```

<a name="method-pull"></a>
#### `Arr::pull(array &$array, int|string $key, mixed $default = null): mixed`

Récupère une valeur d'un tableau (avec la notation « point ») puis la supprime du tableau d'origine :

```php
$array = ['name' => 'Bureau', 'price' => 100];

$name = Arr::pull($array, 'name');
// $name  : 'Bureau'
// $array : ['price' => 100]
```

<a name="method-push"></a>
#### `Arr::push(array|ArrayAccess &$array, int|string|null $key, mixed ...$values): array`

Ajoute une ou plusieurs valeurs à la fin d'un sous-tableau identifié par sa clé en notation « point » :

```php
$data = ['tags' => ['php']];

Arr::push($data, 'tags', 'blitzphp', 'framework');
// ['tags' => ['php', 'blitzphp', 'framework']]
```

<a name="method-query"></a>
#### `Arr::query(array $array): string`

Convertit un tableau associatif en chaîne de requête URL encodée selon la RFC 3986 :

```php
$query = Arr::query(['name' => 'Alice Dupont', 'page' => 2]);
// 'name=Alice%20Dupont&page=2'
```

<a name="method-random"></a>
#### `Arr::random(array $array, ?int $number = null, bool $preserveKeys = false): mixed`

Retourne un élément aléatoire (si `$number === null`) ou un tableau de `$number` éléments aléatoires. Lève une `InvalidArgumentException` si `$number` dépasse la taille du tableau :

```php
$one = Arr::random([1, 2, 3, 4, 5]);
$two = Arr::random([1, 2, 3, 4, 5], 2);
$withKeys = Arr::random(['a' => 1, 'b' => 2, 'c' => 3], 2, true);
```

<a name="method-reject"></a>
#### `Arr::reject(array $array, callable $callback): array`

Filtre le tableau en excluant tous les éléments pour lesquels `$callback($value, $key)` retourne `true` :

```php
$even = Arr::reject([1, 2, 3, 4], fn ($n) => $n % 2 !== 0);
// [1 => 2, 3 => 4]
```

<a name="method-remove"></a>
#### `Arr::remove(array $data, string $path): array`

Supprime les entrées correspondant au chemin `$path` (supporte `{n}`, `{s}` et les conditions d'attributs comme [`Arr::extract()`](#method-extract)) et retourne le tableau modifié :

```php
$users = [
    ['User' => ['id' => 1, 'active' => true]],
    ['User' => ['id' => 2, 'active' => false]],
];

$cleaned = Arr::remove($users, '{n}.User[active=0]');
```

<a name="method-select"></a>
#### `Arr::select(array $array, array|string $keys): array`

Sélectionne uniquement les clés spécifiées dans chaque élément (tableau ou objet) d'un tableau multidimensionnel :

```php
$users = [
    ['id' => 1, 'name' => 'Alice', 'password' => 'secret'],
    ['id' => 2, 'name' => 'Bob', 'password' => 'secret'],
];

$public = Arr::select($users, ['id', 'name']);
// [['id' => 1, 'name' => 'Alice'], ['id' => 2, 'name' => 'Bob']]
```

<a name="method-set"></a>
#### `Arr::set(array &$array, int|string|null $key, mixed $value): array`

Définit une valeur dans un tableau imbriqué (par référence) en utilisant la notation « point ». Si `$key` est `null`, remplace tout le tableau :

```php
$array = ['products' => ['desk' => ['price' => 100]]];

Arr::set($array, 'products.desk.price', 200);
// ['products' => ['desk' => ['price' => 200]]]
```

<a name="method-set-recursive"></a>
#### `Arr::setRecursive(array &$data, ?string $key = null, mixed $value = null): void`

Définit récursivement une valeur dans un tableau à l'aide de la notation « point » :

```php
$data = [];
Arr::setRecursive($data, 'app.mail.host', 'smtp.example.com');
// ['app' => ['mail' => ['host' => 'smtp.example.com']]]
```

<a name="method-shuffle"></a>
#### `Arr::shuffle(array $array, ?int $seed = null): array`

Mélange aléatoirement les éléments d'un tableau. Un entier `$seed` optionnel permet d'obtenir un mélange reproductible :

```php
$shuffled = Arr::shuffle([1, 2, 3, 4, 5]);
$seeded   = Arr::shuffle([1, 2, 3, 4, 5], 1234);
```

<a name="method-sole"></a>
#### `Arr::sole(array $array, ?callable $callback = null): mixed`

Retourne le seul élément du tableau (éventuellement filtré par `$callback`). Lève une `ItemNotFoundException` s'il n'y en a aucun, ou une `MultipleItemsFoundException` s'il y en a plus d'un :

```php
$admin = Arr::sole(
    [['role' => 'user'], ['role' => 'admin']],
    fn ($u) => $u['role'] === 'admin'
);
// ['role' => 'admin']
```

<a name="method-some"></a>
#### `Arr::some(iterable $array, callable $callback): bool`

Détermine si au moins un élément du tableau satisfait le test de vérité `$callback($value, $key)` :

```php
$hasAdmin = Arr::some($users, fn ($user) => $user['role'] === 'admin');
```

<a name="method-sort"></a>
#### `Arr::sort(iterable $array, array|callable|string|null $callback = null): array`

Trie un tableau par ses valeurs, éventuellement via une clé en notation « point » ou un callback :

```php
$sorted = Arr::sort([
    ['name' => 'Chaise'],
    ['name' => 'Bureau'],
], 'name');
```

<a name="method-sort-desc"></a>
#### `Arr::sortDesc(iterable $array, array|callable|string|null $callback = null): array`

Trie un tableau par ordre décroissant selon ses valeurs, une clé ou un callback :

```php
$sorted = Arr::sortDesc([['price' => 50], ['price' => 150]], 'price');
```

<a name="method-sort-field"></a>
#### `Arr::sortField(array $data, string $field, int $direction = Arr::SORT_ASC): array`

Trie un tableau d'enregistrements selon le champ `$field` (notation « point ») dans le sens `Arr::SORT_ASC` ou `Arr::SORT_DESC` :

```php
$users = [
    ['user' => ['age' => 35]],
    ['user' => ['age' => 22]],
];

$sorted = Arr::sortField($users, 'user.age', Arr::SORT_ASC);
```

<a name="method-sort-recursive"></a>
#### `Arr::sortRecursive(array $array, int $options = SORT_REGULAR, bool $descending = false): array`

Trie récursivement un tableau : par clés (`ksort`/`krsort`) pour les tableaux associatifs, et par valeurs (`sort`/`rsort`) pour les listes :

```php
$sorted = Arr::sortRecursive([
    ['Charlie', 'Alice'],
    'b' => ['z' => 1, 'a' => 2],
]);
```

<a name="method-sort-recursive-desc"></a>
#### `Arr::sortRecursiveDesc(array $array, int $options = SORT_REGULAR): array`

Équivalent à `Arr::sortRecursive($array, $options, true)` pour un tri récursif décroissant :

```php
$sorted = Arr::sortRecursiveDesc($data);
```

<a name="method-string"></a>
#### `Arr::string(array|ArrayAccess $array, int|string|null $key, ?string $default = null): string`

Récupère une chaîne de caractères (`string`) depuis un tableau en utilisant la notation « point ». Lève une `InvalidArgumentException` si la valeur n'est pas de type `string` :

```php
$name = Arr::string(['app' => ['name' => 'BlitzPHP']], 'app.name'); // 'BlitzPHP'
```

<a name="method-take"></a>
#### `Arr::take(array $array, int $limit): array`

Retourne les `$limit` premiers éléments du tableau (ou les derniers si `$limit` est négatif) :

```php
Arr::take([0, 1, 2, 3, 4, 5], 3);  // [0, 1, 2]
Arr::take([0, 1, 2, 3, 4, 5], -2); // [4, 5]
```

<a name="method-to-css-classes"></a>
#### `Arr::toCssClasses(array $array): string`

Compile conditionnellement un tableau de classes CSS en une chaîne. Les entrées à clé numérique sont toujours incluses ; les entrées associatives le sont lorsque leur valeur est vraie :

```php
$classes = Arr::toCssClasses([
    'p-4',
    'font-bold' => true,
    'bg-red-500' => false,
]);
// 'p-4 font-bold'
```

<a name="method-to-css-styles"></a>
#### `Arr::toCssStyles(array $array): string`

Compile conditionnellement un tableau de styles CSS en ligne en s'assurant que chaque instruction se termine par `;` :

```php
$styles = Arr::toCssStyles([
    'background-color: blue',
    'color: white' => true,
    'display: none' => false,
]);
// 'background-color: blue; color: white;'
```

<a name="method-to-string"></a>
#### `Arr::toString(array $array, string $separator, bool $space = true): string`

Sérialise un tableau associatif en chaîne de paires `cle=valeur` (les valeurs `true` deviennent simplement `cle`, et les valeurs contenant des espaces sont entourées de guillemets) :

```php
$str = Arr::toString(['foo' => 'abc', 'bar' => true, 'baz' => 'a b c'], ',');
// 'foo=abc, bar, baz="a b c"'
```

<a name="method-undot"></a>
#### `Arr::undot(iterable $array): array`

Opération inverse de [`Arr::dot()`](#method-dot) : reconstruit un tableau multidimensionnel à partir de clés en notation « point » :

```php
$array = Arr::undot([
    'user.name' => 'Alice',
    'user.age'  => 28,
]);
// ['user' => ['name' => 'Alice', 'age' => 28]]
```

<a name="method-where"></a>
#### `Arr::where(array $array, callable $callback): array`

Filtre le tableau à l'aide de `$callback($value, $key)` en conservant les clés :

```php
$strings = Arr::where([100, '200', 300, '400'], fn ($value) => is_string($value));
// [1 => '200', 3 => '400']
```

<a name="method-where-not-null"></a>
#### `Arr::whereNotNull(array $array): array`

Supprime toutes les entrées dont la valeur est strictement `null` :

```php
$filtered = Arr::whereNotNull([0, null, '', 'ok', null]);
// [0 => 0, 2 => '', 3 => 'ok']
```

<a name="method-wrap"></a>
#### `Arr::wrap(mixed $value): array`

Enveloppe une valeur dans un tableau si ce n'en est pas déjà un. Si la valeur est `null`, retourne un tableau vide `[]` :

```php
Arr::wrap('bonjour'); // ['bonjour']
Arr::wrap(['a', 'b']); // ['a', 'b']
Arr::wrap(null);      // []
```
