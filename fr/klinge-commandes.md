---
title: Commandes Klinge
---

<a name="introduction"></a>
## Introduction

BlitzPHP embarque un large éventail de commandes Klinge prêtes à l'emploi. Certaines sont incluses directement dans le noyau (`blitz-php/framework`), tandis que d'autres apparaissent automatiquement dès que vous installez les modules officiels ([Base de données](/docs/{version}/base-de-donnees), [Wolke ORM](/docs/{version}/wolke), [Schild Auth](/docs/{version}/schild), [Planification des tâches](/docs/{version}/planification-des-taches), etc.).

Pour consulter en direct les commandes disponibles dans votre projet, exécutez :

```bash
php klinge
```

Pour afficher la documentation d'une commande spécifique directement dans le terminal :

```bash
php klinge <commande> --help
```

<a name="serveur-et-application"></a>
## Serveur, environnement et application (`BlitzPHP`)

<a name="serve"></a>
### `serve`

Lance le serveur web de développement PHP intégré pointant vers le répertoire `public/`. Si le port demandé est déjà utilisé, Klinge tente automatiquement les 10 ports suivants.

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`--php` | Chemin vers le binaire PHP à utiliser | `PHP_BINARY`
`--host` | Adresse d'écoute HTTP | `localhost`
`--port` | Port d'écoute HTTP | `3300`

</div>

```bash
# Démarrer sur http://localhost:3300
php klinge serve

# Démarrer sur une IP et un port personnalisés
php klinge serve --host=0.0.0.0 --port=8080
```

<a name="about"></a>
### `about`

Affiche un récapitulatif général de votre application réparti en plusieurs sections :
- **Environnement** : nom de l'application, version de BlitzPHP et de PHP, environnement, mode debug, URL, fuseau horaire, locale, route Health Check (`/up`).
- **Cache** : cache de configuration, localisateur de fichiers, vues compilées et statut d'OPcache.
- **Gestionnaires** : cache actif (incluant la chaîne failover le cas échéant), verrous atomiques (`lock`), logs, mail, session et base de données active.
- **Mode Worker** : état FrankenPHP (`ACTIF`, `INSTALLE` ou `NON INSTALLE`), nombre de services persistants et état du ramasse-miettes forcé.

<div class="overflow-auto">

Option | Description
------ | -----------
`--only` | Filtre les sections à afficher (séparées par des virgules, ex: `environnement,cache,mode_worker`)
`--json` | Formate strictement la sortie en JSON

</div>

```bash
php klinge about
php klinge about --only=environnement,mode_worker --json
```

> **Note**  
> Vous pouvez enrichir la sortie de `about` depuis vos propres packages ou services grâce aux méthodes statiques `BlitzPHP\Cli\Commands\Config\About::add()` et `About::format()`.

<a name="down"></a>
### `down`

Met l'application en mode maintenance (HTTP 503 par défaut).

<div class="overflow-auto">

Option | Description
------ | -----------
`--redirect` | URL vers laquelle rediriger toutes les requêtes
`--render` | Vue à pré-rendre dès l'activation (ex: `errors/503`)
`--retry` | Durée en secondes pour l'en-tête `Retry-After`
`--refresh` | Durée en secondes pour l'en-tête `Refresh`
`--secret` | Jeton secret permettant de contourner la maintenance
`-g`, `--generate-secret` | Génère automatiquement un jeton secret de contournement
`--status` | Code de statut HTTP retourné (`503` par défaut)
`--message` | Message personnalisé affiché sur la page de maintenance
`--except` | URIs exclues séparées par des virgules

</div>

```bash
php klinge down --generate-secret --retry=60 --refresh=15
php klinge down --message="Mise à jour en cours" --except="/up"
```

<a name="up"></a>
### `up`

Sort l'application du mode maintenance et rétablit le trafic normal.

```bash
php klinge up
```

<a name="env"></a>
### `env`

Affiche l'environnement d'exécution actuel ou modifie la clé `ENVIRONMENT` dans votre fichier `.env`.

<div class="overflow-auto">

Argument | Description
-------- | -----------
`[environment]` | *(Optionnel)* Nouvel environnement à définir (`production` ou `development`). L'environnement `testing` est réservé aux tests unitaires et est refusé en CLI.

</div>

```bash
# Afficher l'environnement courant
php klinge env

# Basculer le fichier .env vers l'environnement de production
php klinge env production
```

<a name="namespaces"></a>
### `namespaces`

Liste les espaces de noms PSR-4 configurés dans votre application et vérifie que chaque répertoire cible existe bien sur le disque.

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`-b` | Affiche uniquement les namespaces déclarés dans `app/Config/autoload.php` | `false`
`-r` | Affiche les chemins bruts complets sans les raccourcir | `false`
`-m` | Longueur maximale des chemins affichés | `60`

</div>

```bash
php klinge namespaces
php klinge namespaces -b -r -m 100
```

<a name="optimize"></a>
### `optimize`

Optimise votre application pour un déploiement en production :

1. Active `config_cache_enabled` et `locator_cache_enabled` dans `app/Config/optimize.php`.
2. Supprime les fichiers de cache existants (`FileLocatorCache`, `FactoriesCache_config`).
3. Exécute `composer install --no-dev` à la racine du projet.

```bash
php klinge optimize
```

> **Attention**  
> Comme cette commande exécute `composer install --no-dev`, elle supprime les dépendances de développement (telles que Kahlan) de `vendor/`. Ne l'exécutez que dans un contexte de mise en production.

<a name="phpini-check"></a>
### `phpini:check`

Vérifie la configuration `php.ini` actuelle face aux recommandations de production de BlitzPHP.

<div class="overflow-auto">

Argument | Description
-------- | -----------
`opcache` | *(Optionnel)* Affiche les vérifications détaillées liées à OPcache

</div>

```bash
php klinge phpini:check
php klinge phpini:check opcache
```

<a name="middleware-check"></a>
### `middleware:check`

Affiche la liste des middlewares exécutés pour une méthode HTTP et une URI données.

<div class="overflow-auto">

Argument | Description
-------- | -----------
`method` | Méthode HTTP (`get`, `post`, `put`, `delete`, etc.)
`route` | Chemin d'URI de la route à inspecter

</div>

```bash
php klinge middleware:check GET /
php klinge middleware:check PUT products/1
```

<a name="publish"></a>
### `publish`

Découvre et exécute toutes les classes `BlitzPHP\Publisher\Publisher` situées dans les répertoires `Publishers/` des namespaces enregistrés (pratique après l'installation d'un package).

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`directory` *(arg)* | Sous-répertoire à analyser dans chaque namespace | `Publishers`
`-n`, `--namespace` *(opt)* | Limite la découverte à un namespace précis | Tous

</div>

```bash
php klinge publish
php klinge publish -n BlitzPHP\\Tasks
```

<a name="route-list"></a>
### `route:list`

Répertorie toutes les routes de votre application (routes définies dans `app/Config/routes.php` et routes découvertes automatiquement si l'auto-routage est activé).

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`--host` | Spécifie le nom d'hôte (`HTTP_HOST`) simulé | —
`--domain` | Filtre par domaine | —
`--method` | Filtre par méthode HTTP (`GET`, `POST`, etc.) | —
`--name` | Filtre par nom de route | —
`--handler` | Filtre par contrôleur / gestionnaire | —
`--path` | Affiche uniquement les URI contenant le motif donné | —
`--except-path` | Exclut les URI contenant le motif donné (séparés par des virgules) | —
`--except-vendor` | Exclut les routes définies dans `vendor/` | —
`--only-vendor` | N'affiche que les routes définies dans `vendor/` | —
`--sort` | Colonne de tri (`domain`, `method`, `uri`, `name`, `handler`, `middleware`, `definition`) | `uri`
`-r`, `--reverse` | Inverse l'ordre d'affichage | —
`--json` | Exporte la liste des routes au format JSON | —
`--show-stats` | Affiche un résumé statistique des routes collectées | —
`-v`, `--verbosity` | Affiche également les middlewares associés sous chaque route | `0`

</div>

```bash
php klinge route:list
php klinge route:list --method=POST --show-stats
php klinge route:list -v --except-vendor
```

<a name="test"></a>
### `test` *(fournie par `blitz-php/spec`)*

Exécute la suite de tests de l'application via le package officiel `blitz-php/spec` (`composer require --dev blitz-php/spec`). La commande apparaît automatiquement dès que le package est installé.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`path` *(arg)* | Chemin optionnel d'un fichier ou dossier de specs à exécuter | —
`--filter` *(opt)* | Filtre les spécifications par motif (`--grep`) | —
`--testsuite` *(opt)* | Exécute une suite déclarée dans `suites` de `app/Config/spec.php` (insensible à la casse ; repli sur `spec/<suite>`) | —
`--coverage` *(opt)* | Active le rapport de couverture de code (niveau `1` à `4`, avec `XDEBUG_MODE=coverage`) | —
`--clover` *(opt)* | Exporte le rapport Clover XML vers un fichier | —
`--stop-on-failure` *(opt)* | Arrête l'exécution dès le premier échec (`--ff=1`) | `false`
`--reporter` *(opt)* | Format de sortie (`dot`, `verbose`, `tree`, `bar`, `tap`) | `dot`
`--no-colors` *(opt)* | Désactive les couleurs ANSI | `false`
`--no-header` *(opt)* | Masque la bannière d'en-tête | `false`

</div>

```bash
php klinge test
php klinge test --testsuite=Feature --stop-on-failure
php klinge test spec/Unit/OrderService.spec.php --filter="calcule" --reporter=verbose
php klinge test --coverage=3 --clover=clover.xml
```

<a name="configuration"></a>
## Configuration (`Configuration`)

<a name="config-cache"></a>
### `config:cache`

Compile, valide et regroupe toutes les configurations de l'application, du framework et des packages dans un unique fichier optimisé `storage/framework/cache/config.php` afin d'accélérer le démarrage de l'application.

<div class="overflow-auto">

Option | Description
------ | -----------
`--strict` | Interrompt la commande avec une erreur si un groupe contient une valeur non sérialisable (ex: `Closure`)

</div>

```bash
php klinge config:cache
php klinge config:cache --strict
```

<a name="config-clear"></a>
### `config:clear`

Supprime le fichier de cache compilé de la configuration (`storage/framework/cache/config.php`).

```bash
php klinge config:clear
```

<a name="config-check"></a>
### `config:check`

Inspecte et affiche de manière lisible toutes les clés et valeurs effectives d'un groupe de configuration (après fusion avec `.env` et valeurs par défaut).

<div class="overflow-auto">

Argument | Description
-------- | -----------
`config` | Nom du fichier/groupe de configuration à inspecter (ex: `app`, `database`, `auth`)

</div>

```bash
php klinge config:check app
php klinge config:check database
```

<a name="config-list"></a>
### `config:list`

Liste tous les fichiers de configuration disponibles (fournis par BlitzPHP et ses packages) ainsi que leur statut de publication dans `app/Config/`.

<div class="overflow-auto">

Option | Description
------ | -----------
`--only-available` | Affiche uniquement les configurations non encore publiées
`--only-published` | Affiche uniquement les configurations déjà publiées
`--namespace` | Filtre par namespace racine (ex: `--namespace=BlitzPHP\\Database`)

</div>

```bash
php klinge config:list
php klinge config:list --only-available
```

<a name="config-publish"></a>
### `config:publish`

Publie un ou plusieurs fichiers de configuration du framework ou des packages dans votre dossier `app/Config/`. Si aucun nom n'est fourni, un menu interactif à choix multiples vous est proposé.

<div class="overflow-auto">

Argument / Option | Description
----------------- | -----------
`name` *(arg)* | Nom du fichier de configuration (ou plusieurs noms séparés par des virgules)
`--all` *(opt)* | Publie tous les fichiers de configuration disponibles
`-c, --config` *(opt)* | Clés de premier niveau à extraire, séparées par des virgules (utilisable sur un seul fichier à la fois)
`--skip-on-missing` *(opt)* | Ignore les fichiers ou clés non reconnus sans interrompre l'exécution
`--force` *(opt)* | Écrase les fichiers déjà présents dans `app/Config/`

</div>

```bash
php klinge config:publish database
php klinge config:publish log --config=handlers,valid_handlers
php klinge config:publish app,cache --force
php klinge config:publish --all
```

> **Note**  
> Lorsqu'un fichier est publié partiellement avec `--config`, toutes les clés de premier niveau omises restent accessibles au runtime : BlitzPHP bascule automatiquement vers les valeurs internes du framework ou du package concerné.

<a name="config-sync"></a>
### `config:sync`

Détecte et synchronise les nouvelles clés de configuration de premier niveau introduites par le framework ou les packages dans les fichiers déjà publiés dans `app/Config/`. Si aucun argument ni option `--list`/`--all` n'est fourni, un menu interactif propose les configurations à mettre à jour.

<div class="overflow-auto">

Argument / Option | Description
----------------- | -----------
`name` *(arg)* | Nom du fichier de configuration à synchroniser (ou plusieurs noms séparés par des virgules)
`--list` *(opt)* | Liste les configurations publiées dans l'application et leurs nouvelles clés disponibles
`--all` *(opt)* | Synchronise toutes les configurations publiées ayant de nouvelles clés
`-k, --keys` *(opt)* | Clés de premier niveau à synchroniser, séparées par des virgules (utilisable sur un seul fichier à la fois)
`--dry-run` *(opt)* | Prévisualise les clés qui seraient ajoutées sans modifier les fichiers
`--namespace` *(opt)* | Filtre par namespace racine lors du listage ou avec `--all` (ex: `--namespace=BlitzPHP\\Database`)

</div>

```bash
php klinge config:sync --list
php klinge config:sync cache
php klinge config:sync cache -k failover
php klinge config:sync --all --dry-run
php klinge config:sync --all
```

> **Note**  
> `config:sync` préserve vos valeurs personnalisées, commentaires et appels `env()`, et importe automatiquement les instructions `use` manquantes nécessaires aux nouvelles clés. Si un fichier n'est pas encore publié dans `app/Config/`, utilisez d'abord `php klinge config:publish <nom>`.

<a name="cache"></a>
## Cache (`Cache`)

<a name="cache-clear"></a>
### `cache:clear`

Vide l'ensemble du cache système pour le pilote spécifié (ou le pilote configuré par défaut dans `config('cache.handler')`).

<div class="overflow-auto">

Argument | Description | Défaut
-------- | ----------- | ------
`driver` | *(Optionnel)* Nom du pilote de cache à vider (`file`, `redis`, `memcached`, `apcu`, etc.) | `config('cache.handler')`

</div>

```bash
php klinge cache:clear
php klinge cache:clear file
```

<a name="cache-info"></a>
### `cache:info`

Affiche un tableau détaillant les entrées présentes dans le cache (nom, chemin serveur, taille, date).

<div class="overflow-auto">

Argument | Description
-------- | -----------
`driver` | *(Optionnel)* Pilote à inspecter (seul le gestionnaire `file` configuré est supporté par cette commande)

</div>

```bash
php klinge cache:info
```

<a name="securite"></a>
## Sécurité (`Sécurité`)

<a name="key-generate"></a>
### `key:generate`

Génère une nouvelle clé de chiffrement aléatoire pour votre application et l'enregistre sous la clé `encryption.key` dans votre fichier `.env` (en créant `.env` depuis `.env.example` s'il n'existe pas encore).

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`-f`, `--force` | Force le remplacement de la clé existante sans confirmation | `false`
`--length` | Longueur aléatoire en octets avant encodage | `32`
`--prefix` | Format d'encodage (`hex2bin` ou `base64`) | `hex2bin`
`--show` | Affiche la clé générée dans le terminal sans modifier `.env` | `false`

</div>

```bash
php klinge key:generate
php klinge key:generate --force --prefix=base64
php klinge key:generate --show
```

<a name="generateurs"></a>
## Générateurs de code (`Générateurs`)

Les commandes `make:*` génèrent rapidement le squelette des classes de votre application. Elles partagent généralement les options `--namespace` (défaut `APP_NAMESPACE`), `--suffix` (ajoute le suffixe du composant, ex. `User` -> `UserController`) et `--force` (écrase un fichier existant).

<a name="make-command"></a>
### `make:command`

Génère une nouvelle commande Klinge dans `app/Commands/`.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe de commande | —
`--command` *(opt)* | Nom d'invocation de la commande en CLI | `command:name`
`--type` *(opt)* | Type de commande (`basic` ou `generator`) | `basic`
`--group` *(opt)* | Groupe d'affichage dans l'aide | `{APP_NAME}` ou `{APP_NAME}:Generateurs`
`--namespace` *(opt)* | Namespace racine cible | `APP_NAMESPACE`
`--suffix` *(opt)* | Ajoute `Command` au nom de la classe | `false`
`--force` *(opt)* | Force l'écrasement du fichier existant | `false`

</div>

```bash
php klinge make:command SendNewsletter --command=newsletter:send --group=Emails
```

<a name="make-component"></a>
### `make:component`

Génère un composant de vue contrôlé dans `app/Components/` (suffixé automatiquement par `Component`) ainsi que son fichier de vue associé en `kebab-case`.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe du composant | —
`--namespace` *(opt)* | Namespace racine cible | `APP_NAMESPACE`
`--force` *(opt)* | Force l'écrasement des fichiers existants | `false`

</div>

```bash
php klinge make:component AlertBox
```

<a name="make-controller"></a>
### `make:controller`

Génère un nouveau contrôleur dans `app/Controllers/` (suffixé automatiquement par `Controller`).

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe du contrôleur | —
`--bare` *(opt)* | Étend `BlitzPHP\Controllers\BaseController` au lieu de `AppController` | `false`
`--restful` *(opt)* | Étend un contrôleur RESTful (`controller` pour `ResourceController` ou `presenter` pour `ResourcePresenter`) | —
`--invokable` *(opt)* | Génère un contrôleur à action unique (`__invoke`) | `false`
`--namespace` *(opt)* | Namespace racine cible | `APP_NAMESPACE`
`--force` *(opt)* | Force l'écrasement du fichier existant | `false`

</div>

```bash
php klinge make:controller Post
php klinge make:controller Api/Product --restful=controller
php klinge make:controller Dashboard --invokable
```

<a name="make-mail"></a>
### `make:mail`

Génère une classe d'e-mail dans `app/Mail/`.

<div class="overflow-auto">

Argument | Description
-------- | -----------
`name` | Nom de la classe d'e-mail

</div>

```bash
php klinge make:mail WelcomeMail
```

<a name="make-middleware"></a>
### `make:middleware`

Génère un middleware dans `app/Middlewares/`.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe du middleware | —
`--standard` *(opt)* | Standard du middleware (`psr15` ou `psr7`) | `psr15`
`--namespace` *(opt)* | Namespace racine cible | `APP_NAMESPACE`
`--suffix` *(opt)* | Ajoute `Middleware` au nom de la classe | `false`
`--force` *(opt)* | Force l'écrasement du fichier existant | `false`

</div>

```bash
php klinge make:middleware Auth --suffix
php klinge make:middleware Cors --standard=psr7
```

<a name="make-validation"></a>
### `make:validation`

Génère une classe de validation de requête dans `app/Validations/`.

<div class="overflow-auto">

Argument | Description
-------- | -----------
`name` | Nom de la classe de validation

</div>

```bash
php klinge make:validation CreatePostValidation
```

<a name="make-scaffold"></a>
### `make:scaffold`

Génère en une seule passe un ensemble complet de fichiers pour une ressource : contrôleur (`make:controller`), et si le package `blitz-php/database` est installé : modèle (`make:model`), migration (`make:migration`) et seeder (`make:seeder`).

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de base de la ressource | —
`--bare` *(opt)* | Transmet `--bare` à `make:controller` | `false`
`--restful` *(opt)* | Transmet `--restful` à `make:controller` | —
`--table` *(opt)* | Transmet `--table` à `make:model` | —
`--dbgroup` *(opt)* | Transmet `--dbgroup` à `make:model` | —
`--return` *(opt)* | Transmet `--return` à `make:model` | —
`--namespace` *(opt)* | Namespace racine cible | `APP_NAMESPACE`
`--suffix` *(opt)* | Ajoute le suffixe du composant | `true`
`--force` *(opt)* | Force l'écrasement des fichiers existants | `false`

</div>

```bash
php klinge make:scaffold Article --restful=controller --return=entity
```

<a name="make-test"></a>
### `make:test` *(fournie par `blitz-php/spec`)*

Génère un nouveau fichier de spécification `.spec.php` compatible `blitz-php/spec` dans `spec/` (disponible lorsque `blitz-php/spec` est installé).

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom du test (ex. `UserController`, `Auth/Login`) | —
`--unit` *(opt)* | Génère un test unitaire dans `spec/Unit/` (sinon `spec/Feature/`) | `false`
`--http` *(opt)* | Inclut un squelette de test HTTP avec `http()->get(...)` | `false`
`--database` *(opt)* | Inclut un squelette isolé par transaction (`database()->useTransactions()`) | `false`
`--console` *(opt)* | Génère un test de commande Klinge dans `spec/Console/` | `false`
`--browser` *(opt)* | Génère un test navigateur réel dans `spec/Browser/` | `false`
`--with-each` *(opt)* | Ajoute un exemple de data provider `withEach()` | `false`
`--force` *(opt)* | Force l'écrasement si le fichier existe déjà | `false`

</div>

```bash
php klinge make:test UserController
php klinge make:test Auth/TokenService --unit --with-each
php klinge make:test OrderRepository --database
php klinge make:test SyncCommand --console
php klinge make:test Checkout --browser
```

<a name="nettoyage"></a>
## Maintenance et nettoyage (`Housekeeping`)

<a name="logs-clear"></a>
### `logs:clear`

Supprime tous les fichiers de journaux situés dans `storage/logs/`. Demande confirmation sauf si `--force` est passé.

<div class="overflow-auto">

Option | Description
------ | -----------
`--force` | Supprime tous les fichiers de logs sans demander de confirmation

</div>

```bash
php klinge logs:clear
php klinge logs:clear --force
```

<a name="debugbar-clear"></a>
### `debugbar:clear`

Supprime tous les fichiers JSON générés par la barre de débogage dans `storage/framework/debugbar/`.

```bash
php klinge debugbar:clear
```

<a name="sessions-clear"></a>
### `sessions:clear`

Supprime les fichiers ou entrées de sessions expirées (ou toutes les sessions avec `--all`).

<div class="overflow-auto">

Option | Description
------ | -----------
`-a, --all` | Supprime toutes les sessions, y compris les sessions encore actives
`-d, --days` | Supprime les sessions inactives depuis plus de N jours (remplace `session.expiration`)
`-f, --force` | Force la suppression sans confirmation (avec `--all`)

</div>

```bash
php klinge sessions:clear
php klinge sessions:clear --days=7
php klinge sessions:clear --all --force
```

<a name="traduction"></a>
## Traduction (`Translation`)

<a name="translations-find"></a>
### `translations:find`

Analyse les fichiers PHP de `app/` pour extraire les appels `lang('fichier.cle')` et `__('cle')`, compare avec les fichiers de traduction existants dans `app/Translations/{locale}/` et y ajoute les nouvelles clés trouvées.

<div class="overflow-auto">

Option | Description
------ | -----------
`--locale` | Langue cible (doit figurer dans `config('app.supported_locales')`, défaut : locale courante)
`--dir` | Sous-répertoire de recherche relatif à `APP_PATH`
`--show-new` | Affiche les nouvelles clés détectées dans un tableau sans écrire dans les fichiers
`--verbose` | Affiche le détail des fichiers analysés et des clés mal formées

</div>

```bash
php klinge translations:find --locale=fr
php klinge translations:find --show-new --verbose
```

<a name="divers"></a>
## Divers (`Various`)

<a name="inspire"></a>
### `inspire`

Affiche une citation d'inspiration aléatoire dans le terminal.

```bash
php klinge inspire
```

<a name="base-de-donnees"></a>
## Base de données (`Base de données`)

> **Note**  
> Les commandes de cette section sont fournies par le package `blitz-php/database`. Consultez la documentation [Base de données](/docs/{version}/base-de-donnees), [Migrations](/docs/{version}/migrations) et [Seeders](/docs/{version}/seeders) pour plus de détails.

<a name="db-create"></a>
### `db:create`

Crée une nouvelle base de données ou schéma (ou un fichier SQLite3 dans `storage/app/`). Si aucun nom n'est fourni, la valeur configurée dans la connexion est utilisée (ou demandée interactivement).

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la base de données à créer | `config('database.*.database')`
`--ext` *(opt)* | Extension pour SQLite3 (`db` ou `sqlite`) | `db`

</div>

```bash
php klinge db:create ma_base
php klinge db:create local_db --ext=sqlite
```

<a name="db-seed"></a>
### `db:seed`

Exécute une classe *seeder* afin de peupler la base de données. Recherche par défaut dans `App\Database\Seeds\` et `App\Database\Seeders\`.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom du seeder (ex: `DatabaseSeeder` ou `Users\UserSeeder`) | Demandé (`DatabaseSeeder`)
`--group` *(opt)* | Groupe de connexion à utiliser | `config('database.connection', 'default')`
`--silent` *(opt)* | Mode silencieux (masque les sorties du seeder) | `false`
`--locale` *(opt)* | Locale utilisée par Faker | `config('app.language', 'fr_FR')`

</div>

```bash
php klinge db:seed
php klinge db:seed UserSeeder --locale=fr_FR
```

<a name="db-table"></a>
### `db:table`

Inspecte la base de données : liste toutes les tables, affiche les métadonnées des colonnes ou prévisualise les enregistrements d'une table.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`table` *(arg)* | Nom de la table à inspecter (menu interactif si omis) | —
`--show` *(opt)* | Liste toutes les tables avec leur nombre de lignes et de colonnes | `false`
`--metadata` *(opt)* | Affiche les métadonnées des colonnes (type, taille, nullable, défaut, PK) | `false`
`--desc` *(opt)* | Trie les lignes en ordre décroissant | `false`
`--limit-rows` *(opt)* | Nombre maximum de lignes affichées | `10`
`--limit-field-value` *(opt)* | Longueur maximale affichée par cellule | `15`
`--group` *(opt)* | Groupe de base de données à utiliser | Défaut

</div>

```bash
php klinge db:table --show
php klinge db:table users --metadata
php klinge db:table users --limit-rows=5 --limit-field-value=25 --desc
```

<a name="db-backup"></a>
### `db:backup`

Exporte et sauvegarde la base de données au format `.sql`, `.gz` ou `.bz2`.

> **Note**  
> Cette commande requiert le package `dimtrovich/db-dumper` (déclaré dans `$required`). Klinge proposera de l'installer s'il est absent.

<div class="overflow-auto">

Option | Description
------ | -----------
`--path` | Dossier de destination de la sauvegarde (défaut : `storage/app/backups`)
`--group` | Groupe de connexion à la base de données
`--compress` | Moteur de compression (`Gzip`, `Bzip2`, `None`)
`--default-character-set` | Encodage utilisé pour le dump
`--include-tables` | Liste des tables à inclure (séparées par des virgules)
`--exclude-tables` | Liste des tables à exclure (séparées par des virgules)
`--include-views` | Liste des vues à inclure (séparées par des virgules)
`--if-not-exists`, `--add-drop-database`, `--add-drop-table`, `--add-drop-trigger`, `--add-locks`, `--complete-insert`, `--databases`, `--disable-keys`, `--extended-insert`, `--events`, `--hex-blob`, `--insert-ignore`, `--lock-tables`, `--reset-auto-increment`, `--routines`, `--single-transaction`, `--skip-triggers`, `--skip-dump-date`, `--skip-definer` | Options avancées de génération SQL transmises au dumper

</div>

```bash
php klinge db:backup --compress=Gzip --exclude-tables=sessions,logs
```

<a name="db-restore"></a>
### `db:restore`

Restaure une base de données à partir d'un fichier de sauvegarde généré par `db:backup`. Si `--file` n'est pas fourni, les 5 dernières sauvegardes disponibles dans le dossier cible sont proposées interactivement.

> **Note**  
> Cette commande requiert également le package `dimtrovich/db-dumper`.

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`--path` | Dossier contenant les sauvegardes | `storage/app/backups`
`--group` | Groupe de connexion cible | Défaut
`--file` | Chemin explicite du fichier de sauvegarde à restaurer | Sélection interactive

</div>

```bash
php klinge db:restore
php klinge db:restore --file=storage/app/backups/app-database-backup_20260101120000.sql
```

<a name="make-migration"></a>
### `make:migration`

Génère un fichier de migration horodaté dans `app/Database/Migrations/`. Analyse automatiquement le nom fourni (ex. `create_users_table`, `CreateUsersTable`, `add_email_to_users`) pour préremplir l'action et le nom de la table.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la migration | —
`--table` *(opt)* | Force le nom de la table | Déduit du nom
`--create` *(opt)* | Indique une migration de création de table (peut recevoir le nom de la table) | —
`--alter` *(opt)* | Indique une migration de modification de table | —
`--session` *(opt)* | Génère la migration de la table des sessions (`blitz_sessions`) | `false`
`--group` *(opt)* | Groupe de base de données associé | —
`--namespace` *(opt)* | Namespace cible | `APP_NAMESPACE`
`--anonymous` *(opt)* | Génère une classe de migration anonyme | `false`
`--suffix` *(opt)* | Ajoute `Migration` au nom de la classe | `false`

</div>

```bash
php klinge make:migration create_articles_table
php klinge make:migration add_slug_to_articles --alter=articles
php klinge make:migration create_sessions_table --session
```

<a name="make-model"></a>
### `make:model`

Génère une classe de modèle dans `app/Models/`. Si `--return=entity` et que Wolke (`make:entity`) est disponible, génère également l'entité correspondante.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe du modèle | —
`--table` *(opt)* | Nom de la table associée | Pluriel du nom en minuscules
`--dbgroup` *(opt)* | Groupe de base de données | —
`--return` *(opt)* | Type de retour (`array`, `object`, `entity`) | `array`
`--namespace` *(opt)* | Namespace cible | `APP_NAMESPACE`
`--suffix` *(opt)* | Ajoute `Model` au nom de la classe | `false`
`--force` *(opt)* | Force l'écrasement | `false`

</div>

```bash
php klinge make:model Article --return=entity --suffix
```

<a name="make-seeder"></a>
### `make:seeder`

Génère une classe seeder dans `app/Database/Seeds/`.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe du seeder | —
`--namespace` *(opt)* | Namespace cible | `APP_NAMESPACE`
`--suffix` *(opt)* | Ajoute `Seeder` au nom de la classe | `false`
`--force` *(opt)* | Force l'écrasement | `false`

</div>

```bash
php klinge make:seeder ArticleSeeder
```

<a name="migrate"></a>
### `migrate`

Exécute toutes les migrations en attente. En environnement `production`, demande une confirmation sauf si `--force` est utilisé.

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`-g`, `--group` | Groupe de base de données à migrer | `config('migrations.connection')`
`-n`, `--namespace` | Namespace spécifique à migrer | `APP_NAMESPACE`
`--all` | Migre tous les namespaces enregistrés (ignore `--namespace`) | `false`
`--show-stats` | Affiche un tableau récapitulatif après exécution | `false`
`--continue-on-error` | Poursuit l'exécution même si une migration échoue | `false`
`--pretend` | Mode simulation sans modification de la base | `false`
`--seed` | Exécute `db:seed` après la réussite des migrations | `false`
`-f`, `--force` | Force l'exécution en production sans confirmation | `false`

</div>

```bash
php klinge migrate
php klinge migrate --all --seed --show-stats
php klinge migrate --force
```

<a name="migrate-rollback"></a>
### `migrate:rollback`

Annule le dernier lot de migrations (ou jusqu'au lot ciblé).

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`-g`, `--group` | Groupe de base de données | `config('migrations.connection')`
`-n`, `--namespace` | Namespace spécifique à annuler | Tous (`ALL`)
`-b`, `--batch` | Lot cible (ex. `3` pour revenir au lot #3, ou `-2` pour reculer de 2 lots) | `1`
`--all` | Annule toutes les migrations (équivalent à batch `0`) | `false`
`--show-stats` | Affiche les statistiques d'annulation | `false`
`--continue-on-error` | Continue même si une annulation échoue | `false`
`-f`, `--force` | Force l'exécution en production | `false`

</div>

```bash
php klinge migrate:rollback
php klinge migrate:rollback --batch=-2
```

<a name="migrate-refresh"></a>
### `migrate:refresh`

Annule toutes les migrations puis les réexécute depuis zéro.

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`-n`, `--namespace` | Namespace spécifique | —
`--all` | Applique à tous les namespaces (ignore `-n`) | `false`
`-g`, `--group` | Groupe de base de données | `config('migrations.connection')`
`--seed` | Exécute `db:seed` après la réexécution | `false`
`-f`, `--force` | Force l'exécution en production | `false`

</div>

```bash
php klinge migrate:refresh --seed
```

<a name="migrate-reset"></a>
### `migrate:reset`

Annule l'intégralité des migrations exécutées (`migrate:rollback --all`).

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`-g`, `--group` | Groupe de base de données | `config('migrations.connection')`
`-f`, `--force` | Force l'exécution en production | `false`

</div>

```bash
php klinge migrate:reset --force
```

<a name="migrate-status"></a>
### `migrate:status`

Affiche dans un tableau le statut (`EXÉCUTÉE` ou `EN ATTENTE`), la date et le numéro de lot de toutes les migrations découvertes.

<div class="overflow-auto">

Option | Description | Défaut
------ | ----------- | ------
`-g`, `--group` | Groupe de base de données | `config('migrations.connection')`

</div>

```bash
php klinge migrate:status
```

<a name="wolke-orm"></a>
## Wolke ORM (`blitz-php/wolke`)

> **Note**  
> Ces commandes sont disponibles lorsque le package [Wolke ORM](/docs/{version}/wolke) (`blitz-php/wolke`) est installé.

<a name="make-entity"></a>
### `make:entity` *(groupe `Générateurs`)*

Génère une nouvelle entité Wolke dans `app/Entities/` et peut générer conjointement sa migration, son seeder, son contrôleur de ressources et ses classes de validation. Si aucune des options `--seed`, `--validation`, `--migration` ou `--resource` n'est fournie (hors `--all`), un menu interactif vous permet de choisir les éléments à créer.

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe d'entité | —
`-a`, `--all` *(opt)* | Génère migration, seeder, contrôleur de ressources et validation | `false`
`-c`, `--controller` *(opt)* | Crée un contrôleur pour l'entité | `false`
`-m`, `--migration` *(opt)* | Crée une migration `create_{table}_table` | `false`
`-s`, `--seed` *(opt)* | Crée un seeder pour l'entité | `false`
`-r`, `--resource` *(opt)* | Génère un contrôleur de ressources lié à l'entité | `false`
`--api` *(opt)* | Génère un contrôleur de ressources API | `false`
`-v`, `--validation` *(opt)* | Génère les classes `Create*Validation` et `Update*Validation` | `false`
`-p`, `--pivot` *(opt)* | Étend `BlitzPHP\Wolke\Relations\Pivot` | `false`
`--morph-pivot` *(opt)* | Étend `BlitzPHP\Wolke\Relations\MorphPivot` | `false`
`-n`, `--namespace` *(opt)* | Namespace racine cible | `APP_NAMESPACE`
`--suffix` *(opt)* | Ajoute `Entity` au nom de la classe | `false`
`--force` *(opt)* | Force l'écrasement si le fichier existe | `false`

</div>

```bash
php klinge make:entity Article -a
php klinge make:entity Tag --migration --pivot
```

<a name="make-observer"></a>
### `make:observer` *(groupe `Générateurs`)*

Génère un observateur d'entité Wolke dans `app/Observers/` (suffixé automatiquement par `Observer`).

<div class="overflow-auto">

Argument / Option | Description | Défaut
----------------- | ----------- | ------
`name` *(arg)* | Nom de la classe de l'observateur | —
`--observe` *(opt)* | Nom de la classe de l'entité observée | Déduit du nom
`--namespace` *(opt)* | Namespace racine cible | `APP_NAMESPACE`
`--force` *(opt)* | Force l'écrasement du fichier existant | `false`

</div>

```bash
php klinge make:observer ArticleObserver --observe=Article
```

<a name="entity-show"></a>
### `entity:show` *(groupe `Base de données`)*

Inspecte et affiche toutes les informations d'une entité Wolke : base de données, table, *policy*, attributs (types, casts, propriétés `fillable`, `hidden`, `nullable`, `unique`, valeurs par défaut), relations, événements et observateurs.

<div class="overflow-auto">

Argument / Option | Description
----------------- | -----------
`model` *(arg)* | Nom ou classe de l'entité à inspecter (menu interactif si omis)
`--group` *(opt)* | Groupe de connexion à utiliser
`--json` *(opt)* | Affiche les informations au format JSON

</div>

```bash
php klinge entity:show User
php klinge entity:show User --json
```

<a name="schild"></a>
## Schild Auth (`Schild`)

> **Note**  
> Ces commandes sont fournies par le package d'authentification [Schild](/docs/{version}/schild) (`blitz-php/schild`).

<a name="schild-setup"></a>
### `schild:setup`

Assistant interactif de configuration initiale de Schild : choisit le mode (`web`, `api-jwt`, `api-token`, `api-full` ou combinaisons), publie les fichiers `Config/auth*.php`, génère les clés JWT le cas échéant, configure les routes, la protection CSRF, l'envoi d'e-mails et lance les migrations Schild.

<div class="overflow-auto">

Option | Description
------ | -----------
`-f`, `--force` | Force le remplacement de tous les fichiers existants dans la destination
`--no-interaction` | Exécute la configuration sans demander de saisie interactive

</div>

```bash
php klinge schild:setup
php klinge schild:setup --force --no-interaction
```

<a name="schild-user"></a>
### `schild:user`

Administre les comptes utilisateurs Schild directement depuis la ligne de commande.

<div class="overflow-auto">

Argument | Description
-------- | -----------
`action` | Action à effectuer : `create`, `activate`, `deactivate`, `changename`, `changeemail`, `delete`, `password`, `list`, `addgroup`, `removegroup`

</div>

<div class="overflow-auto">

Option | Description
------ | -----------
`-i` | ID de l'utilisateur (utilisé notamment pour `delete`)
`-n` | Nom d'utilisateur (`username`)
`-e` | Adresse e-mail de l'utilisateur
`--new-name` | Nouveau nom d'utilisateur (pour `changename`)
`--new-email` | Nouvelle adresse e-mail (pour `changeemail`)
`-g` | Nom du groupe (pour `create`, `addgroup`, `removegroup`)

</div>

```bash
# Créer un utilisateur
php klinge schild:user create -n johndoe -e john@example.com

# Lister les utilisateurs
php klinge schild:user list

# Activer / désactiver / changer le mot de passe
php klinge schild:user activate -n johndoe
php klinge schild:user password -e john@example.com

# Ajouter ou retirer un groupe
php klinge schild:user addgroup -n johndoe -g admin
php klinge schild:user removegroup -n johndoe -g admin

# Modifier le nom ou l'e-mail, ou supprimer
php klinge schild:user changename -n johndoe --new-name john
php klinge schild:user delete -i 12
```

<a name="schild-hmac"></a>
### `schild:hmac`

Gère le chiffrement des clés secrètes (`secret2`) des tokens HMAC (`hmac_sha256`).

<div class="overflow-auto">

Argument | Description
-------- | -----------
`action` | Action : `reencrypt` (rotation de clé de chiffrement), `encrypt` (chiffre les clés brutes), `decrypt` (déchiffre les clés chiffrées), `invalidateAll` (expire tous les tokens HMAC de tous les utilisateurs)

</div>

```bash
php klinge schild:hmac reencrypt
php klinge schild:hmac invalidateAll
```
