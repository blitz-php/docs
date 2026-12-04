---
title: Migrations
---

<a name="introduction"></a>
## Introduction

Les migrations sont une forme de gestion de versions pour votre base de données. Elles permettent à votre équipe de définir et de partager la structure du schéma de la base de données de l'application de manière portable et reproductible en PHP, sans avoir à partager manuellement des scripts SQL.

Dans BlitzPHP, les fichiers de migration sont stockés par défaut dans `app/Database/Migrations/` (ou dans le dossier `Database/Migrations/` de n'importe quel namespace enregistré auprès de l'[autoloader](/docs/{version}/autoloader)). L'exécuteur (`BlitzPHP\Database\Migration\Runner`) suit automatiquement les migrations déjà exécutées dans une table d'historique (par défaut `migrations`) en enregistrant la version, le nom, le namespace, le groupe de connexion, le numéro de lot (`batch`) et l'horodatage (`time`).

<a name="configuration"></a>
## Configuration

La configuration des migrations se trouve dans le fichier `app/Config/migrations.php` :

```php
<?php

return [
    // Active ou désactive l'exécution des migrations
    'enabled' => true,

    // Nom de la table stockant l'historique des migrations exécutées
    'table' => 'migrations',

    // Format du préfixe d'horodatage des fichiers générés par make:migration
    // Formats pris en charge : 'YmdHis_', 'Y-m-d-His_', 'Y_m_d_His_'
    'timestampFormat' => 'Y-m-d-His_',

    // Groupe de connexion utilisé par défaut par les commandes de migration
    'connection' => config('database.connection', 'default'),
];
```

> **Attention**  
> Si vous définissez une valeur pour `timestampFormat` différente des trois formats pris en charge (`YmdHis_`, `Y-m-d-His_`, `Y_m_d_His_`), l'exécuteur de migrations (`Runner`) ne pourra pas reconnaître ni ordonner vos fichiers de migration.

<a name="generer-des-migrations"></a>
## Générer des migrations

Vous pouvez créer un nouveau fichier de migration à l'aide de la commande [Klinge](/docs/{version}/klinge) `make:migration` :

```shell
php klinge make:migration create_users_table
```

Le générateur analyse automatiquement le nom fourni (en *snake_case* ou en *CamelCase*) afin de déduire l'action (`create`, `alter`, `drop`) et le nom de la table cible :

```shell
# Détecte l'action 'create' et la table 'articles'
php klinge make:migration create_articles_table
php klinge make:migration CreateArticlesTable

# Détecte l'action 'alter' et la table 'users'
php klinge make:migration add_avatar_to_users

# Détecte l'action 'drop' et la table 'sessions'
php klinge make:migration drop_sessions_table
```

Le fichier généré est préfixé avec l'horodatage UTC configuré dans `migrations.timestampFormat`, par exemple : `app/Database/Migrations/2026-12-03-231500_create_users_table.php`.

<a name="options-de-make-migration"></a>
### Options de `make:migration`

<div class="overflow-auto">

| Option | Description |
| --- | --- |
| `--table` | Force explicitement le nom de la table cible (utile si le nom ne peut pas être déduit) |
| `--create` | Spécifie qu'il s'agit d'une création de table (accepte éventuellement le nom de la table) |
| `--alter` | Spécifie qu'il s'agit d'une modification de table existante |
| `--session` | Génère la migration pour la table de [sessions](/docs/{version}/session) (`blitz_sessions` par défaut) |
| `--group` | Génère une méthode `useConnection()` ciblant le groupe de base de données indiqué |
| `--namespace` | Namespace racine de la migration (par défaut `APP_NAMESPACE`) |
| `--anonymous` | Génère une classe anonyme (`return new class extends Migration`) au lieu d'une classe nommée |
| `--suffix` | Ajoute `Migration` au nom de la classe générée (ex: `User` => `UserMigration`) |

</div>

```shell
# Migration anonyme pour modifier la table posts sur la connexion analytics
php klinge make:migration add_views_to_posts --alter=posts --group=analytics --anonymous
```

<a name="structure-d-une-migration"></a>
## Structure d'une migration

Une classe de migration étend `BlitzPHP\Database\Migration\Migration` et implémente deux méthodes abstraites : `up()` (pour appliquer les changements) et `down()` (pour les annuler).

BlitzPHP prend en charge aussi bien les classes nommées que les classes anonymes :

```php
<?php

namespace App\Database\Migrations;

use BlitzPHP\Database\Migration\Builder;
use BlitzPHP\Database\Migration\Migration;

class CreateFlightsTable extends Migration
{
    /**
     * Exécute la migration.
     */
    public function up(): void
    {
        $this->create('flights', function (Builder $table) {
            $table->id();
            $table->string('name');
            $table->string('airline');
            $table->timestamps();
        });
    }

    /**
     * Annule la migration.
     */
    public function down(): void
    {
        $this->dropIfExists('flights');
    }
}
```

<a name="execution-conditionnelle"></a>
### Exécution conditionnelle (`shouldRun`)

Vous pouvez surcharger la méthode `shouldRun(): bool` pour décider dynamiquement si une migration doit être exécutée lors de l'appel à `up()`. Si elle retourne `false`, la migration est marquée comme ignorée sans bloquer les suivantes :

```php
public function shouldRun(): bool
{
    return ! $this->hasTable('flights');
}
```

<a name="connexions-et-methodes-d-operation"></a>
### Connexions et opérations sur les tables

Par défaut, une migration s'exécute sur le groupe de connexion `'default'` (ou celui passé via `--group`). Vous pouvez définir une connexion par défaut pour toute la classe en surchargeant `useConnection()` :

```php
protected function useConnection(): string
{
    return 'analytics';
}
```

Vous pouvez aussi cibler ponctuellement une autre connexion au sein d'une même migration avec `$this->connection(string $name)` (qui retourne un `BlitzPHP\Database\Migration\ConnectionProxy` offrant les mêmes méthodes que la classe `Migration`) :

```php
public function up(): void
{
    $this->connection('secondary')->create('audit_logs', function (Builder $table) {
        $table->id();
        $table->string('event');
        $table->timestamps();
    });
}
```

Voici les méthodes disponibles sur `Migration` (et sur `ConnectionProxy`) :

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `create(string $table, callable $callback, bool $ifNotExists = false)` | Crée une nouvelle table |
| `createIfNotExists(string $table, callable $callback)` | Crée la table uniquement si elle n'existe pas encore |
| `alter(string $table, callable $callback)` | Modifie une table existante |
| `modify(string $table, callable $callback)` | Alias de `alter()` |
| `drop(string $table, bool $ifExists = false)` | Supprime une table |
| `dropIfExists(string $table)` | Supprime la table si elle existe |
| `rename(string $from, string $to)` | Renomme une table existante |
| `hasTable(string $name): bool` | Vérifie si une table existe sur la connexion courante |
| `hasColumn(string $table, string $column): bool` | Vérifie si une colonne existe dans une table |

</div>

<a name="tables-et-options-du-builder"></a>
## Tables et options du générateur de schéma

La closure passée à `create()` ou `alter()` reçoit une instance de `BlitzPHP\Database\Migration\Builder`. Avant ou pendant la définition des colonnes, vous pouvez configurer les options de la table :

```php
$this->create('flights', function (Builder $table) {
    $table->innoDb();                   // Raccourci pour $table->engine('InnoDB')
    $table->charset('utf8mb4');
    $table->collation('utf8mb4_unicode_ci');
    $table->comment('Table des vols');

    $table->id();
    $table->string('code', 16);
});
```

- `$table->engine(string $engine)` / `$table->innoDb()` : définit le moteur de stockage (MySQL) ;
- `$table->charset(string $charset)` : définit le jeu de caractères par défaut de la table ;
- `$table->collation(string $collation)` : définit la collation par défaut ;
- `$table->temporary()` : crée une table temporaire ;
- `$table->comment(string $comment)` : ajoute un commentaire à la table ;
- `$table->after(string $column, Closure $callback)` : ajoute un groupe de colonnes après une colonne existante (MySQL).

```php
$this->alter('users', function (Builder $table) {
    $table->after('email', function (Builder $table) {
        $table->string('phone')->nullable();
        $table->string('address')->nullable();
    });
});
```

<a name="types-de-colonnes"></a>
## Types de colonnes

Le `Builder` met à disposition de nombreuses méthodes pour définir vos colonnes. Chaque méthode retourne une instance de `BlitzPHP\Database\Migration\Definitions\Column` (sauf les raccourcis créant plusieurs colonnes comme `timestamps()` ou `morphs()`, et les méthodes de clés étrangères retournant `ForeignId`).

<a name="cles-et-entiers-auto-incrementes"></a>
### Clés et entiers auto-incrémentés

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `id(string $column = 'id')` | Colonne `BIGINT` non signée auto-incrémentée (alias de `bigIncrements`) |
| `increments(string $column)` | Colonne `INTEGER` non signée auto-incrémentée |
| `integerIncrements(string $column)` | Alias de `increments()` |
| `tinyIncrements(string $column)` | Colonne `TINYINT` non signée auto-incrémentée |
| `smallIncrements(string $column)` | Colonne `SMALLINT` non signée auto-incrémentée |
| `mediumIncrements(string $column)` | Colonne `MEDIUMINT` non signée auto-incrémentée |
| `bigIncrements(string $column)` | Colonne `BIGINT` non signée auto-incrémentée |

</div>

<a name="chaines-et-textes"></a>
### Chaînes de caractères et textes

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `char(string $column, ?int $length = null)` | Colonne `CHAR` (longueur par défaut : `Runner::$defaultStringLength`, soit `255`) |
| `string(string $column, ?int $length = null)` | Colonne `VARCHAR` (longueur par défaut : `255`) |
| `tinyText(string $column)` | Colonne `TINYTEXT` |
| `text(string $column)` | Colonne `TEXT` |
| `mediumText(string $column)` | Colonne `MEDIUMTEXT` |
| `longText(string $column)` | Colonne `LONGTEXT` |

</div>

> **Note**  
> Vous pouvez modifier la longueur par défaut des colonnes `string()` et `char()` en configurant `BlitzPHP\Database\Migration\Runner::$defaultStringLength = 191;` (par exemple pour d'anciennes versions de MySQL).

<a name="nombres-entiers-et-decimaux"></a>
### Nombres entiers et décimaux

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `integer(string $column, bool $autoIncrement = false, bool $unsigned = false)` | Colonne `INT` / `INTEGER` |
| `tinyInteger(string $column, bool $autoIncrement = false, bool $unsigned = false)` | Colonne `TINYINT` |
| `smallInteger(string $column, bool $autoIncrement = false, bool $unsigned = false)` | Colonne `SMALLINT` |
| `mediumInteger(string $column, bool $autoIncrement = false, bool $unsigned = false)` | Colonne `MEDIUMINT` |
| `bigInteger(string $column, bool $autoIncrement = false, bool $unsigned = false)` | Colonne `BIGINT` |
| `unsignedInteger(string $column, bool $autoIncrement = false)` | Entier `INT` non signé |
| `unsignedTinyInteger(string $column, bool $autoIncrement = false)` | Entier `TINYINT` non signé |
| `unsignedSmallInteger(string $column, bool $autoIncrement = false)` | Entier `SMALLINT` non signé |
| `unsignedMediumInteger(string $column, bool $autoIncrement = false)` | Entier `MEDIUMINT` non signé |
| `unsignedBigInteger(string $column, bool $autoIncrement = false)` | Entier `BIGINT` non signé |
| `float(string $column, int $total = 8, int $places = 2, bool $unsigned = false)` | Nombre à virgule flottante (`FLOAT` / `DOUBLE`) |
| `double(string $column, ?int $total = null, ?int $places = null, bool $unsigned = false)` | Nombre `DOUBLE` |
| `decimal(string $column, int $total = 8, int $places = 2, bool $unsigned = false)` | Nombre `DECIMAL` |
| `unsignedFloat(string $column, int $total = 8, int $places = 2)` | `FLOAT` non signé |
| `unsignedDouble(string $column, ?int $total = null, ?int $places = null)` | `DOUBLE` non signé |
| `unsignedDecimal(string $column, int $total = 8, int $places = 2)` | `DECIMAL` non signé |

</div>

<a name="booleens-listes-et-json"></a>
### Booléens, listes et JSON

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `boolean(string $column)` | Colonne booléenne (`TINYINT(1)` sous MySQL/SQLite, `BOOLEAN` sous PostgreSQL) |
| `enum(string $column, array $allowed)` | Colonne de valeurs énumérées |
| `set(string $column, array $allowed)` | Colonne `SET` (MySQL ; non supporté sous SQLite) |
| `json(string $column)` | Colonne `JSON` |
| `jsonb(string $column)` | Colonne `JSONB` (PostgreSQL, mappée sur `JSON`/`TEXT` ailleurs) |

</div>

<a name="dates-et-heures"></a>
### Dates et heures

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `date(string $column)` | Colonne `DATE` |
| `dateTime(string $column, int $precision = 0)` | Colonne `DATETIME` |
| `dateTimeTz(string $column, int $precision = 0)` | Colonne `DATETIME` avec fuseau horaire |
| `time(string $column, int $precision = 0)` | Colonne `TIME` |
| `timeTz(string $column, int $precision = 0)` | Colonne `TIME` avec fuseau horaire |
| `timestamp(string $column, int $precision = 0)` | Colonne `TIMESTAMP` |
| `timestampTz(string $column, int $precision = 0)` | Colonne `TIMESTAMP` avec fuseau horaire |
| `timestamps(int $precision = 0)` | Ajoute les colonnes nullables `created_at` et `updated_at` |
| `nullableTimestamps(int $precision = 0)` | Alias de `timestamps()` |
| `timestampsTz(int $precision = 0)` | Ajoute `created_at` et `updated_at` avec fuseau horaire |
| `datetimes(int $precision = 0)` | Ajoute `created_at` et `updated_at` de type `DATETIME` |
| `softDeletes(string $column = 'deleted_at', int $precision = 0)` | Ajoute la colonne nullable `deleted_at` (`TIMESTAMP`) |
| `softDeletesTz(string $column = 'deleted_at', int $precision = 0)` | Ajoute `deleted_at` (`TIMESTAMP` avec fuseau horaire) |
| `softDeletesDatetime(string $column = 'deleted_at', int $precision = 0)` | Ajoute `deleted_at` (`DATETIME`) |
| `year(string $column)` | Colonne `YEAR` |

</div>

<a name="binaires-identifiants-reseau-et-divers"></a>
### Binaires, identifiants, réseau et divers

<div class="overflow-auto">

| Méthode | Description |
| --- | --- |
| `binary(string $column)` | Colonne binaire (`BLOB` / `BYTEA`) |
| `uuid(string $column)` | Colonne UUID (`UUID` sous PostgreSQL, `VARCHAR(36)`/`TEXT(36)` ailleurs) |
| `ulid(string $column = 'ulid', int $length = 26)` | Colonne `CHAR(26)` pour ULID |
| `ipAddress(string $column = 'ip_address')` | Adresse IP (`INET` sous PostgreSQL, `VARCHAR(45)` ailleurs) |
| `macAddress(string $column = 'mac_address')` | Adresse MAC (`MACADDR` sous PostgreSQL, `VARCHAR(17)` ailleurs) |
| `rememberToken()` | Colonne `remember_token` de type `VARCHAR(100)` nullable |
| `computed(string $column, string $expression)` | Colonne calculée (à combiner avec `storedAs()` ou `virtualAs()`) |

</div>

<a name="types-geographiques-et-polymorphiques"></a>
### Types géographiques et polymorphiques

- **Types spatiaux** : `geometry($col)`, `point($col, ?int $srid = null)`, `lineString($col)`, `polygon($col)`, `geometryCollection($col)`, `multiPoint($col)`, `multiLineString($col)`, `multiPolygon($col)`, `multiPolygonZ($col)`.
- **Colonnes polymorphiques** : créent les colonnes `{name}_type`, `{name}_id` et l'index associé :
  - `morphs(string $name, ?string $indexName = null)` et `nullableMorphs(...)` (suit `Runner::$defaultMorphKeyType` : `'int'`, `'uuid'` ou `'ulid'`) ;
  - `numericMorphs(...)` et `nullableNumericMorphs(...)` ;
  - `uuidMorphs(...)` et `nullableUuidMorphs(...)` ;
  - `ulidMorphs(...)` et `nullableUlidMorphs(...)`.

<a name="modificateurs-de-colonnes"></a>
## Modificateurs de colonnes

Les modificateurs de `BlitzPHP\Database\Migration\Definitions\Column` s'enchaînent directement sur n'importe quelle définition de colonne :

```php
$this->create('users', function (Builder $table) {
    $table->id();
    $table->string('email')->unique();
    $table->string('role', 30)->default('member');
    $table->text('bio')->nullable()->comment('Biographie publique');
    $table->timestamp('verified_at')->nullable()->useCurrent();
});
```

<div class="overflow-auto">

| Modificateur | Description |
| --- | --- |
| `nullable(bool $value = true)` | Autorise les valeurs `NULL` dans la colonne |
| `default(mixed $value)` | Définit une valeur par défaut |
| `unsigned()` | Définit un entier comme non signé (MySQL) |
| `autoIncrement()` | Définit une colonne entière comme auto-incrémentée |
| `startingValue(int $startingValue)` | Définit la valeur de départ d'un auto-incrément (MySQL/PostgreSQL) |
| `useCurrent()` | Utilise `CURRENT_TIMESTAMP` comme valeur par défaut |
| `useCurrentOnUpdate()` | Met à jour la colonne avec `CURRENT_TIMESTAMP` lors d'un `UPDATE` (MySQL) |
| `comment(string $comment)` | Ajoute un commentaire sur la colonne |
| `first()` | Place la colonne en première position lors d'un `ALTER TABLE` (MySQL) |
| `after(string $column)` | Place la colonne après une autre colonne lors d'un `ALTER TABLE` (MySQL) |
| `change()` | Indique que la colonne doit être modifiée au lieu d'être ajoutée |
| `invisible()` | Rend la colonne invisible aux requêtes `SELECT *` (MySQL) |
| `storedAs(string $expression)` | Colonne générée et stockée |
| `virtualAs(string $expression)` | Colonne générée virtuellement |
| `generatedAs(string\|Expression $expression = null)` | Colonne d'identité conforme SQL (PostgreSQL) |
| `always(bool $value = true)` | Modificateur pour `generatedAs()` (PostgreSQL) |
| `persisted()` | Marque une colonne calculée comme persistante |
| `type(string $type)` | Surcharge le type de la colonne |
| `primary()` / `unique()` / `index()` / `fulltext()` / `spatialIndex()` | Déclare un index directement depuis la colonne |

</div>

<a name="index"></a>
## Index

Vous pouvez créer des index soit de manière fluide sur une colonne (`$table->string('email')->unique()`), soit via les méthodes dédiées du `Builder` (indispensables pour les index composites sur plusieurs colonnes) :

```php
$this->create('articles', function (Builder $table) {
    $table->id();
    $table->string('slug');
    $table->string('category');
    $table->text('body');

    $table->unique('slug');
    $table->index(['category', 'slug'], 'idx_category_slug');
    $table->fullText('body');
});
```

Les méthodes d'index retournent une instance de `BlitzPHP\Database\Migration\Definitions\Index` :

- `primary(array|string $columns, ?string $name = null, ?string $algorithm = null)` ;
- `unique(array|string $columns, ?string $name = null, ?string $algorithm = null)` ;
- `index(array|string $columns, ?string $name = null, ?string $algorithm = null)` ;
- `fullText(array|string $columns, ?string $name = null, ?string $algorithm = null)` ;
- `spatialIndex(array|string $columns, ?string $name = null)` ;
- `rawIndex(string $expression, string $name)`.

Sur l'objet `Index`, vous pouvez chaîner des modificateurs spécifiques au SGBD : `algorithm(string $algorithm)`, `deferrable(bool $value = true)`, `initiallyImmediate(bool $value = true)` et `language(string $language)`.

> **Note**  
> Si aucun nom d'index n'est fourni, BlitzPHP génère automatiquement un nom suivant la convention `{table}_{colonnes}_{type}` (par exemple `articles_slug_unique`).

<a name="cles-etrangeres"></a>
## Clés étrangères

BlitzPHP propose deux syntaxes pour définir des contraintes de clés étrangères : la syntaxe complète avec `foreign()` et la syntaxe concise avec `foreignId()` / `foreignUuid()` / `foreignUlid()`.

<a name="syntaxe-concise-avec-foreignid"></a>
### Syntaxe concise (`foreignId`, `foreignIdFor`, `foreignUuid`, `foreignUlid`)

La méthode `foreignId()` crée une colonne `BIGINT` non signée et retourne une instance de `BlitzPHP\Database\Migration\Definitions\ForeignId` (qui étend `Column`) :

```php
$this->create('posts', function (Builder $table) {
    $table->id();

    // Déduit automatiquement la table 'users' et la colonne 'id'
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();

    // Table et colonne explicites
    $table->foreignId('category_id')
        ->nullable()
        ->constrained('categories', 'id')
        ->nullOnDelete()
        ->cascadeOnUpdate();

    // À partir d'une classe de modèle
    $table->foreignIdFor(\App\Models\UserModel::class, 'author_id')
        ->constrained('users');
});
```

Vous disposez également de `foreignUuid(string $column)` et `foreignUlid(string $column, int $length = 26)` pour les clés étrangères basées sur des UUIDs ou ULIDs.

<a name="syntaxe-explicite-avec-foreign"></a>
### Syntaxe explicite (`foreign`)

Si la colonne existe déjà ou nécessite une clé composite, utilisez `foreign()` qui retourne une instance de `BlitzPHP\Database\Migration\Definitions\ForeignKey` :

```php
$this->create('posts', function (Builder $table) {
    $table->id();
    $table->unsignedBigInteger('user_id');

    $table->foreign('user_id')
        ->references('id')
        ->on('users')
        ->onDelete('cascade')
        ->onUpdate('cascade');
});
```

Voici les modificateurs disponibles sur `ForeignKey` :

<div class="overflow-auto">

| Méthode | Action SQL générée |
| --- | --- |
| `onDelete(string $action)` / `onUpdate(string $action)` | Définit librement l'action (`CASCADE`, `SET NULL`, `NO ACTION`, `RESTRICT`, `SET DEFAULT`) |
| `cascadeOnDelete()` / `cascadeOnUpdate()` | `ON DELETE CASCADE` / `ON UPDATE CASCADE` |
| `restrictOnDelete()` / `restrictOnUpdate()` | `ON DELETE RESTRICT` / `ON UPDATE RESTRICT` |
| `nullOnDelete()` / `nullOnUpdate()` | `ON DELETE SET NULL` / `ON UPDATE SET NULL` |
| `noActionOnDelete()` / `noActionOnUpdate()` | `ON DELETE NO ACTION` / `ON UPDATE NO ACTION` |
| `deferrable(bool $value = true)` | Contrainte différable (PostgreSQL) |
| `initiallyImmediate(bool $value = true)` | Vérification immédiate par défaut (PostgreSQL) |

</div>

> **Note**  
> Sous SQLite, le créateur `BlitzPHP\Database\Creator\SQLite` ne prend pas en charge les noms personnalisés de clés étrangères et applique automatiquement le format interne `prefix_table_column_referencecolumn_foreign`.

<a name="modifier-et-supprimer"></a>
## Modifier et supprimer des colonnes, index et tables

Dans une méthode `up()` ou `down()`, utilisez `$this->alter()` pour modifier une table existante :

<a name="ajouter-et-modifier-des-colonnes"></a>
### Ajouter et modifier des colonnes

```php
public function up(): void
{
    $this->alter('users', function (Builder $table) {
        // Ajout d'une colonne
        $table->string('phone', 20)->nullable()->after('email');

        // Modification d'une colonne existante grâce à ->change()
        $table->string('name', 150)->nullable()->change();
    });
}
```

<a name="supprimer-des-colonnes-index-et-cles-etrangeres"></a>
### Supprimer des colonnes, index et clés étrangères

```php
public function up(): void
{
    $this->alter('posts', function (Builder $table) {
        // Supprimer une ou plusieurs colonnes
        $table->dropColumn('subtitle');
        $table->dropColumn(['temp_col1', 'temp_col2']);

        // Supprimer les colonnes helpers
        $table->dropTimestamps();       // created_at, updated_at
        $table->dropSoftDeletes();      // deleted_at
        $table->dropRememberToken();    // remember_token
        $table->dropMorphs('taggable'); // taggable_type, taggable_id + index

        // Supprimer et renommer des index
        $table->dropPrimary();
        $table->dropUnique('posts_slug_unique');
        $table->dropIndex(['category', 'slug']);
        $table->dropFullText('posts_body_fulltext');
        $table->dropSpatialIndex('posts_location_spatialindex');
        $table->renameIndex('old_index_name', 'new_index_name');

        // Supprimer des clés étrangères
        $table->dropForeign(['user_id']);
        $table->dropConstrainedForeignId('category_id'); // Supprime la FK ET la colonne
        $table->dropForeignIdFor(\App\Models\UserModel::class, 'author_id');
        $table->dropConstrainedForeignIdFor(\App\Models\UserModel::class, 'author_id');
    });
}
```

<a name="renommer-et-supprimer-des-tables"></a>
### Renommer et supprimer des tables

```php
// Renommer une table
$this->rename('old_table', 'new_table');

// Supprimer une table
$this->drop('flights');
$this->dropIfExists('flights');
```

> **Note**  
> Chaque SGBD est géré par un créateur dédié dans `BlitzPHP\Database\Creator\` (`MySQL`, `Postgre`, `SQLite`) qui traduit les définitions du `Builder` en requêtes SQL natives. Par exemple, sous SQLite, `dropColumn()`, `modifyColumn()` et `dropForeignKey()` reconstruisent automatiquement la table temporairement tout en préservant les données.

<a name="commandes-klinge"></a>
## Commandes Klinge

BlitzPHP fournit un ensemble complet de commandes Klinge pour gérer le cycle de vie des migrations et administrer vos bases de données.

<a name="executer-les-migrations"></a>
### `migrate`

Exécute toutes les migrations en attente :

```shell
php klinge migrate
```

<div class="overflow-auto">

| Option | Description |
| --- | --- |
| `-g`, `--group` | Groupe de base de données à utiliser |
| `-n`, `--namespace` | Namespace spécifique à migrer (par défaut `APP_NAMESPACE`) |
| `--all` | Migre tous les namespaces enregistrés (ignore `--namespace`) |
| `--show-stats` | Affiche les statistiques d'exécution (total, exécutées, échouées, lot, etc.) |
| `--continue-on-error` | Poursuit l'exécution des migrations suivantes en cas d'erreur |
| `--pretend` | Mode simulation sans modification de la base de données |
| `--seed` | Exécute `db:seed` automatiquement après les migrations |
| `-f`, `--force` | Force l'exécution sans confirmation en environnement de production |

</div>

<a name="annuler-les-migrations"></a>
### `migrate:rollback`

Annule le dernier lot de migrations exécutées (ou un nombre de lots précis) :

```shell
# Annule le dernier lot
php klinge migrate:rollback

# Annule les 2 derniers lots ou cible un lot spécifique
php klinge migrate:rollback --batch=2
```

Options disponibles : `-g/--group`, `-n/--namespace`, `-b/--batch`, `--all`, `--show-stats`, `--continue-on-error`, `-f/--force`.

<a name="reinitialiser-et-reexecuter"></a>
### `migrate:reset` et `migrate:refresh`

- `migrate:reset` annule **toutes** les migrations exécutées (options : `-g/--group`, `-f/--force`) :

```shell
php klinge migrate:reset
```

- `migrate:refresh` annule toutes les migrations puis les réexécute proprement (options : `-n/--namespace`, `--all`, `-g/--group`, `-f/--force`, `--seed`) :

```shell
php klinge migrate:refresh --seed
```

<a name="verifier-le-statut"></a>
### `migrate:status`

Affiche un tableau récapitulatif de toutes les migrations trouvées (date d'exécution, numéro de lot et statut `EXÉCUTÉE` ou `EN ATTENTE`) :

```shell
php klinge migrate:status
php klinge migrate:status --group=testing
```

<a name="commandes-utilitaires-de-base-de-donnees"></a>
### Commandes utilitaires de base de données

En complément des commandes de migration, Klinge propose plusieurs outils pour gérer vos bases de données :

- **`db:create [name]`** : crée un nouveau schéma de base de données (ou fichier SQLite avec `--ext=db` ou `--ext=sqlite`) :

```shell
php klinge db:create ma_base
php klinge db:create database --ext=sqlite
```

- **`db:table [table]`** : inspecte les tables de la base de données (liste des tables, métadonnées des colonnes, aperçu des enregistrements) :

```shell
php klinge db:table --show
php klinge db:table users --metadata
php klinge db:table users --limit-rows=5 --limit-field-value=20 --desc
```

- **`db:backup`** : exporte et sauvegarde votre base de données au format `.sql`, `.gz` ou `.bz2` (nécessite le package `dimtrovich/db-dumper` et utilise les options de `app/Config/dump.php`). Accepte notamment `--path`, `--group`, `--compress`, `--include-tables`, `--exclude-tables`, `--include-views`, `--single-transaction`, `--add-drop-table`, etc. :

```shell
php klinge db:backup --compress=Gzip --exclude-tables=sessions,logs
```

- **`db:restore`** : restaure la base de données à partir d'un fichier de sauvegarde généré par `db:backup` (interactif si `--file` n'est pas précisé) :

```shell
php klinge db:restore
php klinge db:restore --file=storage/app/backups/mon-app-database-backup_20261203231500.sql
```
