---
title: Packages autonomes
---

<a name="introduction"></a>
## Introduction

Bien que BlitzPHP soit conçu comme un framework complet et cohérent, son architecture est modulaire : la majorité de ses fonctionnalités sont extraites dans des packages Composer indépendants sous l'organisation `blitz-php/*`.

Vous pouvez ainsi utiliser ces bibliothèques **au sein d'une application BlitzPHP** (certaines sont déjà incluses par défaut dans `blitz-php/framework`, d'autres s'installent à la demande), mais également **en dehors de BlitzPHP**, dans n'importe quel projet PHP compatible.

<a name="composants-coeur-du-framework"></a>
## Composants cœur du framework

Ces bibliothèques constituent les briques fondamentales de `blitz-php/framework`. Elles sont installées automatiquement avec le framework, mais peuvent aussi être installées individuellement dans un projet PHP autonome.

<a name="blitz-php-annotations"></a>
### `blitz-php/annotations`

Gestion des annotations PHP basée sur `mindplay/annotations`.

* **Namespace** : `BlitzPHP\Annotations\`
* **Prérequis** : PHP `>=7.4 | ^8.0`, `mindplay/annotations` (`^1.3`)

```bash
composer require blitz-php/annotations
```

<a name="blitz-php-autoloader"></a>
### `blitz-php/autoloader`

Système d'autoloading PSR-4, classmap, fichiers et découverte automatique de composants Composer pour BlitzPHP. Consultez [la documentation de l'Autoloader](/docs/{version}/autoloader).

* **Namespace** : `BlitzPHP\Autoloader\`
* **Prérequis** : PHP `^8.2`, `blitz-php/contracts` (`^1.14`), `psr/simple-cache` (`^2.0`)

```bash
composer require blitz-php/autoloader
```

<a name="blitz-php-cache"></a>
### `blitz-php/cache`

Bibliothèque de mise en cache multi-pilotes implémentant la norme PSR-16 (`psr/simple-cache-implementation`). Consultez [la documentation du Cache](/docs/{version}/cache).

* **Namespace** : `BlitzPHP\Cache\`
* **Prérequis** : PHP `>=8.0`, `blitz-php/traits` (`^1.6 <1.7`), `psr/simple-cache` (`^2.0`)

```bash
composer require blitz-php/cache
```

<a name="blitz-php-contracts"></a>
### `blitz-php/contracts`

Ensemble des interfaces et contrats partagés par les composants de l'écosystème BlitzPHP. Consultez [la documentation des Contrats](/docs/{version}/contrats).

* **Namespace** : `BlitzPHP\Contracts\`
* **Prérequis** : PHP `^8.2`

```bash
composer require blitz-php/contracts
```

<a name="blitz-php-filesystem"></a>
### `blitz-php/filesystem`

Abstraction du système de fichiers basée sur `league/flysystem` et `symfony/finder`. Consultez [la documentation sur le stockage des fichiers](/docs/{version}/fichiers).

* **Namespace** : `BlitzPHP\Filesystem\`
* **Prérequis** : PHP `>=8.0`, `blitz-php/traits` (`^1.0`), `blitz-php/translator` (`^0.1.3`), `league/flysystem` (`^3.15`), `symfony/finder` (`^6.0`)
* **Suggestions optionnelles** : `ext-ftp`, `guzzlehttp/psr7`, `league/flysystem-aws-s3-v3`, `league/flysystem-ftp`, `league/flysystem-sftp-v3`, `psr/http-message`, `symfony/filesystem`, `symfony/mime`

```bash
composer require blitz-php/filesystem
```

<a name="blitz-php-session"></a>
### `blitz-php/session`

Bibliothèque de gestion des sessions HTTP et des données flash. Consultez [la documentation sur les Sessions](/docs/{version}/session).

* **Namespace** : `BlitzPHP\Session\`
* **Prérequis** : PHP `^8.2`, `blitz-php/utilities` (`^1.9`), `psr/log` (`^3.0`)

```bash
composer require blitz-php/session
```

<a name="blitz-php-traits"></a>
### `blitz-php/traits`

Collection de traits PHP transversaux utilisés à travers les différents composants de BlitzPHP (ex. `Macroable`, `SingletonTrait`, `Conditionable`, etc.).

* **Namespace** : `BlitzPHP\Traits\`
* **Prérequis** : PHP `>=8.0`, `blitz-php/utilities` (`^1.6 <1.7`)

```bash
composer require blitz-php/traits
```

<a name="blitz-php-translator"></a>
### `blitz-php/translator`

Module de traduction et d'internationalisation avec chargement de fichiers de langue par locale. Consultez [la documentation de Localisation](/docs/{version}/localisation).

* **Namespace** : `BlitzPHP\Translator\`
* **Prérequis** : PHP `^8.2`, `blitz-php/autoloader` (`^1.2`)

```bash
composer require blitz-php/translator
```

<a name="blitz-php-utilities"></a>
### `blitz-php/utilities`

Bibliothèque regroupant les classes utilitaires de BlitzPHP : [Arr](/docs/{version}/arr), [Collection](/docs/{version}/collection), [Date](/docs/{version}/date), [Formatter](/docs/{version}/formatter), [Inflector](/docs/{version}/inflector), [Helpers](/docs/{version}/classe-helper), [Text](/docs/{version}/text), [Timer](/docs/{version}/timer) et [UUID](/docs/{version}/uuid).

* **Namespace** : `BlitzPHP\Utilities\`
* **Prérequis** : PHP `^8.2`, `blitz-php/contracts` (`^1.14`)
* **Suggestions optionnelles** : `firebase/php-jwt` (pour la classe `BlitzPHP\Utilities\Jwt`), `jawira/case-converter` (pour la conversion de casse dans `BlitzPHP\Utilities\Str`)

```bash
composer require blitz-php/utilities
```

<a name="base-de-donnees-orm-et-authentification"></a>
## Base de données, ORM et authentification

Ces packages fournissent la persistance des données et la gestion complète de l'authentification. Ils ne sont pas inclus dans `blitz-php/framework` par défaut et s'installent à la carte selon les besoins de votre application.

<a name="blitz-php-database"></a>
### `blitz-php/database`

Couche d'abstraction de base de données reposant sur PDO : gestion des connexions, [Query Builder](/docs/{version}/query-builder), [Repositories](/docs/{version}/repositories), [Migrations](/docs/{version}/migrations) et [Seeders](/docs/{version}/seeders). Consultez [le guide Base de données](/docs/{version}/base-de-donnees).

* **Namespace** : `BlitzPHP\Database\`
* **Prérequis** : PHP `^8.2`, `ext-pdo`, `blitz-php/traits` (`^1.7`)
* **Suggestion optionnelle** : `dimtrovich/db-dumper` (pour la sauvegarde et la restauration de la base de données)

```bash
composer require blitz-php/database
```

<a name="blitz-php-wolke"></a>
### `blitz-php/wolke`

ORM rapide pour BlitzPHP offrant entités/modèles, [relations](/docs/{version}/wolke-relations), [collections](/docs/{version}/wolke-collections), [mutateurs et casts](/docs/{version}/wolke-mutateurs) ainsi que la [sérialisation](/docs/{version}/wolke-serialisation). Consultez [la documentation de Wolke](/docs/{version}/wolke).

* **Namespace** : `BlitzPHP\Wolke\`
* **Prérequis** : PHP `^8.2`, `blitz-php/database` (`^1.0.0-rc`)

```bash
composer require blitz-php/wolke
```

<a name="blitz-php-schild"></a>
### `blitz-php/schild`

Solution officielle d'authentification et d'autorisation pour BlitzPHP : connexion par session, tokens API/mobiles, authentification JWT, groupes, permissions, réinitialisation de mot de passe et bannissement d'utilisateurs. Consultez [la documentation de Schild](/docs/{version}/schild).

* **Namespace** : `BlitzPHP\Schild\`
* **Prérequis** : PHP `^8.2`, `blitz-php/wolke` (`^1.2.0-rc`), `blitz-php/parametres` (`^1.3.0-rc`), `phpmailer/phpmailer` (`^6.12`)
* **Suggestions optionnelles** : `ext-openssl` et `firebase/php-jwt` (pour l'authentificateur JWT), `blitz-php/http-client` (pour `PwnedValidator`)

```bash
composer require blitz-php/schild
```

<a name="packages-officiels-et-adaptateurs"></a>
## Packages officiels et adaptateurs

Ces composants additionnels complètent votre application avec des fonctionnalités avancées (requêtes HTTP sortantes, files d'attente, OAuth2, planification, Inertia.js, etc.).

<a name="blitz-php-http-client"></a>
### `blitz-php/http-client`

Client HTTP fluide et expressif basé sur Guzzle pour consommer des API externes. Consultez [la documentation du Client HTTP](/docs/{version}/client-http).

* **Namespace** : `BlitzPHP\HttpClient\`
* **Prérequis** : PHP `>=8.0`, `blitz-php/traits` (`^1`), `guzzlehttp/guzzle` (`^7.5`)

```bash
composer require blitz-php/http-client
```

<a name="blitz-php-parametres"></a>
### `blitz-php/parametres`

Bibliothèque permettant de stocker, lire et gérer dynamiquement des paramètres applicatifs persistants. Consultez [la documentation de Paramètres](/docs/{version}/parametres).

* **Namespace** : `BlitzPHP\Parametres\`
* **Prérequis** : PHP `^8.2`

```bash
composer require blitz-php/parametres
```

<a name="blitz-php-queue"></a>
### `blitz-php/queue`

Gestionnaire de files d'attente et de workers asynchrones avec prise en charge de plusieurs pilotes (base de données, Redis, Predis, RabbitMQ).

* **Namespace** : `BlitzPHP\Queue\`
* **Prérequis** : PHP `^8.1`, `blitz-php/database` (`^0.8.3`)
* **Suggestions optionnelles** : `ext-redis` (`RedisDriver`), `predis/predis` (`PredisDriver`), `php-amqplib/php-amqplib` (`RabbitMQDriver`)

```bash
composer require blitz-php/queue
```

<a name="blitz-php-socialite"></a>
### `blitz-php/socialite`

Enveloppe BlitzPHP autour des bibliothèques OAuth 1 et OAuth 2 (inspirée de Laravel Socialite) pour authentifier vos utilisateurs via des fournisseurs tiers (GitHub, Google, Facebook, etc.).

* **Namespace** : `BlitzPHP\Socialite\`
* **Prérequis** : PHP `^8.1`, `ext-json`, `blitz-php/utilities` (`^1.0`), `guzzlehttp/guzzle` (`^6.0|^7.0`)
* **Suggestions optionnelles** : `firebase/php-jwt`, `phpseclib/phpseclib` (requis pour l'authentification via Facebook)

```bash
composer require blitz-php/socialite
```

<a name="blitz-php-tasks"></a>
### `blitz-php/tasks`

Planificateur de tâches récurrentes (cron) pour exécuter périodiquement des commandes, fermetures ou requêtes HTTP. Consultez [la documentation de Planification des tâches](/docs/{version}/planification-des-taches).

* **Namespace** : `BlitzPHP\Tasks\`
* **Prérequis** : PHP `^8.2`, `ext-json`, `blitz-php/parametres` (`^1.4.0-rc`)

```bash
composer require blitz-php/tasks
```

<a name="blitz-php-vollmacht"></a>
### `blitz-php/vollmacht`

Serveur OAuth2 officiel de BlitzPHP reposant sur `league/oauth2-server` et intégré avec Schild pour délivrer et valider des jetons d'accès OAuth2 / JWT.

* **Namespace** : `BlitzPHP\Vollmacht\`
* **Prérequis** : PHP `^8.2`, `ext-json`, `ext-openssl`, `blitz-php/schild` (`^1.7.1-rc`), `firebase/php-jwt` (`^7.0.5`), `league/oauth2-server` (`^9.0`), `spatie/crypto` (`^2.1`)

```bash
composer require blitz-php/vollmacht
```

<a name="blitz-php-inertia"></a>
### `blitz-php/inertia`

Adaptateur Inertia.js côté serveur pour BlitzPHP avec support du rendu côté serveur (SSR). Consultez [la documentation d'Inertia](/docs/{version}/inertia).

* **Namespace** : `BlitzPHP\Inertia\`
* **Prérequis** : PHP `>=8.0`, `blitz-php/http-client` (`^0.0.1`)

```bash
composer require blitz-php/inertia
```

<a name="tableau-recapitulatif"></a>
## Tableau récapitulatif

<div class="overflow-auto">

| Package | Catégorie | PHP min. | Documentation |
| :--- | :--- | :--- | :--- |
| `blitz-php/annotations` | Cœur | `>=7.4 \| ^8.0` | — |
| `blitz-php/autoloader` | Cœur | `^8.2` | [Autoloader](/docs/{version}/autoloader) |
| `blitz-php/cache` | Cœur | `>=8.0` | [Gestion du cache](/docs/{version}/cache) |
| `blitz-php/contracts` | Cœur | `^8.2` | [Les contrats](/docs/{version}/contrats) |
| `blitz-php/filesystem` | Cœur | `>=8.0` | [Stockage des fichiers](/docs/{version}/fichiers) |
| `blitz-php/session` | Cœur | `^8.2` | [Session](/docs/{version}/session) |
| `blitz-php/traits` | Cœur | `>=8.0` | — |
| `blitz-php/translator` | Cœur | `^8.2` | [Localisation](/docs/{version}/localisation) |
| `blitz-php/utilities` | Cœur | `^8.2` | [Classes utilitaires](/docs/{version}/arr) |
| `blitz-php/database` | BDD | `^8.2` | [Base de données](/docs/{version}/base-de-donnees) |
| `blitz-php/wolke` | ORM | `^8.2` | [Wolke - ORM](/docs/{version}/wolke) |
| `blitz-php/schild` | Auth | `^8.2` | [Schild - Auth](/docs/{version}/schild) |
| `blitz-php/http-client` | Officiel | `>=8.0` | [Client HTTP](/docs/{version}/client-http) |
| `blitz-php/parametres` | Officiel | `^8.2` | [Paramètres](/docs/{version}/parametres) |
| `blitz-php/queue` | Composant | `^8.1` | — |
| `blitz-php/socialite` | Composant | `^8.1` | — |
| `blitz-php/tasks` | Composant | `^8.2` | [Planification des tâches](/docs/{version}/planification-des-taches) |
| `blitz-php/vollmacht` | Composant | `^8.2` | — |
| `blitz-php/inertia` | Adaptateur | `>=8.0` | [Inertia](/docs/{version}/inertia) |

</div>
