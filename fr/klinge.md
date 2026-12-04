---
title: Démarrer
---

<a name="introduction"></a>
## Introduction

**Klinge** est l'interface en ligne de commande (CLI) intégrée à BlitzPHP. Elle fournit un ensemble complet de commandes pour vous assister tout au long du développement et de la maintenance de votre application : démarrage du serveur de développement, génération de code (contrôleurs, modèles, middlewares, entités, migrations...), gestion du cache, inspection des routes, administration de la base de données ou encore planification des tâches.

Klinge repose sur la classe `BlitzPHP\Cli\Console\Console` (elle-même propulsée par `Dimtrovich\Console\Application`) et est accessible directement via le script exécutable `klinge` situé à la racine de votre projet.

<a name="architecture-et-fonctionnement"></a>
## Architecture et fonctionnement

<a name="le-script-racine-klinge"></a>
### Le script racine `klinge`

À la racine de votre projet BlitzPHP se trouve le fichier `klinge`. Il s'agit du point d'entrée unique pour toutes les commandes CLI :

```bash
php klinge
```

Lors de son exécution, ce script :

1. Vérifie que PHP s'exécute bien en mode `php-cli` (l'exécution via `php-cgi` est explicitement refusée).
2. Active l'affichage complet des erreurs (`E_ALL`) pour faciliter le diagnostic en terminal.
3. Définit la constante `KLINGED` à `true` et positionne le répertoire courant sur `public/`.
4. Charge les chemins de votre application depuis `app/Config/paths.php` puis amorce le framework via `boot/setup.php` (`Boot::klinge()`).
5. Instancie `BlitzPHP\Cli\Console\Console` avec le [conteneur de dépendances](/docs/{version}/conteneur) et exécute la commande demandée.

> **Note**  
> Sur les systèmes Unix/Linux et macOS, le fichier `klinge` possède le shebang `#!/usr/bin/env php`. S'il dispose des droits d'exécution (`chmod +x klinge`), vous pouvez l'appeler directement avec `./klinge` au lieu de `php klinge`.

<a name="decouverte-automatique-des-commandes"></a>
### Découverte automatique des commandes

Vous n'avez pas besoin d'enregistrer manuellement vos commandes dans un fichier de configuration. Lors de son initialisation, `BlitzPHP\Cli\Console\Console` découvre automatiquement toutes les commandes disponibles :

- **Commandes de votre application et des packages** : tous les fichiers situés dans un dossier `Commands/` de n'importe quel namespace PSR-4 enregistré dans [l'autoloader](/docs/{version}/autoloader) (notamment `app/Commands/`).
- **Commandes internes du framework** : toutes les commandes situées dans `Cli/Commands/` du noyau BlitzPHP.

Pour être reconnue comme une commande Klinge valide, une classe doit :
1. Être instantiable (non abstraite).
2. Hériter de `BlitzPHP\Cli\Console\Command`.

Chaque commande découverte est ensuite instanciée via le [conteneur d'injection de dépendances](/docs/{version}/conteneur), ce qui permet d'injecter automatiquement vos services dans son constructeur ou sa méthode `handle()`.

<a name="verification-des-dependances-requises"></a>
### Vérification des dépendances requises

Certaines commandes optionnelles (comme `db:backup` ou `db:restore` qui s'appuient sur `dimtrovich/db-dumper`) déclarent leurs dépendances Composer via la propriété `$required`. Avant d'exécuter une commande, Klinge vérifie automatiquement si les packages déclarés sont installés via Composer ; si l'un d'eux manque, Klinge vous propose interactivement de l'installer immédiatement avec `composer require`.

<a name="executer-des-commandes-en-cli"></a>
## Exécuter des commandes en CLI

<a name="lister-les-commandes-et-afficher-l-aide"></a>
### Lister les commandes et afficher l'aide

Pour afficher la liste de toutes les commandes Klinge disponibles, regroupées par catégorie, exécutez simplement `klinge` sans argument :

```bash
php klinge
```

Chaque commande dispose également de son propre écran d'aide détaillant sa syntaxe (`Usage`), sa description, ses arguments et ses options grâce au drapeau `-h` ou `--help` :

```bash
php klinge make:controller --help
```

Pour obtenir la liste complète des commandes fournies nativement par BlitzPHP et ses packages officiels, consultez le chapitre [Commandes Klinge](/docs/{version}/klinge-commandes).

<a name="syntaxe-d-appel-et-options-globales"></a>
### Syntaxe d'appel et options globales

Une commande Klinge suit la syntaxe générale :

```bash
php klinge <nom-de-la-commande> [arguments] [options]
```

Par exemple, pour créer un contrôleur RESTful nommé `ArticleController` :

```bash
php klinge make:controller Article --restful=controller
```

Plusieurs options globales sont disponibles pour l'ensemble des commandes :

<div class="overflow-auto">

Option | Description
------ | -----------
`-h`, `--help` | Affiche l'aide de la commande (ou de la console si aucune commande n'est précisée).
`-V`, `--version` | Affiche la version de la commande ou de l'interface CLI.
`-v`, `--verbosity` | Augmente le niveau de verbosité de la sortie (certaines commandes comme `route:list` affichent des détails supplémentaires).
`--no-header` | Supprime l'en-tête d'information (`BlitzPHP Command Line Interface - v...`) affiché avant l'exécution.
`--no-colors` | Désactive la colorisation ANSI dans la sortie du terminal (également désactivée si la variable d'environnement `NO_COLOR` est définie).
`--debug` | Active le mode débogage afin d'afficher la pile d'appels complète (*stack trace*) si une exception non capturée survient.

</div>

> **Note**  
> Si vous saisissez un nom de commande inexistant avec une légère faute de frappe, Klinge calcule la distance entre votre saisie et les commandes enregistrées pour vous suggérer automatiquement la commande la plus proche.

<a name="configuration-de-la-console"></a>
## Configuration de l'apparence

`BlitzPHP\Cli\Console\Console` lit plusieurs clés optionnelles depuis la configuration `klinge` (que vous pouvez définir dans `app/Config/klinge.php` et lire via `config('klinge.*')`) :

```php
<?php

return [
    // Thème de couleurs appliqué à la console (défaut : 'monokai')
    // Valeurs intégrées : 'default', 'light', 'dark', 'solarized', 'monokai', 'nord', 'dracula', 'github'
    'theme' => 'monokai',

    // Styles personnalisés supplémentaires pour Ahc\Cli\Output\Color
    'styles' => [
        // 'custom' => ['fg' => 36, 'bold' => 1],
    ],

    // Affichage des icônes Unicode par défaut selon le composant
    'icons' => [
        'alert'  => false,
        'badge'  => false,
        'logger' => true,
    ],

    // Chemins des flux d'entrée/sortie simulés lorsque la commande est appelée hors CLI (ex: depuis le web)
    'interactor' => [
        'input'  => FRAMEWORK_TEMP_PATH . 'klinge' . DS . 'input',
        'output' => FRAMEWORK_TEMP_PATH . 'klinge' . DS . 'output',
    ],
];
```

<a name="execution-programmatique"></a>
## Appel programmatique depuis le code PHP

Il arrive souvent que vous souhaitiez exécuter une commande Klinge depuis votre code applicatif : dans un contrôleur, un événement, un test ou depuis une autre commande. BlitzPHP offre plusieurs façons de le faire.

<a name="la-fonction-globale-command"></a>
### La fonction globale `command()`

La manière la plus simple d'exécuter une commande Klinge en passant une chaîne de commande identique à celle du terminal est d'utiliser le helper global `command()` :

```php
// Exécute la commande et récupère sa sortie texte
$output = command('cache:clear');

// Avec des arguments et options en ligne
$output = command('make:migration create_posts_table --create=posts');
```

En interne, `command()` démarre un tampon de sortie (`ob_start()`), appelle `service(Console::class)->callRaw($command)` puis retourne la sortie capturée (`string|false`).

> **Attention**  
> L'exécution de commandes interactives nécessitant une saisie utilisateur via le clavier (ou des commandes bloquantes comme `serve`) depuis une requête HTTP est déconseillée. Privilégiez les options non interactives telles que `--force` ou `--no-interaction`.

<a name="le-service-console"></a>
### Utiliser le service `BlitzPHP\Cli\Console\Console`

Pour un contrôle plus fin (passage d'arguments et d'options sous forme de tableaux associatifs, exécution silencieuse ou récupération directe de la valeur de retour de `handle()`), utilisez le service `BlitzPHP\Cli\Console\Console` :

```php
use BlitzPHP\Cli\Console\Console;

/** @var Console $console */
$console = service(Console::class);

// Appelle une commande avec des tableaux d'arguments et d'options (affiche la sortie)
$exitCode = $console->call('make:controller', ['name' => 'Post'], ['restful' => 'controller']);

// Appelle une commande silencieusement (sans afficher sa sortie)
$exitCode = $console->callSilent('cache:clear');

// Appelle une commande via une chaîne brute (affiche la sortie)
$exitCode = $console->callRaw('migrate --force');

// Appelle une commande via une chaîne brute silencieusement
$exitCode = $console->callRawSilent('migrate:status');
```

<div class="overflow-auto">

Méthode | Description
------- | -----------
`call(string $commandName, array $arguments = [], array $options = [])` | Exécute la commande par son nom, son alias ou son FQCN en affichant sa sortie et sans afficher l'en-tête Klinge.
`callSilent(string $commandName, array $arguments = [], array $options = [])` | Exécute la commande comme `call()`, mais capture et masque toute sortie dans le tampon.
`callRaw(string $commandLine)` | Analyse et exécute une chaîne de commande complète (comme tapée en CLI) en affichant la sortie.
`callRawSilent(string $commandLine)` | Comme `callRaw()`, mais capture et masque toute sortie.

</div>

<a name="appel-depuis-une-autre-commande"></a>
### Appel depuis une autre commande

À l'intérieur d'une classe étendant `BlitzPHP\Cli\Console\Command`, vous pouvez appeler directement d'autres commandes grâce aux méthodes `$this->call()` et `$this->commandExists()` :

```php
public function handle()
{
    $name = $this->argument('name');

    $this->call('make:controller', ['name' => $name], ['--restful' => 'controller']);

    if ($this->commandExists('make:model')) {
        $this->call('make:model', ['name' => $name], ['--force' => true]);
    }

    return EXIT_SUCCESS;
}
```

Notez que les clés d'options passées à `call()` peuvent inclure ou non le préfixe `--` (par exemple `'force' => true` ou `'--force' => true`).

<a name="pour-aller-plus-loin"></a>
## Pour aller plus loin

- [Commandes Klinge](/docs/{version}/klinge-commandes) : catalogue complet de toutes les commandes intégrées.
- [Créer une commande](/docs/{version}/klinge-creer-une-commande) : apprenez à créer vos propres commandes et générateurs.
- [Références des méthodes](/docs/{version}/klinge-methodes) : toutes les méthodes d'affichage, d'interaction, de progression et utilitaires de `Command`.
- [Planification des tâches](/docs/{version}/planification-des-taches) : automatisez l'exécution périodique de vos commandes Klinge.
