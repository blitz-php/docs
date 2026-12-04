---
title: Query Builder
---

<a name="introduction"></a>
## Introduction

Le **Query Builder** de BlitzPHP (`BlitzPHP\Database\Builder\BaseBuilder`) offre une interface fluide et expressive pour construire et exécuter la quasi-totalité des opérations de base de données (sélections, jointures, conditions complexes, regroupements, agrégats, insertions, mises à jour, suppressions, verrouillages, traitement par lots).

Il compile automatiquement les requêtes selon le pilote actif (**MySQL**, **PostgreSQL** ou **SQLite**) et utilise des requêtes préparées PDO via `BlitzPHP\Database\Builder\BindingCollection`, vous protégeant contre les injections SQL.

<a name="obtenir-une-instance-du-query-builder"></a>
### Obtenir une instance du Query Builder

La manière recommandée consiste à appeler la méthode `table()` sur une instance de connexion (via `db()`, `service('database')` ou la façade `Db`). Cela crée à chaque appel une nouvelle instance non partagée de `BaseBuilder` :

```php
use BlitzPHP\Facades\Db;

// Via le helper db()
$users = db()->table('users')->where('active', 1)->collect();

// Via la façade Db
$posts = Db::table('posts')->orderBy('created_at', 'DESC')->result();

// Créer un builder vide sans clause FROM initiale
$query = db()->newQuery();
```

Vous pouvez également utiliser la [façade](/docs/{version}/facades) `BlitzPHP\Facades\Builder` (ou `service('builder')`) :

```php
use BlitzPHP\Facades\Builder;

$users = Builder::table('users')->where('role', 'admin')->collect();
```

> **Note**  
> L'architecture de `BaseBuilder` s'appuie sur plusieurs traits spécialisés : `CoreMethods` (clauses SQL de base), `DataMethods` (agrégats, expressions brutes, extraction de valeurs), `AdvancedMethods` (requêtes de dates, JSON et `UNION`), `BuildsQueries` (traitement par lots, curseurs paresseux, `when`/`unless`, `tap`/`pipe`, `sole`) et `ProxyMethods` (alias de méthodes et macros via `Macroable`).

<a name="index-des-methodes"></a>
### Index des méthodes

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

[afterQuery](#method-afterquery)
[aggregate](#method-aggregate)
[all](#method-result)
[avg](#method-avg)
[beforeQuery](#method-beforequery)
[bulkInsert](#method-bulkinsert)
[bulkInsertIgnore](#method-bulkinsertignore)
[bulkUpdate](#method-bulkupdate)
[chunk](#method-chunk)
[chunkById](#method-chunkbyid)
[chunkByIdDesc](#method-chunkbyiddesc)
[chunkMap](#method-chunkmap)
[clearBindings](#method-clearbindings)
[clone](#method-clone)
[collect](#method-collect)
[count](#method-count)
[countAllResults](#method-countallresults)
[countDistinct](#method-countdistinct)
[crossJoin](#method-crossjoin)
[dd](#method-dd)
[decrement](#method-decrement)
[decrementEach](#method-decrementeach)
[delete](#method-delete)
[distinct](#method-distinct)
[distinctOn](#method-distincton)
[doesntExist](#method-doesntexist)
[dump](#method-dump)
[each](#method-each)
[eachById](#method-eachbyid)
[execute](#method-execute)
[exists](#method-exists)
[explain](#method-explain)
[first](#method-first)
[firstOrCreate](#method-firstorcreate)
[firstOrNew](#method-firstornew)
[forPage](#method-forpage)
[forPageAfterId](#method-forpageafterid)
[forPageBeforeId](#method-forpagebeforeid)
[from](#method-from)
[fromSubquery](#method-fromsubquery)
[fullJoin](#method-fulljoin)
[get](#method-collect)
[getBindings](#method-getbindings)
[groupBy](#method-groupby)
[groupByRaw](#method-groupbyraw)
[groupBySub](#method-groupbysub)
[having](#method-having)
[havingBetween](#method-havingbetween)
[havingExists](#method-havingexists)
[havingIn](#method-havingin)
[havingLike](#method-havinglike)
[havingNull](#method-havingnull)
[havingRaw](#method-havingraw)
[increment](#method-increment)
[incrementEach](#method-incrementeach)
[innerJoin](#method-innerjoin)
[insert](#method-insert)
[insertAndGet](#method-insertandget)
[insertGetId](#method-insertgetid)
[insertIgnore](#method-insertignore)
[insertOrIgnore](#method-insertorignore)
[insertUsing](#method-insertusing)
[into](#method-into)
[join](#method-join)
[joinComplex](#method-joincomplex)
[joinLateral](#method-joinlateral)
[joinRaw](#method-joinraw)
[joinSub](#method-joinsub)
[joinWhere](#method-joinwhere)
[latest](#method-latest)
[lazy](#method-lazy)
[lazyById](#method-lazybyid)
[lazyByIdDesc](#method-lazybyiddesc)
[leftJoin](#method-leftjoin)
[leftOuterJoin](#method-leftouterjoin)
[limit](#method-limit)
[lockForUpdate](#method-lockforupdate)
[lockNowait](#method-locknowait)
[macro](#method-macro)
[max](#method-max)
[min](#method-min)
[offset](#method-offset)
[oldest](#method-oldest)
[one](#method-first)
[orderBy](#method-orderby)
[orderByMultiple](#method-orderbymultiple)
[orderByNulls](#method-orderbynulls)
[orderByRaw](#method-orderbyraw)
[orderBySub](#method-orderbysub)
[orHaving](#method-orhaving)
[orWhere](#method-orwhere)
[orWhereColumn](#method-orwherecolumn)
[orWhereDate](#method-orwheredate)
[orWhereExists](#method-orwhereexists)
[orWhereIn](#method-orwherein)
[orWhereJsonContains](#method-orwherejsoncontains)
[orWhereLike](#method-orwherelike)
[orWhereLikeAny](#method-orwherelikeany)
[orWhereNot](#method-orwherenot)
[orWhereNull](#method-orwherenull)
[orWhereRaw](#method-orwhereraw)
[pending](#method-pending)
[pipe](#method-pipe)
[pluck](#method-pluck)
[rand](#method-rand)
[reorder](#method-reorder)
[replace](#method-replace)
[reset](#method-reset)
[result](#method-result)
[rightJoin](#method-rightjoin)
[rightOuterJoin](#method-rightouterjoin)
[row](#method-row)
[select](#method-select)
[selectAs](#method-selectas)
[selectExpr](#method-selectexpr)
[selectRaw](#method-selectraw)
[selectSubquery](#method-selectsubquery)
[set](#method-set)
[sharedLock](#method-sharedlock)
[skip](#method-offset)
[skipLocked](#method-skiplocked)
[sole](#method-sole)
[sql](#method-sql)
[sum](#method-sum)
[table](#method-table)
[take](#method-limit)
[tap](#method-tap)
[testMode](#method-testmode)
[toRawSql](#method-torawsql)
[toSql](#method-tosql)
[truncate](#method-truncate)
[union](#method-union)
[unionAll](#method-unionall)
[unless](#method-unless)
[update](#method-update)
[updateOrInsert](#method-updateorinsert)
[upsert](#method-upsert)
[value](#method-value)
[values](#method-values)
[valuesChunked](#method-valueschunked)
[when](#method-when)
[where](#method-where)
[whereAll](#method-whereall)
[whereAny](#method-whereany)
[whereBetween](#method-wherebetween)
[whereBetweenColumns](#method-wherebetweencolumns)
[whereColumn](#method-wherecolumn)
[whereDate](#method-wheredate)
[whereDay](#method-whereday)
[whereDayOfWeek](#method-wheredayofweek)
[whereExists](#method-whereexists)
[whereFuture](#method-wherefuture)
[whereIn](#method-wherein)
[whereInSub](#method-whereinsub)
[whereJsonContains](#method-wherejsoncontains)
[whereJsonContainsKey](#method-wherejsoncontainskey)
[whereJsonLength](#method-wherejsonlength)
[whereJsonSearch](#method-wherejsonsearch)
[whereLike](#method-wherelike)
[whereLikeAny](#method-wherelikeany)
[whereMonth](#method-wheremonth)
[whereNone](#method-wherenone)
[whereNot](#method-wherenot)
[whereNotBetween](#method-wherenotbetween)
[whereNotColumn](#method-wherenotcolumn)
[whereNotExists](#method-wherenotexists)
[whereNotIn](#method-wherenotin)
[whereNotLike](#method-wherenotlike)
[whereNotNull](#method-wherenotnull)
[whereNull](#method-wherenull)
[wherePast](#method-wherepast)
[whereQuarter](#method-wherequarter)
[whereRaw](#method-whereraw)
[whereTime](#method-wheretime)
[whereToday](#method-wheretoday)
[whereValueBetween](#method-wherevaluebetween)
[whereWeek](#method-whereweek)
[whereYear](#method-whereyear)

</div>

<a name="selection-des-colonnes-et-sources"></a>
## Sélection des colonnes et sources

<a name="method-table"></a>
<a name="method-from"></a>
<a name="method-into"></a>
#### `table()`, `from()` et `into()`

- `table($from)` : définit la table principale de la requête en remplaçant les tables précédemment définies (`from($from, true)`). Accepte un nom de table (avec alias optionnel `'users u'` ou `'users AS u'`), une liste séparée par des virgules ou un tableau.
- `from($from, bool $overwrite = false)` : ajoute une ou plusieurs tables à la clause `FROM` (ou les remplace si `$overwrite === true`). Passer `null` réinitialise `FROM`.
- `into(string $table)` : alias sémantique de `table()` pour les insertions.

```php
$users = db()->table('users u')->select('u.id, u.name')->result();

// Plusieurs tables dans FROM
$rows = db()->newQuery()->from(['users u', 'profiles p'])->result();
```

<a name="method-fromsubquery"></a>
#### `fromSubquery()`

Permet d'utiliser le résultat d'une sous-requête comme source `FROM` :

```php
$posts = db()->newQuery()->fromSubquery(function ($query) {
    $query->table('posts')->select('user_id, COUNT(*) AS total')->groupBy('user_id');
}, 'post_stats')
    ->where('post_stats.total', '>', 5)
    ->result();
```

<a name="method-select"></a>
<a name="method-selectas"></a>
#### `select()` et `selectAs()`

Par défaut, si `select()` n'est pas appelée, toutes les colonnes (`*`) sont sélectionnées. Vous pouvez passer une chaîne (colonnes séparées par des virgules), un tableau ou une `Expression` :

```php
// Chaîne ou tableau
db()->table('users')->select('id, name, email')->result();
db()->table('users')->select(['id', 'name', 'email'])->result();

// Alias via tableau associatif ['colonne' => 'alias']
db()->table('users')->select(['name' => 'username', 'email' => 'user_email'])->result();

// Alias explicite via selectAs($column, string $alias)
db()->table('users')->selectAs('COUNT(id)', 'total_users')->first();
```

L'alias `addSelect()` redirige vers `select()` et ajoute des colonnes à la sélection existante.

<a name="method-selectraw"></a>
<a name="method-selectexpr"></a>
<a name="method-selectsubquery"></a>
#### `selectRaw()`, `selectExpr()` et `selectSubquery()`

- `selectRaw(Expression|string $expression, array $bindings = [])` : ajoute une expression SQL brute dans `SELECT` avec d'éventuels paramètres liés.
- `selectExpr(string $expression, string $alias, array $bindings = [])` : ajoute une expression SQL et ses bindings à la sélection.
- `selectSubquery(BuilderInterface $subquery, string $as)` (alias `selectSub`) : ajoute une sous-requête nommée dans la clause `SELECT`.

```php
$users = db()->table('users')
    ->select('id, name')
    ->selectRaw('price * ? AS price_with_tax', [1.2])
    ->selectSubquery(
        db()->table('orders')->select('COUNT(*)')->whereColumn('orders.user_id', 'users.id'),
        'orders_count'
    )
    ->result();
```

<a name="method-distinct"></a>
<a name="method-distincton"></a>
#### `distinct()` et `distinctOn()`

```php
// SELECT DISTINCT
$roles = db()->table('users')->select('role')->distinct()->result();

// SELECT DISTINCT ON (...) (PostgreSQL uniquement)
$latestLogs = db()->table('logs')
    ->distinctOn(['user_id'])
    ->orderBy('user_id')
    ->orderBy('created_at', 'DESC')
    ->result();
```

<a name="recuperation-des-resultats"></a>
## Récupération des résultats

<a name="method-execute"></a>
#### `execute()`

Exécute la requête compilée, déclenche les callbacks `beforeQuery` / `afterQuery`, réinitialise le builder et retourne l'objet `BlitzPHP\Database\Query\Result` :

```php
$result = db()->table('users')->where('active', 1)->execute();
```

<a name="method-result"></a>
<a name="method-collect"></a>
#### `result()` et `collect()`

- `result(int|string $type = PDO::FETCH_OBJ): array` (alias `all()`) : exécute la requête et retourne tous les résultats sous forme de tableau (`stdClass[]` par défaut, ou `'array'` / `PDO::FETCH_ASSOC`, ou nom de classe).
- `collect(int|string $type = PDO::FETCH_OBJ): Collection` (alias `get()`) : retourne tous les résultats encapsulés dans une [Collection](/docs/{version}/collection) (`BlitzPHP\Utilities\Iterable\Collection`).

```php
$usersArray = db()->table('users')->result('array');
$usersCol   = db()->table('users')->where('active', 1)->collect();
```

<a name="method-first"></a>
<a name="method-row"></a>
<a name="method-sole"></a>
#### `first()`, `row()` et `sole()`

- `first(int|string $type = PDO::FETCH_OBJ): mixed` (alias `one()`) : ajoute `LIMIT 1` et retourne la première ligne (ou `null`).
- `row(int $index, int|string $type = PDO::FETCH_OBJ): mixed` : retourne la ligne à l'index `$index` (0-indexé) ou `null`.
- `sole(array|string $columns = ['*'])` : exige exactement **un** résultat correspondant. Lève `RecordsNotFoundException` si aucun enregistrement n'est trouvé, ou `MultipleRecordsFoundException` s'il y en a plus d'un.

```php
$user = db()->table('users')->where('email', 'alice@example.com')->first();
$onlyAdmin = db()->table('users')->where('role', 'superadmin')->sole();
```

<a name="method-value"></a>
<a name="method-values"></a>
<a name="method-valueschunked"></a>
<a name="method-pluck"></a>
#### `value()`, `values()`, `valuesChunked()` et `pluck()`

Ces méthodes permettent d'extraire directement une ou plusieurs colonnes sans manipuler les objets complets :

```php
// Valeur unique de la première ligne
$email = db()->table('users')->where('id', 1)->value('email');

// Plusieurs valeurs de la première ligne sous forme de tableau associatif
$info = db()->table('users')->where('id', 1)->value(['name', 'email']);

// Liste des valeurs d'une colonne sur toutes les lignes
$names = db()->table('users')->orderBy('name')->values('name');
// ['Alice', 'Bob', ...]

// Liste de tableaux associatifs pour plusieurs colonnes
$pairs = db()->table('users')->values(['id', 'name']);

// Générateur paginé par lots (économise la mémoire)
foreach (db()->table('users')->orderBy('id')->valuesChunked('email', 500) as $email) {
    // ...
}

// Pluck : tableau simple ou indexé par une seconde colonne
$emailsById = db()->table('users')->pluck('email', 'id');
// [1 => 'alice@example.com', 2 => 'bob@example.com']
```

<a name="method-exists"></a>
<a name="method-doesntexist"></a>
#### `exists()` et `doesntExist()`

Vérifient efficacement l'existence d'au moins un enregistrement correspondant (`SELECT 1 ... LIMIT 1`) :

```php
if (db()->table('orders')->where('status', 'pending')->exists()) {
    // Au moins une commande en attente
}

if (db()->table('users')->where('email', $email)->doesntExist()) {
    // Adresse disponible
}
```

<a name="traitement-par-lots-et-curseurs-paresseux"></a>
## Traitement par lots et curseurs paresseux

Pour traiter des milliers ou millions de lignes sans saturer la mémoire PHP, `BuildsQueries` propose des méthodes par lots (*chunk*) et des collections paresseuses (`LazyCollection`).

<a name="method-chunk"></a>
<a name="method-chunkmap"></a>
<a name="method-each"></a>
#### `chunk()`, `chunkMap()` et `each()`

> **Attention**  
> `chunk()`, `each()` et `lazy()` exigent qu'une clause `orderBy()` soit définie sur la requête ; dans le cas contraire, une `RuntimeException` est levée.

```php
// Traitement par lots de 200 lignes
db()->table('users')->orderBy('id')->chunk(200, function ($users, int $page) {
    foreach ($users as $user) {
        // ...
    }

    // Retourner false interrompt le traitement
    if ($page >= 5) {
        return false;
    }
});

// Transformer chaque élément sur l'ensemble des lots
$names = db()->table('users')->orderBy('id')->chunkMap(fn ($user) => strtoupper($user->name), 500);

// Itérer directement sur chaque ligne par lots
db()->table('users')->orderBy('id')->each(function ($user, int $index) {
    // ...
}, 500);
```

<a name="method-chunkbyid"></a>
<a name="method-chunkbyiddesc"></a>
<a name="method-eachbyid"></a>
#### `chunkById()`, `chunkByIdDesc()`, `orderedChunkById()` et `eachById()`

Si vous modifiez les lignes pendant l'itération (ou sur de très grandes tables), préférez `chunkById()` qui pagine via la clé primaire plutôt qu'avec `OFFSET` :

```php
db()->table('users')
    ->where('active', 0)
    ->chunkById(100, function ($users, int $page) {
        foreach ($users as $user) {
            db()->table('users')->where('id', $user->id)->update(['archived' => 1]);
        }
    }, column: 'id');

// En ordre décroissant
db()->table('logs')->chunkByIdDesc(100, function ($logs) {
    // ...
});

// Élément par élément via ID
db()->table('users')->eachById(function ($user) {
    // ...
}, count: 500, column: 'id');
```

<a name="method-lazy"></a>
<a name="method-lazybyid"></a>
<a name="method-lazybyiddesc"></a>
#### `lazy()`, `lazyById()`, `lazyByIdDesc()` et `orderedLazyById()`

Retournent une `BlitzPHP\Utilities\Iterable\LazyCollection` basée sur un générateur PHP :

```php
foreach (db()->table('users')->orderBy('id')->lazy(500) as $user) {
    // Chargement à la demande par blocs de 500
}

// Ou basé sur l'ID (recommandé pour les très grandes tables)
$stream = db()->table('events')->lazyById(1000, column: 'id');
$desc   = db()->table('events')->lazyByIdDesc(1000, column: 'id');
```

<a name="jointures"></a>
## Jointures (`JOIN`)

<a name="jointures-simples"></a>
### Jointures simples

`BaseBuilder` supporte les jointures `INNER`, `LEFT`, `LEFT OUTER`, `RIGHT`, `RIGHT OUTER`, `FULL OUTER` et `CROSS` :

```php
// Jointure interne standard : join($table, $first, $operator = null, $second = null, $type = 'INNER')
$posts = db()->table('posts')
    ->select('posts.*, users.name AS author_name')
    ->join('users', 'users.id', '=', 'posts.user_id')
    ->result();

// Raccourcis par type de jointure
db()->table('users')->innerJoin('profiles', 'profiles.user_id', '=', 'users.id');
db()->table('users')->leftJoin('orders', 'orders.user_id', '=', 'users.id');
db()->table('users')->leftOuterJoin('orders', 'orders.user_id', '=', 'users.id');
db()->table('users')->rightJoin('orders', 'orders.user_id', '=', 'users.id');
db()->table('users')->rightOuterJoin('orders', 'orders.user_id', '=', 'users.id');
db()->table('users')->fullJoin('profiles', 'profiles.user_id', '=', 'users.id');
db()->table('sizes')->crossJoin('colors');
```

<a name="method-join"></a>
<a name="method-innerjoin"></a>
<a name="method-leftjoin"></a>
<a name="method-leftouterjoin"></a>
<a name="method-rightjoin"></a>
<a name="method-rightouterjoin"></a>
<a name="method-fulljoin"></a>
<a name="method-crossjoin"></a>
<a name="jointures-complexes-avec-joinclause"></a>
### Jointures complexes avec `JoinClause`

Passez une closure en deuxième argument de `join()` (ou utilisez `joinComplex()`) pour recevoir une instance de `BlitzPHP\Database\Builder\JoinClause` et combiner des conditions `on()`, `orOn()`, `where()`, `orWhere()`, `whereIn()`, `whereNotIn()`, `whereNull()`, `whereNotNull()` et des groupes imbriqués :

```php
use BlitzPHP\Database\Builder\JoinClause;

$users = db()->table('users')
    ->leftJoin('orders', function (JoinClause $join) {
        $join->on('orders.user_id', '=', 'users.id')
             ->where('orders.status', '=', 'paid')
             ->whereNotNull('orders.shipped_at');
    })
    ->result();
```

<a name="method-joincomplex"></a>
<a name="method-joinwhere"></a>
<a name="method-joinsub"></a>
<a name="method-joinlateral"></a>
<a name="method-joinraw"></a>
### Jointures avancées : `joinSub()`, `joinLateral()`, `joinWhere()` et `joinRaw()`

```php
// Jointure avec une sous-requête
$latestPosts = db()->table('posts')
    ->select('user_id, MAX(created_at) AS last_post_at')
    ->groupBy('user_id');

$users = db()->table('users')
    ->joinSub($latestPosts, 'latest_posts', function (JoinClause $join) {
        $join->on('users.id', '=', 'latest_posts.user_id');
    })
    ->result();

// Jointure LATERAL (PostgreSQL / MySQL 8+)
$users = db()->table('users')
    ->joinLateral(function ($query) {
        $query->table('orders')->whereColumn('orders.user_id', 'users.id')->limit(1);
    }, 'last_order', function (JoinClause $join) {
        $join->on('last_order.user_id', '=', 'users.id');
    }, 'LEFT')
    ->result();

// Jointure brute avec bindings
db()->table('users')->joinRaw('profiles p', 'p.user_id = users.id AND p.type = ?', ['public'], 'LEFT');
```

<a name="clauses-where"></a>
## Clauses `WHERE`

<a name="method-where"></a>
<a name="method-orwhere"></a>
<a name="method-wherenot"></a>
<a name="method-orwherenot"></a>
### Conditions basiques et opérateurs

La méthode `where($column, $operator = null, $value = null, string $boolean = 'and')` accepte plusieurs signatures :

```php
// Égalité implicite (2 arguments)
db()->table('users')->where('status', 'active');

// Opérateur explicite (3 arguments)
db()->table('users')->where('age', '>=', 18);

// Chaîne avec opérateur intégré
db()->table('users')->where('age >= 18');

// Opérateur personnalisé BlitzPHP : % (LIKE), !% (NOT LIKE), @ (IN), !@ (NOT IN)
db()->table('users')->where('name', '%', 'dupont');
db()->table('users')->where('role', '@', ['admin', 'editor']);

// Tableau associatif de conditions (AND)
db()->table('users')->where([
    'active' => 1,
    'age'    => ['>=', 18],
]);

// Clause OR et négation (alias : notWhere, orNotWhere)
db()->table('users')
    ->where('role', 'admin')
    ->orWhere('role', 'moderator')
    ->whereNot('status', 'banned')
    ->orWhereNot('deleted', true);
```

> **Note**  
> Si vous passez `null` en valeur à `where('deleted_at', null)`, la clause est automatiquement compilée en `deleted_at IS NULL` (ou `IS NOT NULL` si l'opérateur est différent de `'='`).

<a name="groupes-logiques-et-sous-requetes"></a>
### Groupes logiques et `addNestedWhereQuery()`

Passez une closure à `where()` ou `orWhere()` pour entourer un ensemble de conditions de parenthèses :

```php
// SELECT * FROM users WHERE active = 1 AND (role = 'admin' OR score >= 100)
$users = db()->table('users')
    ->where('active', 1)
    ->where(function ($query) {
        $query->where('role', 'admin')
              ->orWhere('score', '>=', 100);
    })
    ->result();
```

Vous pouvez aussi imbriquer un builder existant avec `addNestedWhereQuery($subBuilder, string $boolean = 'and')`.

<a name="method-wherein"></a>
<a name="method-wherenotin"></a>
<a name="method-orwherein"></a>
<a name="method-whereinsub"></a>
### `whereIn()`, `whereNotIn()` et sous-requêtes

Alias disponibles via `ProxyMethods` : `in()`, `notIn()`, `orIn()`, `orNotIn()`.

```php
// Liste de valeurs
db()->table('users')->whereIn('id', [1, 2, 3]);
db()->table('users')->whereNotIn('role', ['guest', 'banned']);
db()->table('users')->where('active', 1)->orWhereIn('role', ['admin', 'staff']);
db()->table('users')->orWhereNotIn('status', ['archived']);

// Avec une sous-requête (closure) -> whereInSub()
$users = db()->table('users')
    ->whereIn('id', function ($query) {
        $query->table('orders')->select('user_id')->where('total', '>', 100);
    })
    ->result();
```

<a name="method-wherenull"></a>
<a name="method-wherenotnull"></a>
<a name="method-orwherenull"></a>
### `whereNull()` et `whereNotNull()`

Acceptent une colonne ou un tableau de colonnes :

```php
db()->table('users')->whereNull('deleted_at');
db()->table('users')->whereNotNull(['email_verified_at', 'activated_at']);
db()->table('users')->where('active', 1)->orWhereNull('banned_at');
db()->table('users')->orWhereNotNull('verified_at');
```

<a name="method-wherebetween"></a>
<a name="method-wherenotbetween"></a>
<a name="method-wherebetweencolumns"></a>
<a name="method-wherevaluebetween"></a>
### `whereBetween()`, `whereBetweenColumns()` et `whereValueBetween()`

Alias disponibles : `between()`, `notBetween()`, `orBetween()`, `orNotBetween()`.

```php
// Entre deux valeurs
db()->table('products')->whereBetween('price', 10, 100);
db()->table('products')->whereNotBetween('stock', 1, 5);
db()->table('products')->orWhereBetween('rating', 4, 5);

// Valeur d'une colonne comprise entre deux autres colonnes
db()->table('events')->whereBetweenColumns('current_date', ['starts_at', 'ends_at']);
db()->table('events')->whereNotBetweenColumns('current_date', ['starts_at', 'ends_at']);

// Valeur fixe comprise entre deux colonnes : WHERE ? BETWEEN min_price AND max_price
db()->table('tiers')->whereValueBetween(50, 'min_price', 'max_price');
```

<a name="method-wherelike"></a>
<a name="method-wherenotlike"></a>
<a name="method-orwherelike"></a>
<a name="method-wherelikeany"></a>
<a name="method-orwherelikeany"></a>
### `whereLike()` et `whereLikeAny()`

Alias disponibles : `like()`, `notLike()`, `orLike()`, `orNotLike()`, `likeAny()`, `notLikeAny()`, `orLikeAny()`, `orNotLikeAny()`.

Signature complète : `whereLike(string $column, string $value, string $boolean = 'and', bool $not = false, bool $caseSensitive = false, string $side = 'both')`.

- `$side` contrôle le placement des `%` : `'both'` (`%val%`, par défaut), `'before'` (`%val`), `'after'` (`val%`), ou toute autre chaîne (ex. `'none'`) pour conserver `$value` intact. Si `$value` contient déjà `%`, `$side` est déduit automatiquement.
- `$caseSensitive = true` utilise `ILIKE` / `NOT ILIKE` sous PostgreSQL et `LIKE BINARY` sous MySQL.

```php
db()->table('articles')->whereLike('title', 'BlitzPHP');
db()->table('articles')->whereLike('slug', 'guide-', side: 'after');
db()->table('articles')->whereNotLike('title', 'brouillon');

// Recherche sur plusieurs colonnes avec OR imbriqué :
// WHERE active = 1 AND (title LIKE '%php%' OR body LIKE '%php%')
db()->table('articles')
    ->where('active', 1)
    ->whereLikeAny(['title', 'body'], 'php');
```

<a name="method-wherecolumn"></a>
<a name="method-orwherecolumn"></a>
<a name="method-wherenotcolumn"></a>
### `whereColumn()` et `whereNotColumn()`

Compare deux colonnes entre elles (alias : `notWhereColumn()`, `orNotWhereColumn()`) :

```php
db()->table('orders')->whereColumn('updated_at', '>', 'created_at');
db()->table('orders')->whereColumn(['first_name' => 'last_name', 'shipped_at' => 'paid_at']);
db()->table('orders')->whereNotColumn('status', 'previous_status');
```

<a name="method-whereexists"></a>
<a name="method-wherenotexists"></a>
<a name="method-orwhereexists"></a>
### `whereExists()` et `whereNotExists()`

```php
$usersWithOrders = db()->table('users')
    ->whereExists(function ($query) {
        $query->table('orders')
              ->selectRaw('1')
              ->whereColumn('orders.user_id', 'users.id');
    })
    ->result();
```

<a name="method-whereany"></a>
<a name="method-whereall"></a>
<a name="method-wherenone"></a>
<a name="method-whereraw"></a>
<a name="method-orwhereraw"></a>
### `whereAny()`, `whereAll()`, `whereNone()` et `whereRaw()`

```php
// Comparaison avec une liste de valeurs (compilé en ANY / ALL ou simulé sous SQLite)
db()->table('products')->whereAny('price', '>', [100, 200]);
db()->table('products')->whereAll('price', '<', [500, 1000]);
db()->table('products')->whereNone('category_id', '=', [3, 4]);

// Clause WHERE brute avec bindings
db()->table('orders')
    ->whereRaw('price * quantity > ?', [500])
    ->orWhereRaw('vip = ?', [1]);
```

<a name="requetes-de-dates-et-json"></a>
## Requêtes de dates et JSON (`AdvancedMethods`)

<a name="method-wheredate"></a>
<a name="method-wheretime"></a>
<a name="method-whereday"></a>
<a name="method-wheremonth"></a>
<a name="method-whereyear"></a>
<a name="method-whereweek"></a>
<a name="method-wheredayofweek"></a>
<a name="method-wherequarter"></a>
<a name="method-orwheredate"></a>
<a name="method-wheretoday"></a>
<a name="method-wherepast"></a>
<a name="method-wherefuture"></a>
### Requêtes sur les dates et heures

Le trait `AdvancedMethods` fournit un jeu complet de helpers temporels (acceptant chaînes, timestamps ou objets `DateTimeInterface` / `Date`) :

- `whereDate()`, `whereNotDate()`, `orWhereDate()`, `orWhereNotDate()`
- `whereTime()`, `whereNotTime()`, `orWhereTime()`, `orWhereNotTime()`
- `whereDay()`, `whereNotDay()`, `orWhereDay()`, `orWhereNotDay()`
- `whereMonth()`, `whereNotMonth()`, `orWhereMonth()`, `orWhereNotMonth()`
- `whereYear()`, `whereNotYear()`, `orWhereYear()`, `orWhereNotYear()`
- `whereWeek()`, `whereDayOfWeek()`, `whereQuarter()`
- `wherePast()`, `whereFuture()`, `whereNowOrPast()`
- `whereToday()`, `whereNotToday()`, `orWhereToday()`, `orWhereNotToday()`
- `whereBeforeToday()`, `whereAfterToday()`, `whereTodayOrBefore()`, `whereTodayOrAfter()`

```php
db()->table('orders')->whereDate('created_at', '2026-05-01');
db()->table('orders')->whereYear('created_at', '>=', 2025);
db()->table('orders')->whereMonth('created_at', 12);
db()->table('invoices')->wherePast('due_at');
db()->table('appointments')->whereToday('scheduled_at');
```

<a name="method-wherejsoncontains"></a>
<a name="method-orwherejsoncontains"></a>
<a name="method-wherejsoncontainskey"></a>
<a name="method-wherejsonlength"></a>
<a name="method-wherejsonsearch"></a>
### Requêtes sur les colonnes JSON

Les méthodes JSON génèrent automatiquement la syntaxe adaptée au pilote (fonctions `JSON_*` sous MySQL, opérateurs `@>` / `?` / `jsonb_*` sous PostgreSQL, et fonctions `json_*` sous SQLite 3.38+) :

- `whereJsonContains()`, `whereJsonDoesntContain()`, `orWhereJsonContains()`, `orWhereJsonDoesntContain()`
- `whereJsonContainsKey()`, `whereJsonDoesntContainKey()`, `orWhereJsonContainsKey()`, `orWhereJsonDoesntContainKey()`
- `whereJsonLength()`, `orWhereJsonLength()`
- `whereJsonSearch()`

```php
db()->table('users')
    ->whereJsonContains('preferences', 'dark_mode')
    ->whereJsonContainsKey('preferences->notifications')
    ->whereJsonLength('tags', '>=', 2)
    ->result();
```

<a name="clauses-conditionnelles"></a>
## Clauses conditionnelles (`when()` & `unless()`)

<a name="method-when"></a>
<a name="method-unless"></a>
<a name="method-tap"></a>
<a name="method-pipe"></a>
Le trait `BuildsQueries` intègre `BlitzPHP\Traits\Conditionable`, ce qui vous permet d'appliquer des clauses uniquement si une condition est vraie (`when`) ou fausse (`unless`), sans casser le chaînage :

```php
$role   = $this->request->query('role');
$search = $this->request->query('q');

$users = db()->table('users')
    ->when($role, function ($query, $role) {
        $query->where('role', $role);
    }, function ($query) {
        // Callback optionnel exécuté si $role est vide/faux
        $query->where('role', 'member');
    })
    ->unless($search === null, function ($query) use ($search) {
        $query->whereLikeAny(['name', 'email'], $search);
    })
    ->collect();
```

Vous disposez également de :
- `tap(callable $callback): static` : exécute un callback avec le builder et retourne toujours `$this`.
- `pipe(callable $callback)` : exécute un callback avec le builder et retourne sa valeur de retour (ou `$this` si `null`/`void`).

<a name="regroupement-filtrage-et-tri"></a>
## Regroupement, filtrage, tri, pagination et unions

<a name="method-groupby"></a>
<a name="method-groupbyraw"></a>
<a name="method-groupbysub"></a>
### `GROUP BY`

```php
db()->table('orders')
    ->select('user_id, SUM(total) AS spent')
    ->groupBy('user_id') // alias : group()
    ->result();

// Plusieurs colonnes, expression brute ou sous-requête
db()->table('sales')->groupBy(['year', 'month']);
db()->table('sales')->groupByRaw('DATE(created_at)');
db()->table('sales')->groupBySub($subquery);

// Gestion des groupes déjà ajoutés
$builder->hasGroup();     // bool
$builder->getGroups();    // array
$builder->withoutGroup(); // supprime les GROUP BY
```

<a name="method-having"></a>
<a name="method-orhaving"></a>
<a name="method-havingin"></a>
<a name="method-havingbetween"></a>
<a name="method-havingnull"></a>
<a name="method-havinglike"></a>
<a name="method-havingexists"></a>
<a name="method-havingraw"></a>
### `HAVING`

La clause `HAVING` propose les mêmes variantes que `WHERE` : `having()`, `orHaving()`, `havingIn()`, `havingNotIn()`, `orHavingIn()`, `orHavingNotIn()`, `havingInSub()`, `havingBetween()`, `havingNotBetween()`, `orHavingBetween()`, `orHavingNotBetween()`, `havingNull()`, `havingNotNull()`, `orHavingNull()`, `orHavingNotNull()`, `havingLike()`, `havingNotLike()`, `orHavingLike()`, `orHavingNotLike()`, `havingExists()`, `havingNotExists()`, `orHavingExists()`, `orHavingNotExists()`, `havingRaw()`, `orHavingRaw()`.

```php
$topCustomers = db()->table('orders')
    ->select('user_id, SUM(total) AS total_spent')
    ->groupBy('user_id')
    ->having('total_spent', '>', 1000)
    ->result();
```

<a name="method-orderby"></a>
<a name="method-orderbymultiple"></a>
<a name="method-orderbysub"></a>
<a name="method-orderbynulls"></a>
<a name="method-orderbyraw"></a>
<a name="method-rand"></a>
<a name="method-reorder"></a>
<a name="method-latest"></a>
<a name="method-oldest"></a>
### `ORDER BY`

```php
db()->table('users')->orderBy('name', 'ASC'); // alias : order()
db()->table('users')->orderBy(['role' => 'ASC', 'created_at' => 'DESC']);
db()->table('users')->orderByMultiple(['last_name', 'first_name'], 'ASC');
db()->table('users')->orderByRaw('FIELD(status, "pending", "active", "closed")');
db()->table('users')->orderByNulls('deleted_at', 'ASC', 'LAST'); // PostgreSQL

// Tri aléatoire (graine entière optionnelle)
db()->table('questions')->rand(); // alias : sortRand(), inRandomOrder()

// Raccourcis temporels (par défaut sur 'created_at')
db()->table('posts')->latest();            // orderBy('created_at', 'DESC')
db()->table('posts')->oldest('updated_at'); // orderBy('updated_at', 'ASC')
db()->table('posts')->sortAsc('name');
db()->table('posts')->sortDesc('score');

// Réinitialiser / manipuler les tris
$builder->reorder('id', 'ASC'); // alias : reorderDesc()
$builder->orderByPrepend('priority', 'DESC');
$builder->orderByAppend('id', 'ASC');
$builder->withoutOrder();
```

<a name="method-limit"></a>
<a name="method-offset"></a>
<a name="method-forpage"></a>
<a name="method-forpagebeforeid"></a>
<a name="method-forpageafterid"></a>
### `LIMIT`, `OFFSET` et pagination simple

```php
// LIMIT et OFFSET (alias : take() et skip())
db()->table('posts')->limit(10, 20)->result();
db()->table('posts')->offset(20)->limit(10)->result();

// Pagination par numéro de page (page 2, 15 éléments par page)
db()->table('posts')->orderBy('id')->forPage(2, 15)->collect();

// Pagination par curseur d'ID
db()->table('posts')->forPageAfterId(perPage: 15, lastId: 120, column: 'id')->collect();
db()->table('posts')->forPageBeforeId(perPage: 15, lastId: 120, column: 'id')->collect();
```

<a name="method-union"></a>
<a name="method-unionall"></a>
### `UNION` et `UNION ALL`

```php
$archived = db()->table('archived_users')->select('id, name, email');

$allUsers = db()->table('users')
    ->select('id, name, email')
    ->union($archived) // ou ->unionAll($archived)
    ->result();
```

<a name="agregats"></a>
## Agrégats

`DataMethods` fournit les fonctions d'agrégation standards. Elles retournent un `int` (pour `count`, `countDistinct`, `countAllResults`) ou un `float` (pour `sum`, `avg`, `min`, `max`, `aggregate`), ou bien la chaîne SQL si `testMode()` est activé :

<a name="method-count"></a>
<a name="method-countdistinct"></a>
<a name="method-countallresults"></a>
<a name="method-sum"></a>
<a name="method-avg"></a>
<a name="method-min"></a>
<a name="method-max"></a>
<a name="method-aggregate"></a>
```php
$totalUsers   = db()->table('users')->where('active', 1)->count();
$uniqueEmails = db()->table('users')->countDistinct('email');
$allMatching  = db()->table('users')->limit(10)->orderBy('id')->countAllResults(); // ignore limit et orderBy

$totalRevenue = db()->table('orders')->where('status', 'paid')->sum('amount');
$avgAge       = db()->table('users')->avg('age');
$minPrice     = db()->table('products')->min('price');
$maxPrice     = db()->table('products')->max('price');
```

<a name="operations-d-ecriture"></a>
## Opérations d'écriture

<a name="method-set"></a>
<a name="method-insert"></a>
<a name="method-insertignore"></a>
<a name="method-insertgetid"></a>
<a name="method-insertandget"></a>
### Insertion simple : `set()`, `insert()`, `insertIgnore()`, `insertGetId()`, `insertAndGet()`

```php
// Insertion standard (retourne bool)
$ok = db()->table('users')->insert([
    'name'  => 'Alice',
    'email' => 'alice@example.com',
]);

// Insertion avec set() chaîné
db()->table('users')
    ->set('name', 'Bob')
    ->set('email', 'bob@example.com')
    ->insert();

// Insertion en ignorant les doublons (INSERT IGNORE / ON CONFLICT DO NOTHING / INSERT OR IGNORE)
db()->table('users')->insertIgnore([
    'email' => 'alice@example.com',
    'name'  => 'Alice',
]);

// Insérer et récupérer l'ID auto-incrémenté (?int)
$id = db()->table('users')->insertGetId([
    'name'  => 'Claire',
    'email' => 'claire@example.com',
]);

// Insérer et récupérer directement l'enregistrement complet (?object)
$user = db()->table('users')->insertAndGet([
    'name'  => 'David',
    'email' => 'david@example.com',
]);
```

<a name="method-bulkinsert"></a>
<a name="method-bulkinsertignore"></a>
<a name="method-insertusing"></a>
### Insertion multiple et `INSERT ... SELECT`

- `bulkInsert(array $data, bool $ignore = false, int $chunkSize = 100)` : insère un tableau à 2 dimensions par lots à l'intérieur d'une transaction et retourne le nombre total de lignes affectées.
- `bulkInsertIgnore(array $data, int $chunkSize = 100)` : identique à `bulkInsert()` avec `ignore: true`.
- `insertUsing(array $columns, BuilderInterface|Closure $query)` : exécute `INSERT INTO table (...) SELECT ...`.

```php
$affected = db()->table('users')->bulkInsert([
    ['name' => 'User 1', 'email' => 'u1@example.com'],
    ['name' => 'User 2', 'email' => 'u2@example.com'],
], ignore: false, chunkSize: 100);

$copied = db()->table('archived_users')->insertUsing(
    ['id', 'name', 'email'],
    function ($query) {
        $query->table('users')->select('id, name, email')->where('active', 0);
    }
);
```

<a name="method-upsert"></a>
<a name="method-insertorignore"></a>
<a name="method-replace"></a>
### `upsert()`, `insertOrIgnore()` et `replace()`

- `upsert(array $values, array $uniqueBy, ?array $update = null)` : insère les lignes ou met à jour les colonnes spécifiées en cas de conflit (`ON DUPLICATE KEY UPDATE` sous MySQL, `ON CONFLICT (...) DO UPDATE` sous PostgreSQL, `INSERT OR REPLACE` sous SQLite).
- `insertOrIgnore(array $values)` : raccourci vers `ignore(true)->upsert($values, [], [])`.
- `replace(array|object $data = [])` : génère `REPLACE INTO` (MySQL), `INSERT ... ON CONFLICT DO UPDATE` (PostgreSQL) ou `INSERT OR REPLACE INTO` (SQLite).

```php
db()->table('settings')->upsert(
    [
        ['key' => 'site_name', 'value' => 'BlitzPHP'],
        ['key' => 'timezone', 'value' => 'Africa/Douala'],
    ],
    uniqueBy: ['key'],
    update: ['value']
);
```

<a name="method-update"></a>
<a name="method-bulkupdate"></a>
<a name="method-increment"></a>
<a name="method-incrementeach"></a>
<a name="method-decrement"></a>
<a name="method-decrementeach"></a>
### Mises à jour : `update()`, `bulkUpdate()`, `increment()` et `decrement()`

```php
// Mise à jour classique (retourne le nombre de lignes affectées)
$affected = db()->table('users')
    ->where('id', 1)
    ->update(['name' => 'Alice Martin', 'active' => 1]);

// Mise à jour en masse via CASE WHEN dans une transaction
$affected = db()->table('products')->bulkUpdate([
    ['id' => 1, 'price' => 120, 'stock' => 15],
    ['id' => 2, 'price' => 250, 'stock' => 8],
], column: 'id', chunkSize: 100);

// Incrémentation / décrémentation atomique
db()->table('posts')->where('id', 10)->increment('views');
db()->table('users')->where('id', 1)->increment('points', 50, ['updated_at' => date('Y-m-d H:i:s')]);
db()->table('products')->where('id', 3)->decrement('stock', 2);

// Plusieurs colonnes à la fois
db()->table('stats')->where('id', 1)->incrementEach(['views' => 1, 'clicks' => 2]);
db()->table('stats')->where('id', 1)->decrementEach(['quota' => 5]);
```

<a name="method-updateorinsert"></a>
<a name="method-firstorcreate"></a>
<a name="method-firstornew"></a>
### `updateOrInsert()`, `firstOrCreate()` et `firstOrNew()`

```php
// Met à jour si l'enregistrement correspondant à $attributes existe, sinon insère
db()->table('users')->updateOrInsert(
    ['email' => 'alice@example.com'],
    ['name' => 'Alice', 'votes' => 10]
);

// Retourne le premier enregistrement correspondant, ou l'insère et le retourne
$user = db()->table('users')->firstOrCreate(
    ['email' => 'alice@example.com'],
    ['name' => 'Alice']
);

// Retourne le premier enregistrement correspondant, ou un objet stdClass non persisté
$user = db()->table('users')->firstOrNew(
    ['email' => 'bob@example.com'],
    ['name' => 'Bob']
);
```

<a name="method-delete"></a>
<a name="method-truncate"></a>
### Suppression : `delete()` et `truncate()`

```php
// Suppression avec clause WHERE préalable ou passée en argument
$deleted = db()->table('sessions')->where('expires_at', '<', time())->delete();
$deleted = db()->table('users')->delete(['status' => 'spam'], limit: 50);

// Vidage complet de la table (TRUNCATE TABLE / DELETE FROM + reset sqlite_sequence)
$ok = db()->table('temp_logs')->truncate();
```

<a name="verrouillage-pessimiste"></a>
## Verrouillage pessimiste (Locking)

À l'intérieur d'une transaction, vous pouvez poser des verrous au niveau des lignes (MySQL et PostgreSQL ; ignorés sous SQLite) :

<a name="method-lockforupdate"></a>
<a name="method-sharedlock"></a>
<a name="method-skiplocked"></a>
<a name="method-locknowait"></a>
```php
db()->transaction(function ($db) {
    $account = $db->table('accounts')
        ->where('id', 1)
        ->lockForUpdate() // FOR UPDATE
        ->first();

    // Verrou partagé : sharedLock() -> LOCK IN SHARE MODE (MySQL) / FOR SHARE (PgSQL)
    // Modificateurs combinables : ->skipLocked() (SKIP LOCKED) ou ->lockNowait() (NOWAIT)
});
```

<a name="hooks-macros-et-clonage"></a>
## Hooks, macros et clonage

<a name="method-beforequery"></a>
<a name="method-afterquery"></a>
<a name="method-clone"></a>
<a name="method-reset"></a>
<a name="method-macro"></a>
- `beforeQuery(callable $callback)` : exécute une closure sur le builder juste avant `execute()`.
- `afterQuery(callable $callback)` : transforme ou inspecte le `Result` retourné juste après `execute()`.
- `clone(): static` : duplique le builder et sa `BindingCollection` sans altérer la requête d'origine (très utile avant d'appeler `count()` ou `first()`).
- `reset(): static` : réinitialise toutes les clauses et bindings du builder.
- `BaseBuilder::macro(string $name, callable $macro)` : enregistre une méthode personnalisée sur tous les builders grâce au trait `Macroable`.

```php
$baseQuery = db()->table('users')->where('active', 1);

$total = $baseQuery->clone()->count();
$items = $baseQuery->clone()->limit(20)->collect();
```

<a name="debogage-et-compilation-sql"></a>
## Débogage et compilation SQL

Le Query Builder offre plusieurs méthodes pour inspecter la requête SQL compilée et ses paramètres avant ou à la place de son exécution :

<div class="overflow-auto">

Méthode | Retour | Réinitialise le builder | Description
------------- | ------------- | ------------- | -------------
`toSql()` | `string` | Non | Compile la requête SQL avec les marqueurs `?`.
`toRawSql()` | `string` | Non | Compile la requête SQL en remplaçant les `?` par les valeurs échappées.
`sql(bool $preserve = false)` | `string` | Oui (sauf si `true`) | Retourne `toRawSql()` et réinitialise le builder par défaut.
`getBindings()` | `list<mixed>` | Non | Retourne la liste ordonnée des bindings préparés.
`clearBindings(?string $context = null)` | `void` | — | Vide tout ou partie des bindings (`'where'`, `'join'`, `'values'`, etc.).
`explain()` | `array` | Non | Exécute `EXPLAIN <sql>` et retourne le plan d'exécution (`resultArray()`).
`dump()` | `static` | Non | Appelle `dump($this->toRawSql())` et retourne `$this`.
`dd()` | `void` | Non | Appelle `dd($this->toRawSql())` et interrompt le script.
`testMode(bool $mode = true)` | `static` | — | Fait retourner le SQL brut aux méthodes d'écriture/agrégat sans exécution réelle.
`pending(bool $state = true)` | `static` | — | Retourne `$this` sans exécuter les requêtes `insert`/`update`/`delete`/`truncate`.

</div>

<a name="method-tosql"></a>
<a name="method-torawsql"></a>
<a name="method-sql"></a>
<a name="method-getbindings"></a>
<a name="method-clearbindings"></a>
<a name="method-explain"></a>
<a name="method-dump"></a>
<a name="method-dd"></a>
<a name="method-testmode"></a>
<a name="method-pending"></a>
```php
$builder = db()->table('users')
    ->select('id, name')
    ->where('active', 1)
    ->where('age', '>=', 18);

// SQL avec placeholders '?'
$sql      = $builder->toSql();
// "SELECT `id`, `name` FROM `users` WHERE `active` = ? AND `age` >= ?"

$bindings = $builder->getBindings();
// [1, 18]

// SQL avec valeurs interpolées et échappées
$rawSql   = $builder->toRawSql();
// "SELECT `id`, `name` FROM `users` WHERE `active` = 1 AND `age` >= 18"

// Mode test : retourne le SQL sans modifier la base
$insertSql = db()->table('users')->testMode()->insert([
    'name'  => 'Alice',
    'email' => 'alice@example.com',
]);

// Plan d'exécution SQL
$plan = $builder->explain();

// Affichage rapide en développement
$builder->dump()->collect();
```
