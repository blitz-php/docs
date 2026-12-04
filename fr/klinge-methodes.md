---
title: References des méthodes
---

<a name="introduction"></a>
## Introduction

Toute commande Klinge hérite de `BlitzPHP\Cli\Console\Command` (qui étend `Dimtrovich\Console\Command`). Cette classe intègre un vaste ensemble de méthodes utilitaires pour lire les arguments et options, formater la sortie dans le terminal, interagir avec l'utilisateur, afficher des tableaux, gérer la progression et manipuler les composants visuels.

<a name="proprietes-internes"></a>
### Propriétés utilitaires disponibles

Au sein de la méthode `handle()`, vous disposez également d'un accès direct aux objets sous-jacents suivants :

<div class="overflow-auto">

Propriété | Classe | Rôle
--------- | ------ | ----
`$this->app` | `Dimtrovich\Console\Console` | Instance de la console applicative.
`$this->io` | `Ahc\Cli\IO\Interactor` | Gestionnaire combiné d'entrée/sortie (lecteur et rédacteur).
`$this->writer` | `Ahc\Cli\Output\Writer` | Écrivain de sortie standard/erreur supportant les couleurs chaînées.
`$this->reader` | `Ahc\Cli\Input\Reader` | Lecteur des flux d'entrée (`STDIN`).
`$this->color` | `Ahc\Cli\Output\Color` | Coloriseur ANSI et gestionnaire de styles/balises.
`$this->cursor` | `Dimtrovich\Console\Overrides\Cursor` | Contrôle du curseur dans le terminal (déplacement, masquage, effacement).
`$this->terminal` | `Ahc\Cli\Helper\Terminal` | Informations sur le terminal (largeur, hauteur, OS).

</div>

<a name="liste-des-methodes"></a>
## Liste des méthodes

<div class="collection-method-list" markdown="1">

[alert](#method-alert)
[animation](#method-animation)
[argument](#method-argument)
[arguments](#method-arguments)
[ask](#method-ask)
[askWithCompletion](#method-askwithcompletion)
[badge](#method-badge)
[beep](#method-beep)
[black](#method-couleurs-directes)
[blue](#method-couleurs-directes)
[bold](#method-styles-texte)
[border](#method-border)
[bulletList](#method-bulletlist)
[call](#method-call)
[caution](#method-caution)
[center](#method-center)
[chart](#method-chart)
[choice](#method-choice)
[choices](#method-choices)
[clearScreen](#method-clearscreen)
[colorize](#method-colorize)
[commandExists](#method-commandexists)
[comment](#method-comment)
[confirm](#method-confirm)
[counter](#method-counter)
[cyan](#method-couleurs-directes)
[debug](#method-debug)
[eol](#method-eol)
[error](#method-error)
[fail](#method-fail)
[gray](#method-couleurs-directes)
[green](#method-couleurs-directes)
[grid](#method-grid)
[hasArgument](#method-hasargument)
[hasOption](#method-hasoption)
[hasParameter](#method-hasparameter)
[heatmap](#method-heatmap)
[icomment](#method-comment)
[ierror](#method-error)
[iinfo](#method-info)
[indigo](#method-couleurs-directes)
[info](#method-info)
[io](#method-io)
[iok](#method-ok)
[iquestion](#method-question)
[isuccess](#method-success)
[italic](#method-styles-texte)
[iwarn](#method-warn)
[iwarning](#method-warn)
[json](#method-json)
[justify](#method-justify)
[line](#method-line)
[liveCounter](#method-livecounter)
[log](#method-log)
[magenta](#method-couleurs-directes)
[menu](#method-menu)
[newLine](#method-newline)
[note](#method-note)
[notice](#method-notice)
[notify](#method-notify)
[numberedList](#method-numberedlist)
[ok](#method-ok)
[option](#method-option)
[options](#method-options)
[pad](#method-pad)
[parameter](#method-parameter)
[parameters](#method-parameters)
[pause](#method-pause)
[progress](#method-progress)
[prompt](#method-prompt)
[promptHidden](#method-prompthidden)
[purple](#method-couleurs-directes)
[question](#method-question)
[red](#method-couleurs-directes)
[secret](#method-secret)
[strike](#method-styles-texte)
[success](#method-success)
[tab](#method-tab)
[table](#method-table)
[task](#method-task)
[timeline](#method-timeline)
[underline](#method-styles-texte)
[wait](#method-wait)
[warn](#method-warn)
[warning](#method-warn)
[white](#method-couleurs-directes)
[withProgressBar](#method-withprogressbar)
[withSpinner](#method-withspinner)
[write](#method-write)
[yellow](#method-couleurs-directes)

</div>

<a name="parametres-arguments-et-options"></a>
## Récupération des arguments et options

<a name="method-argument"></a>
### `argument()`

Récupère la valeur d'un argument positionnel défini dans `$arguments`, ou retourne `$default` s'il n'est pas fourni.

```php
public function argument(string $name, mixed $default = null): mixed
```

```php
$name = $this->argument('name', 'Guest');
```

<a name="method-arguments"></a>
### `arguments()`

Retourne un tableau associatif de tous les arguments reçus par la commande.

```php
public function arguments(): array
```

<a name="method-hasargument"></a>
### `hasArgument()`

Vérifie si un argument donné est défini (non `null`).

```php
public function hasArgument(string $name): bool
```

<a name="method-option"></a>
### `option()`

Récupère la valeur d'une option définie dans `$options` (sans les tirets `--` ou `-`), ou retourne `$default` si elle n'est pas définie.

```php
public function option(string $name, mixed $default = null): mixed
```

```php
$force = (bool) $this->option('force', false);
$group = $this->option('group', 'default');
```

<a name="method-options"></a>
### `options()`

Retourne un tableau associatif de toutes les options reçues par la commande.

```php
public function options(): array
```

<a name="method-hasoption"></a>
### `hasOption()`

Vérifie si une option donnée a été renseignée (y compris un drapeau booléen).

```php
public function hasOption(string $name): bool
```

```php
if ($this->hasOption('force')) {
    // ...
}
```

<a name="method-parameter"></a>
### `parameter()`

Récupère la valeur d'un argument ou d'une option indistinctement par sa clé.

```php
public function parameter(string $key, mixed $default = null): mixed
```

<a name="method-parameters"></a>
### `parameters()`

Retourne un tableau fusionnant tous les arguments et toutes les options (`array_merge($arguments, $options)`).

```php
public function parameters(): array
```

<a name="method-hasparameter"></a>
### `hasParameter()`

Vérifie si une clé existe parmi les arguments ou les options de la commande.

```php
public function hasParameter(string $name): bool
```

<a name="affichage-et-formatage"></a>
## Affichage et formatage de texte

La quasi-totalité des méthodes d'affichage retournent `$this` afin de permettre le chaînage fluide.

<a name="method-write"></a>
### `write()`

Écrit un texte brut sur la sortie standard, avec un retour à la ligne optionnel si `$eol` vaut `true`.

```php
public function write(string $text, bool $eol = false): self
```

```php
$this->write('Traitement...')->write(' terminé.', true);
```

<a name="method-line"></a>
### `line()`

Écrit une ligne de texte (avec retour à la ligne automatique) et une couleur optionnelle.

```php
public function line(string $message, ?string $color = null, int $verbosity = 1): self
```

```php
$this->line('Ligne standard');
$this->line('Ligne en cyan', 'cyan');
```

<a name="method-eol"></a>
### `eol()`

Ajoute `$n` sauts de ligne (`PHP_EOL`).

```php
public function eol(int $n = 1): static
```

<a name="method-newline"></a>
### `newLine()`

Ajoute une ligne vide (raccourci pour `$this->eol(1)`).

```php
public function newLine(): self
```

<a name="method-tab"></a>
### `tab()`

Écrit `$repeat` tabulations (`\t`).

```php
public function tab(int $repeat = 1): self
```

<a name="method-info"></a>
### `info()` / `iinfo()`

Affiche un message d'information (style `info`). `iinfo()` écrit sans retour à la ligne (*inline*).

```php
public function info(string $message): self
public function iinfo(string $message): self
```

<a name="method-ok"></a>
### `ok()` / `iok()`

Affiche un message de validation vert (style `ok`). `iok()` écrit en ligne sans saut final.

```php
public function ok(string $message): self
public function iok(string $message): self
```

<a name="method-success"></a>
### `success()` / `isuccess()`

Affiche un message de succès (délègue au style `ok`). `isuccess()` écrit en ligne sans saut final.

```php
public function success(string $message): self
public function isuccess(string $message): self
```

<a name="method-warn"></a>
### `warn()` / `iwarn()` / `warning()` / `iwarning()`

Affiche un message d'avertissement jaune (style `warn`). `warning()` et `iwarning()` sont des alias de `warn()` et `iwarn()`.

```php
public function warn(string $message): self
public function iwarn(string $message): self
public function warning(string $message): self
public function iwarning(string $message): self
```

<a name="method-error"></a>
### `error()` / `ierror()`

Affiche un message d'erreur rouge sur `STDERR` (style `error`). `ierror()` écrit en ligne sans saut final.

```php
public function error(string $message): self
public function ierror(string $message): self
```

<a name="method-comment"></a>
### `comment()` / `icomment()`

Affiche un message discret en style `comment`. `icomment()` écrit en ligne sans saut final.

```php
public function comment(string $message): self
public function icomment(string $message): self
```

<a name="method-question"></a>
### `question()` / `iquestion()`

Affiche un texte formaté comme une question (style `question`). `iquestion()` écrit en ligne sans saut final.

```php
public function question(string $message): self
public function iquestion(string $message): self
```

<a name="method-note"></a>
### `note()`

Affiche un message préfixé par `NOTE: ` avec le style `comment`.

```php
public function note(string $message): self
```

<a name="method-notice"></a>
### `notice()`

Affiche un message préfixé par `NOTICE: ` avec le style `info`.

```php
public function notice(string $message): self
```

<a name="method-caution"></a>
### `caution()`

Affiche un message préfixé par `CAUTION: ` avec le style `warn`.

```php
public function caution(string $message): self
```

<a name="method-debug"></a>
### `debug()`

Affiche un message préfixé par `DEBUG: ` avec le style `comment`.

```php
public function debug(string $message): self
```

<a name="method-fail"></a>
### `fail()`

Affiche un message préfixé par `FAIL: ` avec le style `error`.

```php
public function fail(string $message): self
```

<a name="couleurs-et-styles"></a>
## Couleurs et styles

<a name="method-colorize"></a>
### `colorize()`

Affiche un texte avec n'importe quel style ou couleur supporté par `Ahc\Cli\Output\Color`.

```php
public function colorize(string $message, string $style, bool $eol = false): self
```

```php
$this->colorize('Message important', 'boldRed', true);
```

<a name="method-styles-texte"></a>
### `bold()`, `italic()`, `underline()`, `strike()`

Appliquent une mise en forme typographique au message :

```php
public function bold(string $message, bool $eol = false): self
public function italic(string $message, bool $eol = false): self
public function underline(string $message, bool $eol = false): self
public function strike(string $message, bool $eol = false): self
```

<a name="method-couleurs-directes"></a>
### Méthodes de couleurs directes

Les méthodes suivantes appliquent directement la couleur correspondante via `colorize()` :

`red()`, `green()`, `blue()`, `yellow()`, `magenta()`, `cyan()`, `gray()`, `black()`, `white()`, `purple()`, `indigo()`.

Toutes partagent la même signature :

```php
public function green(string $message, bool $eol = false): self
```

<a name="utilisation-de-writer-et-color"></a>
### Styles combinés avec `$this->writer`

L'objet `$this->writer` (`Ahc\Cli\Output\Writer`) permet de combiner dynamiquement modificateurs, couleurs de texte et couleurs de fond, ou d'utiliser la syntaxe à balises `<style>...</end>` :

```php
// Méthodes magiques combinées
$this->writer->boldGreen('Succès total !', true);
$this->writer->boldWhiteBgRed(' ALERTE ', true);

// Chaînage de styles
$this->writer->bold->bgBlue->white('En-tête', true);

// Balises de couleur en ligne
$this->writer->colors('<boldYellow>Attention</end> : <green>opération prête</end><eol>');
```

<a name="saisie-interactive"></a>
## Saisie interactive

<a name="method-prompt"></a>
### `prompt()`

Invite l'utilisateur à saisir une valeur au clavier. Supporte une valeur par défaut, un callback de validation/transformation et un nombre de tentatives en cas d'échec ou de saisie vide.

```php
public function prompt(string $text, $default = null, ?callable $fn = null, int $retry = 3): mixed
```

```php
$email = $this->prompt('Adresse e-mail', null, function ($value) {
    if (! filter_var($value, FILTER_VALIDATE_EMAIL)) {
        throw new \InvalidArgumentException('Adresse e-mail invalide.');
    }

    return $value;
});
```

<a name="method-ask"></a>
### `ask()`

Alias simplifié de `prompt()` pour poser une question avec une valeur par défaut optionnelle.

```php
public function ask(string $question, mixed $default = null): mixed
```

```php
$name = $this->ask('Quel est votre nom ?', 'Anonyme');
```

<a name="method-prompthidden"></a>
### `promptHidden()`

Demande une saisie masquée (idéale pour les mots de passe ou clés secrètes) sans afficher les caractères saisis dans le terminal.

```php
public function promptHidden(string $text, ?callable $fn = null, int $retry = 3): mixed
```

<a name="method-secret"></a>
### `secret()`

Alias de `promptHidden()`.

```php
public function secret(string $text, ?callable $fn = null, int $retry = 3): mixed
```

```php
$password = $this->secret('Mot de passe');
```

<a name="method-askwithcompletion"></a>
### `askWithCompletion()`

Invite l'utilisateur à saisir une valeur qui doit impérativement correspondre à l'une des valeurs autorisées dans `$choices`.

```php
public function askWithCompletion(string $question, array $choices, mixed $default = null): mixed
```

```php
$env = $this->askWithCompletion('Environnement cible', ['local', 'staging', 'production'], 'local');
```

<a name="method-confirm"></a>
### `confirm()`

Pose une question fermée (`y` / `n`) et retourne un booléen.

```php
public function confirm(string $question, string $default = 'y'): bool
```

```php
if ($this->confirm('Voulez-vous vraiment continuer ?', 'n')) {
    // ...
}
```

<a name="method-choice"></a>
### `choice()`

Affiche une liste numérotée ou indexée d'options et demande à l'utilisateur de faire un choix unique.

```php
public function choice(string $question, array $choices, $default = null, bool $case = false): mixed
```

```php
$driver = $this->choice('Quel pilote utiliser ?', ['file', 'redis', 'memcached'], 'file');
```

<a name="method-choices"></a>
### `choices()`

Permet à l'utilisateur de sélectionner plusieurs options (séparées par des virgules). Retourne un tableau de valeurs validées.

```php
public function choices(string $question, array $choices, $default = null, bool $case = false): array
```

```php
$modules = $this->choices('Modules à activer', ['auth', 'cache', 'mail']);
```

<a name="method-menu"></a>
### `menu()`

Affiche un menu interactif stylisé avec des clés personnalisées (chaque entrée peut être une chaîne ou un tableau `['label' => '...']`) et retourne la valeur sélectionnée.

```php
public function menu(string $title, array $options, ?string $default = null): mixed
```

```php
$action = $this->menu('Actions disponibles', [
    '1' => ['label' => 'Créer un utilisateur'],
    '2' => ['label' => 'Exporter les données'],
    'q' => 'Quitter',
], '1');
```

<a name="tableaux-et-mise-en-page"></a>
## Tableaux et mise en page

<a name="method-table"></a>
### `table()`

Affiche un tableau ASCII formaté. Deux signatures sont prises en charge :

1. **En-têtes séparés + lignes** : `table(array $headers, array $rows, array $styles = [])`
2. **Tableau associatif 2D** : `table(array $rows, array $styles = [])` (les clés de la première ligne servent d'en-têtes)

```php
public function table(array $headers, array $rows = [], array $styles = []): self
```

```php
// Signature 1 : en-têtes et lignes séparés
$this->table(
    ['ID', 'Nom', 'Rôle'],
    [
        [1, 'Alice', 'Admin'],
        [2, 'Bob', 'Éditeur'],
    ],
    ['head' => 'boldCyan', 'odd' => 'comment']
);

// Signature 2 : tableau associatif 2D
$this->table([
    ['Nom' => 'Alice', 'Email' => 'alice@example.com'],
    ['Nom' => 'Bob',   'Email' => 'bob@example.com'],
], ['head' => 'boldGreen']);
```

<a name="method-grid"></a>
### `grid()`

Affiche un tableau à deux dimensions sous forme de grille alignée sans bordures, avec un formateur de cellule optionnel.

```php
public function grid(array $data, ?callable $formatter = null): self
```

```php
$this->grid([
    ['Nom', 'Âge', 'Ville'],
    ['Alice', 30, 'Yaoundé'],
    ['Bob', 25, 'Lyon'],
], fn ($cell) => strtoupper((string) $cell));
```

<a name="method-justify"></a>
### `justify()`

Affiche deux textes alignés respectivement à gauche et à droite sur toute la largeur du terminal, reliés par un caractère séparateur (`.` par défaut).

```php
public function justify(string $first, ?string $second = '', array $options = []): self
```

```php
$this->justify('Cache vidé', 'OK', [
    'first'  => ['fg' => \Ahc\Cli\Output\Color::WHITE],
    'second' => ['fg' => \Ahc\Cli\Output\Color::GREEN, 'bold' => 1],
    'sep'    => '.',
]);
```

<a name="method-center"></a>
### `center()`

Centre un texte sur la largeur du terminal, entouré éventuellement d'un caractère de remplissage (`sep`).

```php
public function center(string $text, array $options = []): self
```

```php
$this->center('Rapport quotidien', ['sep' => '=', 'fg' => \Ahc\Cli\Output\Color::YELLOW]);
```

<a name="method-border"></a>
### `border()`

Trace une ligne de séparation horizontale sur la largeur du terminal (ou sur `$length` caractères).

```php
public function border(?int $length = null, string $char = '-'): self
```

<a name="method-pad"></a>
### `pad()`

Aligne une chaîne avec des espaces et une indentation optionnelle pour faciliter l'alignement manuel de colonnes.

```php
public function pad(string $item, int $max, int $extra = 2, int $indent = 0): string
```

<a name="method-bulletlist"></a>
### `bulletList()`

Affiche une liste à puces (`•`) précédée d'un titre optionnel coloré.

```php
public function bulletList(array $items, string $title = '', string $color = 'yellow'): self
```

```php
$this->bulletList(['Étape 1', 'Étape 2', 'Étape 3'], 'À faire :');
```

<a name="method-numberedlist"></a>
### `numberedList()`

Affiche une liste numérotée précédée d'un titre optionnel coloré.

```php
public function numberedList(array $items, string $title = '', string $color = 'yellow'): self
```

<a name="method-json"></a>
### `json()`

Encode une donnée au format JSON lisible (`JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES`) et l'affiche dans le terminal.

```php
public function json($data): self
```

<a name="method-clearscreen"></a>
### `clearScreen()`

Efface le contenu affiché à l'écran du terminal.

```php
public function clearScreen(): void
```

<a name="progression-et-taches"></a>
## Progression, tâches et animations

<a name="method-task"></a>
### `task()`

Affiche le libellé d'une tâche en cours d'exécution préfixé par `>> ` et marque éventuellement une pause de `$sleep` secondes.

```php
public function task(string $task, ?int $sleep = null): self
```

```php
$this->task('Compilation des assets en cours...');
```

<a name="method-progress"></a>
### `progress()`

Initialise et retourne une instance de barre de progression (`Dimtrovich\Console\Components\ProgressBar`).

```php
public function progress(?int $total = null): ProgressBar
```

```php
$bar = $this->progress(100);

for ($i = 0; $i < 100; $i++) {
    // Traitement...
    $bar->advance(1, "Élément #{$i}");
}

$bar->finish();
$bar->showStats();
```

Méthodes principales disponibles sur `ProgressBar` :
- `total(int $total): self` : définit le nombre total d'étapes.
- `option(string|array $key, ?string $value = null): self` : personnalise `pointer`, `loader`, `color`, `labelColor`, `labelPosition` (`top`, `bottom`, `left`, `right`), `showPercentage`.
- `current(int $current, string $label = '')` : positionne la progression à une étape précise.
- `advance(int $increment = 1, string $label = '')` : fait avancer la barre.
- `advanceWithMessage(int $step = 1, string $message = ''): void` : avance tout en mémorisant le message pour `showStats()`.
- `each(iterable $items, ?callable $callback = null)` : itère automatiquement sur une collection.
- `finish(): void` : termine la barre à 100 %.
- `showStats(): void` : affiche le temps écoulé, la cadence (`items/s`) et les messages enregistrés.

<a name="method-withprogressbar"></a>
### `withProgressBar()`

Exécute automatiquement un callback avec une barre de progression gérée pour vous (à partir d'un tableau/itérable ou d'un nombre total d'étapes).

```php
public function withProgressBar(int|iterable $items, callable $callback): void
```

```php
// Avec un tableau ou une collection
$this->withProgressBar($users, function ($user, $bar, $key) {
    $user->sync();
});

// Avec un entier (dans ce cas, appelez $bar->advance() manuellement)
$this->withProgressBar(10, function ($bar) {
    for ($i = 0; $i < 10; $i++) {
        // ...
        $bar->advance();
    }
});
```

<a name="method-withspinner"></a>
### `withSpinner()`

Exécute un callback en affichant un indicateur rotatif animé (`⠋ ⠙ ⠹ ...`) puis une coche `✓` à la fin. Utilise `pcntl_fork()` s'il est disponible pour une animation parallèle fluide.

```php
public function withSpinner(callable $callback, string $message = 'Processing...'): mixed
```

```php
$result = $this->withSpinner(function () {
    sleep(2);

    return 'Terminé';
}, 'Synchronisation en cours...');
```

<a name="method-counter"></a>
### `counter()`

Affiche un compteur de pourcentage animé de `$start` à `$end` par pas de `$step`.

```php
public function counter(int $start = 0, int $end = 100, int $step = 1): void
```

<a name="method-livecounter"></a>
### `liveCounter()`

Affiche un compteur temps réel mis à jour `$step` fois via le callback `$updater` à intervalle régulier (`$interval` en microsecondes).

```php
public function liveCounter(callable $updater, int $step = 10, string $label = 'Counter', int $interval = 1000000): void
```

<a name="method-animation"></a>
### `animation()`

Joue une séquence d'animation texte à partir d'un tableau de *frames*.

```php
public function animation(array $frames, int $iterations = 3, int $delay = 100000): self
```

```php
$this->animation(['◐', '◓', '◑', '◒'], 5, 100000);
```

<a name="method-wait"></a>
### `wait()`

Met l'exécution en pause pendant `$seconds` secondes (avec compte à rebours optionnel si `$countdown` vaut `true`). Si `$seconds <= 0`, attend l'appui sur la touche Entrée.

```php
public function wait(int $seconds, bool $countdown = false, string $waitMsg = 'Press any key to continue...'): void
```

<a name="method-pause"></a>
### `pause()`

Met la commande en pause jusqu'à ce que l'utilisateur appuie sur Entrée.

```php
public function pause(string $message = 'Press any key to continue...'): void
```

<a name="visualisations"></a>
## Visualisations graphiques

<a name="method-timeline"></a>
### `timeline()`

Affiche une chronologie d'événements avec des indicateurs de statut (`completed` -> `✓`, `failed` -> `✗`, `processing` -> `↻`, `pending` -> `○`).

```php
public function timeline(array $events): self
```

```php
$this->timeline([
    ['status' => 'completed',  'description' => 'Migrations exécutées'],
    ['status' => 'processing', 'description' => 'Vidage du cache'],
    ['status' => 'pending',    'description' => 'Redémarrage des workers'],
]);
```

<a name="method-heatmap"></a>
### `heatmap()`

Convertit une série de valeurs numériques en carte thermique ASCII selon des caractères de densité croissants.

```php
public function heatmap(array $data, array $colors = ['░', '▒', '▓', '█']): self
```

<a name="method-chart"></a>
### `chart()`

Génère un graphique ASCII en barres (`'bar'`) ou en pourcentages (`'pie'`) à partir d'un tableau associatif.

```php
public function chart(array $data, string $type = 'bar', int $height = 10): self
```

```php
$this->chart(['PHP' => 65, 'JS' => 25, 'CSS' => 10], 'bar');
```

<a name="composants-visuels"></a>
## Composants visuels (`Alert`, `Badge`, `Logger`)

<a name="method-alert"></a>
### `alert()`

Retourne le composant `Dimtrovich\Console\Components\Alert` permettant d'afficher des encadrés d'alerte bien mis en valeur.

Méthodes disponibles : `info()`, `success()`, `warning()`, `error()`, `danger()`, `primary()`, `secondary()`, `dark()`, `light()`, `custom()`.

```php
$this->alert()->info('Configuration mise à jour.', 'INFO');
$this->alert()->success('Déploiement réussi !', 'SUCCÈS', \Dimtrovich\Console\Icon::CHECK);
$this->alert()->error('Impossible de joindre la base de données.');
```

<a name="method-badge"></a>
### `badge()`

Retourne le composant `Dimtrovich\Console\Components\Badge` pour afficher des étiquettes colorées suivies d'un message.

Méthodes disponibles : `info()`, `success()`, `warning()`, `error()`, `danger()`, `primary()`, `secondary()`, `dark()`, `light()`, `outline()`, `pill()`, `custom()`.

```php
$this->badge()->success('app/Controllers/UserController.php', 'CRÉÉ');
$this->badge()->warning('Fichier existant ignoré', 'AVERTISSEMENT');
$this->badge()->pill('Tâche planifiée démarrée', 'CRON', 'primary');
```

<a name="method-log"></a>
### `log()`

Retourne le composant `Dimtrovich\Console\Components\Logger` qui écrit simultanément dans la console (sous forme de badge stylisé) et dans le logger PSR-3 configuré sur l'application.

```php
public function log(string $prefix = ''): Logger
```

```php
$this->log()->info('Synchronisation démarrée');
$this->log('DB')->warning('Temps de réponse élevé', ['ms' => 840]);
$this->log('APP')->withPrefix('CACHE')->success('Cache réchauffé');
```

<a name="appels-systeme-et-utilitaires"></a>
## Appels, système et utilitaires

<a name="method-call"></a>
### `call()`

Appelle une autre commande Klinge enregistrée depuis votre commande.

```php
public function call(string $command, array $arguments = [], array $options = []): mixed
```

```php
$this->call('cache:clear', ['driver' => 'file']);
$this->call('migrate', options: ['--force' => true]);
```

<a name="method-commandexists"></a>
### `commandExists()`

Vérifie si une commande donnée est enregistrée et disponible dans la console.

```php
public function commandExists(string $commandName): bool
```

<a name="method-io"></a>
### `io()` et affichage de l'en-tête

Retourne l'instance `Ahc\Cli\IO\Interactor` associée à la commande. Vous pouvez notamment l'utiliser pour afficher un en-tête formaté (`help_header`) ou accéder directement aux flux d'entrée/sortie :

```php
// Afficher un en-tête de section dans la console
$this->io()->help_header('Mon outil CLI - v1.0', true);
```

> **Note**  
> L'en-tête global affiché par Klinge avant chaque commande (`BlitzPHP Command Line Interface - v...`) est géré automatiquement par `Console::beforeHook()`. Pour le désactiver sur une commande précise, définissez `protected bool $suppress = true;` ou exécutez la commande avec l'option `--no-header`.

<a name="method-beep"></a>
### `beep()`

Émet `$count` signaux sonores système (caractère ASCII bell `\x07`).

```php
public function beep(int $count = 1): self
```

<a name="method-notify"></a>
### `notify()`

Envoie une notification bureau native selon le système d'exploitation (macOS via `osascript`, Linux via `notify-send`, Windows via PowerShell).

```php
public function notify(string $title, string $message): self
```

<a name="codes-de-sortie"></a>
## Codes de sortie

À la fin de la méthode `handle()`, il est recommandé de retourner un code de sortie entier indiquant le statut d'exécution au système d'exploitation. BlitzPHP définit pour cela des constantes globales :

<div class="overflow-auto">

Constante | Valeur | Signification
--------- | ------ | -------------
`EXIT_SUCCESS` | `0` | Succès, aucune erreur.
`EXIT_ERROR` | `1` | Erreur générique.
`EXIT_CONFIG` | `3` | Erreur de configuration.
`EXIT_UNKNOWN_FILE` | `4` | Fichier introuvable.
`EXIT_UNKNOWN_CLASS` | `5` | Classe inconnue.
`EXIT_UNKNOWN_METHOD` | `6` | Méthode inconnue.
`EXIT_USER_INPUT` | `7` | Saisie utilisateur invalide.
`EXIT_DATABASE` | `8` | Erreur liée à la base de données.
`EXIT__AUTO_MIN` | `9` | Code d'erreur automatique minimum.
`EXIT__AUTO_MAX` | `125` | Code d'erreur automatique maximum.

</div>

```php
public function handle()
{
    if (! $this->isValid()) {
        $this->error('Paramètres invalides.');

        return EXIT_USER_INPUT;
    }

    $this->success('Opération réussie.');

    return EXIT_SUCCESS;
}
```
