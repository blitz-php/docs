---
title: Collection
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\Iterable\Collection` offre une interface fluide et orientée objet pour manipuler des tableaux de données. Elle implémente les interfaces `ArrayAccess` et `BlitzPHP\Contracts\Support\Enumerable` (ainsi que `Arrayable`, `Countable`, `IteratorAggregate`, `Jsonable`, `JsonSerializable`).

Pour les jeux de données volumineux (fichiers CSV, flux, curseurs de base de données), BlitzPHP fournit également `BlitzPHP\Utilities\Iterable\LazyCollection`, qui repose sur des générateurs PHP afin de traiter les éléments à la volée sans tout charger en mémoire.

> **Note**  
> Les collections retournées par l'ORM Wolke (`BlitzPHP\Wolke\Collection`) étendent directement `BlitzPHP\Utilities\Iterable\Collection`. Consultez la documentation [Wolke - Collections](/docs/{version}/wolke-collections) pour les méthodes spécifiques aux entités.

<a name="creation-d-une-collection"></a>
### Création d'une collection

Vous pouvez créer une collection à l'aide du helper global [`collect()`](/docs/{version}/helpers-blitzphp), du constructeur ou de la méthode statique `Collection::make()` :

```php
use BlitzPHP\Utilities\Iterable\Collection;

$collection = collect([1, 2, 3]);

$collection = Collection::make(['a' => 1, 'b' => 2]);

$collection = new Collection(['Alice', 'Bob']);
```

Les collections sont immuables pour la majorité de leurs méthodes de transformation (`map`, `filter`, `slice`, `merge`, etc.), qui retournent une nouvelle instance sans modifier l'originale. Certaines méthodes (`push`, `prepend`, `put`, `forget`, `pop`, `shift`, `pull`, `transform`, `add`, `unshift`) modifient toutefois la collection en place.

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

[add](#method-add)
[after](#method-after)
[all](#method-all)
[before](#method-before)
[chunk](#method-chunk)
[chunkWhile](#method-chunk-while)
[collapse](#method-collapse)
[collapseWithKeys](#method-collapse-with-keys)
[collect](#method-collect)
[combine](#method-combine)
[concat](#method-concat)
[contains](#method-contains)
[containsOneItem](#method-contains-one-item)
[containsStrict](#method-contains-strict)
[count](#method-count)
[countBy](#method-count-by)
[crossJoin](#method-cross-join)
[dd](#method-dd)
[diff](#method-diff)
[diffAssoc](#method-diff-assoc)
[diffAssocUsing](#method-diff-assoc-using)
[diffKeys](#method-diff-keys)
[diffKeysUsing](#method-diff-keys-using)
[diffUsing](#method-diff-using)
[doesntContain](#method-doesnt-contain)
[doesntContainStrict](#method-doesnt-contain-strict)
[dot](#method-dot)
[dump](#method-dump)
[duplicates](#method-duplicates)
[duplicatesStrict](#method-duplicates-strict)
[each](#method-each)
[eachSpread](#method-each-spread)
[empty](#method-empty)
[escapeWhenCastingToString](#method-escape-when-casting-to-string)
[every](#method-every)
[except](#method-except)
[filter](#method-filter)
[first](#method-first)
[firstOrFail](#method-first-or-fail)
[firstWhere](#method-first-where)
[flatMap](#method-flat-map)
[flatten](#method-flatten)
[flip](#method-flip)
[forget](#method-forget)
[forPage](#method-for-page)
[get](#method-get)
[getCachingIterator](#method-get-caching-iterator)
[getIterator](#method-get-iterator)
[getOrPut](#method-get-or-put)
[groupBy](#method-group-by)
[has](#method-has)
[hasAny](#method-has-any)
[implode](#method-implode)
[intersect](#method-intersect)
[intersectAssoc](#method-intersect-assoc)
[intersectAssocUsing](#method-intersect-assoc-using)
[intersectByKeys](#method-intersect-by-keys)
[intersectUsing](#method-intersect-using)
[isEmpty](#method-is-empty)
[isNotEmpty](#method-is-not-empty)
[join](#method-join)
[jsonSerialize](#method-json-serialize)
[keyBy](#method-key-by)
[keys](#method-keys)
[last](#method-last)
[lazy](#method-lazy)
[macro](#method-macro)
[make](#method-make)
[map](#method-map)
[mapInto](#method-map-into)
[mapSpread](#method-map-spread)
[mapToDictionary](#method-map-to-dictionary)
[mapToGroups](#method-map-to-groups)
[mapWithKeys](#method-map-with-keys)
[max](#method-max)
[median](#method-median)
[merge](#method-merge)
[mergeRecursive](#method-merge-recursive)
[min](#method-min)
[mode](#method-mode)
[multiply](#method-multiply)
[nth](#method-nth)
[only](#method-only)
[pad](#method-pad)
[partition](#method-partition)
[pipe](#method-pipe)
[pipeInto](#method-pipe-into)
[pipeThrough](#method-pipe-through)
[pluck](#method-pluck)
[pop](#method-pop)
[prepend](#method-prepend)
[proxy](#method-proxy)
[pull](#method-pull)
[push](#method-push)
[put](#method-put)
[random](#method-random)
[range](#method-range)
[reduce](#method-reduce)
[reduceSpread](#method-reduce-spread)
[reject](#method-reject)
[replace](#method-replace)
[replaceRecursive](#method-replace-recursive)
[reverse](#method-reverse)
[search](#method-search)
[select](#method-select)
[shift](#method-shift)
[shuffle](#method-shuffle)
[skip](#method-skip)
[skipUntil](#method-skip-until)
[skipWhile](#method-skip-while)
[slice](#method-slice)
[sliding](#method-sliding)
[sole](#method-sole)
[some](#method-some)
[sort](#method-sort)
[sortBy](#method-sort-by)
[sortByDesc](#method-sort-by-desc)
[sortDesc](#method-sort-desc)
[sortKeys](#method-sort-keys)
[sortKeysDesc](#method-sort-keys-desc)
[sortKeysUsing](#method-sort-keys-using)
[splice](#method-splice)
[split](#method-split)
[splitIn](#method-split-in)
[sum](#method-sum)
[take](#method-take)
[takeUntil](#method-take-until)
[takeWhile](#method-take-while)
[tap](#method-tap)
[times](#method-times)
[toArray](#method-to-array)
[toBase](#method-to-base)
[toJson](#method-to-json)
[transform](#method-transform)
[undot](#method-undot)
[union](#method-union)
[unique](#method-unique)
[uniqueStrict](#method-unique-strict)
[unless](#method-unless)
[unlessEmpty](#method-unless-empty)
[unlessNotEmpty](#method-unless-not-empty)
[unshift](#method-unshift)
[unwrap](#method-unwrap)
[value](#method-value)
[values](#method-values)
[when](#method-when)
[whenEmpty](#method-when-empty)
[whenNotEmpty](#method-when-not-empty)
[where](#method-where)
[whereBetween](#method-where-between)
[whereIn](#method-where-in)
[whereInStrict](#method-where-in-strict)
[whereInstanceOf](#method-where-instance-of)
[whereNotBetween](#method-where-not-between)
[whereNotIn](#method-where-not-in)
[whereNotInStrict](#method-where-not-in-strict)
[whereNotNull](#method-where-not-null)
[whereNull](#method-where-null)
[whereStrict](#method-where-strict)
[wrap](#method-wrap)
[zip](#method-zip)

</div>

<a name="reference-des-methodes"></a>
## Référence des méthodes

<a name="method-add"></a>
#### `add(mixed $item): self`

Ajoute un élément à la fin de la collection courante (modification en place) :

```php
$collection = collect([1, 2])->add(3);
// [1, 2, 3]
```

<a name="method-after"></a>
#### `after($value, bool $strict = false): mixed`

Retourne l'élément qui suit immédiatement `$value` (ou le premier élément satisfaisant un callback). Retourne `null` si l'élément n'est pas trouvé ou s'il est le dernier :

```php
collect([1, 2, 3, 4])->after(2); // 3
collect([1, 2, 3, 4])->after(4); // null
```

<a name="method-all"></a>
#### `all(): array`

Retourne le tableau PHP sous-jacent représenté par la collection :

```php
collect([1, 2, 3])->all(); // [1, 2, 3]
```

<a name="method-before"></a>
#### `before($value, bool $strict = false): mixed`

Retourne l'élément qui précède immédiatement `$value` (ou un callback). Retourne `null` si l'élément n'est pas trouvé ou s'il est en première position :

```php
collect([1, 2, 3, 4])->before(3); // 2
collect([1, 2, 3, 4])->before(1); // null
```

<a name="method-chunk"></a>
#### `chunk(int $size, bool $preserveKeys = true): static`

Découpe la collection en plusieurs sous-collections de taille `$size` :

```php
$chunks = collect([1, 2, 3, 4, 5])->chunk(2);
// [[1, 2], [2 => 3, 3 => 4], [4 => 5]]
```

<a name="method-chunk-while"></a>
#### `chunkWhile(callable $callback): static`

Regroupe les éléments consécutifs tant que `$callback($value, $key, $chunk)` retourne `true` :

```php
$chunks = collect(str_split('AABBCC'))->chunkWhile(
    fn ($value, $key, $chunk) => $value === $chunk->last()
);
// [['A', 'A'], ['B', 'B'], ['C', 'C']]
```

<a name="method-collapse"></a>
#### `collapse(): static`

Réduit une collection de tableaux ou de collections en une seule collection plate d'un niveau :

```php
$collapsed = collect([[1, 2], [3, 4]])->collapse();
// [1, 2, 3, 4]
```

<a name="method-collapse-with-keys"></a>
#### `collapseWithKeys(): static`

Fusionne une collection de tableaux ou de collections en préservant les clés de chaque sous-ensemble (via `array_replace`) :

```php
$collapsed = collect([
    ['a' => 1, 'b' => 2],
    ['b' => 20, 'c' => 3],
])->collapseWithKeys();
// ['a' => 1, 'b' => 20, 'c' => 3]
```

<a name="method-collect"></a>
#### `collect(): Collection`

Convertit une instance `Enumerable` (notamment une `LazyCollection`) en une instance standard de `Collection` :

```php
$collection = LazyCollection::range(1, 5)->collect();
```

<a name="method-combine"></a>
#### `combine($values): static`

Utilise les valeurs de la collection courante comme clés et les combine avec `$values` :

```php
$combined = collect(['name', 'age'])->combine(['Alice', 28]);
// ['name' => 'Alice', 'age' => 28]
```

<a name="method-concat"></a>
#### `concat(iterable $source): static`

Ajoute les valeurs d'un itérable (tableau ou collection) à la fin d'une nouvelle copie de la collection :

```php
$concatenated = collect(['Alice'])->concat(['Bob'])->concat(['Charlie']);
// ['Alice', 'Bob', 'Charlie']
```

<a name="method-contains"></a>
#### `contains($key, mixed $operator = null, mixed $value = null): bool`

Détermine si la collection contient un élément donné, un couple clé/valeur (avec opérateur optionnel), ou si un callback retourne `true` :

```php
$c = collect([1, 2, 3]);
$c->contains(2); // true

$users = collect([['name' => 'Alice', 'age' => 30]]);
$users->contains('name', 'Alice');        // true
$users->contains('age', '>=', 18);        // true
$users->contains(fn ($u) => $u['age'] > 25); // true
```

<a name="method-contains-one-item"></a>
#### `containsOneItem(?callable $callback = null): bool`

Détermine si la collection contient exactement un élément (éventuellement après filtrage via `$callback`) :

```php
collect(['a'])->containsOneItem();                           // true
collect([1, 2, 3])->containsOneItem(fn ($n) => $n > 2);      // true
```

<a name="method-contains-strict"></a>
#### `containsStrict($key, mixed $value = null): bool`

Identique à `contains()`, mais effectue une comparaison stricte (`===`) :

```php
collect([1, 2, 3])->containsStrict('1'); // false
```

<a name="method-count"></a>
#### `count(): int`

Retourne le nombre total d'éléments dans la collection :

```php
collect([1, 2, 3, 4])->count(); // 4
```

<a name="method-count-by"></a>
#### `countBy($countBy = null): static`

Compte les occurrences des valeurs de la collection, ou les regroupe selon un callback ou une clé :

```php
collect(['a', 'b', 'a', 'c', 'a'])->countBy();
// ['a' => 3, 'b' => 1, 'c' => 1]

collect(['alice@gmail.com', 'bob@yahoo.com', 'eve@gmail.com'])
    ->countBy(fn ($email) => substr(strrchr($email, '@'), 1));
// ['gmail.com' => 2, 'yahoo.com' => 1]
```

<a name="method-cross-join"></a>
#### `crossJoin(...$lists): static`

Calcule le produit cartésien des éléments de la collection avec les tableaux ou collections passés en argument :

```php
$matrix = collect([1, 2])->crossJoin(['a', 'b']);
// [[1, 'a'], [1, 'b'], [2, 'a'], [2, 'b']]
```

<a name="method-dd"></a>
#### `dd(...$args): never`

Affiche le contenu de la collection (via `Kint`) puis interrompt immédiatement l'exécution du script :

```php
collect(['a' => 1, 'b' => 2])->dd();
```

<a name="method-diff"></a>
#### `diff($items): static`

Retourne les éléments de la collection qui ne sont pas présents dans `$items` (comparaison des valeurs) :

```php
collect([1, 2, 3, 4, 5])->diff([2, 4, 6]);
// [0 => 1, 2 => 3, 4 => 5]
```

<a name="method-diff-assoc"></a>
#### `diffAssoc($items): static`

Compare les collections par paires clé/valeur et retourne les entrées absentes de `$items` :

```php
collect(['color' => 'orange', 'type' => 'fruit', 'remain' => 6])
    ->diffAssoc(['color' => 'yellow', 'type' => 'fruit', 'drink' => 'apple']);
// ['color' => 'orange', 'remain' => 6]
```

<a name="method-diff-assoc-using"></a>
#### `diffAssocUsing($items, callable $callback): static`

Identique à `diffAssoc()`, en utilisant une fonction de comparaison personnalisée pour les clés :

```php
$diff = $collection->diffAssocUsing($other, 'strcasecmp');
```

<a name="method-diff-keys"></a>
#### `diffKeys($items): static`

Retourne les entrées dont les clés sont absentes de `$items` :

```php
collect(['one' => 10, 'two' => 20, 'three' => 30])->diffKeys(['two' => 2, 'four' => 4]);
// ['one' => 10, 'three' => 30]
```

<a name="method-diff-keys-using"></a>
#### `diffKeysUsing($items, callable $callback): static`

Identique à `diffKeys()`, mais compare les clés avec `$callback` :

```php
$diff = $collection->diffKeysUsing($other, 'strcasecmp');
```

<a name="method-diff-using"></a>
#### `diffUsing($items, callable $callback): static`

Identique à `diff()`, mais utilise `$callback` pour comparer les valeurs :

```php
$diff = collect(['A', 'B'])->diffUsing(['a'], 'strcasecmp');
// [1 => 'B']
```

<a name="method-doesnt-contain"></a>
#### `doesntContain(mixed $key, mixed $operator = null, mixed $value = null): bool`

Inverse de [`contains()`](#method-contains) : vérifie qu'aucun élément ne correspond :

```php
collect([1, 2, 3])->doesntContain(5); // true
```

<a name="method-doesnt-contain-strict"></a>
#### `doesntContainStrict(mixed $key, mixed $operator = null, mixed $value = null): bool`

Inverse de [`containsStrict()`](#method-contains-strict) avec comparaison stricte :

```php
collect([1, 2, 3])->doesntContainStrict('1'); // true
```

<a name="method-dot"></a>
#### `dot(): static`

Aplatit une collection multidimensionnelle en un seul niveau avec la notation « point » :

```php
collect(['user' => ['name' => 'Alice']])->dot();
// ['user.name' => 'Alice']
```

<a name="method-dump"></a>
#### `dump(): $this`

Affiche le contenu de la collection sans interrompre l'exécution et retourne `$this` pour permettre le chaînage :

```php
collect([1, 2, 3])->dump()->map(fn ($n) => $n * 2);
```

<a name="method-duplicates"></a>
#### `duplicates($callback = null, bool $strict = false): static`

Retourne les valeurs en double présentes dans la collection en conservant leurs clés d'origine :

```php
collect(['a', 'b', 'a', 'c', 'b'])->duplicates();
// [2 => 'a', 4 => 'b']
```

<a name="method-duplicates-strict"></a>
#### `duplicatesStrict($callback = null): static`

Identique à `duplicates()`, mais utilise une comparaison stricte (`===`) :

```php
collect([1, '1', 1])->duplicatesStrict();
// [2 => 1]
```

<a name="method-each"></a>
#### `each(callable $callback): $this`

Itère sur chaque élément en appelant `$callback($item, $key)`. Retourner `false` depuis le callback interrompt la boucle :

```php
$collection->each(function ($item, $key) {
    if ($item === 'stop') {
        return false;
    }
});
```

<a name="method-each-spread"></a>
#### `eachSpread(callable $callback): $this`

Itère sur chaque sous-tableau de la collection en passant ses valeurs comme arguments individuels à `$callback` (suivis de la clé) :

```php
collect([['Alice', 28], ['Bob', 34]])->eachSpread(function ($name, $age) {
    // ...
});
```

<a name="method-empty"></a>
#### `Collection::empty(): static`

Crée une nouvelle collection vide :

```php
$empty = Collection::empty();
```

<a name="method-escape-when-casting-to-string"></a>
#### `escapeWhenCastingToString(bool $escape = true): $this`

Active l'échappement HTML lors de la conversion de la collection en chaîne via `__toString()` :

```php
echo $collection->escapeWhenCastingToString();
```

<a name="method-every"></a>
#### `every($key, mixed $operator = null, mixed $value = null): bool`

Vérifie que tous les éléments de la collection satisfont un test de vérité ou une condition clé/valeur :

```php
collect([2, 4, 6])->every(fn ($n) => $n % 2 === 0); // true
collect([['active' => true], ['active' => true]])->every('active', true); // true
```

<a name="method-except"></a>
#### `except($keys): static`

Retourne tous les éléments de la collection sauf ceux dont les clés figurent dans `$keys` :

```php
collect(['id' => 1, 'name' => 'Bureau', 'price' => 200])->except(['price']);
// ['id' => 1, 'name' => 'Bureau']
```

<a name="method-filter"></a>
#### `filter(?callable $callback = null): static`

Filtre la collection avec `$callback($value, $key)`. Si aucun callback n'est fourni, supprime toutes les valeurs équivalentes à `false` :

```php
collect([1, 2, 3, 4])->filter(fn ($v) => $v > 2); // [2 => 3, 3 => 4]
collect([1, 0, null, 'ok', ''])->filter();       // [0 => 1, 3 => 'ok']
```

<a name="method-first"></a>
#### `first(?callable $callback = null, mixed $default = null): mixed`

Retourne le premier élément passant le test de vérité (ou le premier élément de la collection si `$callback === null`), sinon `$default` :

```php
collect([1, 2, 3, 4])->first(fn ($v) => $v > 2); // 3
collect([])->first(null, 'aucun');               // 'aucun'
```

<a name="method-first-or-fail"></a>
#### `firstOrFail($key = null, mixed $operator = null, mixed $value = null): mixed`

Retourne le premier élément correspondant au filtre, ou lève une `BlitzPHP\Utilities\Exceptions\ItemNotFoundException` s'il n'existe pas :

```php
$admin = $users->firstOrFail('role', 'admin');
```

<a name="method-first-where"></a>
#### `firstWhere($key, $operator = null, $value = null): mixed`

Retourne le premier élément correspondant à une paire clé/valeur (avec opérateur optionnel) :

```php
$user = $users->firstWhere('age', '>=', 18);
```

<a name="method-flat-map"></a>
#### `flatMap(callable $callback): static`

Applique `$callback` à chaque élément puis aplatit le résultat d'un niveau (`map` suivi de `collapse`) :

```php
$result = collect([
    ['tags' => ['php', 'web']],
    ['tags' => ['cli', 'orm']],
])->flatMap(fn ($item) => $item['tags']);
// ['php', 'web', 'cli', 'orm']
```

<a name="method-flatten"></a>
#### `flatten(float|int $depth = INF): static`

Aplatit une collection multidimensionnelle en un seul niveau (ou jusqu'à la profondeur `$depth`) :

```php
collect(['a' => [1, 2], 'b' => [3, [4]]])->flatten(1);
// [1, 2, 3, [4]]
```

<a name="method-flip"></a>
#### `flip(): static`

Échange les clés et les valeurs de la collection :

```php
collect(['name' => 'Alice', 'role' => 'admin'])->flip();
// ['Alice' => 'name', 'admin' => 'role']
```

<a name="method-forget"></a>
#### `forget($keys): self`

Supprime une ou plusieurs clés de la collection courante (modification en place) :

```php
$collection = collect(['name' => 'Alice', 'age' => 28])->forget('age');
// ['name' => 'Alice']
```

<a name="method-for-page"></a>
#### `forPage(int $page, int $perPage): static`

Retourne une nouvelle collection correspondant aux éléments de la page `$page` pour `$perPage` éléments par page :

```php
collect([1, 2, 3, 4, 5, 6, 7])->forPage(2, 3);
// [3 => 4, 4 => 5, 5 => 6]
```

<a name="method-get"></a>
#### `get(int|string|null $key, mixed $default = null): mixed`

Retourne l'élément associé à `$key` ou `$default` (ou le résultat d'une closure) si la clé n'existe pas :

```php
collect(['name' => 'Alice'])->get('email', 'non-renseigne');
```

<a name="method-get-caching-iterator"></a>
#### `getCachingIterator(int $flags = CachingIterator::CALL_TOSTRING): CachingIterator`

Retourne une instance de `CachingIterator` sur les éléments de la collection.

<a name="method-get-iterator"></a>
#### `getIterator(): Traversable`

Retourne un itérateur (`ArrayIterator` pour `Collection`, générateur/itérateur pour `LazyCollection`) permettant de parcourir la collection avec `foreach`.

<a name="method-get-or-put"></a>
#### `getOrPut(mixed $key, mixed $value): mixed`

Retourne la valeur de `$key` si elle existe, sinon l'ajoute à la collection (en évaluant `$value` s'il s'agit d'une closure) et la retourne :

```php
$token = $collection->getOrPut('token', fn () => bin2hex(random_bytes(8)));
```

<a name="method-group-by"></a>
#### `groupBy($groupBy, bool $preserveKeys = false): static`

Regroupe les éléments par la valeur d'une clé, par un callback ou sur plusieurs niveaux avec un tableau de critères :

```php
$grouped = collect([
    ['role' => 'admin', 'name' => 'Alice'],
    ['role' => 'user', 'name' => 'Bob'],
    ['role' => 'admin', 'name' => 'Charlie'],
])->groupBy('role');
```

<a name="method-has"></a>
#### `has(mixed $key): bool`

Détermine si une ou plusieurs clés (toutes) existent dans la collection :

```php
collect(['a' => 1, 'b' => 2])->has(['a', 'b']); // true
```

<a name="method-has-any"></a>
#### `hasAny(mixed $key): bool`

Détermine si au moins l'une des clés spécifiées existe dans la collection :

```php
collect(['a' => 1, 'b' => 2])->hasAny(['b', 'c']); // true
```

<a name="method-implode"></a>
#### `implode(callable|string $value, ?string $glue = null): string`

Concatène les éléments de la collection en une chaîne de caractères (sur une clé, via un callback, ou directement sur des scalaires) :

```php
collect([['name' => 'Alice'], ['name' => 'Bob']])->implode('name', ', ');
// 'Alice, Bob'

collect([1, 2, 3])->implode('-');
// '1-2-3'
```

<a name="method-intersect"></a>
#### `intersect($items): static`

Retourne les éléments présents à la fois dans la collection et dans `$items` en préservant les clés d'origine :

```php
collect(['Desk', 'Sofa', 'Chair'])->intersect(['Desk', 'Chair', 'Bookcase']);
// [0 => 'Desk', 2 => 'Chair']
```

<a name="method-intersect-assoc"></a>
#### `intersectAssoc($items): static`

Retourne l'intersection de deux collections en vérifiant à la fois les clés et les valeurs :

```php
$intersect = $collection->intersectAssoc($other);
```

<a name="method-intersect-assoc-using"></a>
#### `intersectAssocUsing($items, callable $callback): static`

Identique à `intersectAssoc()`, avec une fonction de comparaison personnalisée pour les clés.

<a name="method-intersect-by-keys"></a>
#### `intersectByKeys($items): static`

Retourne les éléments de la collection dont les clés existent également dans `$items` :

```php
collect(['a' => 1, 'b' => 2])->intersectByKeys(['b' => 99, 'c' => 3]);
// ['b' => 2]
```

<a name="method-intersect-using"></a>
#### `intersectUsing($items, callable $callback): static`

Identique à `intersect()`, en utilisant `$callback` pour comparer les valeurs.

<a name="method-is-empty"></a>
#### `isEmpty(): bool`

Retourne `true` si la collection est vide, `false` sinon :

```php
collect([])->isEmpty(); // true
```

<a name="method-is-not-empty"></a>
#### `isNotEmpty(): bool`

Retourne `true` si la collection contient au moins un élément :

```php
collect([1])->isNotEmpty(); // true
```

<a name="method-join"></a>
#### `join(string $glue, string $finalGlue = ''): string`

Joint les valeurs de la collection avec `$glue`, et optionnellement `$finalGlue` avant le dernier élément :

```php
collect(['a', 'b', 'c'])->join(', ', ' et '); // 'a, b et c'
```

<a name="method-json-serialize"></a>
#### `jsonSerialize(): array`

Convertit la collection et ses objets internes (`JsonSerializable`, `Jsonable`, `Arrayable`) en tableau prêt pour `json_encode()`.

<a name="method-key-by"></a>
#### `keyBy($keyBy): static`

Indexe la collection par la valeur d'une clé donnée ou d'un callback (en cas de doublon, la dernière valeur l'emporte) :

```php
$keyed = collect([
    ['code' => 'FR', 'name' => 'France'],
    ['code' => 'CM', 'name' => 'Cameroun'],
])->keyBy('code');
```

<a name="method-keys"></a>
#### `keys(): static`

Retourne une nouvelle collection contenant uniquement les clés de la collection :

```php
collect(['a' => 1, 'b' => 2])->keys(); // ['a', 'b']
```

<a name="method-last"></a>
#### `last(?callable $callback = null, mixed $default = null): mixed`

Retourne le dernier élément satisfaisant `$callback`, ou le dernier élément de la collection si aucun callback n'est fourni :

```php
collect([1, 2, 3, 4])->last(fn ($v) => $v < 3); // 2
```

<a name="method-lazy"></a>
#### `lazy(): LazyCollection`

Convertit la `Collection` en une instance de [`LazyCollection`](#lazy-collection) :

```php
$lazy = collect([1, 2, 3, 4])->lazy();
```

<a name="method-macro"></a>
#### `Collection::macro(string $name, callable|object $macro): void`

Enregistre une méthode personnalisée sur la classe `Collection` (ou `LazyCollection`) via `Macroable` :

```php
Collection::macro('toUpper', function () {
    return $this->map(fn ($value) => strtoupper($value));
});

collect(['a', 'b'])->toUpper(); // ['A', 'B']
```

<a name="method-make"></a>
#### `Collection::make($items = []): static`

Crée une nouvelle instance de collection à partir d'un tableau, d'un `iterable` ou d'un `Arrayable` :

```php
$collection = Collection::make([1, 2, 3]);
```

<a name="method-map"></a>
#### `map(callable $callback): static`

Itère sur la collection et passe chaque élément et sa clé à `$callback($value, $key)` pour produire une nouvelle collection transformée :

```php
collect([1, 2, 3])->map(fn ($item, $key) => $item * 2); // [2, 4, 6]
```

<a name="method-map-into"></a>
#### `mapInto(string $class): static`

Instancie une nouvelle instance de `$class` pour chaque élément en passant `($value, $key)` au constructeur :

```php
$dates = collect(['2025-01-01', '2025-02-01'])->mapInto(Date::class);
```

<a name="method-map-spread"></a>
#### `mapSpread(callable $callback): static`

Applique `$callback` à chaque sous-tableau en dépaquetant ses valeurs comme arguments (suivis de la clé) :

```php
collect([[1, 2], [3, 4]])->mapSpread(fn ($a, $b) => $a + $b); // [3, 7]
```

<a name="method-map-to-dictionary"></a>
#### `mapToDictionary(callable $callback): static`

Regroupe les valeurs dans un dictionnaire associatif de tableaux à partir des paires `[$cle => $valeur]` retournées par `$callback` :

```php
$dict = collect([
    ['dept' => 'IT', 'name' => 'Alice'],
    ['dept' => 'IT', 'name' => 'Bob'],
    ['dept' => 'RH', 'name' => 'Eve'],
])->mapToDictionary(fn ($item) => [$item['dept'] => $item['name']]);
// ['IT' => ['Alice', 'Bob'], 'RH' => ['Eve']]
```

<a name="method-map-to-groups"></a>
#### `mapToGroups(callable $callback): static`

Identique à `mapToDictionary()`, mais chaque groupe retourné est lui-même une instance de `Collection` :

```php
$groups = $collection->mapToGroups(fn ($item) => [$item['dept'] => $item['name']]);
```

<a name="method-map-with-keys"></a>
#### `mapWithKeys(callable $callback): static`

Transforme chaque élément en une ou plusieurs paires clé/valeur retournées sous forme de tableau associatif :

```php
$keyed = collect([
    ['id' => 1, 'name' => 'Alice'],
    ['id' => 2, 'name' => 'Bob'],
])->mapWithKeys(fn ($item) => [$item['id'] => $item['name']]);
// [1 => 'Alice', 2 => 'Bob']
```

<a name="method-max"></a>
#### `max($callback = null): mixed`

Retourne la valeur maximale de la collection (ou d'une clé/callback donnée) :

```php
collect([1, 5, 3])->max(); // 5
collect([['price' => 10], ['price' => 25]])->max('price'); // 25
```

<a name="method-median"></a>
#### `median($key = null): float|int|null`

Calcule la médiane des valeurs de la collection (ou d'une clé donnée) :

```php
collect([1, 1, 2, 4])->median(); // 1.5
```

<a name="method-merge"></a>
#### `merge($items): static`

Fusionne `$items` avec la collection courante. Les clés textuelles existantes sont écrasées, les clés numériques sont ajoutées à la suite :

```php
collect(['price' => 100])->merge(['price' => 200, 'discount' => true]);
// ['price' => 200, 'discount' => true]
```

<a name="method-merge-recursive"></a>
#### `mergeRecursive($items): static`

Fusionne récursivement `$items` avec la collection (les valeurs de clés identiques sont combinées dans un tableau) :

```php
collect(['id' => 1])->mergeRecursive(['id' => 2]);
// ['id' => [1, 2]]
```

<a name="method-min"></a>
#### `min($callback = null): mixed`

Retourne la valeur minimale de la collection (ou d'une clé/callback donnée) :

```php
collect([10, 2, 30])->min(); // 2
```

<a name="method-mode"></a>
#### `mode($key = null): ?array`

Retourne la ou les valeurs les plus fréquentes (le mode) de la collection ou d'une clé donnée :

```php
collect([1, 2, 2, 3])->mode(); // [2]
```

<a name="method-multiply"></a>
#### `multiply(int $multiplier): static`

Duplique les éléments de la collection `$multiplier` fois :

```php
collect([1, 2])->multiply(3); // [1, 2, 1, 2, 1, 2]
```

<a name="method-nth"></a>
#### `nth(int $step, int $offset = 0): static`

Crée une nouvelle collection contenant un élément tous les `$step` éléments, en commençant à `$offset` :

```php
collect(['a', 'b', 'c', 'd', 'e', 'f'])->nth(2, 1); // ['b', 'd', 'f']
```

<a name="method-only"></a>
#### `only($keys): static`

Retourne les éléments de la collection possédant uniquement les clés demandées :

```php
collect(['id' => 1, 'name' => 'Alice', 'role' => 'admin'])->only(['id', 'name']);
// ['id' => 1, 'name' => 'Alice']
```

<a name="method-pad"></a>
#### `pad(int $size, mixed $value): static`

Complète la collection avec `$value` jusqu'à atteindre la taille `$size` (comme `array_pad`) :

```php
collect(['A', 'B'])->pad(4, 0);  // ['A', 'B', 0, 0]
collect(['A', 'B'])->pad(-4, 0); // [0, 0, 'A', 'B']
```

<a name="method-partition"></a>
#### `partition($key, ?string $operator = null, mixed $value = null): static`

Sépare la collection en deux sous-collections `[validés, rejetés]` selon un callback ou une condition :

```php
[$passed, $failed] = collect([1, 2, 3, 4])->partition(fn ($i) => $i < 3);
```

<a name="method-pipe"></a>
#### `pipe(callable $callback): mixed`

Passe la collection entière à `$callback($this)` et retourne le résultat produit :

```php
$sum = collect([1, 2, 3])->pipe(fn ($c) => $c->sum()); // 6
```

<a name="method-pipe-into"></a>
#### `pipeInto(string $class): mixed`

Instancie `$class` en lui passant la collection courante comme argument du constructeur :

```php
$report = $collection->pipeInto(OrderReport::class);
```

<a name="method-pipe-through"></a>
#### `pipeThrough(array $callbacks): mixed`

Fait passer la collection successivement à travers un tableau de callables :

```php
$result = collect([1, 2, 3])->pipeThrough([
    fn ($c) => $c->map(fn ($n) => $n * 2),
    fn ($c) => $c->sum(),
]); // 12
```

<a name="method-pluck"></a>
#### `pluck($value, $key = null): static`

Extrait toutes les valeurs associées à `$value` (supporte la notation « point » et les closures) et les indexe éventuellement par `$key` :

```php
$names = collect([
    ['id' => 1, 'user' => ['name' => 'Alice']],
    ['id' => 2, 'user' => ['name' => 'Bob']],
])->pluck('user.name', 'id');
// [1 => 'Alice', 2 => 'Bob']
```

<a name="method-pop"></a>
#### `pop(int $count = 1): mixed`

Supprime et retourne le dernier élément (ou une collection des `$count` derniers éléments si `$count > 1`) :

```php
$collection = collect([1, 2, 3, 4]);
$last = $collection->pop(); // 4 ($collection vaut [1, 2, 3])
```

<a name="method-prepend"></a>
#### `prepend(mixed $value, mixed $key = null): self`

Ajoute un élément (avec clé optionnelle) au début de la collection courante (modification en place) :

```php
$collection = collect([2, 3])->prepend(1); // [1, 2, 3]
```

<a name="method-proxy"></a>
#### `Collection::proxy(string $method): void`

Enregistre une méthode supplémentaire utilisable via les [messages d'ordre supérieur](#messages-d-ordre-superieur) :

```php
Collection::proxy('customMethod');
```

<a name="method-pull"></a>
#### `pull(string $key, mixed $default = null): mixed`

Récupère et supprime un élément de la collection par sa clé (en place) :

```php
$collection = collect(['name' => 'Alice', 'age' => 28]);
$age = $collection->pull('age'); // 28
```

<a name="method-push"></a>
#### `push(...$values): self`

Ajoute un ou plusieurs éléments à la fin de la collection courante (modification en place) :

```php
$collection = collect([1, 2])->push(3, 4); // [1, 2, 3, 4]
```

<a name="method-put"></a>
#### `put(int|string $key, mixed $value): self`

Définit la clé et la valeur données dans la collection courante (modification en place) :

```php
$collection = collect(['a' => 1])->put('b', 2); // ['a' => 1, 'b' => 2]
```

<a name="method-random"></a>
#### `random($number = null, bool $preserveKeys = false): mixed`

Retourne un élément aléatoire (si `$number === null`) ou une nouvelle collection de `$number` éléments aléatoires (ou via un callable recevant la collection) :

```php
$one  = collect([1, 2, 3, 4, 5])->random();
$some = collect([1, 2, 3, 4, 5])->random(2);
```

<a name="method-range"></a>
#### `Collection::range($from, $to, $step = 1): static`

Crée une collection contenant une plage d'entiers ou de caractères entre `$from` et `$to` :

```php
Collection::range(1, 5); // [1, 2, 3, 4, 5]
```

<a name="method-reduce"></a>
#### `reduce(callable $callback, mixed $initial = null): mixed`

Réduit la collection à une seule valeur en passant successivement `($carry, $item, $key)` à `$callback` :

```php
$total = collect([1, 2, 3])->reduce(fn ($carry, $item) => $carry + $item, 0); // 6
```

<a name="method-reduce-spread"></a>
#### `reduceSpread(callable $callback, ...$initial): array`

Similaire à `reduce()`, mais permet d'accumuler et de retourner plusieurs valeurs simultanément dans un tableau :

```php
[$sum, $count] = collect([10, 20, 30])->reduceSpread(
    fn ($sum, $count, $value) => [$sum + $value, $count + 1],
    0,
    0
);
// $sum = 60, $count = 3
```

<a name="method-reject"></a>
#### `reject($callback = true): static`

Exclut les éléments pour lesquels `$callback($value, $key)` retourne `true` (ou ceux strictement égaux à une valeur scalaire donnée) :

```php
collect([1, 2, 3, 4])->reject(fn ($v) => $v > 2); // [0 => 1, 1 => 2]
```

<a name="method-replace"></a>
#### `replace($items): static`

Remplace les éléments dont les clés (numériques ou textuelles) correspondent à `$items` et ajoute les nouvelles entrées :

```php
collect(['a', 'b', 'c'])->replace([1 => 'B', 3 => 'D']);
// ['a', 'B', 'c', 'D']
```

<a name="method-replace-recursive"></a>
#### `replaceRecursive($items): static`

Identique à `replace()`, mais applique le remplacement récursivement aux sous-tableaux.

<a name="method-reverse"></a>
#### `reverse(): static`

Inverse l'ordre des éléments tout en préservant les clés d'origine :

```php
collect(['a', 'b', 'c'])->reverse(); // [2 => 'c', 1 => 'b', 0 => 'a']
```

<a name="method-search"></a>
#### `search($value, bool $strict = false): int|string|false`

Recherche une valeur ou un élément correspondant à un callback et retourne sa clé, ou `false` si introuvable :

```php
collect([2, 4, 6, 8])->search(6);                  // 2
collect([2, 4, 6, 8])->search(fn ($v) => $v > 5);  // 2
```

<a name="method-select"></a>
#### `select($keys): static`

Sélectionne uniquement les clés spécifiées pour chaque élément (tableau ou objet) de la collection :

```php
$users->select(['id', 'name']);
```

<a name="method-shift"></a>
#### `shift(int $count = 1): mixed`

Supprime et retourne le premier élément (ou une collection des `$count` premiers éléments) de la collection courante (modification en place) :

```php
$collection = collect([1, 2, 3]);
$first = $collection->shift(); // 1 ($collection vaut [2, 3])
```

<a name="method-shuffle"></a>
#### `shuffle(?int $seed = null): static`

Mélange aléatoirement les éléments de la collection (avec une graine `$seed` optionnelle) :

```php
$shuffled = collect([1, 2, 3, 4, 5])->shuffle();
```

<a name="method-skip"></a>
#### `skip(int $count): static`

Retourne une nouvelle collection en ignorant les `$count` premiers éléments :

```php
collect([1, 2, 3, 4, 5])->skip(3); // [3 => 4, 4 => 5]
```

<a name="method-skip-until"></a>
#### `skipUntil($value): static`

Ignore les éléments jusqu'à ce que `$value` soit rencontré (ou que le callback retourne `true`), puis conserve tous les suivants :

```php
collect([1, 2, 3, 4, 5])->skipUntil(3); // [2 => 3, 3 => 4, 4 => 5]
```

<a name="method-skip-while"></a>
#### `skipWhile($value): static`

Ignore les éléments tant que la valeur correspond à `$value` (ou que le callback retourne `true`) :

```php
collect([1, 2, 3, 4])->skipWhile(fn ($v) => $v <= 2); // [2 => 3, 3 => 4]
```

<a name="method-slice"></a>
#### `slice(int $offset, ?int $length = null): static`

Extrait une tranche de la collection à partir de `$offset` sur une longueur `$length` :

```php
collect([1, 2, 3, 4, 5])->slice(2, 2); // [2 => 3, 3 => 4]
```

<a name="method-sliding"></a>
#### `sliding(int $size = 2, int $step = 1): static`

Crée une vue par « fenêtre glissante » de sous-collections de taille `$size` avançant de `$step` à chaque pas :

```php
collect([1, 2, 3, 4])->sliding(2);
// [[1, 2], [1 => 2, 2 => 3], [2 => 3, 3 => 4]]
```

<a name="method-sole"></a>
#### `sole($key = null, mixed $operator = null, mixed $value = null): mixed`

Retourne l'unique élément de la collection (ou l'unique élément correspondant au filtre). Lève `ItemNotFoundException` s'il n'y en a aucun, ou `MultipleItemsFoundException` s'il y en a plusieurs :

```php
$ceo = $users->sole('role', 'ceo');
```

<a name="method-some"></a>
#### `some($key, mixed $operator = null, mixed $value = null): bool`

Alias de [`contains()`](#method-contains).

<a name="method-sort"></a>
#### `sort($callback = null): static`

Trie les valeurs de la collection (avec des drapeaux `SORT_*` ou un callback de comparaison) tout en conservant les clés :

```php
collect([5, 3, 1, 2, 4])->sort()->values(); // [1, 2, 3, 4, 5]
```

<a name="method-sort-by"></a>
#### `sortBy($callback, int $options = SORT_REGULAR, bool $descending = false): static`

Trie la collection par une clé, un callback ou un tableau de critères multiples (ex. `[['age', 'desc'], ['name', 'asc']]`) :

```php
$sorted = $users->sortBy('age');
$multi  = $users->sortBy([['role', 'asc'], ['name', 'desc']]);
```

<a name="method-sort-by-desc"></a>
#### `sortByDesc($callback, int $options = SORT_REGULAR): static`

Identique à [`sortBy()`](#method-sort-by), mais trie en ordre décroissant :

```php
$sorted = $users->sortByDesc('created_at');
```

<a name="method-sort-desc"></a>
#### `sortDesc(int $options = SORT_REGULAR): static`

Trie les valeurs de la collection par ordre décroissant :

```php
collect([1, 3, 2])->sortDesc()->values(); // [3, 2, 1]
```

<a name="method-sort-keys"></a>
#### `sortKeys(int $options = SORT_REGULAR, bool $descending = false): static`

Trie la collection par ses clés en ordre croissant :

```php
collect(['b' => 2, 'a' => 1])->sortKeys(); // ['a' => 1, 'b' => 2]
```

<a name="method-sort-keys-desc"></a>
#### `sortKeysDesc(int $options = SORT_REGULAR): static`

Trie la collection par ses clés en ordre décroissant.

<a name="method-sort-keys-using"></a>
#### `sortKeysUsing(callable $callback): static`

Trie les clés de la collection à l'aide d'un callback de comparaison (`uksort`).

<a name="method-splice"></a>
#### `splice(int $offset, ?int $length = null, array $replacement = []): static`

Extrait et supprime une portion de la collection (en place), avec remplacement optionnel, et retourne les éléments extraits :

```php
$collection = collect([1, 2, 3, 4, 5]);
$chunk = $collection->splice(2, 2, [10, 20]);
// $chunk      : [3, 4]
// $collection : [1, 2, 10, 20, 5]
```

<a name="method-split"></a>
#### `split(int $numberOfGroups): static`

Divise la collection en `$numberOfGroups` groupes de taille aussi égale que possible :

```php
collect([1, 2, 3, 4, 5])->split(3);
// [[1, 2], [3, 4], [5]]
```

<a name="method-split-in"></a>
#### `splitIn(int $numberOfGroups): static`

Divise la collection en `$numberOfGroups` groupes en remplissant complètement tous les premiers groupes avant le dernier :

```php
collect([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])->splitIn(3);
// [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10]]
```

<a name="method-sum"></a>
#### `sum($callback = null): mixed`

Calcule la somme de tous les éléments, d'une clé donnée ou du résultat d'un callback :

```php
collect([1, 2, 3, 4])->sum();              // 10
collect([['price' => 10], ['price' => 25]])->sum('price'); // 35
```

<a name="method-take"></a>
#### `take(int $limit): static`

Retourne une collection contenant les `$limit` premiers éléments (ou les derniers si `$limit < 0`) :

```php
collect([0, 1, 2, 3, 4])->take(3);  // [0, 1, 2]
collect([0, 1, 2, 3, 4])->take(-2); // [3 => 3, 4 => 4]
```

<a name="method-take-until"></a>
#### `takeUntil($value): static`

Prend les éléments jusqu'à ce que `$value` soit atteint (ou que le callback retourne `true`) :

```php
collect([1, 2, 3, 4])->takeUntil(3); // [1, 2]
```

<a name="method-take-while"></a>
#### `takeWhile($value): static`

Prend les éléments tant que `$value` correspond (ou tant que le callback retourne `true`) :

```php
collect([1, 2, 3, 4])->takeWhile(fn ($v) => $v < 3); // [1, 2]
```

<a name="method-tap"></a>
#### `tap(callable $callback): $this`

Passe la collection à `$callback($this)` (par exemple pour journaliser ou déboguer) sans interrompre le chaînage, et retourne `$this` :

```php
$collection->tap(fn ($c) => logger()->debug('Count: ' . $c->count()))->filter(...);
```

<a name="method-times"></a>
#### `Collection::times(int $number, ?callable $callback = null): static`

Crée une collection en appelant `$callback($index)` `$number` fois (ou une suite `1..$number` si `$callback` est `null`) :

```php
Collection::times(3, fn ($n) => $n * 9); // [9, 18, 27]
```

<a name="method-to-array"></a>
#### `toArray(): array`

Convertit la collection et tous ses objets `Arrayable` imbriqués en tableau PHP simple.

<a name="method-to-base"></a>
#### `toBase(): Collection`

Retourne une nouvelle instance de `BlitzPHP\Utilities\Iterable\Collection` contenant les éléments courants (utile depuis une sous-classe comme `Wolke\Collection`).

<a name="method-to-json"></a>
#### `toJson(int $options = 0): string`

Sérialise la collection au format JSON (accepte les constantes `JSON_*` de PHP) :

```php
$json = collect(['name' => 'Alice'])->toJson(JSON_PRETTY_PRINT);
```

<a name="method-transform"></a>
#### `transform(callable $callback): self`

Remplace chaque élément de la collection courante (modification en place) par le résultat de `$callback($value, $key)` :

```php
$collection = collect([1, 2, 3])->transform(fn ($item) => $item * 2);
```

<a name="method-undot"></a>
#### `undot(): static`

Reconstruit une collection multidimensionnelle à partir de clés en notation « point » :

```php
collect(['user.name' => 'Alice'])->undot();
// ['user' => ['name' => 'Alice']]
```

<a name="method-union"></a>
#### `union($items): static`

Ajoute les paires clé/valeur de `$items` dont les clés n'existent pas encore dans la collection :

```php
collect([1 => 'a', 2 => 'b'])->union([2 => 'B', 3 => 'c']);
// [1 => 'a', 2 => 'b', 3 => 'c']
```

<a name="method-unique"></a>
#### `unique($key = null, bool $strict = false): static`

Retourne tous les éléments uniques de la collection (ou selon une clé/callback donnée) :

```php
collect([1, 1, 2, 2, 3])->unique()->values(); // [1, 2, 3]
```

<a name="method-unique-strict"></a>
#### `uniqueStrict($key = null): static`

Identique à [`unique()`](#method-unique), mais utilise une comparaison stricte (`===`).

<a name="method-unless"></a>
#### `unless($value = null, ?callable $callback = null, ?callable $default = null): mixed`

Exécute `$callback($this, $value)` uniquement si `$value` est évalué comme faux (inverse de `when()`).

<a name="method-unless-empty"></a>
#### `unlessEmpty(callable $callback, ?callable $default = null): mixed`

Exécute `$callback` uniquement si la collection n'est pas vide (alias de [`whenNotEmpty()`](#method-when-not-empty)).

<a name="method-unless-not-empty"></a>
#### `unlessNotEmpty(callable $callback, ?callable $default = null): mixed`

Exécute `$callback` uniquement si la collection est vide (alias de [`whenEmpty()`](#method-when-empty)).

<a name="method-unshift"></a>
#### `unshift(...$values): self`

Ajoute un ou plusieurs éléments au début de la collection courante (modification en place) :

```php
$collection = collect([3, 4])->unshift(1, 2); // [1, 2, 3, 4]
```

<a name="method-unwrap"></a>
#### `Collection::unwrap($value): array`

Retourne le tableau sous-jacent si `$value` est une instance `Enumerable`, ou `$value` tel quel si c'est déjà un tableau :

```php
Collection::unwrap(collect([1, 2])); // [1, 2]
```

<a name="method-value"></a>
#### `value(string $key, mixed $default = null): mixed`

Récupère la valeur d'une clé unique depuis le premier élément correspondant de la collection :

```php
$email = $users->value('email');
```

<a name="method-values"></a>
#### `values(): static`

Réindexe les clés de la collection avec des entiers consécutifs à partir de `0` :

```php
collect([10 => 'a', 20 => 'b'])->values(); // [0 => 'a', 1 => 'b']
```

<a name="method-when"></a>
#### `when($value = null, ?callable $callback = null, ?callable $default = null): mixed`

Exécute `$callback($this, $value)` lorsque `$value` est vrai (ou le fallback `$default` sinon) tout en permettant le chaînage :

```php
$collection = collect([1, 2, 3])->when($onlyEven, fn ($c) => $c->filter(fn ($n) => $n % 2 === 0));
```

<a name="method-when-empty"></a>
#### `whenEmpty(callable $callback, ?callable $default = null): mixed`

Exécute `$callback` si la collection est vide.

<a name="method-when-not-empty"></a>
#### `whenNotEmpty(callable $callback, ?callable $default = null): mixed`

Exécute `$callback` si la collection n'est pas vide.

<a name="method-where"></a>
#### `where(string $key, ?string $operator = null, mixed $value = null): static`

Filtre les éléments selon une paire clé/valeur (supporte `=`, `==`, `!=`, `<>`, `<`, `>`, `<=`, `>=`, `===`, `!==`, `<=>`) :

```php
$adults = $users->where('age', '>=', 18);
```

<a name="method-where-between"></a>
#### `whereBetween(string $key, iterable $values): static`

Filtre les éléments dont la valeur pour `$key` est comprise entre les deux bornes de `$values` :

```php
$filtered = $products->whereBetween('price', [100, 200]);
```

<a name="method-where-in"></a>
#### `whereIn(string $key, iterable $values, bool $strict = false): static`

Filtre les éléments dont la valeur de `$key` figure dans `$values` :

```php
$filtered = $products->whereIn('id', [1, 3, 5]);
```

<a name="method-where-in-strict"></a>
#### `whereInStrict(string $key, iterable $values): static`

Identique à [`whereIn()`](#method-where-in) avec comparaison stricte (`===`).

<a name="method-where-instance-of"></a>
#### `whereInstanceOf(array|string $type): static`

Ne conserve que les éléments qui sont des instances de la ou des classes `$type` :

```php
$users = $items->whereInstanceOf(User::class);
```

<a name="method-where-not-between"></a>
#### `whereNotBetween(string $key, iterable $values): static`

Exclut les éléments dont la valeur pour `$key` se situe dans l'intervalle `$values`.

<a name="method-where-not-in"></a>
#### `whereNotIn(string $key, iterable $values, bool $strict = false): static`

Exclut les éléments dont la valeur de `$key` figure dans `$values`.

<a name="method-where-not-in-strict"></a>
#### `whereNotInStrict(string $key, iterable $values): static`

Identique à [`whereNotIn()`](#method-where-not-in) avec comparaison stricte (`===`).

<a name="method-where-not-null"></a>
#### `whereNotNull(?string $key = null): static`

Filtre les éléments dont la valeur pour `$key` n'est pas `null`.

<a name="method-where-null"></a>
#### `whereNull(?string $key = null): static`

Filtre les éléments dont la valeur pour `$key` est strictement `null`.

<a name="method-where-strict"></a>
#### `whereStrict(string $key, mixed $value): static`

Identique à `where($key, '===', $value)` avec comparaison stricte.

<a name="method-wrap"></a>
#### `Collection::wrap($value): static`

Enveloppe `$value` dans une collection si ce n'est pas déjà un `Enumerable` :

```php
Collection::wrap('Alice'); // Collection(['Alice'])
```

<a name="method-zip"></a>
#### `zip($items): static`

Associe les valeurs de la collection avec celles des tableaux/collections passés en argument au même index :

```php
collect(['Chair', 'Desk'])->zip([100, 200]);
// [Collection(['Chair', 100]), Collection(['Desk', 200])]
```

<a name="messages-d-ordre-superieur"></a>
## Messages d'ordre supérieur

Les collections prennent en charge les *Higher Order Messages* sur de nombreuses méthodes courantes (`each`, `map`, `filter`, `reject`, `first`, `every`, `some`, `contains`, `doesntContain`, `flatMap`, `groupBy`, `keyBy`, `max`, `min`, `partition`, `skipUntil`, `skipWhile`, `sortBy`, `sortByDesc`, `sum`, `takeUntil`, `takeWhile`, `unique`, `when`, `unless`, `until`, `average`, `avg`).

Ils permettent d'accéder directement à une propriété ou méthode sur chaque élément sans écrire de closure :

```php
$users->each->sendWelcomeEmail();

$total = $orders->sum->amount;

$activeNames = $users->filter->isActive()->map->name;
```

<a name="lazy-collection"></a>
## LazyCollection

`BlitzPHP\Utilities\Iterable\LazyCollection` implémente les mêmes méthodes que `Collection` (via `Enumerable` et `EnumeratesValues`), mais s'appuie sur des **générateurs PHP** (`Closure` retournant un `Generator`). Aucune donnée n'est traitée tant que la collection n'est pas itérée.

```php
use BlitzPHP\Utilities\Iterable\LazyCollection;

$lazy = LazyCollection::make(function () {
    $handle = fopen('logs.txt', 'r');

    while (($line = fgets($handle)) !== false) {
        yield $line;
    }

    fclose($handle);
});

$errors = $lazy
    ->filter(fn ($line) => str_contains($line, 'ERROR'))
    ->take(10)
    ->all();
```

> **Attention**  
> Ne passez pas directement une instance `Generator` au constructeur de `LazyCollection` : passez toujours une `Closure` qui contient `yield`, afin que la collection puisse être réitérée si besoin (sinon une `InvalidArgumentException` est levée).

<a name="methodes-specifiques-a-lazycollection"></a>
### Méthodes spécifiques à `LazyCollection`

- **`eager(): static`** : charge tous les éléments en mémoire dans une nouvelle `LazyCollection` adossée à un tableau PHP.
- **`remember(): static`** : met en cache les valeurs déjà énumérées lors du premier parcours afin d'éviter de ré-exécuter le générateur lors des itérations suivantes.
- **`takeUntilTimeout(DateTimeInterface $timeout, ?callable $callback = null): static`** : arrête l'énumération lorsque l'horodatage `$timeout` est atteint (et appelle éventuellement `$callback($value, $key)`).
- **`tapEach(callable $callback): static`** : exécute `$callback($value, $key)` de manière paresseuse sur chaque élément au moment où il est énuméré.
- **`throttle(float $seconds): static`** : limite le débit d'énumération à au plus un élément toutes les `$seconds` secondes (avec `usleep`).
- **`withHeartbeat(DateInterval|int $interval, callable $callback): static`** : exécute périodiquement `$callback()` chaque fois que `$interval` s'est écoulé pendant le parcours.
