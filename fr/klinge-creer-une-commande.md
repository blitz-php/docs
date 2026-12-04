---
title: Créer une commande
---

<a name="introduction"></a>
## Introduction

En plus des commandes fournies nativement par BlitzPHP, vous pouvez créer vos propres commandes Klinge pour automatiser des tâches métier : envoi d'e-mails groupés, synchronisation de données, import/export, maintenance applicative ou encore génération de fichiers personnalisés.

Toutes les commandes applicatives sont placées par défaut dans le répertoire `app/Commands/` et sont découvertes automatiquement par Klinge au démarrage.

<a name="generer-une-commande"></a>
## Générer une commande

Pour créer rapidement une nouvelle commande, utilisez le générateur `make:command` :

```bash
php klinge make:command SendEmails --command=emails:send
```

Cette commande génère le fichier `app/Commands/SendEmails.php`. Vous pouvez personnaliser la génération grâce aux options suivantes :

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`--command` | Nom d'invocation de la commande dans le terminal | `command:name`
`--type` | Type de squelette généré : `basic` ou `generator` | `basic`
`--group` | Nom du groupe sous lequel la commande apparaît dans `php klinge` | `{APP_NAME}` ou `{APP_NAME}:Generateurs`
`--namespace` | Namespace racine cible | `APP_NAMESPACE` (`App`)
`--suffix` | Ajoute automatiquement `Command` au nom de la classe (ex: `SendEmailsCommand`) | `false`
`--force` | Écrase le fichier s'il existe déjà | `false`

</div>

Par exemple, pour générer une commande génératrice suffixée :

```bash
php klinge make:command MakeService --command=make:service --type=generator --suffix
```

<a name="anatomie-d-une-commande"></a>
## Anatomie d'une commande

Une commande Klinge est une classe PHP qui hérite de `BlitzPHP\Cli\Console\Command` et implémente la méthode `handle()`. Voici un exemple complet :

```php
<?php

namespace App\Commands;

use BlitzPHP\Cli\Console\Command;

class SendEmails extends Command
{
    /** @var string Groupe auquel appartient la commande */
    protected string $group = 'Emails';

    /** @var string Nom de la commande */
    protected string $name = 'emails:send';

    /** @var string Alias court optionnel */
    protected string $alias = 'e:s';

    /** @var string Version de la commande */
    protected string $version = '1.0.0';

    /** @var string Description courte affichée dans la liste et l'aide */
    protected string $description = 'Envoie les e-mails en attente aux utilisateurs.';

    /** @var string Exemple d'utilisation affiché dans --help */
    protected string $usage = 'php klinge emails:send <user> [--queue] [--limit=50]';

    /** @var array Arguments de la commande */
    protected array $arguments = [
        'user' => ['L\'identifiant ou l\'e-mail du destinataire.'],
    ];

    /** @var array Options de la commande */
    protected array $options = [
        '-q, --queue' => ['Place l\'envoi dans la file d\'attente.', false],
        '-l, --limit' => ['Nombre maximal de messages à envoyer.', 50],
    ];

    /**
     * Exécution de la commande
     */
    public function handle()
    {
        $user  = $this->argument('user');
        $queue = (bool) $this->option('queue');
        $limit = (int) $this->option('limit', 50);

        $this->task("Envoi des e-mails pour {$user} (limite : {$limit})");

        if ($queue) {
            $this->info('Les e-mails ont été ajoutés à la file d\'attente.');
        } else {
            $this->success('Les e-mails ont été envoyés avec succès.');
        }

        return EXIT_SUCCESS;
    }
}
```

<a name="proprietes-de-configuration"></a>
### Propriétés de configuration

<div class="overflow-auto">

Propriété | Type | Description
--------- | ---- | -----------
`$group` | `string` | Groupe sous lequel la commande est classée dans l'écran d'aide principal (`php klinge`). Si vide, la commande apparaît en tête de liste.
`$name` | `string` | Nom unique d'appel de la commande (ex: `emails:send`). **Obligatoire.**
`$description` | `string` | Description courte affichée en regard du nom dans la liste des commandes et dans `--help`.
`$usage` | `string` | Exemple(s) d'utilisation affiché(s) dans la section `Usage:` de `--help`.
`$alias` | `string` | Alias alternatif pour invoquer la commande (ex: `e:s`).
`$version` | `string` | Numéro de version retourné avec `-V` / `--version`.
`$arguments` | `array` | Définition des arguments positionnels acceptés par la commande.
`$options` | `array` | Définition des options/drapeaux acceptés par la commande.
`$service` | `string` | Libellé descriptif du service associé à la commande.
`$required` | `array` | Liste des packages Composer requis (`['vendor/package']` ou `['vendor/package:^1.0']`). Klinge vérifie leur présence avant l'exécution et propose de les installer si besoin.
`$suppress` | `bool` | Indique si l'en-tête par défaut de Klinge doit être supprimé pour cette commande.

</div>

<a name="definir-les-arguments"></a>
### Définir les arguments

La propriété `$arguments` est un tableau associatif où chaque clé définit le nom (et éventuellement le caractère obligatoire ou variadique) de l'argument, et la valeur contient sa description et sa valeur par défaut :

```php
protected array $arguments = [
    // Argument optionnel avec description uniquement
    'name' => ['Le nom de l\'utilisateur.'],

    // Argument optionnel avec valeur par défaut
    'role' => ['Le rôle attribué à l\'utilisateur.', 'member'],

    // Syntaxe explicite : <...> pour obligatoire, [...] pour optionnel
    '<email>' => ['Adresse e-mail obligatoire.'],

    // Argument variadique (doit être le dernier argument défini)
    'tags...' => ['Liste de tags séparés par des espaces.'],
];
```

> **Note**  
> Vous pouvez également fournir une simple chaîne comme valeur (`'name' => 'Le nom de l\'utilisateur.'`) lorsque vous n'avez pas besoin de spécifier de valeur par défaut.

<a name="definir-les-options"></a>
### Définir les options

La propriété `$options` associe une signature d'option (forme courte et/ou longue) à un tableau `[description, valeur_par_defaut, filtre_optionnel]` :

```php
protected array $options = [
    // Drapeau booléen simple
    '--force' => ['Force l\'exécution sans demander de confirmation.'],

    // Option avec alias court et long (séparés par une virgule ou un pipe)
    '-g, --group' => ['Groupe de base de données cible.', 'default'],

    // Option avec valeur par défaut et filtre/sanitiseur callable
    '-l, --limit' => ['Nombre maximal d\'éléments.', 10, 'intval'],
];
```

En ligne de commande, l'utilisateur peut passer les options sous plusieurs formes : `--force`, `-f`, `--group=admin`, `--group admin` ou `-g admin`.

<a name="methode-handle-et-parametres"></a>
### Méthode `handle()` et récupération des paramètres

La logique de votre commande doit être écrite dans la méthode `handle()`. Pour accéder aux arguments et aux options fournis par l'utilisateur, utilisez les méthodes héritées du trait `InteractsWithParameters` :

```php
public function handle()
{
    // Récupérer un argument précis (avec valeur de repli optionnelle)
    $user = $this->argument('user', 'anonyme');

    // Récupérer une option précise (sans les tirets initiaux)
    $group = $this->option('group', 'default');

    // Vérifier la présence d'un argument ou d'une option
    if ($this->hasOption('force')) {
        // ...
    }

    // Récupérer un argument ou une option indistinctement
    $value = $this->parameter('limit', 10);

    // Récupérer tous les paramètres fusionnés (arguments + options)
    $all = $this->parameters();

    return EXIT_SUCCESS;
}
```

La référence complète des méthodes d'entrée/sortie est détaillée dans [Références des méthodes](/docs/{version}/klinge-methodes).

<a name="injection-de-dependances"></a>
### Injection de dépendances

Klinge résout et exécute chaque commande à travers le [conteneur d'injection de dépendances](/docs/{version}/conteneur). Vous pouvez donc typer vos dépendances aussi bien dans le constructeur `__construct()` que directement dans la signature de `handle()` :

```php
<?php

namespace App\Commands;

use App\Services\ReportGenerator;
use BlitzPHP\Cli\Console\Command;

class GenerateReport extends Command
{
    protected string $name        = 'report:generate';
    protected string $description = 'Génère le rapport mensuel.';

    public function handle(ReportGenerator $generator)
    {
        $path = $generator->build();

        $this->success("Rapport généré : {$path}");

        return EXIT_SUCCESS;
    }
}
```

<a name="creer-une-commande-generatrice"></a>
## Créer une commande génératrice (`GeneratorTrait`)

BlitzPHP fournit le trait `BlitzPHP\Cli\Traits\GeneratorTrait` (ainsi que la classe abstraite `BlitzPHP\Cli\Commands\Generators\GeneratorCommand` qui l'utilise) pour créer facilement des commandes capables de générer des classes PHP ou des vues à partir de modèles (*templates*).

<a name="configuration-du-generateur"></a>
### Configuration du générateur

Lorsque vous utilisez `GeneratorTrait` (ou étendez `GeneratorCommand`), configurez les propriétés suivantes :

<div class="overflow-auto">

Propriété | Description
--------- | -----------
`$component` | Nom du composant généré (ex: `'Service'`). Utilisé notamment pour l'option `--suffix` et les messages de statut.
`$directory` | Sous-répertoire relatif au namespace cible où le fichier sera créé (ex: `'Services'`).
`$template` | Nom du fichier template dans `$templatePath` (ex: `'service.tpl.php'`).
`$templatePath` | Chemin absolu du dossier contenant vos templates (par défaut : `SYST_PATH . 'Cli/Commands/Generators/Views'`).
`$classNameLang` | Clé de traduction utilisée pour demander le nom de la classe s'il est omis.
`$namespace` | Force un namespace spécifique (laisser à `null` pour utiliser `--namespace` ou `APP_NAMESPACE`).

</div>

Voici un exemple complet d'une commande `make:service` :

```php
<?php

namespace App\Commands;

use BlitzPHP\Cli\Commands\Generators\GeneratorCommand;

class MakeServiceCommand extends GeneratorCommand
{
    protected string $group       = 'App:Générateurs';
    protected string $name        = 'make:service';
    protected string $description = 'Génère une nouvelle classe de service dans app/Services.';

    protected array $arguments = [
        'name' => ['Le nom de la classe du service.'],
    ];

    protected array $options = [
        '--repository' => ['Nom du repository à injecter dans le service.'],
        '--namespace'  => ['Namespace racine cible.', APP_NAMESPACE],
        '--suffix'     => ['Ajoute "Service" au nom de la classe.'],
        '--force'      => ['Force l\'écrasement du fichier existant.'],
    ];

    protected string $component    = 'Service';
    protected string $directory    = 'Services';
    protected string $template     = 'service.tpl.php';
    protected string $templatePath = APP_PATH . 'Commands/Views';

    protected function prepare(string $class): string
    {
        $repository = $this->option('repository');

        return $this->parseTemplate(
            $class,
            ['{repository}'],
            [$repository ?: ''],
            ['hasRepository' => is_string($repository) && $repository !== '']
        );
    }
}
```

<a name="le-fichier-template"></a>
### Le fichier template (`.tpl.php`)

Créez le fichier `app/Commands/Views/service.tpl.php`. Les templates sont rendus avec le moteur de vues natif de BlitzPHP (`NativeAdapter`) et supportent la pseudo-balise `<@php` (convertie automatiquement en `<?php`), ainsi que `{namespace}` et `{class}` :

```php
<@php

namespace {namespace};

<?php if ($hasRepository): ?>
use App\Repositories\{repository};
<?php endif ?>

class {class}
{
<?php if ($hasRepository): ?>
    public function __construct(
        private readonly {repository} $repository,
    ) {
    }
<?php else: ?>
    public function handle(): void
    {
        //
    }
<?php endif ?>
}
```

Lors de l'exécution de `php klinge make:service Payment --repository=PaymentRepository --suffix`, `GeneratorTrait` va :
1. Normaliser le nom de la classe (`PaymentService`) et le qualifier (`App\Services\PaymentService`).
2. Vérifier que le namespace est enregistré dans l'autoloader et résoudre le chemin du fichier cible (`app/Services/PaymentService.php`).
3. Rendre le template, remplacer `<@php`, `{namespace}`, `{class}` et vos marqueurs personnalisés, puis trier automatiquement les instructions `use` par ordre alphabétique.
4. Écrire le fichier sur disque (en vérifiant l'option `--force` si le fichier existe déjà) et afficher un message de confirmation.

<a name="methodes-avancees-generatortrait"></a>
### Méthodes utiles de `GeneratorTrait`

- `generateClass(array $params): ?string` : génère un fichier de classe et retourne son nom qualifié (ou `null`).
- `generateView(string $view, array $params): void` : génère un fichier de vue à partir d'un template.
- `parseTemplate(string $class, array $search = [], array $replace = [], array $data = []): string` : rend le template avec `$data` et applique les remplacements.
- `setHasClassName(bool $hasClassName): self` : désactive l'invite demandant le nom de la classe si la commande n'en requiert pas.
- `setSortImports(bool $sortImports): self` : active ou désactive le tri alphabétique des `use` (activé par défaut).
- `setEnabledSuffixing(bool $enabledSuffixing): self` : active ou désactive la gestion de `--suffix` (activé par défaut).
- `basename(string $filename): string` : permet de modifier le nom final du fichier avant écriture (par exemple pour ajouter un horodatage comme dans `make:migration`).

<a name="manipuler-des-fichiers-avec-contentreplacer"></a>
## Manipuler des fichiers avec `ContentReplacer`

Si votre commande d'installation ou de configuration doit copier des fichiers, modifier des configurations ou injecter du code dans des fichiers existants de l'application, utilisez le trait `BlitzPHP\Cli\Traits\ContentReplacer` :

```php
<?php

namespace App\Commands;

use BlitzPHP\Cli\Console\Command;
use BlitzPHP\Cli\Traits\ContentReplacer;

class SetupModuleCommand extends Command
{
    use ContentReplacer;

    protected string $name        = 'module:setup';
    protected string $description = 'Configure le module personnalisé.';
    protected array $options      = [
        '-f, --force' => ['Écrase les fichiers existants sans confirmation.'],
    ];

    public function handle()
    {
        $this->sourcePath = __DIR__ . '/../Stubs/';
        $this->distPath   = APP_PATH;

        // 1. Copie un fichier depuis $sourcePath vers $distPath en remplaçant des marqueurs
        $this->copyAndReplace('Config/module.php', [
            '{APP_NAME}' => config('app.name', 'BlitzPHP'),
        ]);

        // 2. Remplace du texte dans un fichier existant de destination
        $this->replace('Config/app.php', [
            "'debug' => true," => "'debug' => false,",
        ]);

        // 3. Ajoute du code dans un fichier existant uniquement s'il n'est pas déjà présent
        $check   = "require __DIR__ . '/module_routes.php';";
        $pattern = '/(\<\?php\s+)/';
        $replace = "$1\n" . $check . "\n";

        $this->addContent('Config/routes.php', $check, $pattern, $replace);

        return EXIT_SUCCESS;
    }
}
```

Les méthodes fournies par `ContentReplacer` sont :
- `copyAndReplace(string $file, array $replaces): void` : lit `$sourcePath/$file`, applique `strtr()` avec `$replaces`, et écrit vers `$distPath/$file` (demande confirmation si le fichier existe et que `-f` n'est pas passé).
- `writeFile(string $file, string $content): void` : écrit le contenu brut dans `$distPath/$file` avec création automatique des dossiers et gestion de `-f`.
- `replace(string $file, array $replaces): bool` : effectue un remplacement `strtr()` dans un fichier existant de `$distPath`.
- `addContent(string $file, string $code, string $pattern, string $replace): void` : vérifie si `$code` est absent du fichier cible, puis applique `preg_replace($pattern, $replace, $content)`.

<a name="planification-et-appel"></a>
## Planification, appel et tests

<a name="planifier-une-commande"></a>
### Planifier une commande

Si le package [Planification des tâches](/docs/{version}/planification-des-taches) (`blitz-php/tasks`) est installé, vous pouvez planifier l'exécution périodique de vos commandes Klinge dans `app/Config/tasks.php` :

```php
<?php

use App\Commands\SendEmails;
use BlitzPHP\Tasks\Scheduler;

return [
    'init' => function (Scheduler $schedule) {
        // Par nom et arguments en chaîne
        $schedule->command('emails:send john@example.com --queue')->dailyAt('08:00');

        // Par nom de classe et tableau d'arguments/options
        $schedule->command(SendEmails::class, ['john@example.com', '--limit=100'])->hourly();
    },
];
```

<a name="appeler-une-commande-depuis-le-code"></a>
### Appeler une commande depuis votre application

Vous pouvez exécuter votre commande depuis n'importe quel endroit de votre code PHP via le helper `command()` ou le service `BlitzPHP\Cli\Console\Console` :

```php
use App\Commands\SendEmails;
use BlitzPHP\Cli\Console\Console;

// Via le helper global
$output = command('emails:send john@example.com --limit=10');

// Via le service Console (silencieux)
service(Console::class)->callSilent(SendEmails::class, [
    'user' => 'john@example.com',
], [
    'limit' => 10,
]);
```

<a name="tester-une-commande"></a>
### Tester une commande avec Kahlan

Vos commandes Klinge peuvent être testées unitairement avec [Kahlan](/docs/{version}/tests) dans le dossier `spec/` :

```php
<?php

use BlitzPHP\Cli\Console\Console;

describe('Commande emails:send', function () {
    it('exécute la commande avec succès', function () {
        $console = service(Console::class);

        ob_start();
        $exitCode = $console->call('emails:send', ['user' => 'john@example.com'], ['limit' => 5]);
        $output = ob_get_clean();

        expect($exitCode)->toBe(EXIT_SUCCESS);
        expect($output)->toContain('john@example.com');
    });
});
```
