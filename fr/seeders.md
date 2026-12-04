---
title: Seeders
---

<a name="introduction"></a>
## Introduction

Les *seeders* permettent de peupler votre base de données avec des données initiales (rôles, paramètres par défaut, compte administrateur) ou des jeux de données factices pour le développement et les tests.

Dans BlitzPHP, les seeders étendent la classe `BlitzPHP\Database\Seeder\Seeder` et sont placés par défaut dans `app/Database/Seeds/` (ou `app/Database/Seeders/`). Le système de seeding combine :

- **`Seeder`** : la classe orchestrant le remplissage d'une ou plusieurs tables et l'appel d'autres seeders ;
- **`Seed`** : un constructeur fluide (`$this->table(...)`) dédié au remplissage d'une table par lots (*bulk insert*) ;
- **`Factory` & Faker** : une intégration native de la bibliothèque `Faker` accessible via `$this->faker`, avec gestion des valeurs uniques, optionnelles et des relations entre tables.

<a name="creer-un-seeder"></a>
## Créer un seeder

Utilisez la commande [Klinge](/docs/{version}/klinge) `make:seeder` pour générer un nouveau fichier seeder dans `app/Database/Seeds/` :

```shell
php klinge make:seeder UserSeeder
```

Les options disponibles pour `make:seeder` sont les suivantes :

<div class="overflow-auto">

| Option | Description |
| --- | --- |
| `--namespace` | Définit l'espace de noms racine (par défaut `APP_NAMESPACE`) |
| `--suffix` | Ajoute `Seeder` au nom de la classe (ex: `User` => `UserSeeder`) |
| `--force` | Force l'écrasement du fichier s'il existe déjà |

</div>

Voici le squelette généré :

```php
<?php

namespace App\Database\Seeds;

use BlitzPHP\Database\Seeder\Seeder;

class UserSeeder extends Seeder
{
    public function run(): void
    {
        //
    }
}
```

<a name="definir-les-donnees-a-inserer"></a>
## Définir les données à insérer

À l'intérieur de la méthode `run()`, utilisez `$this->table(string $table)` pour obtenir une instance de `BlitzPHP\Database\Seeder\Seed` associée à la table ciblée.

<a name="inserer-des-donnees-brutes"></a>
### Insérer des données brutes (`data`)

Pour insérer des enregistrements fixes (comme des rôles ou des catégories de référence), utilisez la méthode `data(array $data)` :

```php
<?php

namespace App\Database\Seeds;

use BlitzPHP\Database\Seeder\Seeder;

class RoleSeeder extends Seeder
{
    public function run(): void
    {
        $this->table('roles')
            ->truncate() // Vide la table avant l'insertion
            ->data([
                ['name' => 'admin', 'label' => 'Administrateur'],
                ['name' => 'editor', 'label' => 'Éditeur'],
                ['name' => 'member', 'label' => 'Membre'],
            ]);
    }
}
```

Vous pouvez également passer un tableau associatif simple pour insérer une seule ligne :

```php
$this->table('settings')->data([
    'key'   => 'site_name',
    'value' => 'Mon Application BlitzPHP',
]);
```

> **Attention**  
> Passer un tableau vide à `data([])` lève une exception `BlitzPHP\Database\Exceptions\SeederException`.

<a name="generer-des-lignes-dynamiquement"></a>
### Générer des lignes dynamiquement (`columns` et `rows`)

Pour générer un grand nombre d'enregistrements, définissez le schéma des colonnes avec `columns(array $columns)` (ou `column(string $name, mixed $definition)`) et le nombre de lignes souhaité avec `rows(int $count)` (par défaut `30`) :

```php
<?php

namespace App\Database\Seeds;

use BlitzPHP\Database\Seeder\Seeder;
use Faker\Generator as FakerGenerator;

class UserSeeder extends Seeder
{
    public function run(): void
    {
        $this->table('users')
            ->truncate()
            ->columns([
                'name'       => fn (FakerGenerator $faker) => $faker->name(),
                'email'      => fn (FakerGenerator $faker) => $faker->unique()->safeEmail(),
                'password'   => password_hash('secret', PASSWORD_DEFAULT),
                'role'       => 'member',
                'created_at' => date('Y-m-d H:i:s'),
            ])
            ->rows(50);
    }
}
```

<a name="options-de-seed"></a>
### Options de `Seed` (`truncate` et `bulkSize`)

- `truncate(bool $truncate = true)` : vide la table avant d'insérer les nouvelles données ;
- `bulkSize(int $size)` : définit la taille des lots envoyés à `bulkInsert()` (par défaut `100`). Augmenter cette valeur accélère l'insertion de milliers de lignes.

```php
$this->table('logs')
    ->columns([
        'level'   => 'info',
        'message' => fn (FakerGenerator $faker) => $faker->sentence(),
    ])
    ->rows(1000)
    ->bulkSize(250);
```

<a name="integration-avec-faker-et-factory"></a>
## Intégration avec Faker et Factory

Chaque seeder embarque automatiquement une instance de `BlitzPHP\Database\Seeder\Factory` accessible via `$this->faker`. Elle encapsule `Faker\Generator` (configuré par défaut avec la locale `'fr_FR'`) et fournit des aides déclaratives pratiques.

<a name="utiliser-les-closures-faker"></a>
### Utiliser les closures avec Faker

Lorsque vous passez une closure à `columns()` ou `column()`, `Seed` l'exécute pour chaque ligne générée en lui transmettant trois arguments :

1. `FakerGenerator $faker` : le générateur Faker natif ;
2. `array $dependencies` : les valeurs résolues pour les relations définies sur les autres colonnes ;
3. `int $index` : l'index de la ligne en cours (à partir de `0`).

```php
$this->table('articles')->columns([
    'user_id'      => $this->faker->relation('users', 'id'),
    'title'        => fn (FakerGenerator $faker, array $deps, int $i) => "Article #{$i} : " . $faker->sentence(4),
    'slug'         => fn (FakerGenerator $faker, array $deps, int $i) => $faker->slug() . '-' . $i,
    'body'         => fn (FakerGenerator $faker) => $faker->paragraphs(3, true),
    'published_at' => fn (FakerGenerator $faker) => $faker->optional(0.8)?->date('Y-m-d H:i:s'),
])->rows(100);
```

<a name="methodes-declaratives-de-factory"></a>
### Méthodes déclaratives de `Factory`

Vous pouvez également utiliser directement les méthodes et propriétés de `$this->faker` (`BlitzPHP\Database\Seeder\Factory`) sans écrire de closure :

<div class="overflow-auto">

| Syntaxe | Description |
| --- | --- |
| `$this->faker->name` / `$this->faker->city()` | Appelle une propriété ou méthode Faker |
| `$this->faker->unique('email')` | Appelle `$faker->unique()->email()` (jusqu'à 10 000 tentatives par défaut) |
| `$this->faker->relation('users', 'id')` | Sélectionne aléatoirement une valeur existante dans la colonne `id` de la table `users` |
| `$this->faker->optional($weight, $default, $value)` | Retourne `$value` selon la probabilité `$weight` (`0.5` par défaut), sinon `$default` |
| `$this->faker->raw($value)` | Conserve une valeur fixe telle quelle |

</div>

> **Note**  
> Les configurations déclaratives sous forme de tableaux retournées par `$this->faker->...` (hors closures) sont mises en cache par signature dans `Seed`. Pour garantir une valeur différente à chaque ligne (comme un nom, un email ou un texte aléatoire), privilégiez une **closure** `fn (FakerGenerator $faker) => ...` et réservez `$this->faker->relation(...)` aux colonnes de clés étrangères.

<a name="relations-entre-tables"></a>
### Relations entre tables

Lorsque vous utilisez `$this->faker->relation('users', 'id')`, `Seed` charge une seule fois toutes les valeurs de la colonne `id` de la table `users` avant la boucle de génération, puis pioche aléatoirement un identifiant valide pour chaque ligne :

```php
$this->table('comments')
    ->columns([
        'post_id' => $this->faker->relation('posts', 'id'),
        'user_id' => $this->faker->relation('users', 'id'),
        'content' => fn (FakerGenerator $faker) => $faker->paragraph(),
    ])
    ->rows(200);
```

Les valeurs résolues sont également transmises dans le second argument `$dependencies` des closures (`$dependencies['posts']`, `$dependencies['users']`).

> **Attention**  
> Assurez-vous que la table cible de `relation()` contient déjà des enregistrements avant d'exécuter le seeder dépendant, sans quoi une `SeederException` sera levée.

<a name="configurer-la-langue-de-faker"></a>
### Configurer la langue (locale) de Faker

Par défaut, `$locale` vaut `'fr_FR'`. Vous pouvez la personnaliser de trois façons :

1. Sur la classe de seeder : `protected string $locale = 'en_US';` ;
2. Dynamiquement dans `run()` : `$this->setLocale('en_US');` ;
3. En ligne de commande : `php klinge db:seed UserSeeder --locale=en_US`.

<a name="callbacks-de-seed"></a>
## Callbacks avant et après insertion

La classe `Seed` permet d'enregistrer des callbacks `beforeInsert()` et `afterInsert()` exécutés pour chaque ligne :

```php
$this->table('users')
    ->columns([
        'name'  => fn (FakerGenerator $faker) => $faker->name(),
        'email' => fn (FakerGenerator $faker) => $faker->unique()->safeEmail(),
    ])
    ->beforeInsert(function (array $data, int $index): array {
        // Modifie la ligne avant l'insertion
        $data['slug'] = strtolower(str_replace(' ', '-', $data['name'])) . '-' . $index;

        return $data;
    })
    ->afterInsert(function (array $data, int $index, ?int $insertId): void {
        // Traitement post-insertion (ex: journalisation, création de profil associé...)
    })
    ->rows(20);
```

Si le callback `beforeInsert` retourne un tableau, il remplace les données de la ligne avant le `bulkInsert()`.

<a name="appeler-d-autres-seeders"></a>
## Appeler d'autres seeders (`call`)

Dans un seeder principal (par convention `DatabaseSeeder`), vous pouvez enchaîner d'autres seeders grâce à la méthode `$this->call(array|string $seeders)` :

```php
<?php

namespace App\Database\Seeds;

use BlitzPHP\Database\Seeder\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        $this->output('Démarrage du remplissage global...');

        $this->call([
            RoleSeeder::class,
            UserSeeder::class,
            PostSeeder::class,
        ]);
    }
}
```

Lors de l'appel à `call()` :

- Chaque seeder reçoit automatiquement la même connexion `$db`, la `locale`, l'état `silent` et l'instance de commande CLI `$command` ;
- Sa méthode `run()` est exécutée immédiatement ;
- Le nom de sa classe est ajouté à la liste des seeders exécutés (consultable via `$this->getCalled()`).

<a name="utilisation-directe-de-la-connexion"></a>
### Utilisation directe de `$this->db` et des modèles

Dans la méthode `run()`, vous disposez également de la propriété `$this->db` (`BlitzPHP\Database\Connection\BaseConnection`) pour exécuter directement des requêtes via le [Query Builder](/docs/{version}/query-builder) ou passer la connexion à vos [Repositories](/docs/{version}/repositories) :

```php
public function run(): void
{
    $this->db->table('users')->insert([
        'name'     => 'Admin',
        'email'    => 'admin@exemple.com',
        'password' => password_hash('admin1234', PASSWORD_DEFAULT),
    ]);

    $this->output('Compte administrateur créé.', 'success');
}
```

La méthode `$this->output(string $message, string $type = 'info')` affiche des messages dans la console tout en respectant l'option `--silent`.

> **Note**  
> Lorsqu'un seeder est exécuté via `php klinge db:seed`, c'est la méthode `execute()` qui est invoquée : elle appelle `run()`, puis exécute tous les objets `Seed` enregistrés via `$this->table()`. En revanche, `$this->call()` invoque uniquement la méthode `run()` des sous-seeders : si un sous-seeder utilise `$this->table()`, appelez `$seeder->execute()` ou privilégiez `$this->db->table(...)` dans les sous-seeders appelés par `call()`.

<a name="executer-les-seeders"></a>
## Exécuter les seeders

Vous pouvez exécuter vos seeders à l'aide de la commande Klinge `db:seed` :

```shell
# Demande interactivement le seeder à exécuter (DatabaseSeeder par défaut)
php klinge db:seed

# Exécute un seeder spécifique par son nom court
php klinge db:seed UserSeeder

# Exécute un seeder avec son sous-namespace ou son FQCN
php klinge db:seed "Users\\UserSeeder"
```

Lorsque vous fournissez un nom court sans namespace, `db:seed` recherche automatiquement la classe dans les namespaces suivants :

- `App\Database\Seeds\`
- `App\Database\Seeders\`
- `Database\Seeds\`
- `Database\Seeders\`

<a name="options-de-db-seed"></a>
### Options de `db:seed`

<div class="overflow-auto">

| Option | Description |
| --- | --- |
| `--group` | Groupe de connexion à utiliser (par défaut `config('database.connection', 'default')`) |
| `--silent` | Mode silencieux : supprime les messages affichés par `$this->output()` |
| `--locale` | Langue utilisée par Faker (ex: `fr_FR`, `en_US`) |

</div>

```shell
php klinge db:seed DatabaseSeeder --group=testing --locale=en_US --silent
```

Vous pouvez également déclencher le seeding automatiquement juste après l'exécution des [migrations](/docs/{version}/migrations) :

```shell
php klinge migrate --seed
php klinge migrate:refresh --seed
```

<a name="bonnes-pratiques"></a>
## Bonnes pratiques

1. **Respectez l'ordre des dépendances** : exécutez toujours les seeders des tables parentes (ex: `RoleSeeder`, `UserSeeder`) avant ceux des tables dépendantes (`PostSeeder`, `CommentSeeder`) pour satisfaire les contraintes de clés étrangères.
2. **Séparez les données essentielles des données de test** : isolez les données indispensables au bon fonctionnement de l'application (rôles, pays, paramètres) dans des seeders dédiés afin de pouvoir les exécuter en production sans injecter de fausses données utilisateurs.
3. **Rendez vos seeders idempotents** : utilisez `->truncate()` en environnement de développement ou vérifiez l'existence des enregistrements avant d'insérer pour éviter les erreurs de doublons lors de réexécutions.
4. **Optimisez les insertions volumineuses** : ajustez `->bulkSize()` (par ex. `250` ou `500`) et utilisez `$this->table()->columns()->rows()` plutôt qu'une boucle de `insert()` individuels.
5. **Ne laissez pas de mots de passe en clair** : utilisez `password_hash()` dans vos seeders et évitez de commiter de véritables identifiants ou données sensibles.
