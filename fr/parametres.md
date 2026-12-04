---
title: Paramètres
---

<a name="introduction"></a>
## Introduction

`blitz-php/parametres` est le package officiel de gestion de paramètres dynamiques pour BlitzPHP. Il vous permet de stocker, modifier et récupérer des réglages persistants (dans des fichiers PHP, un fichier JSON, une base de données ou en mémoire) tout en retombant automatiquement sur les valeurs par défaut définies dans vos fichiers de configuration (`app/Config/*.php`).

Ce package est idéal pour gérer des réglages modifiables par l'administrateur ou par chaque utilisateur (nom du site, mode maintenance, thème, préférences de notification, etc.) sans avoir à réécrire vos fichiers de configuration statiques.

<a name="installation"></a>
## Installation

Installez le package via Composer :

```bash
composer require blitz-php/parametres
```

> **Note**  
> Le package `blitz-php/parametres` requiert PHP `^8.2`. Son fichier d'aide `src/Config/helpers.php` est chargé automatiquement par Composer.

<a name="publication-et-migration"></a>
## Publication et migration

<a name="publier-la-configuration"></a>
### Publier le fichier de configuration

Le package enregistre son fichier de configuration via `BlitzPHP\Parametres\Config\Registrar`. Vous pouvez le publier dans votre dossier `app/Config/` à l'aide de la commande [Klinge](/docs/{version}/klinge-commandes#config-publish) :

```bash
php klinge config:publish parametres
```

Cette commande crée le fichier `app/Config/parametres.php`.

<a name="executer-la-migration"></a>
### Exécuter la migration (gestionnaire `database`)

Si vous choisissez d'utiliser le gestionnaire `database`, vous devez créer la table correspondante dans votre base de données en exécutant les [migrations](/docs/{version}/migrations) :

```bash
php klinge migrate --all
```

La migration `2025-01-14-142118_create_parametres_table.php` (`BlitzPHP\Parametres\Database\Migrations\CreateParametresTable`) vérifie d'abord si le gestionnaire `database` est actif et accessible en écriture (`shouldRun()`). Si c'est le cas, elle crée la table configurée dans `parametres.database.table` (par défaut `parametres`) avec les colonnes suivantes :

<div class="overflow-auto">

| Colonne | Type | Description |
| --- | --- | --- |
| `id` | Clé primaire auto-incrémentée | Identifiant unique de l'entrée |
| `file` | `string` | Nom du fichier de configuration (ex. `app`) |
| `key` | `string` | Nom de la propriété (supporte la notation par points) |
| `value` | `text` *(nullable)* | Valeur stockée (scalaires ou données sérialisées) |
| `type` | `string(31)` *(défaut `'string'`)* | Type PHP d'origine (`string`, `integer`, `boolean`, `array`, etc.) |
| `context` | `string` *(nullable)* | Identifiant du contexte optionnel (ex. `user:42`) |
| `created_at` / `updated_at` | `timestamps` | Horodatage de création et de mise à jour |

</div>

<a name="configuration"></a>
## Configuration

Le fichier `app/Config/parametres.php` permet de choisir les gestionnaires actifs et de configurer chacun d'eux :

```php
<?php

use BlitzPHP\Parametres\Handlers\ArrayHandler;
use BlitzPHP\Parametres\Handlers\DatabaseHandler;
use BlitzPHP\Parametres\Handlers\FileHandler;
use BlitzPHP\Parametres\Handlers\JsonHandler;

return [
    /**
     * Les gestionnaires disponibles.
     * L'alias doit correspondre à une clé disponible plus bas ; avec le tableau des paramètres contenant 'class'.
     *
     * @var list<string>
     */
    'handlers' => ['file'],

    /**
     * Paramètres du gestionnaire "Array".
     */
    'array' => [
        'class'     => ArrayHandler::class,
        'writeable' => true,
    ],

    /**
     * Paramètres du gestionnaire "Database".
     */
    'database' => [
        'class'        => DatabaseHandler::class,
        'table'        => 'parametres',
        'group'        => null,
        'writeable'    => true,
        'defer_writes' => false,
    ],

    /**
     * Paramètres du gestionnaire "Json".
     */
    'json' => [
        'class'        => JsonHandler::class,
        'file'         => storage_path('app/.parametres.json'),
        'writeable'    => true,
        'defer_writes' => false,
    ],

    /**
     * Paramètres du gestionnaire "File".
     */
    'file' => [
        'class'        => FileHandler::class,
        'path'         => storage_path('app/parametres'),
        'writeable'    => true,
        'defer_writes' => false,
    ],
];
```

<a name="ordre-des-gestionnaires-et-droits-d-ecriture"></a>
### Ordre des gestionnaires et droits d'écriture

- La clé `handlers` accepte plusieurs alias dans l'ordre de priorité de lecture. Lors d'un appel à `get()`, le premier gestionnaire contenant la clé renvoie la valeur.
- Seuls les gestionnaires ayant `'writeable' => true` reçoivent les opérations d'écriture (`set`, `setMany`), de suppression (`forget`, `forgetMany`) et de vidage (`flush`).
- Si aucun gestionnaire accessible en écriture n'est configuré, toute tentative d'écriture lève une `RuntimeException`.

<a name="ecritures-differees"></a>
### Écritures différées (`defer_writes`)

Les gestionnaires `database`, `file` et `json` prennent en charge l'option `'defer_writes' => true`. Lorsqu'elle est activée :

- Les modifications restent immédiatement disponibles en mémoire pendant la requête en cours ;
- Les écritures et suppressions sont regroupées et persistées en une seule passe à la fin de l'exécution via l'[événement système](/docs/{version}/evenements#evenements-systeme) `post_system`.

<a name="utilisation-de-base"></a>
## Utilisation de base

Vous pouvez interagir avec les paramètres via le service `service('parametres')` (ou `\BlitzPHP\Parametres\Config\Services::parametres()`) ou via la fonction helper globale `parametre()`.

<a name="le-helper-parametre"></a>
### Le helper `parametre()`

Le package expose la fonction globale `parametre(?string $key = null, $value = null)` :

```php
// Récupérer l'instance du service Parametres
$parametres = parametre();

// Lire un paramètre (retourne config('app.name') si non surchargé)
$siteName = parametre('app.name');

// Enregistrer ou modifier un paramètre
parametre('app.name', 'Mon Super Site');
```

> **Note**  
> Le helper s'appelle bien `parametre()` (au singulier) et gère la lecture (1 argument) ainsi que l'écriture (2 arguments). Pour passer un contexte, une valeur par défaut ou effectuer des opérations par lots, utilisez directement `parametre()->get(...)` ou `service('parametres')->...`.

<a name="syntaxe-des-cles"></a>
### Syntaxe des clés et repli sur `config()`

Chaque clé doit obligatoirement respecter la syntaxe `fichier.propriete` (ou `fichier.sous_cle.propriete`), où la première partie correspond au nom du fichier de configuration dans `app/Config/`.

Si une clé ne contient pas de point (ex. `'site_name'`), une `InvalidArgumentException` est levée.

Lors de la lecture d'une clé :

1. `Parametres` parcourt les gestionnaires configurés dans `handlers` ;
2. Si un contexte est spécifié et qu'aucune valeur n'est trouvée pour ce contexte, il recherche la valeur générale (`context = null`) ;
3. Si aucun gestionnaire ne contient la clé, il lit la valeur par défaut via `config($file)` ;
4. Si la clé n'existe pas non plus dans le fichier de configuration, la valeur `$default` passée à `get()` est retournée.

<a name="lire-ecrire-et-supprimer"></a>
## Lire, écrire et supprimer des paramètres

<a name="lecture-avec-get-et-getmany"></a>
### Lecture (`get` et `getMany`)

```php
$parametres = service('parametres');

// Lire une valeur avec valeur par défaut si absente des gestionnaires et de config()
$perPage = $parametres->get('app.per_page', default: 15);

// Lire plusieurs clés d'un seul coup
$values = $parametres->getMany([
    'app.name',
    'app.timezone',
    'mail.from_address',
]);
```

Les types PHP d'origine (`bool`, `int`, `float`, `string`, `array`, objets sérialisables) sont automatiquement préservés lors de la sauvegarde et restaurés à la lecture.

<a name="ecriture-avec-set-et-setmany"></a>
### Écriture (`set` et `setMany`)

```php
$parametres = service('parametres');

// Définir un seul paramètre
$parametres->set('app.name', 'Blitz Store');
$parametres->set('app.maintenance', true);
$parametres->set('app.allowed_ips', ['127.0.0.1', '10.0.0.1']);

// Définir plusieurs paramètres en lot (optimisé pour File, Json et Database)
$parametres->setMany([
    'app.name'     => 'Blitz Store',
    'app.timezone' => 'Africa/Douala',
    'app.locale'   => 'fr',
]);
```

<a name="suppression-avec-forget-forgetmany-et-flush"></a>
### Suppression (`forget`, `forgetMany` et `flush`)

Supprimer un paramètre efface sa valeur personnalisée du stockage persistant. Lors du prochain appel à `get()`, la valeur par défaut du fichier de configuration sera à nouveau utilisée.

```php
$parametres = service('parametres');

// Supprimer une clé
$parametres->forget('app.name');

// Supprimer plusieurs clés en lot
$parametres->forgetMany([
    'app.name',
    'app.timezone',
]);

// Supprimer TOUS les paramètres persistés (à utiliser avec précaution)
$parametres->flush();
```

<a name="verifier-l-existence-sur-un-gestionnaire"></a>
### Vérifier l'existence sur un gestionnaire (`has`)

Chaque gestionnaire (`BaseHandler`) implémente également `has(string $file, string $property, ?string $context = null): bool` pour vérifier si une valeur est explicitement persistée dans ce gestionnaire (sans repli sur `config()`).

<a name="gestion-des-contextes"></a>
## Contextes (paramètres par utilisateur, par tenant, etc.)

Toutes les méthodes de lecture, d'écriture et de suppression acceptent un paramètre optionnel `?string $context = null` permettant d'isoler des valeurs pour un utilisateur, une organisation ou tout autre identifiant métier :

```php
$userContext = 'user:' . $user->id;

// Enregistrer des préférences spécifiques à cet utilisateur
parametre()->set('app.theme', 'dark', $userContext);
parametre()->setMany([
    'app.locale'   => 'fr',
    'app.timezone' => 'Europe/Paris',
], $userContext);

// Récupérer le thème de l'utilisateur (revient au réglage global si non défini)
$theme = parametre()->get('app.theme', $userContext, 'light');

// Supprimer uniquement le réglage de cet utilisateur
parametre()->forget('app.theme', $userContext);
```

> **Note**  
> Dans `FileHandler`, les contextes sont stockés dans des sous-répertoires nommés à partir du hachage `xxh128` de la chaîne de contexte (`storage/app/parametres/{hash}/{fichier}.php`), ce qui permet d'utiliser n'importe quelle chaîne de contexte sans risque de caractères invalides dans le système de fichiers.

<a name="les-gestionnaires"></a>
## Détail des gestionnaires

<div class="overflow-auto">

| Alias | Classe | Stockage | Usage recommandé |
| --- | --- | --- | --- |
| `file` *(défaut)* | `BlitzPHP\Parametres\Handlers\FileHandler` | Fichiers PHP dans `storage/app/parametres/` | Applications mono-serveur, performant grâce au cache mémoire et verrouillage `flock` |
| `database` | `BlitzPHP\Parametres\Handlers\DatabaseHandler` | Table SQL (`parametres` par défaut) | Applications multi-serveurs / distribuées, requêtes groupées avec transactions |
| `json` | `BlitzPHP\Parametres\Handlers\JsonHandler` | Fichier unique `storage/app/.parametres.json` | Stockage portable lisible au format JSON |
| `array` | `BlitzPHP\Parametres\Handlers\ArrayHandler` | Tableau PHP en mémoire (non persistant) | [Tests unitaires](/docs/{version}/tests) ou surcharges temporaires |

</div>

<a name="gestionnaire-json-exceptions"></a>
### Exceptions spécifiques au gestionnaire JSON

`JsonHandler` lève une `BlitzPHP\Parametres\Exceptions\ParametresException` dans les cas suivants :
- le chemin du fichier de stockage n'est pas défini (`ParametresException::fileForStorageNotDefined()`) ;
- le répertoire parent du fichier JSON n'existe pas (`ParametresException::directoryOfFileNotFound($path)`).

<a name="commande-cli-klinge"></a>
## Commande Klinge (`parametres:clear`)

Le package enregistre automatiquement la commande Klinge `parametres:clear` (groupe `Housekeeping`), qui appelle `service('parametres')->flush()` afin de vider tous les paramètres stockés dans les gestionnaires accessibles en écriture :

```bash
# Avec confirmation interactive
php klinge parametres:clear

# Sans demande de confirmation
php klinge parametres:clear --yes
# ou
php klinge parametres:clear -y
```
