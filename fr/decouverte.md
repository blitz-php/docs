---
title: Découverte de BlitzPHP
---

<a name="introduction"></a>
## Introduction

**BlitzPHP** est un framework web PHP moderne, open-source (licence MIT), conçu pour vous permettre de bâtir rapidement des applications web robustes, performantes et maintenables. Créé par **Dimitri Sitchet Tomkeu**, il s'adresse aussi bien aux développeurs débutants qu'aux équipes expérimentées à la recherche d'un outil alliant clarté architecturale et productivité au quotidien.

Que vous développiez une application web full-stack avec rendu serveur, une application hybride SPA via [Inertia](/docs/{version}/inertia), ou une API REST destinée à une application mobile ou JavaScript, BlitzPHP vous fournit une base solide, cohérente et modulaire.

<a name="philosophie-et-atouts"></a>
## Philosophie et atouts

BlitzPHP repose sur une idée simple : réunir le meilleur de l'écosystème PHP moderne sans imposer de lourdeur inutile.

<a name="simplicite-et-expressivite"></a>
### Simplicité de CodeIgniter et expressivité de Laravel

BlitzPHP puise le meilleur de deux approches complémentaires :

- **La légèreté et la clarté de CodeIgniter 4** : une configuration transparente reposant sur de simples tableaux PHP dans `app/Config/*.php`, une structure de projet limpide, des [helpers](/docs/{version}/helpers) accessibles et une courbe d'apprentissage douce.
- **L'expressivité de Laravel** : des [façades](/docs/{version}/facades) fluides (`BlitzPHP\Facades\Route`, `BlitzPHP\Facades\Cache`, `BlitzPHP\Facades\View`, etc.), un système de [validation](/docs/{version}/validation) riche et déclaratif, des [collections](/docs/{version}/collection) puissantes et des utilitaires ergonomiques pour manipuler tableaux, chaînes et dates.

<a name="performance-et-optimisation"></a>
### Performance et sobriété

Le cœur du framework (`blitz-php/framework`) est pensé pour limiter la consommation mémoire et accélérer le temps de réponse :

- **Chargement à la demande** des [services](/docs/{version}/services) et des helpers.
- **Mise en cache du localisateur de fichiers et de la configuration** via la commande `php klinge optimize` pour éviter les parcours inutiles du système de fichiers en production (voir [Déploiement](/docs/{version}/deploiement#optimisation)).
- **Prise en charge du préchargement OPcache** (`preload.php` via `Boot::preload()`).
- **Métriques intégrées** et barre de débogage dédiée en environnement de développement.

<a name="architecture-modulaire-et-decouplee"></a>
### Architecture modulaire et découplée

BlitzPHP n'est pas un monolithe rigide. Le framework s'appuie sur des briques indépendantes et réutilisables :

- **Composants fondamentaux (`core-components`)** : `blitz-php/contracts`, `blitz-php/autoloader`, `blitz-php/cache`, `blitz-php/filesystem`, `blitz-php/session`, `blitz-php/traits`, `blitz-php/translator`, `blitz-php/utilities` et `blitz-php/annotations`.
- **Écosystème officiel extensible** : ajoutez uniquement ce dont vous avez besoin (`blitz-php/database`, `blitz-php/wolke`, `blitz-php/schild`, `blitz-php/parametres`, `blitz-php/http-client`, `blitz-php/inertia`, `blitz-php/tasks`, `blitz-php/queue`, `blitz-php/socialite`, `blitz-php/vollmacht`).
- **Programmation modulaire native** : découpez votre application métier en modules autonomes dotés de leurs propres contrôleurs, routes, vues, migrations et traductions grâce à l'auto-découverte PSR-4 (voir [Programmation modulaire](/docs/{version}/programmation-modulaire)).

<a name="respect-des-standards-psr"></a>
### Respect des standards PHP (PSR)

BlitzPHP adopte largement les recommandations du **PHP-FIG** afin de garantir l'interopérabilité avec l'ensemble de l'écosystème PHP :

<div class="overflow-auto">

| Standard | Rôle dans BlitzPHP | Implémentation / Détails |
|---|---|---|
| **PSR-3** | Journalisation standardisée | `monolog/monolog` via `logger()` et le service `logger` |
| **PSR-4** | Chargement automatique des classes | Autoloader Composer et `BlitzPHP\Autoloader` |
| **PSR-7** | Représentation des messages HTTP | `guzzlehttp/psr7` (`Request` et `Response`) |
| **PSR-11** | Conteneur d'injection de dépendances | `php-di/php-di` avec résolution automatique sans configuration |
| **PSR-14 / Événements** | Architecture événementielle | Système d'événements et découverte automatique des écouteurs |
| **PSR-15** | Gestionnaires de requêtes et middlewares | `psr/http-server-middleware` (`MiddlewareInterface`) |
| **PSR-16** | Interface de mise en cache simple | `blitz-php/cache` (`psr/simple-cache-implementation`) |

</div>

<a name="tour-d-horizon-des-fonctionnalites"></a>
## Tour d'horizon des fonctionnalités

<a name="routage-et-middlewares"></a>
### Routage et middlewares

Définissez vos routes dans `app/Config/routes.php` avec la façade `BlitzPHP\Facades\Route` ou l'instance `$routes`, ou profitez du routage automatique par convention :

```php
<?php

use App\Controllers\ArticleController;
use BlitzPHP\Facades\Route;

Route::get('/articles', [ArticleController::class, 'index']);
Route::middleware('auth')->post('/articles', [ArticleController::class, 'store']);
```

Les [middlewares](/docs/{version}/middleware) suivent le standard **PSR-15** (et prennent également en charge les signatures PSR-7), avec alias, groupes et paramètres dynamiques. Consultez la documentation complète sur le [Routage](/docs/{version}/routage).

<a name="controleurs-et-injection-de-dependances"></a>
### Contrôleurs et injection de dépendances

Vos contrôleurs vivent dans `app/Controllers/` et étendent `AppController` (ou `BaseController`, `RestController`, `ResourceController`, `ResourcePresenter`). Grâce au [conteneur d'injection de dépendances](/docs/{version}/conteneur), BlitzPHP résout automatiquement vos dépendances dans le constructeur comme dans les méthodes d'action :

```php
<?php

namespace App\Controllers;

use App\Repositories\ArticleRepository;

class ArticleController extends AppController
{
    public function __construct(protected ArticleRepository $articles)
    {
    }

    public function show(int $id)
    {
        return $this->view('show', [
            'article' => $this->articles->findOrFail($id),
        ]);
    }
}
```

Pour aller plus loin, explorez les chapitres [Contrôleurs](/docs/{version}/controleurs), [Prestation de services](/docs/{version}/services) et [Les façades](/docs/{version}/facades).

<a name="vues-et-frontend"></a>
### Vues et développement frontend

BlitzPHP propose des [vues natives PHP](/docs/{version}/vues-natives) stockées dans `app/Views/` avec prise en charge des layouts, sections, composants de vue et cache de rendu, ainsi que l'intégration d'autres moteurs de templates ([Rendu des vues](/docs/{version}/vues)).

Si vous préférez construire des interfaces modernes avec **React** ou **Vue.js**, utilisez l'adaptateur officiel [Inertia](/docs/{version}/inertia) combiné à [Vite](/docs/{version}/vite) et consultez le guide [Frontend](/docs/{version}/frontend).

<a name="validation-des-donnees"></a>
### Validation des données

Propulsée par le package autonome `dimtrovich/validation`, la validation de BlitzPHP offre des dizaines de règles prêtes à l'emploi, des messages personnalisables, des objets de règles dédiés et une négociation de contenu automatique (redirection avec erreurs flash pour le web, réponse JSON structurée pour les API) :

```php
$validated = $this->request->validate([
    'title' => ['required', 'string', 'max:255'],
    'email' => 'required|email|unique:users',
]);
```

Découvrez toutes les règles disponibles dans la section [Validation des données](/docs/{version}/validation).

<a name="base-de-donnees-et-wolke-orm"></a>
### Base de données et Wolke ORM

La couche [Base de données](/docs/{version}/base-de-donnees) (`blitz-php/database`) fournit une abstraction PDO multi-pilotes (MySQL, PostgreSQL, SQL Server, SQLite) dotée d'un [Query Builder](/docs/{version}/query-builder) fluide, de [Repositories](/docs/{version}/repositories), de [Migrations](/docs/{version}/migrations) et de [Seeders](/docs/{version}/seeders).

Pour modéliser vos données orientées objet, **Wolke** (`blitz-php/wolke`) offre un ORM rapide et expressif prenant en charge les [relations](/docs/{version}/wolke-relations), les [collections](/docs/{version}/wolke-collections), les [mutateurs et casts](/docs/{version}/wolke-mutateurs) ainsi que la [sérialisation](/docs/{version}/wolke-serialisation). Consultez [Wolke - ORM](/docs/{version}/wolke).

<a name="authentification-avec-schild"></a>
### Authentification et autorisation avec Schild

**Schild** (`blitz-php/schild`) est la solution officielle d'authentification et d'autorisation pour BlitzPHP. Elle inclut la gestion des sessions, les groupes et permissions, la réinitialisation de mot de passe, le bannissement d'utilisateurs, les tokens d'accès personnels pour API/mobile et l'authentification **JWT**. Pour les besoins OAuth2 complets, vous pouvez également vous appuyer sur `blitz-php/vollmacht` et `blitz-php/socialite`.

Parcourez le guide [Schild - Auth](/docs/{version}/schild) pour démarrer.

<a name="interface-cli-klinge"></a>
### Interface en ligne de commande Klinge

**Klinge** (`php klinge ...`) est l'outil CLI de BlitzPHP, propulsé par `dimtrovich/console`. Il vous accompagne tout au long du cycle de développement :

- Démarrer le serveur de développement local : `php klinge serve`
- Inspecter l'application et la configuration : `php klinge about`, `php klinge config:check <fichier>`
- Générer du code applicatif (contrôleurs, middlewares, commandes, événements, règles de validation, migrations...) : `php klinge list make`
- Gérer le cache, les migrations et l'optimisation : `php klinge cache:clear`, `php klinge optimize`

Vous pouvez également écrire vos propres commandes dans `app/Commands/`. Voir [Klinge - CLI](/docs/{version}/klinge).

<a name="cache-et-stockage"></a>
### Cache et stockage de fichiers

- **Cache PSR-16** (`/docs/{version}/cache`) : API unifiée via `Cache::read()`, `Cache::write()`, `Cache::remember()` ou le helper `cache()`, avec pilotes `file`, `memcached`, `redis`, `wincache` et `apcu`.
- **Stockage de fichiers** (`/docs/{version}/fichiers`) : abstraction basée sur `league/flysystem` permettant de manipuler fichiers locaux, S3, FTP ou SFTP avec la même API.

<a name="securite"></a>
### Sécurité intégrée

BlitzPHP suit les recommandations de l'**OWASP** et intègre nativement des mécanismes de protection essentiels :

- [Chiffrement des données](/docs/{version}/chiffrement) et [Hachage](/docs/{version}/hashage) sécurisé des mots de passe.
- [Protection CSRF](/docs/{version}/csrf) et gestion de [CORS](/docs/{version}/cors).
- [Middlewares de sécurité](/docs/{version}/middlewares-de-securite) (forçage HTTPS, chiffrement des cookies, en-têtes CSP via `paragonie/csp-builder`).
- Limitation de débit (*Throttler*) et séparation stricte entre le dossier exposé `public/` et le code applicatif.

Consultez le [Guide de sécurité](/docs/{version}/securite).

<a name="tests-avec-kahlan"></a>
### Tests automatisés avec Kahlan

BlitzPHP adopte [Kahlan](https://kahlan.github.io/docs/) pour offrir une syntaxe BDD expressive (`describe`, `it`, `expect`) accompagnée d'outils d'amorçage et de helpers dédiés (`BlitzPHP\Spec\*`) dans le dossier `spec/`. Consultez la documentation [Tests unitaires](/docs/{version}/tests).

<a name="ecosysteme-de-packages"></a>
### Écosystème de packages officiels

En plus du noyau, BlitzPHP propose des packages officiels et adaptés pour répondre aux besoins courants :

- [Client HTTP](/docs/{version}/client-http) (`blitz-php/http-client`) : client fluide basé sur Guzzle.
- [Paramètres](/docs/{version}/parametres) (`blitz-php/parametres`) : gestion de paramètres dynamiques persistés en base de données.
- [Planification des tâches](/docs/{version}/planification-des-taches) (`blitz-php/tasks`) : exécution de tâches récurrentes de type cron.
- `blitz-php/queue` : gestionnaire de files d'attente (Base de données, Redis, RabbitMQ).
- [Packages autonomes](/docs/{version}/packages) : utilisation des composants BlitzPHP hors du framework complet.

<a name="prerequis-systeme"></a>
## Prérequis système

Pour exécuter une application BlitzPHP (branche `1.x`), votre environnement doit répondre aux exigences suivantes :

<div class="overflow-auto">

| Exigence | Version / Détail | Remarque |
|---|---|---|
| **PHP** | `>= 8.2` (`^8.2`) | Requis par `blitz-php/framework` et les composants `1.x` |
| **Composer** | Dernière version stable | Gestionnaire de dépendances PHP |
| **ext-intl** | Activée | Requise par le noyau (`blitz-php/framework`) |
| **ext-mbstring** | Activée | Requise par le noyau (`blitz-php/framework`) |
| **ext-pdo** | Activée | Requise pour `blitz-php/database` et `blitz-php/wolke` |
| **ext-json** | Activée | Requise pour la sérialisation JSON et certains composants (`tasks`, `vollmacht`, `socialite`) |
| **ext-openssl** | Activée | Recommandée pour le chiffrement et requise pour JWT / OAuth2 (`vollmacht`, `schild`) |
| **Node.js & NPM** | Optionnel | Recommandé pour compiler les assets frontend ([Vite](/docs/{version}/vite) / [Inertia](/docs/{version}/inertia)) |

</div>

<a name="prochaines-etapes"></a>
## Prochaines étapes

Prêt à démarrer votre premier projet ? Poursuivez votre découverte avec les guides suivants :

<div class="content-list" markdown="1">

- [Installation](/docs/{version}/installation)
- [Configuration](/docs/{version}/configuration)
- [Structure des dossiers](/docs/{version}/structure)
- [Cycle de vie](/docs/{version}/cycle-de-vie)

</div>
