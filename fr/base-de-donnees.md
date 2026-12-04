---
title: Démarrer
---

<a name="introduction"></a>
## Introduction

BlitzPHP intègre une couche d'abstraction de base de données complète et expressive via le package `blitz-php/database`. Construite autour de **PDO**, elle prend en charge nativement **MySQL**, **PostgreSQL** et **SQLite** et met à votre disposition :

- Un gestionnaire de connexions multiples et dynamiques (`DatabaseManager`) ;
- Une interface directe d'exécution de requêtes SQL préparées, de transactions et d'inspection de métadonnées (`BaseConnection`) ;
- Un [Query Builder](/docs/{version}/query-builder) fluide et indépendant du moteur de base de données (`BaseBuilder`) ;
- Des outils de gestion de schéma, de [migrations](/docs/{version}/migrations), de [seeders](/docs/{version}/seeders) et de [repositories](/docs/{version}/repositories).

<a name="installation"></a>
## Installation

Le composant `blitz-php/database` nécessite **PHP 8.2+** ainsi que l'extension **PDO** (`ext-pdo`) et le pilote PDO correspondant à votre SGBD (`pdo_mysql`, `pdo_pgsql` ou `pdo_sqlite`).

Si vous utilisez `blitz-php/database` de manière autonome ou s'il n'est pas encore installé dans votre projet, ajoutez-le via Composer :

```bash
composer require blitz-php/database
```

Si vous souhaitez également utiliser les services d'exportation et d'importation de sauvegardes (`dbExporter` et `dbImporter`), installez le package suggéré :

```bash
composer require dimtrovich/db-dumper
```

Lors de l'intégration dans un projet BlitzPHP, publiez les fichiers de configuration (`database.php`, `dump.php` et `migrations.php`) dans `app/Config/` à l'aide de [Klinge](/docs/{version}/klinge) :

```bash
php klinge publish
```

<a name="configuration"></a>
## Configuration

La configuration de vos connexions à la base de données se trouve dans le fichier `app/Config/database.php`. Ce fichier retourne un tableau associatif définissant la stratégie de sélection de connexion ainsi que les différents **groupes de connexion** de votre application.

<a name="structure-du-fichier-de-configuration"></a>
### Structure du fichier de configuration

Voici la structure par défaut du fichier `app/Config/database.php` :

```php
<?php

return [
    /**
     * Groupe de connexion à utiliser par défaut.
     *
     * Si défini à 'auto', le groupe correspondant à l'environnement courant
     * ('production', 'development', etc.) est utilisé s'il existe, sinon 'default'.
     */
    'connection' => env('db.connection', 'auto'),

    /**
     * Groupe de connexion par défaut
     */
    'default' => [
        'driver'    => env('db.default.driver', 'mysql'),
        'port'      => env('db.default.port', 3306),
        'hostname'  => env('db.default.hostname', 'localhost'),
        'username'  => env('db.default.username', 'root'),
        'password'  => env('db.default.password', ''),
        'database'  => env('db.default.database', 'test'),
        'debug'     => ! on_prod(),
        'charset'   => 'utf8mb4',
        'collation' => 'utf8mb4_general_ci',
        'prefix'    => env('db.default.prefix', ''),

        'options' => [
            'column_case'  => 'inherit',
            'enable_stats' => false,
            'enable_cache' => true,
        ],
    ],
];
```

<a name="selection-automatique-par-environnement"></a>
### Sélection automatique par environnement

Lorsque la clé `'connection'` vaut `'auto'`, `BlitzPHP\Database\DatabaseManager` interroge la fonction `environment()` pour déterminer le nom du groupe à charger :

- Si un groupe portant le nom de l'environnement actif existe (par exemple `'production'`, `'development'` ou `'testing'`), il est utilisé automatiquement.
- Sinon, BlitzPHP bascule sur le groupe `'default'`.

Vous pouvez également définir directement vos paramètres sensibles dans le fichier `.env` à la racine du projet :

```ini
db.connection = default

db.default.driver = mysql
db.default.hostname = localhost
db.default.port = 3306
db.default.database = blitzapp
db.default.username = root
db.default.password = secret
db.default.prefix =
```

> **Note**  
> Vous pouvez inspecter la configuration active de la base de données à tout moment depuis le terminal avec la commande `php klinge config:check database`.

<a name="options-de-configuration"></a>
### Options de configuration

Le tableau ci-dessous récapitule l'ensemble des clés prises en charge par un groupe de connexion :

<div class="overflow-auto">

Clé | Type | Description
------------- | ------------- | -------------
`driver` | `string` | Pilote de base de données : `'mysql'` (ou `'pdomysql'`), `'pgsql'` / `'postgre'` / `'postgresql'`, ou `'sqlite'`.
`hostname` | `string` | Adresse du serveur de base de données (ex. `'localhost'`, `'127.0.0.1'`).
`port` | `int` | Port de connexion (ex. `3306` pour MySQL, `5432` pour PostgreSQL).
`username` | `string` | Nom d'utilisateur pour l'authentification.
`password` | `string` | Mot de passe de l'utilisateur.
`database` | `string` | Nom de la base de données, ou chemin vers le fichier SQLite (ou `':memory:'`).
`dsn` | `string` | Chaîne DSN PDO native ou URI DSN universelle (ex. `mysql://user:pass@host:3306/db`).
`charset` | `string` | Jeu de caractères utilisé par la connexion (ex. `'utf8mb4'`, `'utf8'`).
`collation` | `string` | Interclassement (MySQL uniquement, ex. `'utf8mb4_general_ci'`).
`strict_on` | `bool` | Active le mode strict SQL sur MySQL (`SET sql_mode = 'STRICT_ALL_TABLES'`).
`schema` | `string` | Schéma par défaut sur PostgreSQL (`'public'` par défaut).
`foreign_keys` | `bool` | Active la vérification des clés étrangères sur SQLite (`PRAGMA foreign_keys = ON`).
`prefix` | `string` | Préfixe ajouté automatiquement aux noms de tables via le Query Builder et les métadonnées.
`debug` | `bool` | Active ou désactive le mode débogage (par défaut `! on_prod()`).
`options` | `array` | Options complémentaires (`column_case`, `enable_stats`, `enable_cache`).

</div>

<a name="pilotes-et-exemples-de-configuration"></a>
### Pilotes et exemples de configuration

<a name="mysql"></a>
#### MySQL / MariaDB

```php
'mysql_main' => [
    'driver'    => 'mysql',
    'hostname'  => '127.0.0.1',
    'port'      => 3306,
    'username'  => 'app_user',
    'password'  => 'secret',
    'database'  => 'blitz_app',
    'charset'   => 'utf8mb4',
    'collation' => 'utf8mb4_unicode_ci',
    'strict_on' => true,
    'prefix'    => 'bp_',
],
```

<a name="postgresql"></a>
#### PostgreSQL

Le pilote PostgreSQL accepte les identifiants `'pgsql'`, `'postgre'` et `'postgresql'` :

```php
'pgsql_main' => [
    'driver'   => 'pgsql',
    'hostname' => '127.0.0.1',
    'port'     => 5432,
    'username' => 'postgres',
    'password' => 'secret',
    'database' => 'blitz_app',
    'schema'   => 'public',
    'charset'  => 'utf8',
    'prefix'   => '',
],
```

<a name="sqlite"></a>
#### SQLite

Pour SQLite, indiquez soit `':memory:'` pour une base en mémoire, soit le chemin du fichier de base de données :

```php
'sqlite_file' => [
    'driver'       => 'sqlite',
    'database'     => 'database.sqlite',
    'foreign_keys' => true,
    'prefix'       => '',
],

'sqlite_memory' => [
    'driver'       => 'sqlite',
    'database'     => ':memory:',
    'foreign_keys' => true,
],
```

> **Note**  
> Si le paramètre `database` d'une connexion SQLite ne contient pas de séparateur de dossier (`/` ou `\`) et n'est pas `':memory:'`, `DatabaseManager` le place automatiquement dans `APP_STORAGE_PATH` lorsque cette constante est définie. Vérifiez également que le répertoire cible est accessible en écriture.

<a name="configuration-par-dsn"></a>
#### Configuration via une chaîne DSN

Vous pouvez fournir un DSN universel sous forme d'URL dans la clé `'dsn'`. `DatabaseManager` extrait automatiquement le pilote, l'hôte, le port, les identifiants, le nom de la base et les paramètres de requête :

```php
'analytics' => [
    'dsn'    => 'mysql://analyst:secret@db.example.com:3306/analytics?charset=utf8mb4&strict_on=true',
    'prefix' => 'an_',
],
```

Il est également possible de passer un DSN PDO natif (par exemple `'mysql:host=localhost;dbname=app;charset=utf8mb4'` avec `'driver' => 'mysql'`).

<a name="connexion-a-la-base-de-donnees"></a>
## Connexion à la base de données

BlitzPHP met à votre disposition plusieurs façons d'obtenir une instance de connexion (`BlitzPHP\Database\Connection\BaseConnection`). Toutes reposent en interne sur le gestionnaire `BlitzPHP\Database\DatabaseManager`.

<a name="via-le-helper-db"></a>
### Via la fonction helper `db()`

La fonction globale `db()` est le moyen le plus rapide d'obtenir une connexion :

```php
// Connexion par défaut (partagée)
$db = db();

// Connexion vers un groupe spécifique défini dans app/Config/database.php
$analytics = db('analytics');

// Nouvelle instance non partagée
$isolated = db('default', shared: false);
```

<a name="via-le-service-database"></a>
### Via les services

Vous pouvez également résoudre la connexion ou le gestionnaire via le [système de services](/docs/{version}/services) :

```php
use BlitzPHP\Database\Config\Services;

// Via la fonction globale service()
$db      = service('database');
$manager = service('dbManager');

// Ou via la classe Services
$db      = Services::database('default');
$manager = Services::dbManager();
```

<a name="via-la-facade-db"></a>
### Via la façade `Db`

Pour une syntaxe statique concise dans vos contrôleurs ou routes, vous pouvez utiliser la [façade](/docs/{version}/facades) `BlitzPHP\Facades\Db`, qui pointe vers l'instance partagée du service `database` :

```php
use BlitzPHP\Facades\Db;

$users = Db::query('SELECT * FROM users WHERE active = ?', [1])->resultObject();

// Accès direct au Query Builder depuis la façade Db
$admins = Db::table('users')->where('role', 'admin')->collect();
```

De la même manière, la façade `BlitzPHP\Facades\Builder` cible le service `builder` pour accéder au [Query Builder](/docs/{version}/query-builder).

> **Note**  
> Comme pour toutes les façades BlitzPHP, `Db` utilise toujours l'instance **partagée** de la connexion par défaut. Si vous devez cibler un autre groupe ou obtenir une instance isolée, utilisez `db('autre_groupe')` ou `service('database', 'autre_groupe', false)`.

<a name="via-le-gestionnaire-databasemanager"></a>
### Via `DatabaseManager`

Si vous utilisez `blitz-php/database` hors du framework complet ou si vous injectez le gestionnaire de connexions (`BlitzPHP\Contracts\Database\ConnectionResolverInterface`), vous pouvez manipuler directement `BlitzPHP\Database\DatabaseManager` :

```php
use BlitzPHP\Database\DatabaseManager;

$manager = new DatabaseManager();

// Récupère ou ouvre la connexion par défaut
$default = $manager->connection();

// Ouvre une connexion nommée ou ad-hoc
$reporting = $manager->connect('reporting');

// Récupère la dernière connexion utilisée
$active = $manager->activeConnection();

// Crée un Query Builder lié à une connexion
$builder = $manager->builder($reporting);
```

> **Note**  
> La connexion PDO réelle est établie de manière paresseuse (*lazy loading*) uniquement lors de la première requête ou lors d'un appel explicite à `$db->initialize()` ou `$db->getConnection()`.

<a name="connexions-multiples-et-changement-dynamique"></a>
## Connexions multiples et changement dynamique

<a name="configurer-et-utiliser-plusieurs-groupes"></a>
### Configurer et utiliser plusieurs groupes

Dans `app/Config/database.php`, vous pouvez déclarer autant de groupes de connexion que nécessaire :

```php
return [
    'connection' => env('db.connection', 'default'),

    'default' => [
        'driver'   => 'mysql',
        'hostname' => 'localhost',
        'username' => 'root',
        'password' => '',
        'database' => 'app_main',
    ],

    'reporting' => [
        'driver'   => 'pgsql',
        'hostname' => '10.0.0.12',
        'port'     => 5432,
        'username' => 'readonly',
        'password' => 'secret',
        'database' => 'warehouse',
    ],
];
```

Vous pouvez ensuite interroger chaque base indépendamment :

```php
$users  = db('default')->table('users')->collect();
$orders = db('reporting')->table('orders_summary')->collect();
```

<a name="connexion-a-la-volee-avec-un-tableau"></a>
### Connexion à la volée avec un tableau

Les méthodes `db()` et `DatabaseManager::connect()` acceptent également un tableau de configuration ad-hoc :

```php
$tempDb = db([
    'driver'   => 'sqlite',
    'database' => ':memory:',
]);

$tempDb->statement('CREATE TABLE logs (id INTEGER PRIMARY KEY, message TEXT)');
```

<a name="changer-de-groupe-ou-de-base-dynamiquement"></a>
### Changer de groupe ou de base dynamiquement

Vous pouvez modifier le groupe par défaut du gestionnaire à l'exécution ou inspecter les connexions ouvertes :

```php
$manager = service('dbManager');

// Changer la connexion par défaut
$manager->setDefaultConnection('reporting');

// Lister les connexions déjà ouvertes
$names = $manager->getConnectionNames();

// Récupérer une connexion ouverte par son nom
$conn = $manager->getConnection('reporting');

// Fermer toutes les connexions ouvertes
$manager->closeAll();
```

Sur une connexion MySQL existante, il est également possible de basculer vers une autre base de données sur le même serveur avec `setDatabase()` :

```php
$db = db('default');
$db->setDatabase('app_archive');
```

Enfin, pour forcer la réouverture d'une connexion, créer une connexion persistante ou accéder à l'objet `\PDO` sous-jacent :

```php
$db->reconnect();            // Ferme puis réinitialise la connexion PDO
$pdo = $db->getConnection(); // Retourne l'instance \PDO initialisée
$persistentPdo = $db->persistentConnect();
$db->close();                // Ferme la connexion
```

<a name="executer-une-premiere-requete"></a>
## Exécuter une première requête

Une fois votre base de données configurée, vous pouvez exécuter des requêtes depuis n'importe quel [contrôleur](/docs/{version}/controleurs) ou service.

Voici un exemple complet utilisant à la fois une requête SQL brute et le [Query Builder](/docs/{version}/query-builder) :

```php
<?php

namespace App\Controllers;

use BlitzPHP\Facades\Db;

class UserController extends AppController
{
    public function index()
    {
        // 1. Requête SQL préparée via la façade Db
        $activeUsers = Db::query(
            'SELECT id, name, email FROM users WHERE active = ? ORDER BY name ASC',
            [1]
        )->resultObject();

        // 2. Même requête avec le Query Builder via le helper db()
        $admins = db()
            ->table('users')
            ->select('id, name, email')
            ->where('role', 'admin')
            ->orderBy('name', 'ASC')
            ->collect();

        return view('users/index', [
            'users'  => $activeUsers,
            'admins' => $admins,
        ]);
    }
}
```

Pour aller plus loin :

- Consultez [Travailler avec la bdd](/docs/{version}/travailler-avec-la-bdd) pour maîtriser les requêtes préparées, les objets `Result`, les transactions, l'échappement et les métadonnées.
- Consultez [Query Builder](/docs/{version}/query-builder) pour construire des requêtes complexes de lecture, d'écriture et d'agrégation en PHP.
