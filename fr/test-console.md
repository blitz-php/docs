---
title: Test Console
---

<a name="introduction"></a>
## Introduction

Les commandes en ligne de commande [Klinge](/docs/{version}/klinge) héritent de `BlitzPHP\Cli\Console\Command` et sont orchestrées par `BlitzPHP\Cli\Console\Console`. Pour les tester simplement avec **`blitz-php/spec`**, BlitzPHP met à disposition :

- Le helper fluide **`cli()`** (`BlitzPHP\Spec\Console\ConsoleTester`) et **`CommandResult`** (`assertSuccessful()`, `assertFailed()`, `assertExitCode()`, `assertOutputContains()`, `assertOutputMatches()`, matcher `toHaveExitCode()`).
- L'utilitaire **`BlitzPHP\Spec\CliOutputHelper`**, qui intercepte directement les flux `\STDOUT` et `\STDERR` ainsi que le tampon de sortie PHP.
- La fonction globale **`command(string $command)`**, qui exécute une commande Klinge complète à partir d'une chaîne brute et retourne sa sortie.
- Les méthodes du service **`BlitzPHP\Cli\Console\Console`** (`call()`, `callSilent()`, `callRaw()`, `callRawSilent()`) pour passer des arguments/options structurés et récupérer le code de sortie retourné par la commande.

<a name="capturer-la-sortie-avec-clioutputhelper"></a>
## Capturer la sortie console avec `CliOutputHelper`

La classe `BlitzPHP\Spec\CliOutputHelper` enregistre un filtre de flux PHP (`StreamInterceptor`) sur `\STDOUT` et `\STDERR` et gère la mise en tampon via `ob_start()` / `ob_end_clean()`.

<div class="overflow-auto">

| Méthode | Rôle | Hook Kahlan recommandé |
|---------|------|------------------------|
| `CliOutputHelper::setUpBeforeClass()` | Crée le dossier temporaire et attache le filtre `intercept` sur `\STDOUT` et `\STDERR`. | `beforeAll()` |
| `CliOutputHelper::setUp()` | Démarre la capture (`ob_start()`) et réinitialise le tampon interne avant chaque test. | `beforeEach()` |
| `CliOutputHelper::tearDown()` | Ferme et nettoie le tampon de sortie courant (`ob_end_clean()`). | `afterEach()` |
| `CliOutputHelper::tearDownAfterClass()` | Nettoie le répertoire temporaire utilisé pour la capture. | `afterAll()` |
| `CliOutputHelper::buffer()` | Retourne la chaîne capturée depuis `\STDOUT` et `\STDERR`. | Dans `it()` |

</div>

```php
<?php

use BlitzPHP\Spec\CliOutputHelper;

use function Kahlan\expect;

describe('CLI / Commandes Klinge', function (): void {
    beforeAll(function (): void {
        CliOutputHelper::setUpBeforeClass();
    });

    beforeEach(function (): void {
        CliOutputHelper::setUp();
    });

    afterEach(function (): void {
        CliOutputHelper::tearDown();
    });

    afterAll(function (): void {
        CliOutputHelper::tearDownAfterClass();
    });

    it('affiche les informations de l\'application avec about', function (): void {
        command('about --no-header');

        $output = CliOutputHelper::buffer();

        expect($output)->toContain('BlitzPHP');
    });
});
```

> **Attention**  
> Veillez à toujours appeler `CliOutputHelper::tearDown()` dans `afterEach()`. En cas d'oubli, les tampons `ob_start()` ouverts risquent de déséquilibrer le rapport de sortie de Kahlan.

<a name="executer-des-commandes"></a>
## Exécuter des commandes dans les tests

<a name="utiliser-le-helper-command"></a>
### Le helper global `command()`

La fonction `command(string $command)` accepte une ligne de commande sous forme de chaîne (exactement comme dans le terminal après `php klinge`), exécute `service(Console::class)->callRaw($command)` à l'intérieur d'un tampon `ob_start()`/`ob_get_clean()` et retourne la sortie capturée :

```php
<?php

use function Kahlan\expect;

it('retourne la sortie de la commande via command()', function (): void {
    $output = command('routes --no-header');

    expect($output)->toBeString();
});
```

<a name="utiliser-le-service-console"></a>
### Les méthodes de `BlitzPHP\Cli\Console\Console`

Lorsque vous avez besoin de passer des tableaux d'arguments ou d'options, de récupérer le code de retour ou d'inhiber l'affichage pendant un test, passez par le service `BlitzPHP\Cli\Console\Console` :

<div class="overflow-auto">

| Méthode | Paramètres | Comportement |
|---------|------------|--------------|
| `call()` | `(string $commandName, array $arguments = [], array $options = [])` | Exécute la commande enregistrée avec affichage de la sortie et retourne son résultat / code de sortie. |
| `callSilent()` | `(string $commandName, array $arguments = [], array $options = [])` | Exécute la commande enregistrée **sans** afficher sa sortie dans le terminal. |
| `callRaw()` | `(string $commandLine)` | Exécute une commande à partir d'une chaîne brute complète (ex. `'emails:send 42 --queue'`). |
| `callRawSilent()` | `(string $commandLine)` | Identique à `callRaw()`, sans affichage de la sortie. |

</div>

```php
<?php

use BlitzPHP\Cli\Console\Console;
use BlitzPHP\Spec\CliOutputHelper;

use function Kahlan\expect;

describe('CLI / Console::call()', function (): void {
    beforeAll(function (): void {
        CliOutputHelper::setUpBeforeClass();
    });

    beforeEach(function (): void {
        CliOutputHelper::setUp();
        $this->console = service(Console::class);
    });

    afterEach(function (): void {
        CliOutputHelper::tearDown();
    });

    afterAll(function (): void {
        CliOutputHelper::tearDownAfterClass();
    });

    it('passe des arguments et options structurés à une commande', function (): void {
        $exitCode = $this->console->call(
            'emails:send',
            ['user' => 'alice@example.com'],
            ['queue' => true, 'limit' => 25]
        );

        $output = CliOutputHelper::buffer();

        expect($exitCode)->toBe(EXIT_SUCCESS);
        expect($output)->toContain('alice@example.com');
        expect($output)->toContain('file d\'attente');
    });

    it('exécute une commande en mode silencieux', function (): void {
        $result = $this->console->callSilent('cache:clear');

        expect($result)->toBe(EXIT_SUCCESS);
    });
});
```

<a name="simuler-arguments-et-options"></a>
## Simuler des arguments, options et drapeaux

Lors de vos tests avec `Console::call()` ou `callRaw()`, veillez à couvrir toutes les combinaisons d'entrée exposées par votre commande ([arguments et options](/docs/{version}/klinge-creer-une-commande#definir-les-arguments)) :

```php
// 1. Via callRaw() : syntaxe identique au terminal
$this->console->callRaw('emails:send john@example.com --limit=10 --queue --no-header');

// 2. Via call() : tableaux associatifs pour les arguments et options
$this->console->call('emails:send', [
    'user' => 'john@example.com',
], [
    'limit' => 10,
    'queue' => true,
]);
```

> **Note**  
> Utilisez l'option `--no-header` dans vos invocations brutes (`callRaw()` / `command()`) lorsque vous souhaitez éviter que l'en-tête système (`BlitzPHP Command Line Interface - v... | Server time: ...`) n'apparaisse dans le buffer capturé.

<a name="verifier-les-codes-de-sortie"></a>
## Vérifier les codes de sortie

Les commandes Klinge utilisent les [constantes `EXIT_*`](/docs/{version}/constantes#codes-d-etat-de-sortie) standardisées par BlitzPHP pour signaler le résultat de leur exécution :

<div class="overflow-auto">

| Constante | Valeur | Signification |
|-----------|--------|---------------|
| `EXIT_SUCCESS` | `0` | Succès : la commande s'est terminée sans erreur. |
| `EXIT_ERROR` | `1` | Erreur générique lors de l'exécution. |
| `EXIT_CONFIG` | `3` | Erreur de configuration. |
| `EXIT_UNKNOWN_FILE` | `4` | Fichier introuvable. |
| `EXIT_UNKNOWN_CLASS` | `5` | Classe introuvable. |
| `EXIT_UNKNOWN_METHOD` | `6` | Méthode introuvable. |
| `EXIT_USER_INPUT` | `7` | Argument ou saisie utilisateur invalide. |
| `EXIT_DATABASE` | `8` | Erreur de base de données. |

</div>

Exemple de test vérifiant les cas de succès et d'échec d'une commande applicative :

```php
<?php

use BlitzPHP\Cli\Console\Console;
use BlitzPHP\Spec\CliOutputHelper;

use function Kahlan\expect;

describe('Commands / SyncUsers', function (): void {
    beforeAll(function (): void {
        CliOutputHelper::setUpBeforeClass();
    });

    beforeEach(function (): void {
        CliOutputHelper::setUp();
        $this->console = service(Console::class);
    });

    afterEach(function (): void {
        CliOutputHelper::tearDown();
    });

    afterAll(function (): void {
        CliOutputHelper::tearDownAfterClass();
    });

    it('retourne EXIT_UNKNOWN_FILE si le fichier CSV est absent', function (): void {
        $code = $this->console->call('users:sync', [
            'source' => '/chemin/inexistant.csv',
        ]);

        expect($code)->toBe(EXIT_UNKNOWN_FILE);
        expect(CliOutputHelper::buffer())->toContain('introuvable');
    });

    it('retourne EXIT_SUCCESS lorsque l\'import réussit', function (): void {
        $tmpCsv = tempnam(sys_get_temp_dir(), 'users_') . '.csv';
        file_put_contents($tmpCsv, "name,email\nAlice,alice@example.com\n");

        $code = $this->console->call('users:sync', [
            'source' => $tmpCsv,
        ]);

        @unlink($tmpCsv);

        expect($code)->toBe(EXIT_SUCCESS);
        expect(CliOutputHelper::buffer())->toContain('1 utilisateur');
    });
});
```

<a name="tester-directement-une-classe-commande"></a>
## Tester une classe de commande en isolation (avec mocks)

Si votre commande dépend d'un service externe (client HTTP, passerelle de paiement, envoi d'e-mails), vous pouvez remplacer ce service dans le conteneur ou via Kahlan `Double` / `allow()` avant d'appeler la commande :

```php
<?php

use App\Services\MailerService;
use BlitzPHP\Cli\Console\Console;
use BlitzPHP\Spec\CliOutputHelper;
use Kahlan\Plugin\Double;

use function Kahlan\allow;
use function Kahlan\expect;

describe('Commands / SendDigest', function (): void {
    beforeAll(function (): void {
        CliOutputHelper::setUpBeforeClass();
    });

    beforeEach(function (): void {
        CliOutputHelper::setUp();
    });

    afterEach(function (): void {
        CliOutputHelper::tearDown();
    });

    afterAll(function (): void {
        CliOutputHelper::tearDownAfterClass();
    });

    it('délègue l\'envoi au MailerService sans envoyer de vrai e-mail', function (): void {
        $mailer = Double::instance(['extends' => MailerService::class]);
        allow($mailer)->toReceive('sendWeeklyDigest')->andReturn(12);

        service('container')->set(MailerService::class, $mailer);

        expect($mailer)->toReceive('sendWeeklyDigest')->once();

        $code = service(Console::class)->call('digest:send');

        expect($code)->toBe(EXIT_SUCCESS);
        expect(CliOutputHelper::buffer())->toContain('12');
    });
});
```

<a name="nettoyage-des-fichiers-generes"></a>
### Nettoyage des fichiers générés

Si vous testez une commande génératrice (`make:*` ou une commande écrivant sur le disque), nettoyez systématiquement les fichiers créés dans `afterEach()` afin de garder le dépôt et les tests suivants parfaitement propres :

```php
afterEach(function (): void {
    CliOutputHelper::tearDown();

    $generated = APP_PATH . 'Services/TmpGeneratedService.php';
    if (is_file($generated)) {
        @unlink($generated);
    }
});
```

<a name="tester-avec-helper-cli"></a>
## Tester de façon fluide avec `cli()` (`blitz-php/spec`)

`cli()` encapsule la capture de sortie et retourne un objet `CommandResult` doté d'assertions fluides :

```php
<?php

describe('CLI / Commandes Klinge avec cli()', function (): void {
    it('vérifie la sortie et le code de retour avec call()', function (): void {
        $result = cli()->call('about --no-header');

        $result
            ->assertSuccessful()
            ->assertOutputContains('BlitzPHP')
            ->assertOutputDoesNotContain('Fatal');

        expect($result)->toHaveExitCode(EXIT_SUCCESS);
    });

    it('passe des arguments et options structurés avec run()', function (): void {
        cli()
            ->run('users:sync', ['source' => '/chemin/inexistant.csv'])
            ->assertFailed()
            ->assertExitCode(EXIT_UNKNOWN_FILE)
            ->assertOutputContains('introuvable');
    });
});
```
