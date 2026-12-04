---
title: Débogage
---

<a name="introduction"></a>
## Introduction

BlitzPHP intègre un ensemble complet d'outils de diagnostic, de profilage et de débogage pour accélérer le développement tout en protégeant vos applications en production :

- Des **constantes et variables de mode debug** (`app.debug`, `BLITZ_DEBUG`, `SHOW_DEBUG_BACKTRACE`) pilotées automatiquement par l'environnement (`ENVIRONMENT`).
- Les fonctions d'inspection **Kint** (`d()`, `dump()`, `dd()`, `trace()`) entièrement configurables via `app/Config/kint.php`.
- Un gestionnaire d'erreurs et d'exceptions (`BlitzPHP\Debug\ExceptionManager`) propulsé par **Whoops** en développement et des pages d'erreur sécurisées en production.
- Une **Debug Toolbar** extensible (`BlitzPHP\Debug\Toolbar`) offrant une chronologie d'exécution, l'historique des requêtes, les requêtes SQL, les routes, les événements, les logs, les vues et l'état d'authentification Schild.
- Un système de **rechargement à chaud** (`HotReloader`), un middleware de métriques (`PerformanceMetrics`), des minuteurs (`Timer`) et des commandes [Klinge](/docs/{version}/klinge) de nettoyage (`debugbar:clear`, `logs:clear`).

<a name="mode-debug-et-environnement"></a>
## Mode debug et environnement

Le niveau de détail affiché lors des erreurs et la collecte d'informations de diagnostic dépendent de votre environnement d'exécution (`ENVIRONMENT`) défini dans `.env` (ou via le serveur web) :

- En **développement** (`development`, `dev`, `local`) et en **test** (`testing`, `test`), `Boot` charge `boot/development.php` ou `boot/testing.php`, active l'affichage complet des erreurs PHP et définit `BLITZ_DEBUG` et `SHOW_DEBUG_BACKTRACE` à `true`.
- En **production** (`production`, `prod`), `boot/production.php` désactive l'affichage des erreurs à l'écran et définit `BLITZ_DEBUG` et `SHOW_DEBUG_BACKTRACE` à `false`.

<div class="overflow-auto">

| Option / Constante | Source | Rôle |
|--------------------|--------|------|
| `app.debug` | `.env` / `app/Config/app.php` | Accepte `true`, `false` ou `'auto'` (résolu dynamiquement selon l'environnement). |
| `BLITZ_DEBUG` | `boot/{env}.php` | Active le cache mémoire des logs (`Logger::$logCache`) et les comportements de débogage internes. |
| `SHOW_DEBUG_BACKTRACE` | `boot/{env}.php` | Indique si les traces d'appels (*backtraces*) doivent être incluses sur les écrans d'erreur. |
| `ENVIRONMENT` | `.env` / `Boot` | Détermine le fichier `boot/{ENVIRONMENT}.php` chargé et les helpers `on_dev()`, `on_test()`, `on_prod()`. |

</div>

Vous pouvez tester l'environnement et l'état du débogage dans votre code à l'aide des fonctions globales du framework :

```php
if (defined('BLITZ_DEBUG') && BLITZ_DEBUG) {
    // Collecte ou diagnostic supplémentaire
}

if (on_dev() || on_test()) {
    // Exécuté uniquement hors production
}

if (is_online()) {
    // Exécuté uniquement lorsque l'application tourne sur un serveur en ligne
}
```

> **Attention**  
> Ne déployez jamais une application en production avec `app.debug=true` ou `ENVIRONMENT=development` : cela exposerait les traces d'appels, les chemins système et potentiellement des variables d'environnement sensibles aux utilisateurs finaux.

<a name="fonctions-de-debogage-kint"></a>
## Fonctions de débogage Kint (`d()`, `dump()`, `dd()`, `trace()`)

BlitzPHP embarque la bibliothèque **Kint** (`kint-php/kint`) et expose quatre fonctions d'assistance globales chargées automatiquement au démarrage via `framework/src/Helpers/kint.php` :

<div class="overflow-auto">

| Fonction | Comportement |
|----------|--------------|
| `d(...$vars)` | Fonction native de Kint affichant un rapport interactif riche (en navigateur) ou coloré (en CLI) sans interrompre l'exécution. Un repli retourne `0` si Kint n'est pas installé. |
| `dump(...$vars)` | Alias BlitzPHP de `Kint::dump(...$vars)` enregistrant `'dump'` dans `Kint::$aliases` et laissant le script se poursuivre. |
| `dd(...$vars)` | *Dump and Die* : affiche le rapport Kint de `$vars` puis termine immédiatement l'exécution avec `exit`. |
| `trace()` | Affiche (ou retourne en mode capture) la pile d'appels complète (*backtrace*) au point d'exécution courant via `Kint::trace()`. |

</div>

```php
// Inspecter plusieurs variables sans stopper le script
dump($request->all(), $user);
d($items);

// Inspecter et arrêter immédiatement l'exécution
dd($order->toArray());

// Afficher la pile d'appels courante
trace();
```

> **Note**  
> Lors de l'initialisation (`framework/src/Initializer/kint.php`), si `is_online()` retourne `true`, BlitzPHP ignore la configuration de Kint afin d'éviter toute exposition accidentelle en production.

<a name="configuration-de-kint"></a>
### Configuration de Kint (`app/Config/kint.php`)

Personnalisez l'apparence et la profondeur d'analyse de Kint dans `app/Config/kint.php` :

```php
<?php

return [
    'plugins'                => [],
    'depth_limit'            => 6,
    'display_called_from'    => true,
    'expanded'               => false,
    'rich_theme'             => 'original.css',
    'rich_folder'            => false,
    'rich_value_plugins'     => [],
    'rich_tab_plugins'       => [],
    'cli_colors'             => true,
    'cli_force_utf8'         => false,
    'cli_detect_width'       => true,
    'cli_min_terminal_width' => 40,
];
```

<div class="overflow-auto">

| Clé | Défaut | Description |
|-----|--------|-------------|
| `plugins` | `[]` | Liste des plugins Kint supplémentaires (`Kint::$plugins`). |
| `depth_limit` | `6` | Profondeur maximale d'exploration des tableaux et objets imbriqués. |
| `display_called_from` | `true` | Affiche le fichier et la ligne d'où `d()`/`dump()`/`dd()` a été appelé. |
| `expanded` | `false` | Déplie automatiquement tous les nœuds du rapport par défaut. |
| `rich_theme` | `'original.css'` | Feuille de style du moteur HTML (`RichRenderer::$theme`). |
| `rich_folder` | `false` | Regroupe ou non les appels successifs dans un dossier repliable (`RichRenderer::$folder`). |
| `rich_value_plugins` | `[]` | Plugins de rendu de valeurs pour `RichRenderer::$value_plugins`. |
| `rich_tab_plugins` | `[]` | Plugins d'onglets pour `RichRenderer::$tab_plugins`. |
| `cli_colors` | `true` | Active les couleurs ANSI dans le terminal (`CliRenderer::$cli_colors`). |
| `cli_force_utf8` | `false` | Force les caractères UTF-8 en CLI (`CliRenderer::$force_utf8`). |
| `cli_detect_width` | `true` | Adapte la sortie à la largeur du terminal (`CliRenderer::$detect_width`). |
| `cli_min_terminal_width` | `40` | Largeur minimale prise en charge par le rendu CLI. |

</div>

<a name="gestion-des-exceptions-dev-vs-prod"></a>
## Gestion des exceptions : développement vs production

La classe `BlitzPHP\Debug\ExceptionManager` orchestre la capture et le rendu des erreurs et exceptions PHP à l'aide de `filp/whoops` et de la configuration `app/Config/exceptions.php`.

Lors du démarrage (`ExceptionManager::register()`), trois couches de gestionnaires sont enregistrées :

1. **Gestionnaire Whoops contextuel (`registerWhoopsHandler`)** :
   - **En ligne de commande (`Misc::isCommandLine()`)** : enregistre `PlainTextHandler` couplé au service `logger` pour un affichage lisible dans le terminal.
   - **En production / en ligne (`is_online() === true`)** : n'enregistre aucun handler Whoops afin de ne révéler aucune trace technique.
   - **Requêtes AJAX ou JSON (`Misc::isAjaxRequest()` ou `$request->isJson()`)** : enregistre `JsonResponseHandler` qui formate l'exception en JSON structuré.
   - **Requêtes navigateur en développement** : enregistre `PrettyPageHandler` avec :
     - le lien « ouvrir dans l'éditeur » (`editor`, par défaut `'vscode'`),
     - le titre de page (`title`),
     - les répertoires applicatifs mis en avant (tous les dossiers du projet sauf `vendor/`),
     - les variables masquées (`blacklist`, ex. `['server/DB_PASSWORD', 'env/*']`),
     - des tableaux d'informations personnalisés (`data`, acceptant des tableaux ou des callbacks).
2. **Gestionnaire d'erreurs HTTP (`registerHttpErrorsHandler`)** :
   - Convertit notamment `TokenMismatchException` en `HttpException` de code `419`.
   - Envoie le code d'état HTTP s'il est compris entre `400` et `599`.
   - Journalise l'exception via `service('logger')->error($exception)` si `config('exceptions.log')` vaut `true` et que le code n'est pas listé dans `ignore_codes` (par défaut `[404]`).
   - Recherche une vue d'erreur personnalisée dans `error_view_path` (`app/Views/errors/`) portant le nom `{code}.php` (ou `production.php` lorsque `is_online()` est `true`) et interrompt Whoops si une vue correspond.
3. **Gestionnaires applicatifs (`registerAppHandlers`)** :
   - Instancie via le conteneur DI (ou appelle directement s'il s'agit d'un callable) chaque classe déclarée dans `config('exceptions.handlers')`.

Consultez le guide [Gestion des exceptions](/docs/{version}/exceptions) pour des exemples détaillés de pages d'erreur et de handlers personnalisés.

<a name="debug-toolbar"></a>
## Debug Toolbar

La **Debug Toolbar** (`BlitzPHP\Debug\Toolbar`) est une barre d'outils interactive injectée automatiquement en bas (ou en haut) de vos pages HTML pendant le développement.

<a name="fonctionnement-de-la-toolbar"></a>
### Fonctionnement dans le cycle de vie

À la fin du traitement d'une requête dans `Dispatcher::sendResponse()`, si la requête n'est pas une requête AJAX/JSON/XML/HTMX, le framework appelle `service('toolbar')->process($stats, $request, $response)` :

1. La toolbar s'arrête immédiatement si `is_cli()` ou `on_prod()` est vrai, si des en-têtes PHP natifs non HTML ont déjà été envoyés (`hasNativeHeaderConflict()`), ou si `config('toolbar.show_debugbar')` vaut `false`.
2. Elle interroge chaque collecteur configuré et sérialise les statistiques de la requête dans un fichier JSON horodaté : `STORAGE_PATH/framework/debugbar/debugbar_{microtime}.json`.
3. Si la réponse est de type HTML et non exclue par `disable_on_headers`, elle injecte avant `</head>` (ou en fin de document) le script chargeur `?blitzphp-debugbar` qui récupère et affiche ensuite la barre via `?debugbar_time={time}` (négociation possible en `text/html`, `application/json` ou `application/xml`).
4. Pour les réponses non HTML ou exclues par `disable_on_headers`, elle ajoute simplement les en-têtes `Debugbar-Time` et `Debugbar-Link` afin de pouvoir inspecter la requête depuis l'onglet **Historique**.

<a name="configuration-toolbar-php"></a>
### Configuration (`app/Config/toolbar.php`)

Voici les options disponibles dans `app/Config/toolbar.php` :

```php
<?php

use BlitzPHP\Database\Collectors\DatabaseCollector;
use BlitzPHP\Debug\Toolbar\Collectors\EventsCollector;
use BlitzPHP\Debug\Toolbar\Collectors\FilesCollector;
use BlitzPHP\Debug\Toolbar\Collectors\LogsCollector;
use BlitzPHP\Debug\Toolbar\Collectors\RoutesCollector;
use BlitzPHP\Debug\Toolbar\Collectors\TimersCollector;
use BlitzPHP\Debug\Toolbar\Collectors\ViewsCollector;
use BlitzPHP\Schild\Collectors\Auth;

return [
    // Liste des collecteurs activés
    'collectors' => [
        TimersCollector::class,
        DatabaseCollector::class,
        LogsCollector::class,
        ViewsCollector::class,
        FilesCollector::class,
        RoutesCollector::class,
        EventsCollector::class,
        Auth::class,
    ],

    // Collecter les données des variables de vues pour l'onglet Vars
    'collect_var_data' => true,

    // Nombre maximal de requêtes conservées dans l'historique (debugbar_*.json)
    'max_history' => 20,

    // Chemin des vues de la toolbar
    'view_path' => SYST_PATH . 'Debug' . DS . 'Toolbar' . DS . 'Views',

    // Nombre maximal de requêtes SQL capturées par DatabaseCollector
    'max_queries' => 100,

    // Active ou désactive globalement l'affichage de la toolbar
    'show_debugbar' => true,

    // Désactive l'injection HTML lorsque certains en-têtes sont présents (HTMX, Turbo, AJAX...)
    'disable_on_headers' => [
        'Hx-Request'       => null, // Désactive dès que l'en-tête est présent
        'X-Requested-With' => 'XMLHttpRequest',
    ],

    // Répertoires et extensions surveillés par HotReloader
    'watched_directories' => ['app'],
    'watched_extensions'  => ['php', 'css', 'js', 'html', 'svg', 'json', 'env'],
];
```

<a name="collecteurs-integres"></a>
### Collecteurs intégrés

BlitzPHP et ses packages officiels fournissent dix collecteurs prêts à l'emploi :

<div class="overflow-auto">

| Collecteur | Classe | Informations affichées |
|------------|--------|------------------------|
| **Config** | `BlitzPHP\Debug\Toolbar\Collectors\Config` | Toujours actif (onglet logo BlitzPHP) : versions BlitzPHP et PHP, serveur web, OS, SAPI, nom d'application, `ENVIRONMENT`, `base_url`, `documentRoot`, fuseau horaire et locale active. |
| **Chronologie / Minuteurs** | `BlitzPHP\Debug\Toolbar\Collectors\TimersCollector` | Alimente la chronologie (*Timeline*) à partir de `service('timer')->getTimers(6)` (hors `total_execution`). |
| **Base de données** | `BlitzPHP\Database\Collectors\DatabaseCollector` | Liste des connexions établies, requêtes SQL capturées via l'événement `DBQuery` (`DatabaseCollector::collect()`), coloration des mots-clés SQL, détection des requêtes dupliquées, durée en ms, lignes affectées et stack trace. |
| **Logs** | `BlitzPHP\Debug\Toolbar\Collectors\LogsCollector` | Affiche les entrées journalisées pendant la requête depuis `service('logger')->logCache` (masqué si aucun log n'a été émis). |
| **Vues** | `BlitzPHP\Debug\Toolbar\Collectors\ViewsCollector` | Ajoute chaque vue rendue dans la chronologie, affiche un badge avec le nombre de vues, et expose les variables passées aux vues dans l'onglet **Vars** (en filtrant `ErrorBag`). |
| **Fichiers** | `BlitzPHP\Debug\Toolbar\Collectors\FilesCollector` | Recense tous les fichiers chargés (`get_included_files()`) classés par origine : application (`userFiles`), noyau (`coreFiles`), packages BlitzPHP (`blitzFiles`) et `vendor/` (`vendorFiles`). |
| **Routes** | `BlitzPHP\Debug\Toolbar\Collectors\RoutesCollector` | Détaille la route correspondante (contrôleur, méthode, paramètres reçus et valeurs par défaut), l'état d'`autoRoute` et la liste des routes nommées/définies. |
| **Événements** | `BlitzPHP\Debug\Toolbar\Collectors\EventsCollector` | Affiche dans l'onglet et dans la chronologie tous les événements déclenchés durant la requête (`EventManager::getPerformanceLogs()`), avec leur nombre d'appels et durée cumulée. |
| **Historique** | `BlitzPHP\Debug\Toolbar\Collectors\HistoryCollector` | Chargé automatiquement lors de l'affichage : liste les `max_history` dernières requêtes (`debugbar_*.json`) avec méthode, statut HTTP, URL, AJAX et `Content-Type`, et purge les fichiers plus anciens. |
| **Authentification (Schild)** | `BlitzPHP\Schild\Collectors\Auth` | Fourni par `blitz-php/schild` : affiche la version de Schild, l'authenticator actif, le badge ID de l'utilisateur connecté ainsi que son nom d'utilisateur, e-mail, groupes et permissions. |

</div>

> **Note**  
> En plus des onglets fournis par les collecteurs, l'onglet **Vars** affiche automatiquement les données utilisateur de `$_SESSION`, les paramètres `$_GET` et `$_POST`, les en-têtes de requête, les cookies ainsi que le code d'état et les en-têtes de la réponse HTTP.

<a name="creer-un-collecteur-personnalise"></a>
### Créer un collecteur personnalisé (`BaseCollector`)

Vous pouvez créer votre propre onglet ou alimenter la chronologie / l'onglet **Vars** en créant une classe qui étend `BlitzPHP\Debug\Toolbar\Collectors\BaseCollector` :

```php
<?php

namespace App\Debug\Collectors;

use BlitzPHP\Debug\Toolbar\Collectors\BaseCollector;

class CacheCollector extends BaseCollector
{
    protected bool $hasTimeline = false;

    protected bool $hasTabContent = true;

    protected bool $hasLabel = true;

    protected bool $hasVarData = true;

    protected string $title = 'Cache';

    /**
     * Optionnel : si vide, vaut '_cache.tpl' par défaut.
     * Vous pouvez retourner du HTML directement depuis display()
     * pour éviter d'avoir à créer un fichier de template .tpl.
     */
    public function display(): string
    {
        $keys = cache()->info();

        if ($keys === []) {
            return '<p>Aucune clé en cache.</p>';
        }

        $rows = '';
        foreach ($keys as $key) {
            $rows .= '<tr><td>' . esc($key) . '</td></tr>';
        }

        return '<table><thead><tr><th>Clé</th></tr></thead><tbody>' . $rows . '</tbody></table>';
    }

    public function getTitleDetails(): string
    {
        return '(' . count(cache()->info()) . ' entrées)';
    }

    public function getBadgeValue(): int
    {
        return count(cache()->info());
    }

    public function isEmpty(): bool
    {
        return cache()->info() === [];
    }

    public function getVarData(): ?array
    {
        return [
            'Statistiques Cache' => [
                'Clés actives' => count(cache()->info()),
            ],
        ];
    }

    public function icon(): string
    {
        // Balise <svg> ou URI base64 (24x24px recommandé)
        return 'data:image/svg+xml;base64,' . base64_encode(
            '<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path fill="currentColor" d="M12 2L2 7l10 5l10-5z"/></svg>'
        );
    }
}
```

Propriétés et méthodes principales de `BaseCollector` :

<div class="overflow-auto">

| Membre | Rôle |
|--------|------|
| `$hasTimeline` | `true` si le collecteur fournit des entrées de chronologie via `formatTimelineData()`. |
| `$hasTabContent` | `true` si le collecteur dispose d'un panneau d'onglet dédié (`display()`). |
| `$hasLabel` | `true` pour afficher le bouton du collecteur dans la barre (même sans panneau d'onglet). |
| `$hasVarData` | `true` si le collecteur ajoute des sections dans l'onglet **Vars** via `getVarData()`. |
| `$title` / `$key` / `$view` | Titre affiché, identifiant unique (déduit automatiquement du nom de classe sans `Collector`) et vue `.tpl` (si `display()` retourne un tableau). |
| `formatTimelineData(): array` | Retourne une liste de tableaux `['name' => ..., 'component' => ..., 'start' => float, 'duration' => float]`. |
| `display(): array\|string` | Retourne les données passées à `$view`, ou directement une chaîne HTML. |
| `getBadgeValue(): int\|string\|null` | Valeur numérique ou textuelle affichée dans le badge du bouton. |
| `isEmpty(): bool` | Si `true`, le bouton et l'onglet du collecteur sont masqués. |

</div>

Enregistrez ensuite votre collecteur dans `app/Config/toolbar.php` :

```php
'collectors' => [
    // ...
    \App\Debug\Collectors\CacheCollector::class,
],
```

<a name="rechargement-a-chaud-hotreloader"></a>
## Rechargement à chaud (`HotReloader`)

BlitzPHP intègre un mécanisme de rechargement automatique du navigateur (`BlitzPHP\HotReloader\HotReloader`) piloté directement depuis le bouton dédié de la Debug Toolbar (`Basculer le rechargement à chaud`).

Lorsque vous activez le rechargement à chaud dans la toolbar :

1. Le script client ouvre une connexion **Server-Sent Events (SSE)** (`text/event-stream`) vers `/__hot-reload`.
2. Côté serveur, `HotReloader::run()` ferme la session PHP si elle est active (`session_write_close()`), désactive la compression `zlib`, et calcule une empreinte MD5 initiale via `BlitzPHP\HotReloader\DirectoryHasher`.
3. Toutes les secondes, `DirectoryHasher` recalcule l'empreinte des répertoires configurés dans `toolbar.watched_directories` (par défaut `['app']`) en ne retenant, grâce à `IteratorFilter`, que les fichiers non cachés correspondant aux extensions de `toolbar.watched_extensions` (`['php', 'css', 'js', 'html', 'svg', 'json', 'env']`).
4. Dès qu'une modification est détectée (`$currentHash !== $appHash`), le serveur envoie un événement SSE `reload` qui déclenche `window.location.reload()` dans le navigateur.

Vous pouvez ajuster la liste des dossiers et extensions surveillés dans `app/Config/toolbar.php` :

```php
'watched_directories' => ['app', 'resources'],
'watched_extensions'  => ['php', 'css', 'js', 'html', 'svg', 'json', 'env'],
```

<a name="performancemetrics-timer-et-logger"></a>
## Métriques de performance, `Timer` et `Logger`

<a name="middleware-performancemetrics"></a>
### Middleware `PerformanceMetrics`

Le middleware PSR-15 `BlitzPHP\Middlewares\PerformanceMetrics` permet d'injecter automatiquement dans vos pages HTML le temps total d'exécution et le pic de mémoire consommé à l'aide de deux balises de substitution :

- `{elapsed_time}` : remplacé par `$timer->getElapsedTime('total_execution')` (en secondes).
- `{memory_usage}` : remplacé par `number_format(memory_get_peak_usage() / 1024 / 1024, 3)` (en Mo).

Ajoutez `PerformanceMetrics::class` dans `app/Config/middlewares.php`, puis placez les placeholders dans votre layout ou pied de page :

```html
<footer>
    Page générée en {elapsed_time} s — Mémoire utilisée : {memory_usage} Mo
</footer>
```

<a name="timer-et-logger"></a>
### Profilage avec `Timer` et suivi avec `Logger`

- **`BlitzPHP\Debug\Timer`** : mesure avec précision la durée de vos traitements via `start()`, `stop()`, `record()`, `getElapsedTime()` ou le helper global `timer()`. Tous les minuteurs arrêtés apparaissent automatiquement dans la chronologie de la Debug Toolbar via `TimersCollector`. Consultez la documentation complète de [Timer](/docs/{version}/timer).
- **`BlitzPHP\Debug\Logger`** : implémentation PSR-3 basée sur Monolog. Lorsque `$debug` (par défaut `BLITZ_DEBUG`) vaut `true`, chaque appel à `logger()->info(...)`, `warning(...)`, `error(...)`, etc. est mis en mémoire dans `Logger::$logCache` afin d'alimenter l'onglet **Logs** de la Debug Toolbar. Consultez le guide [Journalisation](/docs/{version}/journalisation) pour la configuration des canaux, formateurs et processeurs.

<a name="commandes-de-maintenance-klinge"></a>
## Commandes de maintenance Klinge (`debugbar:clear` et `logs:clear`)

Deux commandes du groupe `Housekeeping` vous permettent de nettoyer rapidement les fichiers générés par les outils de débogage et de journalisation :

<a name="commande-debugbar-clear"></a>
### `php klinge debugbar:clear`

La commande `BlitzPHP\Cli\Commands\Housekeeping\ClearDebugbar` supprime tous les fichiers JSON d'historique stockés dans `STORAGE_PATH/framework/debugbar/` :

```bash
php klinge debugbar:clear
```

<a name="commande-logs-clear"></a>
### `php klinge logs:clear`

La commande `BlitzPHP\Cli\Commands\Housekeeping\ClearLogs` supprime tous les fichiers de journaux présents dans `STORAGE_PATH/logs/`. Par défaut, elle demande une confirmation interactive avant de procéder à la suppression :

```bash
# Avec confirmation interactive
php klinge logs:clear

# Suppression directe sans confirmation (utile en script ou CI)
php klinge logs:clear --force
```
