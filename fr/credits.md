---
title: Crédits
---

<a name="introduction"></a>
## Introduction

BlitzPHP est un projet open-source qui s'appuie à la fois sur le travail de ses auteurs et sur la richesse de la communauté PHP mondiale. Cette page rend hommage aux personnes, frameworks et bibliothèques qui rendent BlitzPHP possible.

<a name="auteur-principal"></a>
## Auteur principal

BlitzPHP a été conçu, développé et maintenu par :

- **Dimitri Sitchet Tomkeu** ([`@dimtrovich`](https://github.com/dimtrovich) — `devcode.dst@gmail.com`) : créateur du framework `blitz-php/framework`, du squelette d'application `blitz-php/app-skeleton`, de la couche `blitz-php/database`, de l'ORM `blitz-php/wolke`, du module d'authentification `blitz-php/schild`, des normes de codage `blitz-php/coding-standard`, ainsi que de l'ensemble des composants centraux (`core-components`) et officiels (`components`) de l'organisation [BlitzPHP](https://github.com/blitz-php).

<a name="contributeurs"></a>
## Contributeurs

Un grand merci à toutes les personnes qui contribuent à l'amélioration continue de BlitzPHP en proposant des correctifs, de nouvelles fonctionnalités, des tests, des traductions ou des améliorations de la documentation sur les différents dépôts GitHub de l'organisation [`blitz-php`](https://github.com/blitz-php).

Nous remercions également les auteurs d'origine des bibliothèques adaptées dans l'écosystème BlitzPHP, notamment :

- **Taylor Otwell** (`taylor@laravel.com`), co-crédité comme auteur sur `blitz-php/socialite`, adapté depuis Laravel Socialite.
- L'équipe et les contributeurs de **CodeIgniter 4**, dont le travail sur `CodeIgniter/Settings` et `CodeIgniter/coding-standard` a directement inspiré `blitz-php/parametres` et `blitz-php/coding-standard`.

<a name="inspirations-et-frameworks"></a>
## Frameworks et projets inspirateurs

La conception de BlitzPHP puise son inspiration dans plusieurs projets majeurs de l'écosystème PHP :

- **[CodeIgniter 4](https://codeigniter.com/)** : pour la simplicité de configuration, l'architecture des services, le localisateur de fichiers, l'approche modulaire par namespaces, les conventions de sécurité et les règles de style de code.
- **[Laravel](https://laravel.com/)** : pour l'expressivité de l'API, le concept des façades, le système de validation (`Illuminate\Validation`, adapté via `dimtrovich/validation`), les collections, l'ergonomie du client HTTP, les files d'attente et l'authentification OAuth (`blitz-php/socialite`).
- **[CakePHP](https://cakephp.org/)** : pour la gestion de la file de middlewares (`MiddlewareQueue`) et certaines conventions autour des vues et du cache.
- **[Symfony](https://symfony.com/)** : pour ses composants robustes et découplés utilisés au cœur de plusieurs fonctionnalités (recherche de fichiers, e-mails, types MIME, système de fichiers).
- **[The PHP League](https://thephpleague.com/)** : pour l'abstraction du stockage de fichiers (`Flysystem`) et le serveur OAuth2 (`oauth2-server`).
- **[PHP-FIG](https://www.php-fig.org/)** : pour les standards d'interopérabilité PSR-3, PSR-4, PSR-7, PSR-11, PSR-15 et PSR-16.

<a name="ecosysteme-blitzphp"></a>
## Composants internes et officiels de BlitzPHP

L'architecture de BlitzPHP repose sur un ensemble de packages modulaires maintenus au sein de l'organisation `blitz-php` :

<div class="overflow-auto">

| Package | Rôle |
|---|---|
| `blitz-php/framework` | Noyau du framework BlitzPHP |
| `blitz-php/app-skeleton` | Squelette d'application par défaut |
| `blitz-php/annotations` | Gestion des annotations (basée sur `mindplay/annotations`) |
| `blitz-php/autoloader` | Autoloader et localisateur de fichiers PSR-4 |
| `blitz-php/cache` | Bibliothèque de cache implémentant PSR-16 |
| `blitz-php/contracts` | Contrats et interfaces partagés du framework |
| `blitz-php/filesystem` | Système de fichiers basé sur Flysystem et Symfony Finder |
| `blitz-php/session` | Gestionnaire de sessions et cookies |
| `blitz-php/traits` | Traits utilitaires partagés entre composants |
| `blitz-php/translator` | Système d'internationalisation et de traduction |
| `blitz-php/utilities` | Classes utilitaires (`Arr`, `Str`, `Collection`, `Date`, `Jwt`, etc.) |
| `blitz-php/database` | Couche d'abstraction PDO, Query Builder, schémas et migrations |
| `blitz-php/wolke` | ORM rapide de style ActiveRecord pour BlitzPHP |
| `blitz-php/schild` | Authentification et autorisation (sessions, tokens, JWT) |
| `blitz-php/vollmacht` | Serveur OAuth2 officiel pour BlitzPHP |
| `blitz-php/parametres` | Gestion des paramètres applicatifs dynamiques |
| `blitz-php/http-client` | Client HTTP expressif pour BlitzPHP |
| `blitz-php/inertia` | Adaptateur Inertia.js côté serveur (avec support SSR) |
| `blitz-php/queue` | Gestionnaire de files d'attente (Database, Redis, Predis, RabbitMQ) |
| `blitz-php/socialite` | Enveloppe OAuth 1 et OAuth 2 pour l'authentification sociale |
| `blitz-php/tasks` | Planificateur de tâches récurrentes (cron) |
| `blitz-php/coding-standard` | Normes de codage officielles basées sur PHP CS Fixer |

</div>

<a name="bibliotheques-tierces"></a>
## Bibliothèques et outils open-source utilisés

BlitzPHP s'appuie sur de nombreuses bibliothèques open-source éprouvées, déclarées dans les dépendances du noyau et de ses packages officiels :

<div class="overflow-auto">

| Bibliothèque | Usage dans BlitzPHP |
|---|---|
| `php-di/php-di` | Conteneur d'injection de dépendances compatible PSR-11 |
| `guzzlehttp/psr7` | Implémentation PSR-7 des requêtes et réponses HTTP |
| `guzzlehttp/guzzle` | Moteur HTTP sous-jacent de `blitz-php/http-client` et `blitz-php/socialite` |
| `psr/http-server-middleware` | Interfaces PSR-15 pour les middlewares HTTP |
| `psr/simple-cache` & `psr/log` | Interfaces standards PSR-16 (cache) et PSR-3 (journaux) |
| `dimtrovich/console` | Moteur CLI propulsant Klinge |
| `dimtrovich/validation` | Bibliothèque autonome de validation de données |
| `dimtrovich/user-agent` | Détection et analyse du User-Agent |
| `league/flysystem` | Abstraction du stockage de fichiers (local, FTP, SFTP, S3) |
| `league/oauth2-server` | Implémentation du serveur OAuth2 dans `blitz-php/vollmacht` |
| `symfony/finder` | Recherche de fichiers dans `blitz-php/filesystem` |
| `symfony/mailer` & `phpmailer/phpmailer` | Envoi d'e-mails via le service `mail` et `blitz-php/schild` |
| `monolog/monolog` | Journalisation applicative compatible PSR-3 |
| `dflydev/dot-access-data` | Manipulation de structures de données avec notation par points |
| `nette/schema` | Validation et normalisation de schémas de configuration |
| `jawira/case-converter` | Conversion de casse pour les chaînes de caractères |
| `mindplay/annotations` | Analyse d'annotations PHP dans `blitz-php/annotations` |
| `kint-php/kint` | Inspection et débogage visuel de variables |
| `filp/whoops` | Affichage détaillé des exceptions en développement |
| `paragonie/csp-builder` | Construction de politiques Content Security Policy (CSP) |
| `firebase/php-jwt` & `spatie/crypto` | Gestion des jetons JWT et opérations cryptographiques (`schild`, `vollmacht`, `utilities`) |
| `phpseclib/phpseclib` | Primitives cryptographiques supplémentaires (notamment OAuth / Facebook dans `socialite`) |
| `predis/predis` & `php-amqplib/php-amqplib` | Pilotes Redis et RabbitMQ pour `blitz-php/queue` |
| `kahlan/kahlan` | Framework de tests BDD utilisé par le framework et les applications |
| `mockery/mockery` & `mikey179/vfsstream` | Doublures de test et système de fichiers virtuel pour les tests |
| `fakerphp/faker` | Génération de données factices pour les seeders et tests |
| `friendsofphp/php-cs-fixer` & `nexusphp/cs-config` | Application des normes de codage dans `blitz-php/coding-standard` |
| `phpstan/phpstan` & `rector/rector` | Analyse statique et modernisation automatisée du code |

</div>

<a name="licence"></a>
## Licence

Le framework BlitzPHP et l'ensemble de ses composants officiels sont des logiciels open-source publiés sous la **licence MIT**, vous autorisant à les utiliser, modifier et distribuer librement dans vos projets personnels comme commerciaux.
