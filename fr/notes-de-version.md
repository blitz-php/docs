---
title: Notes de version
---

<a name="politique-de-versionnement"></a>
## Politique de versionnement

BlitzPHP suit les principes du **versionnement sémantique ([SemVer](https://semver.org/lang/fr/))** selon le format `MAJEURE.MINEURE.CORRECTIF` :

- **Versions majeures (`X.0.0`)** : introduisent des évolutions structurelles importantes ou des changements incompatibles avec les versions précédentes. Chaque évolution majeure est accompagnée d'instructions détaillées dans le [guide de mise à niveau](/docs/{version}/mise-a-niveau).
- **Versions mineures (`1.X.0`)** : ajoutent de nouvelles fonctionnalités et améliorations tout en préservant la rétrocompatibilité au sein de la même branche majeure.
- **Versions correctives (`1.0.X`)** : livrent des corrections de bogues, des améliorations de stabilité et des correctifs de sécurité sans rupture d'API.

<a name="branche-1-x"></a>
## Branche 1.x et prérequis

La branche **1.x** (`1.x-dev`, portée par `blitz-php/app-skeleton` avec `blitz-php/framework: ^1.0.0-rc`) marque la consolidation modulaire de BlitzPHP après les cycles de développement `0.10.x` à `0.13` (notamment visibles dans le journal de modifications de `blitz-php/framework`).

<a name="exigences-php-et-extensions"></a>
### Exigences PHP et extensions

La série `1.x` relève la version minimale requise afin de tirer pleinement parti des fonctionnalités modernes de PHP :

- **PHP `>= 8.2` (`^8.2`)** : requis par `blitz-php/framework`, `blitz-php/autoloader`, `blitz-php/contracts`, `blitz-php/session`, `blitz-php/translator`, `blitz-php/utilities`, `blitz-php/database`, `blitz-php/wolke`, `blitz-php/schild`, `blitz-php/parametres`, `blitz-php/tasks`, `blitz-php/vollmacht` et `blitz-php/coding-standard`.
- **Extensions PHP requises par le noyau** : `ext-intl` et `ext-mbstring`.
- **Extensions requises selon les composants** :
  - `ext-pdo` pour `blitz-php/database` et `blitz-php/wolke` ;
  - `ext-json` pour `blitz-php/tasks`, `blitz-php/vollmacht` et `blitz-php/socialite` ;
  - `ext-openssl` pour la gestion des clés OAuth2 (`blitz-php/vollmacht`) et l'authentificateur JWT de `blitz-php/schild`.

<a name="points-marquants-de-l-architecture-1-x"></a>
## Points marquants de l'architecture 1.x

<a name="modularisation-du-noyau"></a>
### Modularisation du noyau (`core-components`)

Le cœur du framework (`blitz-php/framework`) s'appuie sur un ensemble de paquets découplés et versionnés indépendamment :

<div class="overflow-auto">

| Composant | Contrainte dans `1.x` | Responsabilité principale |
|---|---|---|
| `blitz-php/contracts` | `^1.14` | Interfaces et contrats officiels du framework |
| `blitz-php/utilities` | `^1.9` | Helpers orientés objet (`Arr`, `Collection`, `Date`, `Str`, `Jwt`, etc.) |
| `blitz-php/traits` | `^1.7` | Traits réutilisables partagés entre les composants |
| `blitz-php/autoloader` | `^1.2` | Chargement PSR-4 et localisateur de fichiers avec mise en cache |
| `blitz-php/cache` | `^1.4` | Gestionnaire de cache compatible **PSR-16** (`file`, `memcached`, `redis`, `wincache`, `apcu`) |
| `blitz-php/filesystem` | `^1.2` | Abstraction de stockage basée sur `league/flysystem` (`^3.15`) et `symfony/finder` |
| `blitz-php/session` | `^1.5` | Gestion des sessions et cookies avec journalisation PSR-3 |
| `blitz-php/translator` | `^0.1` | Système de traduction et localisation multi-langues |
| `blitz-php/annotations` | `^1.0` | Prise en charge des annotations basée sur `mindplay/annotations` |

</div>

<a name="injection-de-dependances-et-standards-http"></a>
### Conteneur PSR-11, HTTP PSR-7/PSR-15 et journalisation

- **Conteneur d'injection de dépendances** : propulsé par `php-di/php-di` (`^7.1`), offrant la résolution automatique sans configuration dans les contrôleurs, middlewares, écouteurs d'événements et commandes CLI.
- **Couche HTTP standardisée** : fondée sur `guzzlehttp/psr7` (`^2.9`) et `psr/http-server-middleware` (`^1.0`) pour des requêtes, réponses et middlewares conformes aux standards PSR-7 et PSR-15.
- **Journalisation et débogage** : intégration de `monolog/monolog` (`^3.10`), `kint-php/kint` (`^6.1`) et `filp/whoops` (`^2.18` en développement).

<a name="validation-autonome"></a>
### Validation des données autonome

Le système de [validation](/docs/{version}/validation) s'appuie directement sur `dimtrovich/validation` (`^1.5`), fournissant de manière autonome les règles de validation inspirées de `Illuminate\Validation`, la syntaxe par points pour les tableaux imbriqués, la validation de schémas (`nette/schema`) et la négociation de contenu automatique en cas d'échec.

<a name="base-de-donnees-et-wolke-orm"></a>
### Base de données et Wolke ORM

- **`blitz-php/database` (`^1.0.0-rc`)** : enveloppe PDO légère et expressive supportant MySQL, PostgreSQL, SQL Server et SQLite, avec Query Builder, générateur de schémas, migrations, seeders et repositories.
- **`blitz-php/wolke` (`^1.2.0-rc`)** : ORM officiel rapide pour BlitzPHP prenant en charge les entités, les [relations](/docs/{version}/wolke-relations), les [collections](/docs/{version}/wolke-collections), les [mutateurs et casts](/docs/{version}/wolke-mutateurs) ainsi que la [sérialisation](/docs/{version}/wolke-serialisation).

<a name="authentification-schild-et-oauth2"></a>
### Authentification Schild, Socialite et serveur OAuth2 Vollmacht

- **`blitz-php/schild` (`^1.7.1-rc`)** : système complet d'authentification et d'autorisation pour BlitzPHP intégrant `blitz-php/wolke` et `blitz-php/parametres`, avec gestion des sessions, groupes et permissions, réinitialisation de mot de passe, bannissement, tokens d'accès et authentification JWT (`firebase/php-jwt`).
- **`blitz-php/vollmacht`** : serveur OAuth2 officiel reposant sur `league/oauth2-server` (`^9.0`), `firebase/php-jwt` (`^7.0.5`) et `spatie/crypto` (`^2.1`).
- **`blitz-php/socialite`** : adaptateur OAuth 1 et OAuth 2 pour l'authentification auprès de fournisseurs tiers.

<a name="klinge-cli-vues-et-evenements"></a>
### Console Klinge, composants de vue et événements

- **Klinge CLI (`dimtrovich/console ^0.12`)** : découverte automatique des commandes dans `Commands/` et `Cli/Commands/`, vérificateur automatique de dépendances requises avant exécution, commandes de génération (`make:*`, notamment `make:component` pour les composants de vue), inspection (`about`, `config:check`, `namespaces`, `route:list`, `middleware:check`) et maintenance (`publish`, `cache:clear`, `optimize`).
- **Composants de vue et moteurs** : prise en charge des composants de vue natifs ([Vues natives BlitzPHP](/docs/{version}/vues-natives)) et d'adaptateurs frontend modernes.
- **Événements et cycle de vie** : découverte automatique des écouteurs via `EventDiscover` et émission de l'événement `app:init` lors de l'initialisation de l'application.

<a name="ecosysteme-de-packages-officiels"></a>
### Packages officiels et adaptés complémentaires

- **`blitz-php/parametres` (`^1.3` / `^1.4`)** : persistance dynamique des paramètres applicatifs (inspiré de `codeigniter4/settings`).
- **`blitz-php/http-client`** : client HTTP fluide construit autour de `guzzlehttp/guzzle` (`^7.5`).
- **`blitz-php/inertia`** : adaptateur serveur [Inertia](/docs/{version}/inertia) avec prise en charge du rendu côté serveur (SSR).
- **`blitz-php/tasks`** : planificateur de tâches récurrentes basé sur `blitz-php/parametres`.
- **`blitz-php/queue`** : gestionnaire de files d'attente supportant les pilotes Base de données, Redis (`ext-redis` / `predis/predis`) et RabbitMQ (`php-amqplib/php-amqplib`).

<a name="outillage-de-developpement-et-qualite"></a>
### Outillage de développement et qualité de code

La branche `1.x` standardise l'outillage de qualité autour de :

- **Kahlan** (`^5.2` / `^6.1`) pour les tests unitaires et fonctionnels ;
- **PHPStan 2** (`^2.1`) avec règles strictes pour l'analyse statique ;
- **Rector** (`2.3.6`) pour les vérifications et modernisations automatisées ;
- **`blitz-php/coding-standard` (`^1.6`)** basé sur **PHP CS Fixer (`^3.94`)** et **Nexus CS Config (`^3.28`)**.
