---
title: Travailler avec la bdd
---

<a name="introduction"></a>
## Introduction

Au-delà du [Query Builder](/docs/{version}/query-builder), `BlitzPHP\Database\Connection\BaseConnection` vous permet d'interagir directement avec votre base de données via des requêtes SQL brutes, des requêtes préparées, des transactions avec points de sauvegarde (*savepoints*), une inspection complète des métadonnées et des outils d'échappement.

Vous pouvez accéder à l'instance de connexion via le helper `db()`, le service `service('database')` ou la façade `BlitzPHP\Facades\Db`.

<a name="execution-de-requetes-sql-brutes"></a>
## Exécution de requêtes SQL brutes

`BaseConnection` expose quatre méthodes principales pour exécuter directement du SQL :

<a name="requetes-avec-resultat-query"></a>
### Requêtes avec résultat : `query()`

La méthode `query(string $sql, array $bindings = []): ResultInterface` prépare la requête avec PDO, lie les paramètres éventuels, exécute l'instruction et retourne une instance de `BlitzPHP\Database\Query\Result` :

```php
use BlitzPHP\Facades\Db;

// Lecture
$result = Db::query('SELECT id, name, email FROM users WHERE active = ?', [1]);
$users  = $result->resultObject();

// Insertion
$result = Db::query(
    'INSERT INTO users (name, email) VALUES (?, ?)',
    ['Alice', 'alice@example.com']
);
$newId = $result->lastId();
```

<a name="instructions-booleennes-statement"></a>
### Instructions booléennes : `statement()`

La méthode `statement(string $query, array $bindings = []): bool` exécute une requête préparée et renvoie simplement un booléen indiquant si l'exécution a réussi. Elle est particulièrement adaptée aux instructions DDL ou utilitaires (`CREATE TABLE`, `ALTER`, `DROP`, `SET`, etc.) :

```php
$created = db()->statement(
    'CREATE TABLE IF NOT EXISTS logs (id INTEGER PRIMARY KEY, level TEXT, message TEXT)'
);
```

<a name="instructions-affectant-des-lignes-affectingstatement"></a>
### Instructions retournant le nombre de lignes affectées : `affectingStatement()`

La méthode `affectingStatement(string $query, array $bindings = []): int` exécute une requête préparée de modification (`INSERT`, `UPDATE`, `DELETE`) et retourne directement le nombre de lignes affectées (`PDOStatement::rowCount()`) :

```php
// Mise à jour
$updated = db()->affectingStatement(
    'UPDATE users SET active = ? WHERE last_login < ?',
    [0, '2025-01-01 00:00:00']
);

// Suppression
$deleted = db()->affectingStatement(
    'DELETE FROM sessions WHERE expires_at < ?',
    [time()]
);
```

<a name="requetes-simples-sans-preparation-simplequery"></a>
### Requêtes simples sans préparation : `simpleQuery()`

Si vous devez exécuter une requête brute directement via `PDO::query()` sans passer par `prepare()` ni bindings, utilisez `simpleQuery(string $query)` :

```php
$pdoStatement = db()->simpleQuery('SELECT COUNT(*) FROM users');
```

> **Attention**  
> `simpleQuery()` n'accepte pas de paramètres liés. N'y concaténez jamais de données provenant des utilisateurs ; utilisez systématiquement `query()`, `statement()` ou `affectingStatement()` avec des bindings.

<a name="informations-apres-execution-sur-la-connexion"></a>
### Informations post-exécution sur la connexion

Après l'exécution d'une requête via `query()`, la connexion conserve une référence au dernier résultat et expose des raccourcis utiles :

```php
$db = db();

$db->query('INSERT INTO posts (title, body) VALUES (?, ?)', ['Bonjour', 'Contenu']);

$lastId       = $db->lastId();       // ou $db->insertID()
$affectedRows = $db->affectedRows(); // Nombre de lignes affectées
$numRows      = $db->numRows();      // Nombre de lignes du dernier résultat
```

> **Note**  
> Sur PostgreSQL, si vous utilisez des séquences nommées, vous pouvez passer le nom de la table ou de la séquence à `lastId(?string $table = null)`.

<a name="requetes-preparees-et-liaison-de-parametres"></a>
## Requêtes préparées et liaison de paramètres

Les méthodes `query()`, `statement()` et `affectingStatement()` utilisent toutes des requêtes préparées PDO (`PDO::ATTR_EMULATE_PREPARES` est désactivé par défaut), vous protégeant ainsi contre les injections SQL.

<a name="parametres-positionnels-et-nommes"></a>
### Paramètres positionnels (`?`) et nommés (`:nom`)

Vous pouvez utiliser des marqueurs positionnels `?` avec un tableau indexé :

```php
$users = db()->query(
    'SELECT * FROM users WHERE role = ? AND active = ?',
    ['editor', true]
)->resultObject();
```

Ou des marqueurs nommés `:nom` avec un tableau associatif :

```php
$users = db()->query(
    'SELECT * FROM users WHERE role = :role AND created_at >= :since',
    [
        'role'  => 'editor',
        'since' => new DateTimeImmutable('-30 days'),
    ]
)->resultObject();
```

<a name="preparation-automatique-des-bindings"></a>
### Préparation automatique des bindings

Avant toute exécution, `BaseConnection::prepareBindings(array $bindings)` normalise automatiquement certains types PHP pour PDO :

- Toute instance de `DateTimeInterface` (`DateTime`, `DateTimeImmutable`, `BlitzPHP\Utilities\DateTime\Date`, etc.) est formatée en chaîne `'Y-m-d H:i:s'`.
- Tout booléen (`bool`) est converti en entier (`1` ou `0`).

<a name="hook-beforeexecuting"></a>
### Hook `beforeExecuting()`

Vous pouvez enregistrer une closure qui sera appelée juste avant l'exécution de chaque requête SQL sur la connexion :

```php
db()->beforeExecuting(function (string $query, array $bindings, $connection) {
    // Journalisation personnalisée, profilage, inspection...
});
```

<a name="exploitation-des-resultats"></a>
## Exploitation des résultats (`Result`)

Chaque appel à `query()` retourne un objet `BlitzPHP\Database\Query\Result` implémentant `BlitzPHP\Contracts\Database\ResultInterface`.

<a name="recuperer-tous-les-enregistrements"></a>
### Récupérer tous les enregistrements

<div class="overflow-auto">

Méthode | Alias | Retour | Description
------------- | ------------- | ------------- | -------------
`resultObject()` | — | `list<stdClass>` | Retourne toutes les lignes sous forme d'objets `stdClass`.
`resultArray()` | — | `list<array>` | Retourne toutes les lignes sous forme de tableaux associatifs.
`resultClass(string $className)` | — | `list<object>` | Hydrate chaque ligne dans une instance de la classe demandée.
`result(int $mode = PDO::FETCH_OBJ, ?string $className = null)` | — | `array` | Exécute `fetchAll()` avec le mode PDO spécifié.
`get(int\|string $type = PDO::FETCH_OBJ)` | `all()` | `array` | Accepte `'array'`, `'object'`, une constante `PDO::FETCH_*` ou un nom de classe, et met à jour `num_rows`.

</div>

```php
$result = db()->query('SELECT id, name, email FROM users');

// Sous forme d'objets stdClass
$objects = $result->resultObject();

// Sous forme de tableaux associatifs
$arrays = $result->resultArray();

// Hydratation dans une classe DTO/Entité
$dtos = $result->resultClass(\App\Entities\UserDto::class);

// Via get() / all()
$rows = $result->get('array');
```

> **Note**  
> Si vous souhaitez obtenir directement une instance de `BlitzPHP\Utilities\Iterable\Collection`, utilisez la méthode `collect()` du [Query Builder](/docs/{version}/query-builder) (ou passez le tableau retourné par `resultObject()` à `collect(...)`).

<a name="recuperer-une-seule-ligne-et-naviguer"></a>
### Récupérer une seule ligne et naviguer

`Result` propose plusieurs méthodes pour lire une ligne précise ou parcourir les enregistrements :

```php
$result = db()->query('SELECT * FROM users ORDER BY id ASC');

// Première ligne (objet stdClass par défaut)
$first = $result->first();

// Première ligne sous forme de tableau associatif (alias : one())
$firstAssoc = $result->first('array');

// Première ligne hydratée dans une classe
$user = $result->first(\App\Entities\UserDto::class);

// Dernière ligne
$last = $result->last();

// Ligne à un index précis (0-indexé)
$third = $result->row(2, 'array');

// Navigation séquentielle
$next     = $result->next();
$previous = $result->previous();
```

Les méthodes `first()`, `last()`, `next()`, `previous()` et `row()` acceptent toutes un paramètre `$type` (`PDO::FETCH_OBJ`, `PDO::FETCH_ASSOC`, `'object'`, `'array'`, ou un nom de classe existant) et retournent `null` si aucune ligne correspondante n'existe.

<a name="metadonnees-des-colonnes-du-resultat"></a>
### Métadonnées des colonnes du résultat

Vous pouvez inspecter la structure des colonnes retournées par la requête :

```php
$result = db()->query('SELECT id, name, email FROM users');

$count = $result->countColumn(); // Alias : columnCount()
$names = $result->columnNames(); // ['id', 'name', 'email']
$meta  = $result->columnData();  // Liste d'objets (name, type, length, precision, flags)
```

<a name="details-et-statut-d-execution"></a>
### Détails et statut d'exécution

```php
$result = db()->query('UPDATE users SET active = 1 WHERE id = ?', [42]);

$result->successful();      // bool : true si execute() a réussi
$result->isWritableQuery(); // bool : true pour INSERT, UPDATE, DELETE, CREATE, etc.
$result->sql();             // string : requête SQL exécutée
$result->affectedRows();    // int : nombre de lignes affectées
$result->numRows();         // int : nombre de lignes
$result->lastId();          // int : dernier ID auto-incrémenté (alias : insertID())
$result->details();         // array : ['affected_rows', 'num_rows', 'insert_id', 'sql']
```

> **Note**  
> Par sécurité, `result()`, `resultObject()`, `resultArray()`, `first('array')` et `first()` retournent un tableau vide `[]` (ou `null` pour `first`) lorsque `isWritableQuery()` vaut `true`.

<a name="expressions-sql-brutes"></a>
## Expressions SQL brutes (`Expression`)

Lorsque vous utilisez les méthodes d'échappement ou le [Query Builder](/docs/{version}/query-builder), les valeurs passées sont automatiquement échappées ou liées en tant que paramètres. Si vous souhaitez injecter une expression SQL qui ne doit **pas** être échappée (comme `NOW()`, `COUNT(*)`, `price + 10`), encapsulez-la dans `BlitzPHP\Database\Query\Expression` (ou utilisez `BaseBuilder::raw()`) :

```php
use BlitzPHP\Database\Builder\BaseBuilder;
use BlitzPHP\Database\Query\Expression;

$expr = new Expression('NOW()');
// ou
$expr = BaseBuilder::raw('NOW()');

// Exemple avec le Query Builder
db()->table('users')
    ->where('id', 1)
    ->update([
        'login_count'   => BaseBuilder::raw('login_count + 1'),
        'last_login_at' => new Expression('CURRENT_TIMESTAMP'),
    ]);

// Créer une copie avec un autre SQL brut
$updatedExpr = $expr->with('UTC_TIMESTAMP()');
```

<a name="transactions"></a>
## Transactions

`BaseConnection` prend en charge les transactions atomiques via closure ainsi que le contrôle manuel avec gestion automatique des transactions imbriquées par **savepoints** (`SAVEPOINT sp_N`).

<a name="transaction-automatique-avec-closure"></a>
### Transaction automatique avec `transaction()`

La méthode `transaction(Closure $callback, int $attempts = 1): mixed` est l'approche la plus sûre : elle démarre une transaction, exécute votre closure et valide (`commit()`) automatiquement si aucune exception n'est levée. En cas d'erreur (`Throwable`), elle annule (`rollback()`) la transaction et peut réessayer jusqu'à `$attempts` fois (utile en cas de *deadlock*) :

```php
use BlitzPHP\Facades\Db;

$orderId = Db::transaction(function ($db) use ($userId, $amount) {
    $db->affectingStatement(
        'UPDATE accounts SET balance = balance - ? WHERE user_id = ?',
        [$amount, $userId]
    );

    $db->query(
        'INSERT INTO orders (user_id, amount) VALUES (?, ?)',
        [$userId, $amount]
    );

    return $db->lastId();
}, attempts: 3);
```

Si la closure échoue encore à la dernière tentative, l'exception est propagée après le rollback.

<a name="transactions-manuelles-et-imbriquees"></a>
### Transactions manuelles et imbriquées

Pour un contrôle manuel, utilisez `beginTransaction()`, `commit()`, `rollback()`, `transComplete()`, `transStatus()` et `transactionLevel()` :

```php
$db = db();

$db->beginTransaction();

try {
    $db->affectingStatement('UPDATE stock SET qty = qty - 1 WHERE product_id = ?', [10]);
    $db->affectingStatement('INSERT INTO order_items (order_id, product_id) VALUES (?, ?)', [5, 10]);

    $db->commit();
} catch (\Throwable $e) {
    $db->rollback();
    throw $e;
}
```

Vous pouvez également vous appuyer sur `transComplete()` et `transStatus()`. Si une erreur PDO survient à l'intérieur d'une transaction exécutée via `run()`, `$db->transStatus()` passe automatiquement à `false` :

```php
$db->beginTransaction();

$db->query('INSERT INTO logs (message) VALUES (?)', ['Étape 1']);
$db->query('INSERT INTO logs (message) VALUES (?)', ['Étape 2']);

// Valide si transStatus() === true, sinon effectue un rollback et retourne false
$success = $db->transComplete();
```

Lorsque vous appelez `beginTransaction()` alors qu'une transaction est déjà active (`$db->transactionLevel() > 0`), BlitzPHP crée automatiquement un `SAVEPOINT` (`sp_1`, `sp_2`, etc.) et les appels correspondants à `commit()` ou `rollback()` libèrent ou restaurent uniquement ce savepoint.

Enfin, `beginTransaction(testMode: true)` démarre une transaction avec `transStatus` initialisé à `false`, ce qui permet à `transComplete()` d'annuler systématiquement les modifications en fin de bloc.

<a name="inspection-des-metadonnees-et-utilitaires"></a>
## Inspection des métadonnées et utilitaires

<a name="collecteur-de-metadonnees-metadatacollector"></a>
### Collecteur de métadonnées (`MetadataCollector`)

`BaseConnection` délègue l'inspection du schéma à `BlitzPHP\Database\Connection\MetadataCollector` via `__call()`. Toutes ces méthodes sont directement appelables sur l'objet de connexion et mettent leurs résultats en cache en mémoire :

<div class="overflow-auto">

Méthode | Retour | Description
------------- | ------------- | -------------
`listTables(bool $constrainByPrefix = false)` | `array` | Liste les tables de la base (filtrées par préfixe si `true`).
`tableExists(string $tableName, bool $cached = true)` | `bool` | Vérifie si une table existe (avec ou sans préfixe).
`getColumnNames(string $table)` | `array` | Retourne la liste des noms de colonnes d'une table.
`columnExists(string $column, string $table)` | `bool` | Vérifie si une colonne existe dans une table.
`getColumnData(string $table)` | `list<object>` | Retourne les métadonnées détaillées de chaque colonne (`name`, `type`, `type_name`, `nullable`, `default`, `auto_increment`, `max_length`, `comment`, `primary_key`, `generation`).
`getIndexData(string $table)` | `list<object>` | Retourne la liste des index (`name`, `columns`, `type`, `unique`, `primary`).
`getForeignKeyData(string $table)` | `list<object>` | Retourne les clés étrangères (`constraint_name`, `table_name`, `column_name`, `foreign_table_name`, `foreign_column_name`, etc.).
`clearCache()` / `resetDataCache()` | `self` | Vide le cache des métadonnées collectées.

</div>

```php
$db = db();

$tables = $db->listTables();

if ($db->tableExists('users') && $db->columnExists('email', 'users')) {
    $columns = $db->getColumnData('users');
    $indexes = $db->getIndexData('users');
    $fks     = $db->getForeignKeyData('posts');
}

// Vider le cache après une modification de schéma
$db->resetDataCache();
```

<a name="methodes-utilitaires-sur-la-connexion"></a>
### Méthodes utilitaires sur la connexion

`BaseConnection` fournit également des méthodes d'information et de gestion des contraintes :

```php
$db = db();

$driver   = $db->getDriver();      // Nom du driver PDO ('mysql', 'pgsql', 'sqlite')
$title    = $db->getDriverTitle(); // Nom du driver configuré
$version  = $db->getVersion();     // Version du serveur SGBD
$database = $db->getDatabase();    // Nom de la base courante
$prefix   = $db->getPrefix();      // Préfixe des tables

$db->setPrefix('bp_');             // Modifie le préfixe à la volée
$prefixed = $db->prefixTable('users');    // '`bp_users`' (selon le pilote)
$aliased  = $db->makeTableName('users u'); // '`bp_users` AS `u`'

// Désactiver / réactiver temporairement les contraintes de clés étrangères
$db->disableForeignKeyChecks();
// ... opérations ...
$db->enableForeignKeyChecks();
```

<a name="la-classe-baseutils"></a>
### La classe `BaseUtils`

La classe abstraite `BlitzPHP\Database\BaseUtils` définit des utilitaires avancés de maintenance et d'exportation basés sur une `ConnectionInterface` :

- `listDatabases()` et `databaseExists(string $databaseName)` : liste et vérifie l'existence des bases de données ;
- `optimizeTable(string $tableName)` et `optimizeDatabase()` : optimise une table ou toutes les tables ;
- `repairTable(string $tableName)` : répare une table ;
- `getCSVFromResult(ResultInterface $query, string $delim = ',', string $newline = "\n", string $enclosure = '"'): string` : convertit un `Result` en chaîne CSV ;
- `getXMLFromResult(ResultInterface $query, array $params = []): string` : convertit un `Result` en document XML (`root`, `element`, `newline`, `tab`) ;
- `backup(array|string $params = [])` : génère une sauvegarde (`gzip` ou `txt`) selon la plateforme.

```php
// Exemple : exporter un résultat en CSV ou XML via une implémentation de BaseUtils
$csv = $utils->getCSVFromResult($result, ';');
$xml = $utils->getXMLFromResult($result, [
    'root'    => 'users',
    'element' => 'user',
]);
```

<a name="utilitaires-statiques-utils"></a>
### Utilitaires statiques (`Utils`)

La classe `BlitzPHP\Database\Utils` regroupe des constantes SQL et des méthodes statiques d'analyse utilisées par la couche base de données :

- `Utils::OPERATORS` et `Utils::CUSTOM_OPERATORS_MAP` (`%` → `LIKE`, `!%` → `NOT LIKE`, `@` → `IN`, `!@` → `NOT IN`) ;
- `Utils::isSqlFunction(string $value)` et `Utils::isWritableSql(string $value)` ;
- `Utils::hasOperator(string $value)`, `Utils::translateOperator(string $operator)`, `Utils::invertOperator(string $operator)` ;
- `Utils::isAlias(string $value)`, `Utils::extractAlias(string $value)` ;
- `Utils::isRawExpression(mixed $value)` ;
- `Utils::formatQualifiedColumn(BaseConnection $db, string $column)` ;
- `Utils::parseExpression(string $expression)` et `Utils::castValue(string $value)`.

<a name="echappement-des-valeurs-et-identifiants"></a>
## Échappement des valeurs et identifiants

Bien que les requêtes préparées soient toujours à privilégier pour les valeurs, `BaseConnection` fournit des méthodes d'échappement adaptées au pilote actif :

<a name="echapper-des-valeurs"></a>
### Échapper des valeurs

- `escape(mixed $str): mixed` : échappe récursivement les tableaux, cite les chaînes via `PDO::quote()`, transforme les booléens en `'1'`/`'0'` et `null` en `'NULL'`.
- `escapeString($str, bool $like = false): array|string` : échappe une chaîne (ou un tableau de chaînes) et, si `$like === true`, échappe également les jokers `%` et `_` (`\%`, `\_`).
- `quote(Expression|string|null $value): string` : retourne `'NULL'` pour `null`, la chaîne brute pour une `Expression`, ou cite la valeur via PDO.

```php
$db = db();

$safeEmail = $db->escape("o'connor@example.com");
$safeLike  = $db->escapeString('100%_test', like: true);
$quoted    = $db->quote(new \BlitzPHP\Database\Query\Expression('NOW()')); // 'NOW()'
```

<a name="echapper-et-desechapper-des-identifiants"></a>
### Échapper et déséchapper des identifiants

Le caractère d'échappement dépend du pilote : `` ` `` pour **MySQL**, `"` pour **PostgreSQL** et **SQLite**.

- `escapeIdentifiers(mixed $item): mixed` : échappe les noms de tables et de colonnes (y compris `table.colonne`, `table.*`, les tableaux d'identifiants et les paramètres d'appels de fonctions SQL comme `COUNT(users.id)`), tout en préservant `*` et les expressions brutes.
- `unescapeIdentifiers(mixed $item): mixed` : retire les caractères d'échappement d'un identifiant ou d'un tableau d'identifiants.
- `isEscapedIdentifier(string $value): bool` : vérifie si une chaîne est déjà échappée.
- `normalizeIdentifier(string $item): string` : déséchappe et normalise les espaces.

```php
$db = db();

$col = $db->escapeIdentifiers('users.email');       // '`users`.`email`' sous MySQL, '"users"."email"' sous PgSQL/SQLite
$raw = $db->unescapeIdentifiers('`users`.`email`'); // 'users.email'
```

<a name="gestion-des-erreurs-et-exceptions"></a>
## Gestion des erreurs et exceptions

Toutes les exceptions propres à la couche base de données implémentent `BlitzPHP\Database\Exceptions\ExceptionInterface` (à l'exception de `QueryException` qui étend directement `\PDOException` et des exceptions de résultat unique).

<div class="overflow-auto">

Exception | Hérite de | Rôle
------------- | ------------- | -------------
`BlitzPHP\Database\Exceptions\DatabaseException` | `\Error` | Erreurs de connexion PDO, pilote non supporté, configuration ou usage invalide du builder.
`BlitzPHP\Database\Exceptions\QueryException` | `\PDOException` | Erreur SQL lors de l'exécution d'une requête préparée ou simple.
`BlitzPHP\Database\Exceptions\RecordsNotFoundException` | `\RuntimeException` | Levée par `sole()` lorsqu'aucun enregistrement n'est trouvé.
`BlitzPHP\Database\Exceptions\MultipleRecordsFoundException` | `\RuntimeException` | Levée par `sole()` lorsque plus d'un enregistrement correspond (`getCount()`).

</div>

`QueryException` enrichit l'exception PDO d'origine avec le contexte complet de la requête :

```php
use BlitzPHP\Database\Exceptions\QueryException;
use BlitzPHP\Facades\Db;

try {
    Db::query('SELECT * FROM unknown_table WHERE id = ?', [42]);
} catch (QueryException $e) {
    $connectionName = $e->getConnectionName();    // ex. 'default'
    $sql            = $e->getSql();               // SQL avec '?'
    $rawSql         = $e->getRawSql();            // SQL avec bindings interpolés
    $bindings       = $e->getBindings();          // [42]
    $details        = $e->getConnectionDetails(); // ['driver', 'name', 'host', 'port', 'database', ...]
}
```

Vous pouvez également récupérer le dernier code et message d'erreur PDO de la connexion via `$db->error()` :

```php
$error = db()->error();
// ['code' => 1146, 'message' => "Table 'app.unknown_table' doesn't exist"]
```
