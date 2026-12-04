---
title: Guide de mise à niveau
---

<a name="introduction"></a>
## Introduction

Ce guide décrit les étapes recommandées pour mettre à niveau une application **BlitzPHP** vers une version plus récente (corrective, mineure ou vers la branche `1.x`) de manière sûre et reproductible.

> **Attention**  
> Effectuez toujours votre mise à niveau dans un environnement de développement local ou de pré-production avant de déployer en production, et vérifiez que votre version de PHP satisfait les prérequis de la version cible.

<a name="avant-de-commencer"></a>
## Avant de commencer

<a name="verifier-les-prerequis"></a>
### Vérifier les prérequis système

Pour la branche `1.x` de BlitzPHP, assurez-vous que votre serveur et votre poste de travail disposent au minimum de :

- **PHP `>= 8.2`** (`^8.2`) ;
- Les extensions PHP **`intl`** et **`mbstring`** (ainsi que **`pdo`** si vous utilisez une base de données, **`json`** et **`openssl`** selon les packages installés) ;
- Une version à jour de **Composer**.

Vous pouvez vérifier rapidement la version de PHP utilisée en CLI :

```shell
php -v
```

<a name="sauvegarder-l-application"></a>
### Sauvegarder votre application et vos données

Avant toute modification :

1. **Code source** : assurez-vous que votre répertoire de travail Git est propre et créez une branche dédiée à la mise à niveau (ou un tag de sauvegarde) :

```shell
git checkout -b chore/upgrade-blitzphp
```

2. **Base de données** : réalisez une sauvegarde complète (dump SQL) de votre base de données avant d'exécuter de nouvelles migrations.
3. **Fichiers sensibles et stockage** : conservez une copie de votre fichier `.env` et, si nécessaire, du contenu applicatif présent dans `storage/app/`.

<a name="etape-1-mettre-a-jour-composer"></a>
## Étape 1 : Mettre à jour les dépendances Composer

<a name="ajuster-les-contraintes-de-version"></a>
### Ajuster les contraintes dans `composer.json`

Si vous passez d'une ancienne branche (par exemple `0.11.x` ou `0.13`) vers la branche `1.x`, mettez à jour la contrainte de `blitz-php/framework` ainsi que celle des packages officiels utilisés dans votre fichier `composer.json` :

```json
{
    "require": {
        "php": "^8.2",
        "blitz-php/framework": "^1.0"
    }
}
```

Vérifiez également les contraintes des packages complémentaires si vous les utilisez (`blitz-php/database`, `blitz-php/wolke`, `blitz-php/schild`, `blitz-php/parametres`, `blitz-php/tasks`, `blitz-php/vollmacht`, `blitz-php/http-client`, `blitz-php/inertia`, etc.), ainsi que vos dépendances de développement (`filp/whoops`, `kahlan/kahlan`, `blitz-php/coding-standard`).

<a name="executer-composer-update"></a>
### Exécuter `composer update`

Lancez ensuite la mise à jour des dépendances :

```shell
composer update
```

Si vous souhaitez limiter la mise à jour aux paquets de l'écosystème BlitzPHP et à leurs dépendances directes :

```shell
composer update "blitz-php/*" --with-all-dependencies
```

> **Note**  
> Le squelette `blitz-php/app-skeleton` exécute automatiquement en hook `post-update-cmd` la classe `BlitzPHP\Initializer\ComposerScripts::postUpdate` ainsi que la commande `php klinge publish`.

<a name="etape-2-configuration-et-publication"></a>
## Étape 2 : Publier les ressources et vérifier `app/Config/`

Après la mise à jour des paquets, publiez les éventuels fichiers mis à jour par le framework ou ses modules officiels :

```shell
php klinge config:publish
```

Ou via la commande générale de découverte des publishers :

```shell
php klinge publish
```

Comparez attentivement les modifications apportées dans `app/Config/` (par exemple avec `git diff app/Config`) afin de fusionner les nouvelles options sans perdre vos réglages existants. Accordez une attention particulière aux fichiers suivants :

- `app/Config/app.php` (locale, timezone, debug, clés de chiffrement) ;
- `app/Config/autoload.php` (espaces de noms PSR-4, helpers, découverte des paquets Composer) ;
- `app/Config/paths.php` (chemins `app`, `storage`, `test`, `boot`, `composer`, `env_directory`) ;
- `app/Config/middlewares.php` (middlewares globaux, alias et groupes) ;
- `app/Config/database.php`, `app/Config/cache.php`, `app/Config/optimize.php` et `app/Config/routes.php`.

Vous pouvez inspecter la configuration active et valider chaque fichier de configuration avec Klinge :

```shell
php klinge about
php klinge config:check app
php klinge config:check database
```

> **Note**  
> Si vous effectuez une mise à niveau majeure, comparez également vos fichiers d'amorçage (`public/index.php`, `klinge`, `boot/setup.php` et `boot/*.php`) avec ceux de la dernière version de `blitz-php/app-skeleton`.

<a name="etape-3-migrations-de-base-de-donnees"></a>
## Étape 3 : Exécuter les migrations

Certains packages officiels (`blitz-php/schild`, `blitz-php/parametres`, `blitz-php/queue`, `blitz-php/vollmacht`) ou vos propres évolutions peuvent inclure de nouvelles migrations. Après avoir sauvegardé votre base de données, exécutez les migrations en attente :

```shell
php klinge migrate
```

En cas de mise à niveau importante sur un module comme **Schild** ou **Paramètres**, consultez ses notes spécifiques avant de lancer la migration en production.

<a name="etape-4-vider-les-caches-et-optimiser"></a>
## Étape 4 : Vider les caches et ré-optimiser l'application

Une fois la configuration et la base de données à jour, purgez le cache système ainsi que le cache du localisateur de fichiers (le fichier `storage/framework/cache/FileLocatorCache` peut conserver d'anciens chemins de classes ou de paquets) :

```shell
php klinge cache:clear
```

Regénérez ensuite les caches d'optimisation et la carte des classes Composer :

```shell
php klinge optimize
composer dump-autoload --optimize
```

En environnement de production, déployez avec l'option `--no-dev` :

```shell
composer install --optimize-autoloader --no-dev
php klinge optimize
```

> **Attention**  
> Lorsque `locator_cache_enabled` ou la mise en cache de la configuration est activée via `php klinge optimize`, toute modification ultérieure d'un fichier de configuration ou du fichier `.env` nécessite un nouvel appel à `php klinge cache:clear` ou `php klinge optimize` pour être prise en compte.

<a name="etape-5-verifier-les-changements-et-tester"></a>
## Étape 5 : Vérifier les changements d'API et exécuter les tests

Parcourez les [notes de version](/docs/{version}/notes-de-version) pour vérifier si des API, signatures de méthodes ou constantes utilisées par votre application ont évolué. Par exemple :

- Remplacez les constantes obsolètes si vous les utilisez directement (par exemple `TEMP_PATH` déprécié au profit de `FRAMEWORK_TEMP_PATH`) ;
- Vérifiez vos implémentations personnalisées d'interfaces issues de `blitz-php/contracts` (écouteurs `EventListenerInterface`, pilotes de cache `CacheInterface`, middlewares PSR-15) ;
- Vérifiez les règles de validation personnalisées et les appels à Wolke ORM.

Enfin, exécutez l'ensemble de votre suite de tests **Kahlan** pour valider le bon fonctionnement de l'application :

```shell
vendor/bin/kahlan
```

Si votre projet utilise l'analyse statique et les normes de codage BlitzPHP, vérifiez également l'absence de régressions :

```shell
vendor/bin/phpstan analyse
vendor/bin/php-cs-fixer check --diff
```

<a name="liste-de-verification"></a>
## Liste de vérification rapide

<div class="overflow-auto">

| Étape | Commande / Action | Objectif |
|---|---|---|
| 1. Sauvegarde | Commit Git + dump BDD + copie `.env` | Pouvoir revenir en arrière à tout moment |
| 2. Dépendances | `composer update` | Mettre à jour `blitz-php/framework` et les paquets |
| 3. Configuration | `php klinge config:publish` / `php klinge publish` et `php klinge config:check` | Aligner `app/Config/` et `boot/` |
| 4. Base de données | `php klinge migrate` | Appliquer les nouvelles migrations |
| 5. Caches | `php klinge cache:clear` puis `php klinge optimize` | Nettoyer et régénérer les caches |
| 6. Validation | `vendor/bin/kahlan` | Confirmer qu'aucune régression n'est apparue |

</div>
