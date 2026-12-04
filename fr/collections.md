---
title: Utilisation des collections
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\Iterable\Collection` offre une interface fluide, expressive et orientée objet pour manipuler les tableaux et les listes de données en PHP. Plutôt que d'imbriquer des appels à `array_map()`, `array_filter()` et `array_reduce()`, vous pouvez enchaîner les transformations de manière claire et lisible.

> **Note**  
> Cette page présente les usages pratiques des collections dans votre application BlitzPHP. Pour consulter la liste complète et la signature détaillée de toutes les méthodes disponibles, reportez-vous à la page de référence [Collection](/docs/{version}/collection).

<a name="creation-d-une-collection"></a>
## Création d'une collection

Vous pouvez créer une collection avec le helper global `collect()` ou directement via la classe `BlitzPHP\Utilities\Iterable\Collection` :

```php
use BlitzPHP\Utilities\Iterable\Collection;

// Via le helper global collect()
$collection = collect([1, 2, 3, 4, 5]);

// Via la fabrique statique make()
$collection = Collection::make(['Alice', 'Bob', 'Charlie']);

// Via le constructeur
$collection = new Collection(['a' => 1, 'b' => 2]);

// À partir d'une plage de valeurs
$numbers = Collection::range(1, 10);       // [1, 2, ..., 10]
$evens   = Collection::range(0, 10, 2);    // [0, 2, 4, 6, 8, 10]

// Envelopper une valeur quelconque dans une collection
$wrapped = Collection::wrap('bonjour');    // Collection(['bonjour'])

// Créer une collection vide
$empty = Collection::empty();
```

`collect()` accepte un tableau, une instance de `BlitzPHP\Contracts\Support\Arrayable`, un `Traversable` (itérateur), ou même `null` (qui retourne une collection vide).

<a name="pipelines-de-transformation"></a>
## Pipelines de transformation

L'un des principaux atouts des collections est le chaînage fluide (*pipeline*). La majorité des méthodes de `Collection` sont **immuables** : elles retournent une nouvelle instance de `Collection` sans altérer la collection d'origine.

<a name="filtrer-et-transformer"></a>
### Filtrer et transformer (`map`, `filter`, `reject`)

```php
$orders = collect([
    ['id' => 1, 'status' => 'paid',    'total' => 120.00, 'customer' => 'Alice'],
    ['id' => 2, 'status' => 'pending', 'total' => 45.50,  'customer' => 'Bob'],
    ['id' => 3, 'status' => 'paid',    'total' => 89.90,  'customer' => 'Charlie'],
    ['id' => 4, 'status' => 'refund',  'total' => 30.00,  'customer' => 'Diane'],
]);

$summary = $orders
    ->filter(fn (array $order) => $order['status'] === 'paid')
    ->map(fn (array $order) => [
        'label' => strtoupper($order['customer']),
        'total' => $order['total'],
    ])
    ->values();
```

`reject()` effectue l'opération inverse de `filter()` en excluant les éléments pour lesquels la fonction de rappel retourne `true` :

```php
$activeOrders = $orders->reject(fn (array $order) => $order['status'] === 'refund');
```

<a name="regrouper-et-extraire"></a>
### Regrouper et extraire (`groupBy`, `pluck`, `flatMap`)

- **`pluck()`** extrait une colonne (ou une clé imbriquée via la notation par points) de chaque élément, avec éventuellement une seconde colonne comme clé :

```php
// ['Alice', 'Bob', 'Charlie', 'Diane']
$customers = $orders->pluck('customer');

// [1 => 120.0, 2 => 45.5, 3 => 89.9, 4 => 30.0]
$totalsById = $orders->pluck('total', 'id');
```

- **`groupBy()`** regroupe les éléments selon une clé ou une closure :

```php
$byStatus = $orders->groupBy('status');
/*
[
    'paid'    => Collection([...]),
    'pending' => Collection([...]),
    'refund'  => Collection([...]),
]
*/
```

- **`flatMap()`** applique une transformation puis aplatit d'un niveau le résultat :

```php
$users = collect([
    ['name' => 'Alice', 'roles' => ['admin', 'editor']],
    ['name' => 'Bob',   'roles' => ['editor', 'author']],
]);

// Collection(['admin', 'editor', 'author'])
$uniqueRoles = $users
    ->flatMap(fn (array $user) => $user['roles'])
    ->unique()
    ->values();
```

<a name="agreger-et-passer-en-pipeline"></a>
### Agréger et passer dans un pipeline (`reduce`, `pipe`)

- **`reduce()`** réduit la collection à une valeur unique en propageant un accumulateur :

```php
$paidRevenue = $orders
    ->filter(fn (array $order) => $order['status'] === 'paid')
    ->reduce(fn (float $carry, array $order) => $carry + $order['total'], 0.0);
// 209.90
```

- **`pipe()`** transmet l'intégralité de la collection à une closure et retourne le résultat de cette closure, ce qui permet d'enchaîner proprement des calculs globaux sans rompre la lecture du pipeline :

```php
$report = $orders
    ->filter(fn (array $order) => $order['status'] === 'paid')
    ->pipe(fn (Collection $paid) => [
        'count'   => $paid->count(),
        'total'   => $paid->sum('total'),
        'average' => round($paid->avg('total'), 2),
    ]);
```

> **Note**  
> Contrairement aux méthodes immuables (`map`, `filter`, `reject`, `pluck`, `groupBy`, `flatMap`), certaines méthodes mutent directement l'instance courante : `push()`, `prepend()`, `put()`, `forget()`, `pop()`, `shift()`, `pull()`, `transform()`, `add()` et `unshift()`.

<a name="collections-paresseuses"></a>
## Collections paresseuses (`LazyCollection`)

Lorsque vous devez manipuler des jeux de données très volumineux (fichiers CSV ou journaux de plusieurs centaines de mégaoctets, flux réseau, milliers d'enregistrements SQL), charger l'ensemble en mémoire dans une `Collection` classique peut saturer la limite mémoire PHP (`memory_limit`).

La classe `BlitzPHP\Utilities\Iterable\LazyCollection` implémente le même contrat `BlitzPHP\Contracts\Support\Enumerable`, mais s'appuie sur des **générateurs PHP** (`Generator`) afin d'évaluer chaque élément à la volée, un par un.

<a name="creer-une-lazy-collection"></a>
### Création d'une `LazyCollection`

Passez une fonction de rappel retournant un générateur (`yield`) à `LazyCollection::make()` ou au constructeur :

```php
use BlitzPHP\Utilities\Iterable\LazyCollection;

$lines = LazyCollection::make(function () {
    $handle = fopen(storage_path('logs/app.log'), 'rb');

    try {
        while (($line = fgets($handle)) !== false) {
            yield trim($line);
        }
    } finally {
        fclose($handle);
    }
});

// Seules les 50 premières lignes contenant "ERROR" sont lues en mémoire
$errors = $lines
    ->filter(fn (string $line) => str_contains($line, 'ERROR'))
    ->take(50)
    ->collect(); // Convertit le résultat final en Collection classique
```

> **Attention**  
> Ne passez **jamais** directement un objet `Generator` déjà instancié à `new LazyCollection(...)` (cela lèverait une `InvalidArgumentException`). Passez toujours une `Closure` qui produit le générateur afin que `LazyCollection` puisse recréer l'itérateur si nécessaire.

Vous pouvez également convertir une collection classique en collection paresseuse avec `->lazy()`, ou matérialiser une `LazyCollection` en `Collection` standard avec `->collect()` (ou en tableau PHP avec `->all()`) :

```php
$lazy = collect([1, 2, 3, 4])->lazy();

// Génère une plage de 1 à 1 000 000 sans allouer de tableau en mémoire
$sum = LazyCollection::range(1, 1_000_000)
    ->filter(fn (int $n) => $n % 2 === 0)
    ->sum();
```

<a name="methodes-specifiques-a-lazycollection"></a>
### Méthodes utiles de `LazyCollection`

En plus des méthodes communes de `Enumerable` (`map`, `filter`, `reject`, `take`, `takeUntil`, `takeWhile`, `chunk`, `each`, `unique`, etc.), `LazyCollection` propose des méthodes pensées pour le streaming et les gros volumes :

- **`remember()`** : met en cache les éléments déjà énumérés si la collection doit être parcourue plusieurs fois.
- **`eager()`** : charge immédiatement tous les éléments dans une nouvelle `LazyCollection` adossée à un tableau.
- **`tapEach(callable $callback)`** : exécute un effet de bord (ex. journalisation, suivi de progression) au fur et à mesure que chaque élément traverse le générateur.
- **`takeUntilTimeout(DateTimeInterface $timeout, ?callable $callback = null)`** : arrête l'itération dès qu'une échéance temporelle est atteinte (pratique pour les workers ou tâches bornées dans le temps).
- **`throttle(float $seconds)`** : limite le débit d'émission à au plus un élément toutes les `$seconds` secondes.
- **`withHeartbeat(DateInterval|int $interval, callable $callback)`** : exécute un callback périodiquement pendant l'itération de longs flux.

```php
// Traitement par lots de 500 lignes CSV sans pic mémoire
LazyCollection::make(function () {
    $file = fopen(storage_path('imports/products.csv'), 'rb');
    fgetcsv($file); // Ignorer l'en-tête

    while (($row = fgetcsv($file)) !== false) {
        yield $row;
    }

    fclose($file);
})
    ->map(fn (array $row) => ['sku' => $row[0], 'price' => (float) $row[1]])
    ->chunk(500)
    ->each(function (LazyCollection $chunk) {
        db()->table('products')->insertBatch($chunk->all());
    });
```

> **Note**  
> Certaines opérations nécessitant de connaître l'ensemble des éléments (comme `sort()`, `sortBy()`, `groupBy()`, `diff()`, `intersect()`) utilisent `passthru()` en interne : elles appellent `$this->collect()` pour matérialiser les données avant d'appliquer l'opération.

<a name="higher-order-messages"></a>
## Messages d'ordre supérieur (*Higher Order Messages*)

Les collections BlitzPHP prennent en charge les **Higher Order Messages** : au lieu d'écrire une closure courte pour accéder à une propriété ou appeler une méthode sur chaque élément de la collection, vous pouvez chaîner directement le nom de cette propriété ou méthode après certaines méthodes de collection.

```php
// Sans Higher Order Message
$users->each(fn ($user) => $user->activate());
$names = $users->map(fn ($user) => $user->fullName());
$total = $orders->sum(fn ($order) => $order->amount);

// Avec Higher Order Message
$users->each->activate();
$names = $users->map->fullName();
$total = $orders->sum->amount;

// Chaînage combiné
$activeEmails = $users->filter->isActive()->map->email;
```

Voici la liste complète des méthodes prenant en charge les messages d'ordre supérieur (définie dans `BlitzPHP\Traits\EnumeratesValues`) :

- `average`, `avg`
- `contains`, `doesntContain`
- `each`
- `every`
- `filter`, `reject`
- `first`
- `flatMap`, `map`
- `groupBy`, `keyBy`
- `max`, `min`, `sum`
- `partition`
- `skipUntil`, `skipWhile`
- `some`
- `sortBy`, `sortByDesc`
- `takeUntil`, `takeWhile`
- `unique`
- `unless`, `until`, `when`

<a name="etendre-les-collections-avec-des-macros"></a>
## Étendre les collections avec `Collection::macro()`

Les classes `Collection` et `LazyCollection` utilisent le trait `BlitzPHP\Traits\Macroable`. Vous pouvez donc y enregistrer vos propres méthodes personnalisées via `Collection::macro()` (par exemple au démarrage de votre application) :

```php
use BlitzPHP\Utilities\Iterable\Collection;
use BlitzPHP\Utilities\String\Text;

Collection::macro('toUpper', function () {
    return $this->map(fn (string $value) => Text::upper($value));
});

$result = collect(['blitz', 'php'])->toUpper();
// Collection(['BLITZ', 'PHP'])
```

Pour regrouper plusieurs macros dans une classe dédiée, vous pouvez également utiliser `Collection::mixin(new MaClasseDeMacros())`.

<a name="usages-concrets-dans-blitzphp"></a>
## Usages concrets dans BlitzPHP

Les collections sont présentes à travers l'ensemble des composants du framework.

<a name="query-builder"></a>
### Résultats du Query Builder (`collect()`, `lazy()`)

Le Query Builder (`BlitzPHP\Database\Builder\BaseBuilder`) expose la méthode `collect()` pour récupérer directement les résultats sous forme de `Collection` au lieu d'un simple tableau, ainsi que `lazy()` et `lazyById()` (via le trait `BuildsQueries`) pour parcourir de grandes tables en `LazyCollection` :

```php
// Récupérer une Collection d'objets (PDO::FETCH_OBJ par défaut)
$users = db()->table('users')
    ->where('active', 1)
    ->orderBy('created_at', 'desc')
    ->collect();

$emails = $users->pluck('email');

// Spécifier un format de retour (ex. tableau associatif)
$rows = db()->table('users')->collect(PDO::FETCH_ASSOC);

// Parcourir des millions de lignes sans saturer la mémoire (LazyCollection)
db()->table('logs')
    ->where('level', 'error')
    ->lazyById(1000)
    ->each(function (object $log) {
        // Traitement ligne par ligne
    });
```

Pour en savoir plus, consultez la documentation du [Query Builder](/docs/{version}/query-builder).

<a name="wolke-orm"></a>
### Wolke ORM

Lorsque vous exécutez des requêtes avec l'ORM Wolke (`get()`, `all()`, `findMany()` ou relations multiples), vous recevez une instance de `BlitzPHP\Wolke\Collection`, qui étend `BlitzPHP\Utilities\Iterable\Collection` et ajoute des méthodes dédiées aux entités (`find()`, `modelKeys()`, `loadMissing()`, `fresh()`, `toQuery()`, etc.). La méthode `cursor()` sur un builder Wolke retourne quant à elle une `LazyCollection` d'entités.

Consultez la documentation dédiée [Wolke - Collections](/docs/{version}/wolke-collections) pour tous les détails.

<a name="donnees-validees"></a>
### Données validées (`ValidatedInput::collect()`)

Lorsqu'une requête ou un validateur réussit, `$validator->safe()` (tout comme `$this->request->validate(...)`) retourne une instance de `Dimtrovich\Validation\ValidatedInput`. Appelez `collect()` pour manipuler les données validées avec l'API des collections :

```php
$validated = $this->request->validate([
    'items'         => 'required|array',
    'items.*.name'  => 'required|string',
    'items.*.price' => 'required|numeric|min:0',
]);

$total = $validated->collect('items')->sum('price');
```

Consultez la documentation sur la [Validation des données](/docs/{version}/validation) pour plus d'informations.

<a name="client-http"></a>
### Réponses du Client HTTP (`Response::collect()`)

Avec le package officiel `blitz-php/http-client`, la méthode `collect(?string $key = null)` de `BlitzPHP\HttpClient\Response` décode automatiquement le corps JSON de la réponse et l'enveloppe dans une `Collection` (avec prise en charge de la notation par points pour extraire un sous-ensemble) :

```php
use BlitzPHP\Facades\Http;

$response = Http::get('https://api.example.com/users');

// Transforme le tableau JSON complet en Collection
$users = $response->collect();

// Ou cible une clé imbriquée (ex: response.data.items)
$activeNames = $response->collect('data.items')
    ->filter(fn (array $item) => $item['active'] === true)
    ->pluck('name');
```

Consultez la documentation du [Client HTTP](/docs/{version}/client-http) pour découvrir toutes les méthodes disponibles sur les réponses HTTP.
