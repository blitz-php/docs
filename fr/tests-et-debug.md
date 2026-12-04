---
title: Démarrer
---

<a name="introduction"></a>
## Introduction

BlitzPHP intègre dès l'installation un écosystème complet dédié aux tests automatisés et à l'assurance qualité du code. Contrairement aux écosystèmes basés sur PHPUnit, BlitzPHP s'appuie sur **Kahlan** (`kahlan/kahlan`), un framework de test PHP orienté **BDD** (*Behavior-Driven Development*), associé à des outils de vérification statique et de formatage stricts :

- **Kahlan BDD** pour les tests unitaires, fonctionnels et d'intégration HTTP/CLI, avec syntaxe expressive (`describe`, `context`, `it`, `expect`) et doublures natives sans configuration complexe.
- **Utilitaires `BlitzPHP\Spec`** prêts à l'emploi pour tester les requêtes HTTP, les contrôleurs, la sortie console, les caches, les e-mails et la réflexion.
- **PHPStan** (et éventuellement **Rector**) pour l'analyse statique et la détection précoce des erreurs de types.
- **`blitz-php/coding-standard`** (basé sur PHP-CS-Fixer) pour garantir un style de code homogène sur l'ensemble du projet.

<a name="organisation-des-tests"></a>
## Organisation des tests

Par convention, toutes les spécifications de test résident dans le répertoire `spec/` à la racine de votre projet et portent l'extension `.spec.php` :

```text
spec/
├── bootstrap.php
├── support/
│   ├── application/
│   └── Middlewares/
├── Controllers/
│   └── ArticleController.spec.php
├── Commands/
│   └── SendEmails.spec.php
├── Models/
│   └── User.spec.php
└── Services/
    └── BillingService.spec.php
```

- `spec/bootstrap.php` : script d'amorçage chargé avant l'exécution des tests.
- `spec/support/` : classes de support, fixtures, handlers de test et squelette d'application de test si nécessaire.
- `spec/**/*.spec.php` : fichiers de spécifications Kahlan reflétant l'architecture de `app/`.

> **Attention**  
> Dans vos fichiers `.spec.php`, n'utilisez **jamais** `static function` pour les closures passées à `describe()`, `context()`, `it()`, `beforeAll()`, `afterAll()`, `beforeEach()` ou `afterEach()`. Kahlan lie dynamiquement `$this` à la portée du test via `Closure::bind()`, ce qui provoque une `TypeError` ou un comportement inattendu sur une closure statique.

<a name="configuration-kahlan"></a>
## Configuration de Kahlan

<a name="le-fichier-kahlan-config"></a>
### Le fichier `kahlan-config.php`

Situé à la racine du projet, `kahlan-config.php` configure les options par défaut de la ligne de commande Kahlan, le mode *fail-fast* (`ff`), l'autoloading PSR-4 des espaces de noms à couvrir, le moteur de couverture de code (Xdebug ou PHPDBG) et le chargement du bootstrap :

```php
<?php

use Kahlan\Filter\Filters;
use Kahlan\Reporter\Coverage;
use Kahlan\Reporter\Coverage\Driver\Phpdbg;
use Kahlan\Reporter\Coverage\Driver\Xdebug;
use Kahlan\Reporter\Coverage\Exporter\Clover;

$commandLine = $this->commandLine();
$commandLine->option('ff', 'default', 1);
$commandLine->option('coverage-scrutinizer', 'default', 'scrutinizer.xml');

// Espaces de noms sources analysés par la couverture
$namespaces = [
    'App' => __DIR__ . '/app',
];

if (! $this->commandLine()->get('src')) {
    $commandLine->set('src', array_values($namespaces));
}

Filters::apply($this, 'reporting', function ($next) {
    $reporter = $this->reporters()->get('coverage');
    if (! $reporter || ! $this->commandLine()->exists('coverage-scrutinizer')) {
        return $next();
    }

    Clover::write([
        'collector' => $reporter,
        'file'      => $this->commandLine()->get('coverage-scrutinizer'),
    ]);

    return $next();
});

Filters::apply($this, 'coverage', function ($next) use ($namespaces) {
    if (! extension_loaded('xdebug') && PHP_SAPI !== 'phpdbg') {
        return;
    }

    $reporters = $this->reporters();
    $coverage  = new Coverage([
        'verbosity' => $this->commandLine()->get('coverage'),
        'driver'    => PHP_SAPI !== 'phpdbg' ? new Xdebug() : new Phpdbg(),
        'path'      => array_values($namespaces),
        'colors'    => ! $this->commandLine()->get('no-colors'),
    ]);

    $reporters->add('coverage', $coverage);
});

Filters::apply($this, 'namespaces', function ($next) use ($namespaces) {
    foreach ($namespaces as $namespace => $path) {
        $this->autoloader()->addPsr4($namespace . '\\', $path);
    }

    return $next();
});

require_once realpath(rtrim(getcwd(), '\\/ ')) . DIRECTORY_SEPARATOR . 'spec' . DIRECTORY_SEPARATOR . 'bootstrap.php';
```

> **Note**  
> Dans le cas d'un package ou d'une application légère amorcée directement depuis `kahlan-config.php`, vous pouvez aussi charger `app/Config/paths.php` et appeler `Boot::console($paths, $pathsConfigFile)` ou `Boot::test($paths, __FILE__)` selon vos besoins d'isolation.

<a name="le-fichier-spec-bootstrap"></a>
### Le fichier `spec/bootstrap.php`

Le fichier `spec/bootstrap.php` place le framework en environnement `testing` et démarre les services via `BlitzPHP\Initializer\Boot::test()` :

```php
<?php

use BlitzPHP\Initializer\Boot;

error_reporting(E_ALL);
ini_set('display_errors', '1');
ini_set('display_startup_errors', '1');

// Garantit que l'application s'exécute en environnement de test
$_SERVER['ENVIRONMENT'] = 'testing';
define('ENVIRONMENT', 'testing');
define('BLITZ_DEBUG', true);

defined('HOME_PATH')   || define('HOME_PATH', realpath(rtrim(getcwd(), '\\/ ')) . DIRECTORY_SEPARATOR);
defined('VENDOR_PATH') || define('VENDOR_PATH', realpath(HOME_PATH . 'vendor') . DIRECTORY_SEPARATOR);

if (! is_file($autoload_file = realpath(VENDOR_PATH . 'autoload.php')) ?: '') {
    echo 'Votre fichier autoload de Composer ne semble pas être défini correctement.';
    exit(3); // EXIT_CONFIG
}

defined('SYST_PATH')        || define('SYST_PATH', realpath(VENDOR_PATH . 'blitz-php/framework/src') . DIRECTORY_SEPARATOR);
defined('TEST_PATH')        || define('TEST_PATH', realpath(HOME_PATH . 'spec') . DIRECTORY_SEPARATOR);
defined('SUPPORT_PATH')     || define('SUPPORT_PATH', TEST_PATH . 'support' . DIRECTORY_SEPARATOR);
defined('APPLICATION_PATH') || define('APPLICATION_PATH', HOME_PATH);
defined('WEBROOT')          || define('WEBROOT', APPLICATION_PATH . 'public' . DIRECTORY_SEPARATOR);

if (! isset($_SERVER['app.baseURL'])) {
    $_SERVER['app.baseURL'] = 'http://example.com/';
}
define('BASE_URL', $_SERVER['app.baseURL']);

require_once $autoload_file;

$paths = [
    'app'      => APPLICATION_PATH . 'app',
    'storage'  => APPLICATION_PATH . 'storage',
    'test'     => TEST_PATH,
    'composer' => VENDOR_PATH,
];

Boot::test($paths, __FILE__);

service('routes')->loadRoutes();
```

L'appel à `Boot::test()` réalise notamment les opérations suivantes :

- Définit les [constantes](/docs/{version}/constantes) de chemin et charge `.env` / `.env.testing`.
- Charge `BlitzPHP\Spec\Mock\MockCommon.php` **avant** les fonctions globales du framework afin de rendre `is_cli()` et `is_online()` pilotables dans vos tests.
- Initialise l'[autoloader](/docs/{version}/autoloader), le conteneur de services, les helpers et la configuration `boot/testing.php`.

<a name="executer-les-tests"></a>
## Exécuter les tests

Les projets BlitzPHP exposent des scripts Composer prêts à l'emploi ainsi que le binaire direct de Kahlan :

```bash
# Lancer toute la suite de tests
composer test

# Ou invoquer directement Kahlan
vendor/bin/kahlan

# Lancer un fichier de test spécifique
vendor/bin/kahlan --spec=spec/Controllers/ArticleController.spec.php

# Filtrer les blocs describe/context/it par mot-clé
vendor/bin/kahlan --grep="ArticleController"

# Sortie détaillée sans codes couleur ANSI (recommandé en CI)
vendor/bin/kahlan --reporter=verbose --no-colors

# Désactiver le mode fail-fast pour voir tous les échecs d'une passe
vendor/bin/kahlan --ff=0
```

Pour générer un rapport de couverture de code (nécessite **Xdebug** avec `XDEBUG_MODE=coverage` ou **phpdbg**) :

```bash
# Via le script Composer (couverture niveau 3 + export Clover XML)
composer test:cov

# Ou manuellement avec Xdebug / phpdbg
XDEBUG_MODE=coverage vendor/bin/kahlan --coverage=3 --reporter=verbose --clover=scrutinizer.xml
phpdbg -qrr vendor/bin/kahlan --coverage=4
```

<a name="qualite-du-code-et-analyse-statique"></a>
## Qualité du code et analyse statique

En complément de Kahlan, BlitzPHP recommande de combiner l'analyse statique et la vérification des normes de codage dans votre flux de travail local et en intégration continue.

<a name="analyse-statique-phpstan"></a>
### Analyse statique avec PHPStan

**PHPStan** (`phpstan/phpstan` et `phpstan/phpstan-strict-rules`) vérifie la cohérence des types, les appels de méthodes et les contrats sans exécuter le code. Voici un exemple minimal de configuration `phpstan.neon.dist` à la racine d'un projet :

```neon
parameters:
    level: 4
    phpVersion: 80200
    paths:
        - app
    treatPhpDocTypesAsCertain: false
```

Exécutez l'analyse via Composer :

```bash
# Lancer l'analyse statique (PHPStan + éventuel contrôle Rector --dry-run)
composer analyze

# Ou cibler uniquement PHPStan
composer phpstan:check
```

Si vous adoptez PHPStan sur une base de code existante, vous pouvez générer une *baseline* initiale :

```bash
composer phpstan:baseline
```

<a name="normes-de-codage-blitzphp"></a>
### Style de code (`blitz-php/coding-standard`)

Le package officiel `blitz-php/coding-standard` embarque les règles PHP-CS-Fixer de BlitzPHP via `BlitzPHP\CodingStandard\Blitz` et `Nexus\CsConfig\Factory`. Configurez un fichier `.php-cs-fixer.dist.php` à la racine :

```php
<?php

use BlitzPHP\CodingStandard\Blitz;
use Nexus\CsConfig\Factory;
use PhpCsFixer\Finder;

$finder = Finder::create()
    ->files()
    ->in([__DIR__ . '/app']) // Exclure spec/ pour éviter que static_lambda ne casse Kahlan
    ->exclude('build')
    ->append([__FILE__]);

return Factory::create(new Blitz(), [], [
    'cacheFile' => 'build/.php-cs-fixer.cache',
    'finder'    => $finder,
])->forProjects();
```

> **Attention**  
> Veillez à ne pas inclure le dossier `spec/` dans le `Finder` si la règle `static_lambda` est active : elle transformerait vos closures Kahlan en `static function`, ce qui empêcherait Kahlan de lier `$this`.

Les commandes Composer associées permettent de vérifier et corriger le style automatiquement :

```bash
# Vérifier la conformité sans modifier les fichiers (mode dry-run / check)
composer cs

# Appliquer automatiquement les corrections de style
composer cs:fix
```

<a name="pipeline-ci-complet"></a>
### Pipeline complet (`composer ci`)

Dans votre `composer.json`, vous pouvez regrouper l'ensemble des vérifications sous un script unique `ci` exécuté avant chaque commit ou en intégration continue :

```json
{
    "scripts": {
        "analyze": "phpstan analyse --verbose --ansi",
        "cs": "php-cs-fixer check --ansi --verbose --diff",
        "cs:fix": "php-cs-fixer fix --ansi --verbose --diff",
        "test": "kahlan",
        "test:cov": "kahlan --coverage=3 --reporter=verbose --clover=scrutinizer.xml",
        "ci": [
            "@cs",
            "@analyze",
            "@test"
        ]
    }
}
```

```bash
composer ci
```

<a name="sommaire-de-la-section"></a>
## Sommaire de la section

Explorez les chapitres suivants pour maîtriser chaque aspect des tests et du diagnostic dans BlitzPHP :

<div class="overflow-auto">

| Chapitre | Description |
|----------|-------------|
| [Tests unitaire](/docs/{version}/tests) | Syntaxe BDD Kahlan (`describe`, `context`, `it`, `expect`), hooks de cycle de vie, doublures et helpers `BlitzPHP\Spec`. |
| [Test HTTP](/docs/{version}/test-http) | Tester les requêtes PSR-7, réponses, middlewares, contrôleurs, routes, sessions, cookies, uploads, validation et API REST. |
| [Test Console](/docs/{version}/test-console) | Tester les commandes Klinge avec `CliOutputHelper`, `command()`, `Console::call()`, arguments, options et codes de sortie. |
| [Test Navigateur](/docs/{version}/test-navigateur) | Tests de bout en bout (E2E) avec Playwright ou Symfony Panther face au serveur `php klinge serve`. |
| [Base de données](/docs/{version}/test-de-base-de-donnees) | Tester vos modèles, repositories, migrations et seeders sur une base isolée. |
| [Mocking](/docs/{version}/mocking) | Simuler des classes, services, fonctions globales, caches, e-mails et horloges avec Kahlan `Double` et `allow()`. |
| [Débogage](/docs/{version}/debug) | Outils de diagnostic BlitzPHP : barre de débogage, `dd()` / `dump()`, Kint, journalisation et gestion des exceptions. |

</div>
