---
title: Base de données
---

<a name="introduction"></a>
## Introduction

Tester les interactions avec la base de données est essentiel pour garantir la fiabilité de vos requêtes SQL, de vos [migrations](/docs/{version}/migrations), de vos [repositories](/docs/{version}/repositories) et de vos entités [Wolke ORM](/docs/{version}/wolke).

Avec BlitzPHP et **`blitz-php/spec`**, vous disposez de plusieurs stratégies complémentaires selon le niveau d'isolation souhaité :

- **Assistant `database()` (`BlitzPHP\Spec\Database\DatabaseTester`)** : compatibilité `PDO` et `BlitzPHP\Database`, transactions auto-rollback (`useTransactions()`), exécution de migrations/seeders et assertions fluides (`assertDatabaseHas()`, `assertDatabaseMissing()`, `assertDatabaseCount()`, `assertDatabaseEmpty()`, `assertSoftDeleted()`, `assertNotSoftDeleted()`).
- **Base SQLite en mémoire (`:memory:`) ou base de test dédiée** : idéale pour exécuter de véritables requêtes SQL, valider vos schémas de migration et tester vos relations Wolke à haute vitesse.
- **Isolation par transactions** (`beginTransaction()` / `rollback()`) : permet de restaurer l'état initial de la base après chaque `it()` sans avoir à recréer les tables.
- **`BlitzPHP\Database\Spec\Mock\MockConnection`** : simule une connexion SQL sans serveur ni base réelle pour les tests unitaires purs.
- **Doublures Kahlan (`allow` / `Double`)** : permettent d'isoler des composants comme `DatabaseManager` ou des services métier sans solliciter de connexion physique.

<a name="configuration-environnement-de-test"></a>
## Configuration de l'environnement de test

<a name="groupe-tests-dans-database-php"></a>
### Configurer un groupe de connexion dédié

Dans le fichier `app/Config/database.php`, la clé `'connection'` vaut par défaut `env('db.connection', 'auto')`. Lorsque `'connection'` est à `'auto'`, `BlitzPHP\Database\DatabaseManager` interroge la fonction `environment()` : si un groupe portant le nom de l'environnement actif (`'testing'`) existe, il est sélectionné automatiquement ; sinon, le gestionnaire bascule sur `'default'`.

Vous pouvez déclarer un groupe `'testing'` (ou `'tests'`) utilisant SQLite en mémoire (`:memory:`) ou une base de données dédiée :

```php
<?php

return [
    'connection' => env('db.connection', 'auto'),

    'default' => [
        'driver'    => env('db.default.driver', 'mysql'),
        'hostname'  => env('db.default.hostname', 'localhost'),
        'port'      => env('db.default.port', 3306),
        'username'  => env('db.default.username', 'root'),
        'password'  => env('db.default.password', ''),
        'database'  => env('db.default.database', 'app_db'),
        'debug'     => ! on_prod(),
        'charset'   => 'utf8mb4',
        'collation' => 'utf8mb4_general_ci',
        'prefix'    => env('db.default.prefix', ''),
    ],

    // Groupe sélectionné automatiquement lorsque ENVIRONMENT === 'testing'
    'testing' => [
        'driver'       => env('db.testing.driver', 'sqlite'),
        'database'     => env('db.testing.database', ':memory:'),
        'foreign_keys' => true,
        'debug'        => true,
        'prefix'       => '',
        'options'      => [
            'column_case'  => 'inherit',
            'enable_stats' => false,
            'enable_cache' => false,
        ],
    ],

    // Ou un groupe nommé explicitement 'tests'
    'tests' => [
        'driver'   => env('db.tests.driver', 'mysql'),
        'hostname' => env('db.tests.hostname', '127.0.0.1'),
        'port'     => env('db.tests.port', 3306),
        'username' => env('db.tests.username', 'root'),
        'password' => env('db.tests.password', ''),
        'database' => env('db.tests.database', 'app_testing'),
        'charset'  => 'utf8mb4',
        'prefix'   => 'test_',
        'debug'    => true,
    ],
];
```

> **Note**  
> Sous SQLite, pensez à activer `'foreign_keys' => true` dans la configuration du groupe de test : `BlitzPHP\Database\Connection\SQLite` exécutera automatiquement `PRAGMA foreign_keys = ON` à l'ouverture de la connexion afin de faire respecter vos contraintes d'intégrité référentielle pendant les tests.

<a name="fichier-env-testing"></a>
### Charger un fichier `.env.testing`

La classe `BlitzPHP\Loader\DotEnv` charge `.env` lors de l'amorçage via `Boot::test()`, et prend en charge les fichiers de surcharge (`$overrides`). Pour utiliser des variables dédiées aux tests sans altérer votre `.env` de développement, créez un fichier `.env.testing` à la racine du projet :

```ini
ENVIRONMENT = testing
BLITZ_DEBUG = true

db.connection = tests
db.tests.driver = sqlite
db.tests.database = ":memory:"
```

Dans `spec/bootstrap.php` (ou avant le lancement de vos spécifications), vous pouvez charger explicitement `.env.testing` en surcharge de `.env` à l'aide de `DotEnv::init()` :

```php
use BlitzPHP\Loader\DotEnv;

DotEnv::init(HOME_PATH, '.env', ['.env.testing']);
```

Si vous souhaitez forcer le rechargement des variables d'environnement au cours d'une suite de tests, utilisez la méthode `reload()` sur l'instance singleton :

```php
DotEnv::instance(HOME_PATH)->reload(['.env.testing']);
```

> **Attention**  
> Ne pointez **jamais** votre configuration de test vers votre base de données de développement ou de production. Utilisez soit `:memory:` avec SQLite, soit un schéma dédié (par exemple `mon_projet_test`) avec un utilisateur aux droits restreints.

<a name="simuler-une-connexion-avec-mockconnection"></a>
## Simuler une connexion avec `MockConnection`

Pour tester des classes qui construisent des requêtes SQL ou manipulent un objet de connexion sans exécuter de véritable requête sur un serveur SGBD, BlitzPHP fournit `BlitzPHP\Database\Spec\Mock\MockConnection` (situé dans `database/spec/_support/Mock/MockConnection.php`).

`MockConnection` étend `BlitzPHP\Database\Connection\SQLite` (avec un DSN `sqlite::memory:` et `$escapeChar = ''`) et court-circuite l'exécution réelle des requêtes :

- `shouldReturn(string $method, mixed $return): self` : définit la valeur retournée par une méthode interceptée (notamment `'execute'`).
- `execute(string $sql, array $params = [])` : retourne directement `$this->returnValues['execute']` sans toucher à PDO.
- `getDriver(): string` : retourne le pilote configuré dans `$config['driver']` (`'mysql'` par défaut), ce qui permet de tester la compilation SQL pour différents dialectes.
- `affectedRows(): int` et `numRows(): int` : retournent `1`.
- `insertID(?string $table = null)` : retourne `1`.
- `getVersion(): string` : retourne `'1.0.0'`.
- `error(): array` : retourne `['code' => 0, 'message' => '']`.

```php
<?php

use BlitzPHP\Database\Builder\BaseBuilder;
use BlitzPHP\Database\Spec\Mock\MockConnection;

use function Kahlan\expect;

describe('Tests sans base réelle avec MockConnection', function () {
    beforeEach(function () {
        $this->db = new MockConnection([
            'driver'   => 'mysql',
            'database' => 'mock_db',
            'prefix'   => '',
        ]);
    });

    it('compile une requête SELECT et simule son exécution', function () {
        $this->db->shouldReturn('execute', true);

        $builder = (new BaseBuilder($this->db))
            ->from('users')
            ->where('active', 1)
            ->orderBy('created_at', 'DESC');

        $sql = $builder->getCompiledSelect();

        expect($sql)->toContain('SELECT *');
        expect($sql)->toContain('FROM users');
        expect($sql)->toContain('WHERE active = 1');
    });

    it('simule le pilote et le nom de base de données', function () {
        expect($this->db->getDriver())->toBe('mysql');
        expect($this->db->getVersion())->toBe('1.0.0');

        $this->db->setDatabase('analytics');
        expect($this->db->getDatabase())->toBe('analytics');
    });
});
```

> **Note**  
> Lors des tests utilisant `MockConnection`, veillez à appeler `$db->shouldReturn('execute', ...)` avant toute méthode déclenchant `execute()`, sans quoi l'accès à `$this->returnValues['execute']` lèvera une notice sur clé inexistante.

<a name="migrations-et-seeders-dans-les-tests"></a>
## Exécuter les migrations et seeders dans les tests

Lorsque vos tests reposent sur une véritable base SQLite (`:memory:` ou fichier) ou sur une base MySQL/PostgreSQL dédiée, vous pouvez exécuter vos [migrations](/docs/{version}/migrations) et vos [seeders](/docs/{version}/seeders) directement depuis les hooks Kahlan.

<a name="executer-les-migrations-avec-runner"></a>
### Exécuter les migrations via `Migration\Runner`

La classe `BlitzPHP\Database\Migration\Runner` accepte dans son constructeur le `DatabaseManager`, le nom du groupe de connexion, un tableau associatif de fichiers de migration indexé par namespace, et la configuration des migrations :

```php
<?php

use BlitzPHP\Database\DatabaseManager;
use BlitzPHP\Database\Migration\Runner;

function runTestMigrations(DatabaseManager $dbManager, string $group = 'testing'): Runner
{
    $migrationFiles = glob(APP_PATH . 'Database/Migrations/*.php') ?: [];

    $config = array_merge(config('migrations', []), [
        'enabled' => true,
    ]);

    $runner = new Runner(
        $dbManager,
        $group,
        [APP_NAMESPACE => $migrationFiles],
        $config
    );

    $runner->latest($group);

    return $runner;
}
```

Méthodes principales exposées par `Runner` pour piloter le schéma pendant vos tests :

<div class="overflow-auto">

| Méthode | Description |
|---------|-------------|
| `latest(?string $group = null): int` | Exécute toutes les migrations en attente et retourne le nombre appliqué. |
| `rollback(int $steps = 1, ?string $group = null): int` | Annule les `$steps` derniers lots de migrations. |
| `reset(?string $group = null): int` | Annule toutes les migrations exécutées. |
| `refresh(?string $group = null): array` | Appelle `reset()` puis `latest()` et retourne `['reset' => int, 'latest' => int]`. |
| `getHistory(?string $group = null): array` | Retourne la liste des entrées enregistrées dans la table d'historique. |

</div>

Vous pouvez également préparer une base de test persistante depuis la ligne de commande avec [Klinge](/docs/{version}/klinge) :

```bash
php klinge migrate:refresh --group=testing --seed
```

<a name="executer-les-seeders"></a>
### Peupler les tables via `Seeder`

Une fois le schéma créé par `Runner`, instanciez vos classes étendant `BlitzPHP\Database\Seeder\Seeder` en leur passant la connexion active (`BaseConnection`), activez le mode silencieux avec `setSilent(true)` pour ne pas polluer la sortie Kahlan, puis appelez `execute()` :

```php
<?php

use App\Database\Seeds\DatabaseSeeder;
use App\Database\Seeds\RoleSeeder;

beforeAll(function () {
    $this->dbManager = service('dbManager');
    $this->db        = $this->dbManager->connect('testing');

    $this->runner = runTestMigrations($this->dbManager, 'testing');

    (new RoleSeeder($this->db))
        ->setSilent(true)
        ->execute();
});
```

> **Note**  
> Utilisez toujours `execute()` plutôt que `run()` lorsque vous appelez un seeder individuel dans vos tests : `execute()` invoque `run()` puis exécute les insertions différées enregistrées via `$this->table(...)->data(...)` ou `$this->table(...)->columns(...)->rows(...)`. Si vous utilisez un seeder orchestrateur qui appelle d'autres seeders via `$this->call(...)`, privilégiez `$this->db->table(...)->insert(...)` ou `bulkInsert()` dans les sous-seeders.

<a name="isolation-par-transactions"></a>
## Isolation des tests via transactions

Recréer et migrer toute la base de données avant chaque `it()` ralentit considérablement une suite de tests. Le schéma recommandé consiste à :

1. Exécuter les migrations (et éventuellement les données de référence immuables) **une seule fois** dans `beforeAll()`.
2. Démarrer une transaction avant chaque test dans `beforeEach()` avec `$db->beginTransaction()`.
3. Annuler la transaction après chaque test dans `afterEach()` avec `$db->rollback()`.

```php
<?php

use BlitzPHP\Database\DatabaseManager;

describe('Tests isolés par transaction', function () {
    beforeAll(function () {
        $this->dbManager = new DatabaseManager();
        $this->db        = $this->dbManager->connect('testing');

        $this->runner = runTestMigrations($this->dbManager, 'testing');
    });

    beforeEach(function () {
        $this->db->beginTransaction();
    });

    afterEach(function () {
        $this->db->rollback();
    });

    afterAll(function () {
        $this->runner->reset('testing');
        $this->dbManager->closeAll();
    });

    it('insère un utilisateur sans polluer les tests suivants', function () {
        $this->db->table('users')->insert([
            'name'  => 'Alice',
            'email' => 'alice@exemple.com',
        ]);

        $count = $this->db->table('users')->countAllResults();
        expect($count)->toBe(1);
    });

    it('démarre le test suivant avec une table vide', function () {
        $count = $this->db->table('users')->countAllResults();
        expect($count)->toBe(0);
    });
});
```

<a name="transactions-imbriquees-et-savepoints"></a>
### Transactions imbriquées et points de sauvegarde (`SAVEPOINT`)

Si le code applicatif que vous testez ouvre lui-même une transaction (via `$db->beginTransaction()` ou `$db->transaction(fn () => ...)`), `BlitzPHP\Database\Connection\BaseConnection` gère automatiquement la profondeur des transactions (`$transDepth`) à l'aide de **savepoints SQL** (`SAVEPOINT` / `RELEASE SAVEPOINT` / `ROLLBACK TO SAVEPOINT`).

Ainsi, le `beginTransaction()` ouvert dans `beforeEach()` passe `$transDepth` à `1`, toute transaction interne du code testé crée un savepoint au niveau `2`, et le `rollback()` final dans `afterEach()` annule l'intégralité des modifications en base.

> **Attention**  
> Sous MySQL et PostgreSQL, les instructions DDL (`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`, `TRUNCATE`) provoquent un **commit implicite** de la transaction en cours. N'exécutez jamais de migration ou de `truncate()` à l'intérieur d'un test isolé par `beginTransaction()` / `rollback()`.

<a name="tester-query-builder-et-models"></a>
## Tester le Query Builder et les Repositories (`Model`)

<a name="tester-le-query-builder"></a>
### Tester le Query Builder (`BaseBuilder`)

Vous pouvez tester aussi bien le SQL compilé (sans exécution, avec `getCompiledSelect()`, `getCompiledInsert()`, `getCompiledUpdate()`, `getCompiledDelete()`) que l'exécution réelle des requêtes sur SQLite `:memory:` :

```php
<?php

use BlitzPHP\Database\DatabaseManager;

use function Kahlan\expect;

describe('Query Builder / Articles', function () {
    beforeAll(function () {
        $this->db = (new DatabaseManager())->connect([
            'driver'   => 'sqlite',
            'database' => ':memory:',
        ]);

        $this->db->query('
            CREATE TABLE posts (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL,
                published INTEGER DEFAULT 0,
                views INTEGER DEFAULT 0
            )
        ');
    });

    beforeEach(function () {
        $this->db->beginTransaction();
    });

    afterEach(function () {
        $this->db->rollback();
    });

    it('filtre uniquement les articles publiés triés par vues', function () {
        $this->db->table('posts')->bulkInsert([
            ['title' => 'Brouillon', 'published' => 0, 'views' => 100],
            ['title' => 'Article A', 'published' => 1, 'views' => 25],
            ['title' => 'Article B', 'published' => 1, 'views' => 80],
        ]);

        $published = $this->db->table('posts')
            ->where('published', 1)
            ->orderBy('views', 'DESC')
            ->result();

        expect($published)->toHaveLength(2);
        expect($published[0]->title)->toBe('Article B');
        expect($published[1]->title)->toBe('Article A');
    });
});
```

<a name="tester-blitzphp-database-model"></a>
### Tester un Repository (`BlitzPHP\Database\Model`)

Les classes étendant `BlitzPHP\Database\Model` reçoivent dans leur constructeur un `ConnectionResolverInterface` (tel que `DatabaseManager`) et optionnellement une `ConnectionInterface` directe. Cette signature facilite grandement l'injection d'une connexion de test isolée :

```php
<?php

use App\Models\UserModel;
use BlitzPHP\Database\DatabaseManager;

use function Kahlan\expect;

describe('Models / UserModel', function () {
    beforeAll(function () {
        $this->manager = new DatabaseManager();
        $this->db      = $this->manager->connect([
            'driver'   => 'sqlite',
            'database' => ':memory:',
        ]);

        $this->db->query('
            CREATE TABLE users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                email TEXT NOT NULL UNIQUE,
                created_at TEXT NULL,
                updated_at TEXT NULL,
                deleted_at TEXT NULL
            )
        ');

        $this->model = new UserModel($this->manager, $this->db);
    });

    beforeEach(function () {
        $this->db->beginTransaction();
    });

    afterEach(function () {
        $this->db->rollback();
    });

    it('crée, retrouve et supprime logiquement un utilisateur', function () {
        $id = $this->model->create([
            'name'  => 'Marc',
            'email' => 'marc@exemple.com',
        ]);

        $user = $this->model->find($id);
        expect($user['name'])->toBe('Marc');
        expect($user['created_at'])->not->toBeNull();

        // Suppression logique (si $useSoftDeletes = true)
        $this->model->remove($id);

        expect($this->model->find($id))->toBeNull();
        expect($this->model->withDeleted()->find($id))->not->toBeNull();
    });
});
```

<a name="tester-wolke-orm"></a>
## Tester les entités et relations Wolke ORM

Dans les tests unitaires et d'intégration utilisant **Wolke ORM** (`BlitzPHP\Wolke\Entity` et `BlitzPHP\Wolke\Model`), configurez le résolveur de connexion et, si vos entités déclenchent des événements ou des observateurs, le répartiteur d'événements dans `beforeAll()` :

```php
<?php

use BlitzPHP\Database\DatabaseManager;
use BlitzPHP\Wolke\Model;
use BlitzPHP\Wolke\Observers\Dispatcher;

beforeAll(function () {
    $this->dbManager = new DatabaseManager();
    $this->db        = $this->dbManager->connect([
        'driver'       => 'sqlite',
        'database'     => ':memory:',
        'foreign_keys' => true,
    ]);

    // Associe le résolveur et le dispatcher à toutes les entités Wolke
    Model::setConnectionResolver($this->dbManager);
    Model::setEventDispatcher(new Dispatcher());
});
```

> **Note**  
> Si vous utilisez une connexion ad-hoc (passée sous forme de tableau à `connect([...])`), pensez à l'enregistrer sous le nom attendu par vos entités (par exemple `'default'` ou `'testing'`) ou à configurer le groupe `'testing'` dans `app/Config/database.php` afin que `Model::resolveConnection()` résolve automatiquement la bonne connexion.

Voici un exemple complet testant des entités `User` et `Post` liées par une relation `HasMany` / `BelongsTo` :

```php
<?php

use App\Entities\Post;
use App\Entities\User;
use BlitzPHP\Database\DatabaseManager;
use BlitzPHP\Wolke\Model;
use BlitzPHP\Wolke\Observers\Dispatcher;

use function Kahlan\expect;

describe('Wolke / Relations User <-> Post', function () {
    beforeAll(function () {
        allow('config')->toBeCalled()->with('database')->andReturn([
            'connection' => 'testing',
            'testing'    => [
                'driver'       => 'sqlite',
                'database'     => ':memory:',
                'foreign_keys' => true,
            ],
        ]);

        $this->dbManager = new DatabaseManager();
        $this->db        = $this->dbManager->connection('testing');

        Model::setConnectionResolver($this->dbManager);
        Model::setEventDispatcher(new Dispatcher());

        $this->db->query('
            CREATE TABLE users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                email TEXT NOT NULL,
                created_at TEXT NULL,
                updated_at TEXT NULL
            )
        ');

        $this->db->query('
            CREATE TABLE posts (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                title TEXT NOT NULL,
                published INTEGER DEFAULT 0,
                created_at TEXT NULL,
                updated_at TEXT NULL,
                FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
            )
        ');
    });

    beforeEach(function () {
        $this->db->beginTransaction();
    });

    afterEach(function () {
        $this->db->rollback();
    });

    it('crée des articles associés et les charge avec eager loading', function () {
        $user = User::create([
            'name'  => 'Claire',
            'email' => 'claire@exemple.com',
        ]);

        $user->posts()->createMany([
            ['title' => 'Premier article', 'published' => 1],
            ['title' => 'Brouillon', 'published' => 0],
        ]);

        $loadedUser = User::with(['posts' => fn ($query) => $query->where('published', 1)])
            ->find($user->id);

        expect($loadedUser->relationLoaded('posts'))->toBe(true);
        expect($loadedUser->posts)->toHaveLength(1);
        expect($loadedUser->posts->first()->title)->toBe('Premier article');
    });

    it('filtre les utilisateurs ayant au moins un article publié avec whereHas', function () {
        $author = User::create(['name' => 'Paul', 'email' => 'paul@exemple.com']);
        $reader = User::create(['name' => 'Luc', 'email' => 'luc@exemple.com']);

        $author->posts()->create(['title' => 'Publié', 'published' => 1]);

        $authors = User::whereHas('posts', fn ($q) => $q->where('published', 1))->get();

        expect($authors)->toHaveLength(1);
        expect($authors->first()->id)->toBe($author->id);
    });
});
```

<a name="references-d-architecture-des-tests"></a>
## Références d'architecture des tests internes

Les spécifications officielles du package `blitz-php/database` offrent deux modèles d'architecture complémentaires pour structurer vos propres tests.

<a name="tester-databasemanager"></a>
### Tester la résolution de connexions (`DatabaseManager.spec.php`)

Dans `database/spec/DatabaseManager.spec.php`, `BlitzPHP\Database\DatabaseManager` est testé en interceptant l'appel global `config('database')` avec la fonction `allow()` de Kahlan. Cela permet de vérifier la sélection de la connexion par défaut, le partage d'instances (`connection()`), la création d'instances isolées (`connect('default', false)`), le parsing de configuration ad-hoc (`connectionInfo()`), le changement de connexion par défaut (`setDefaultConnection()`) et la fermeture (`closeAll()`) sans dépendre du fichier `app/Config/database.php` réel :

```php
<?php

use BlitzPHP\Database\Builder\BaseBuilder;
use BlitzPHP\Database\Connection\MySQL;
use BlitzPHP\Database\Connection\SQLite;
use BlitzPHP\Database\DatabaseManager;

use function Kahlan\expect;

describe('Database / DatabaseManager', function () {
    beforeEach(function () {
        $this->manager = new DatabaseManager();

        // Mock de la fonction globale config() pour isoler la configuration
        allow('config')->toBeCalled()->with('database')->andReturn([
            'default' => [
                'driver'   => 'mysql',
                'hostname' => 'localhost',
                'database' => 'test',
                'username' => 'root',
                'password' => '',
                'prefix'   => '',
            ],
            'test' => [
                'driver'   => 'sqlite',
                'database' => ':memory:',
                'prefix'   => '',
            ],
        ]);
    });

    it('résout la connexion par défaut et les connexions nommées', function () {
        expect($this->manager->connection())->toBeAnInstanceOf(MySQL::class);
        expect($this->manager->connection('test'))->toBeAnInstanceOf(SQLite::class);
    });

    it('partage les connexions par défaut mais permet des connexions isolées', function () {
        expect($this->manager->connection())->toBe($this->manager->connection());
        expect($this->manager->connect('default', false))
            ->not->toBe($this->manager->connect('default', false));
    });

    it('crée un builder et gère la connexion active', function () {
        $connection = $this->manager->connection('test');

        expect($this->manager->builder($connection))->toBeAnInstanceOf(BaseBuilder::class);
        expect($this->manager->activeConnection())->toBeAnInstanceOf(SQLite::class);

        $this->manager->closeAll();
        expect($this->manager->getConnections())->toBe([]);
    });
});
```

<a name="tester-les-utilitaires-sql-purs"></a>
### Tester les utilitaires SQL sans connexion (`Utils.spec.php`)

À l'opposé, `database/spec/Utils.spec.php` illustre le test unitaire pur de la classe `BlitzPHP\Database\Utils` qui ne nécessite ni configuration, ni PDO, ni mock. Isoler la logique de parsing ou de transformation dans des classes statiques ou pures permet d'obtenir des tests instantanés et déterministes :

```php
<?php

use BlitzPHP\Database\Utils;

use function Kahlan\expect;

describe('Database / Utils', function () {
    it('détecte les fonctions et requêtes d\'écriture SQL', function () {
        expect(Utils::isSqlFunction('COUNT'))->toBe(true);
        expect(Utils::isSqlFunction('NOW'))->toBe(true);
        expect(Utils::isSqlFunction('RANDOM'))->toBe(false);

        expect(Utils::isWritableSql('SELECT * FROM users'))->toBe(false);
        expect(Utils::isWritableSql('INSERT INTO users'))->toBe(true);
        expect(Utils::isWritableSql('UPDATE users SET'))->toBe(true);
    });

    it('traduit et inverse les opérateurs et expressions SQL', function () {
        expect(Utils::translateOperator('%'))->toBe('LIKE');
        expect(Utils::translateOperator('@'))->toBe('IN');
        expect(Utils::invertOperator('<'))->toBe('>=');

        expect(Utils::extractOperatorFromColumn('id >'))->toBe(['id', '>']);
        expect(Utils::parseExpression('status IN (1,2,3)'))->toBe(['status', 'IN', [1, 2, 3]]);
        expect(Utils::castValue('123.45'))->toBe(123.45);
    });
});
```

<a name="assistant-databasetester"></a>
## Utiliser l'assistant `database()` de `blitz-php/spec`

Le helper global `database($connection = null)` (acceptant une connexion `PDO`, une `BaseConnection` / `DatabaseManager` BlitzPHP ou le nom d'un groupe configuré) simplifie l'isolation transactionnelle et les assertions SQL :

```php
<?php

describe('Base de données / Utilisateurs', function (): void {
    beforeEach(function (): void {
        // Démarre une transaction et enregistre un rollback automatique en afterEach()
        $this->db = database('testing')->useTransactions();
    });

    it('vérifie la persistance et la suppression logique', function (): void {
        $this->db->connection()->table('users')->insert([
            'name'  => 'Alice',
            'email' => 'alice@example.com',
        ]);

        $this->db
            ->assertDatabaseCount('users', 1)
            ->assertDatabaseHas('users', ['email' => 'alice@example.com'])
            ->assertNotSoftDeleted('users', ['email' => 'alice@example.com'])
            ->assertDatabaseMissing('users', ['email' => 'inconnu@example.com']);
    });

    it('repart d\'une table vide au test suivant', function (): void {
        $this->db->assertDatabaseEmpty('users');
    });
});
```

Méthodes principales exposées par `DatabaseTester` :
- **Cycle de vie** : `beginTransaction()`, `rollback()`, `useTransactions()`, `migrate(string $group = 'testing', ?array $namespaces = null)`, `refreshDatabase(string $group = 'testing', ?array $namespaces = null)`, `seed(string|object $seeder)`.
- **Assertions** : `assertDatabaseHas($table, $criteria)`, `assertDatabaseMissing($table, $criteria)`, `assertDatabaseCount($table, $expected, $criteria = [])`, `assertDatabaseEmpty($table)`, `assertSoftDeleted($table, $criteria, $col = 'deleted_at')`, `assertNotSoftDeleted($table, $criteria, $col = 'deleted_at')`.
