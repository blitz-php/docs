---
title: Constantes
---

<a name="introduction"></a>
## Introduction

BlitzPHP définit un ensemble de constantes globales dès l'amorçage de l'application afin de simplifier l'accès aux répertoires du projet, de gérer l'environnement d'exécution, de manipuler des durées en secondes et d'utiliser des codes de sortie standardisés.

La majorité de ces constantes sont définies dans le fichier système `vendor/blitz-php/framework/src/Config/constants.php`, tandis que certaines constantes fondamentales (chemins principaux, version du noyau, environnement) sont initialisées très tôt par le contrôleur frontal (`public/index.php`), l'outil CLI (`klinge`), le script d'amorçage (`boot/setup.php`) et la classe `BlitzPHP\Initializer\Boot`.

<a name="personnaliser-les-constantes"></a>
### Personnaliser ou ajouter des constantes

Toutes les constantes définies par BlitzPHP dans `constants.php` utilisent le garde `defined('NOM') || define('NOM', ...)`. Lors du démarrage, `Boot::loadConstants()` charge d'abord le fichier `app/Config/constants.php` (s'il existe), **puis** le fichier du framework :

```php
// app/Config/constants.php

// Personnaliser le namespace racine de l'application
define('APP_NAMESPACE', 'MonApp');

// Définir vos propres constantes applicatives
define('ITEMS_PER_PAGE', 25);
```

> **Note**  
> Si vous modifiez `APP_NAMESPACE`, vous devrez mettre à jour manuellement les espaces de noms de vos classes dans `app/` ainsi que la configuration PSR-4 dans `app/Config/autoload.php` et `composer.json`.

<a name="constantes-de-chemins-et-d-espaces-de-noms"></a>
## Constantes de chemins et d'espaces de noms

Les constantes de chemins contiennent toutes le séparateur de répertoire final (`DS`) afin de faciliter la concaténation avec des sous-dossiers ou des noms de fichiers.

<a name="chemins-principaux-et-amorcage"></a>
### Chemins principaux et amorçage

<div class="overflow-auto">

| Constante | Description | Valeur / Source par défaut |
| :--- | :--- | :--- |
| `DS` | Séparateur de répertoire du système d'exploitation (`/` sur Unix, `\` sur Windows). | `DIRECTORY_SEPARATOR` |
| `WEBROOT` | Chemin absolu vers le contrôleur frontal (`public/`), défini dans `public/index.php` et `klinge`. | `.../public/` |
| `ROOTPATH` | Chemin absolu vers la racine du projet (dossier parent de `APP_PATH`). | `realpath(APP_PATH . '../') . DS` |
| `BASEPATH` | Chemin racine du projet calculé par rapport au dossier `vendor/`. | `dirname(VENDOR_PATH) . DS` |
| `APP_PATH` | Chemin absolu vers le répertoire de l'application (`app/`), configuré dans `app/Config/paths.php` (clé `'app'`). | `.../app/` |
| `VENDOR_PATH` | Chemin absolu vers le dossier `vendor/` de Composer, défini dans `boot/setup.php`. | `.../vendor/` |
| `COMPOSER_PATH` | Chemin complet vers l'autoloader de Composer. | `VENDOR_PATH . 'autoload.php'` |
| `SYST_PATH` | Chemin absolu vers le cœur du framework (`vendor/blitz-php/framework/src/`), défini dans `boot/setup.php`. | `VENDOR_PATH . 'blitz-php/framework/src/'` |
| `BOOT_PATH` | Chemin absolu vers le répertoire des fichiers de démarrage (`boot/`), configuré dans `app/Config/paths.php` (clé `'boot'`). | `ROOTPATH . 'boot/'` |
| `STORAGE_PATH` | Chemin absolu vers le répertoire de stockage (`storage/`), configuré dans `app/Config/paths.php` (clé `'storage'`). | `.../storage/` |
| `TEST_PATH` | Chemin absolu vers le répertoire des tests (`spec/`), configuré dans `app/Config/paths.php` (clé `'test'`). | `ROOTPATH . 'spec/'` |
| `PUBLIC_PATH` | Chemin absolu vers le répertoire public du projet. | `ROOTPATH . 'public' . DS` |
| `APP_NAMESPACE` | Espace de noms PHP par défaut de votre application. | `'App'` |
| `BASE_URL` | URL de base extraite du script courant lors du chargement de `boot/setup.php`. | `trim(dirname($_SERVER['SCRIPT_NAME'], 2), '\\')` |

</div>

> **Note**  
> Dans la plupart des cas, vous pouvez utiliser les [fonctions du helper `path`](/docs/{version}/helpers-blitzphp#module-path) (`app_path()`, `storage_path()`, `view_path()`, etc.) plutôt que de concaténer manuellement ces constantes.

<a name="chemins-internes-de-l-application-et-du-stockage"></a>
### Chemins internes de l'application et du stockage

Ces constantes sont définies automatiquement dans `framework/src/Config/constants.php` à partir des chemins principaux :

<div class="overflow-auto">

| Constante | Description | Valeur par défaut |
| :--- | :--- | :--- |
| `CONFIG_PATH` | Dossier des fichiers de configuration. | `APP_PATH . 'Config' . DS` |
| `CONTROLLER_PATH` | Dossier des contrôleurs de l'application. | `APP_PATH . 'Controllers' . DS` |
| `HELPER_PATH` | Dossier des helpers personnalisés de l'application. | `APP_PATH . 'Helpers' . DS` |
| `MIDDLEWARE_PATH` | Dossier des middlewares de l'application. | `APP_PATH . 'Middlewares' . DS` |
| `RESOURCE_PATH` | Dossier des ressources de base du projet. | `BASEPATH . 'resources' . DS` |
| `VIEW_PATH` | Dossier des vues de l'application. | `APP_PATH . 'Views' . DS` |
| `LAYOUT_PATH` | Dossier des layouts de vues. | `VIEW_PATH . 'layouts' . DS` |
| `FRAMEWORK_STORAGE_PATH` | Dossier de stockage interne du framework. | `STORAGE_PATH . 'framework' . DS` |
| `APP_STORAGE_PATH` | Dossier de stockage des fichiers propres à l'application. | `STORAGE_PATH . 'app' . DS` |
| `FRAMEWORK_TEMP_PATH` | Dossier des fichiers temporaires du framework. | `FRAMEWORK_STORAGE_PATH . 'temp' . DS` |
| `TEMP_PATH` | Alias conservé pour compatibilité ascendante (**déprécié**, utilisez `FRAMEWORK_TEMP_PATH`). | `FRAMEWORK_TEMP_PATH` |
| `VIEW_CACHE_PATH` | Dossier de cache des vues compilées. | `FRAMEWORK_STORAGE_PATH . 'cache' . DS` |
| `LOG_PATH` | Dossier des journaux (logs) de l'application. | `STORAGE_PATH . 'logs' . DS` |

</div>

```php
// Exemple d'utilisation des constantes de chemins
$configFile = CONFIG_PATH . 'database.php';
$logFile    = LOG_PATH . 'app-' . date('Y-m-d') . '.log';
```

<a name="constantes-d-environnement-et-de-debogage"></a>
## Constantes d'environnement et de débogage

<div class="overflow-auto">

| Constante | Type | Description |
| :--- | :--- | :--- |
| `ENVIRONMENT` | `string` | Environnement d'exécution courant (`development`, `testing`, `production`, etc.). Résolu dans cet ordre : fonction `environment()`, `$_ENV['ENVIRONMENT']`, `$_SERVER['ENVIRONMENT']`, `getenv('ENVIRONMENT')`, puis `'production'` par défaut. |
| `BLITZ_DEBUG` | `bool` | Active ou désactive le mode débogage du framework. Définie à `true` dans `boot/development.php` et `boot/testing.php`, et à `false` dans `boot/production.php`. |
| `SHOW_DEBUG_BACKTRACE` | `bool` | Indique si les traces d'appels (backtraces) doivent être affichées sur les écrans d'erreur (`true` dans `boot/development.php` et `boot/testing.php`). |
| `KLINGED` | `bool` | Définie à `true` dans le script `klinge` lorsque l'application est exécutée via l'interface en ligne de commande `php klinge`. |
| `BLITZ_CORE_VERSION` | `string` | Version courante du noyau BlitzPHP (définie dans `Boot::__construct()`, ex. `'0.13'`). |

</div>

> **Note**  
> Pour vérifier si l'application s'exécute en ligne de commande (quel que soit le script CLI utilisé), utilisez la fonction globale [`is_cli()`](/docs/{version}/fonctions#fn-is-cli) plutôt que de tester uniquement `KLINGED`.

En fonction de la valeur de `ENVIRONMENT`, `Boot` charge automatiquement le fichier `boot/{ENVIRONMENT}.php` (`boot/development.php`, `boot/production.php` ou `boot/testing.php`) afin de configurer le niveau de rapport d'erreurs PHP (`error_reporting`, `display_errors`) et les constantes `BLITZ_DEBUG` et `SHOW_DEBUG_BACKTRACE`.

```php
if (defined('BLITZ_DEBUG') && BLITZ_DEBUG) {
    // Comportement réservé au mode débogage
}

if (ENVIRONMENT === 'production') {
    // Comportement spécifique à la production
}
```

<a name="constantes-de-temps"></a>
## Constantes de temps

BlitzPHP fournit des constantes représentant des durées en secondes. Elles sont particulièrement pratiques pour configurer la durée de vie du cache, des cookies ou des sessions sans calcul mental.

<div class="overflow-auto">

| Constante | Valeur | Équivalent en secondes |
| :--- | :--- | :--- |
| `SECOND` | `1` | 1 seconde |
| `MINUTE` | `60` | 60 secondes |
| `HOUR` | `60 * MINUTE` | 3 600 secondes |
| `DAY` | `24 * HOUR` | 86 400 secondes |
| `WEEK` | `7 * DAY` | 604 800 secondes |
| `MONTH` | `30 * DAY` | 2 592 000 secondes (30 jours) |
| `QUARTER` | `90 * DAY` | 7 776 000 secondes (90 jours) |
| `YEAR` | `365 * DAY` | 31 536 000 secondes (365 jours) |
| `DECADE` | `10 * YEAR` | 315 360 000 secondes (10 ans) |

</div>

```php
// Mettre en cache pendant 2 heures
cache()->set('statistiques', $stats, 2 * HOUR);

// Durée de vie de 7 jours
$ttl = 7 * DAY; // équivalent à WEEK
```

<a name="codes-d-etat-de-sortie"></a>
## Codes d'état de sortie

Les constantes `EXIT_*` indiquent les conditions dans lesquelles un script PHP ou une commande Klinge se termine via `exit()`. Les valeurs choisies par BlitzPHP respectent les conventions standard C/C++ (`stdlibc`), BSD (`sysexits.h`) et Bash afin d'éviter les conflits.

<div class="overflow-auto">

| Constante | Valeur | Signification |
| :--- | :--- | :--- |
| `EXIT_SUCCESS` | `0` | Succès : aucune erreur. |
| `EXIT_ERROR` | `1` | Erreur générique. |
| `EXIT_CONFIG` | `3` | Erreur de configuration (ex. chemin invalide dans `app/Config/paths.php`). |
| `EXIT_UNKNOWN_FILE` | `4` | Fichier introuvable. |
| `EXIT_UNKNOWN_CLASS` | `5` | Classe inconnue. |
| `EXIT_UNKNOWN_METHOD` | `6` | Méthode inconnue. |
| `EXIT_USER_INPUT` | `7` | Saisie utilisateur invalide. |
| `EXIT_DATABASE` | `8` | Erreur liée à la base de données. |
| `EXIT__AUTO_MIN` | `9` | Borne inférieure des codes d'erreur automatiques. |
| `EXIT__AUTO_MAX` | `125` | Borne supérieure des codes d'erreur automatiques. |

</div>

```php
if (! is_file($fichier)) {
    fwrite(STDERR, "Fichier introuvable.\n");
    exit(EXIT_UNKNOWN_FILE);
}

exit(EXIT_SUCCESS);
```
