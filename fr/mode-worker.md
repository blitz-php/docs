---
title: Mode Worker
---

> **Important**  
> Le mode Worker est une fonctionnalité avancée destinée à la haute performance. La seule implémentation officiellement supportée est **<a href="https://frankenphp.dev/" target="_blank">FrankenPHP</a>**, soutenue par la PHP Foundation.

<a name="introduction"></a>
## Introduction

<a name="qu-est-ce-que-le-mode-worker"></a>
### Qu'est-ce que le mode Worker ?

Le mode Worker permet à BlitzPHP de traiter de multiples requêtes HTTP au sein d'une même instance déjà démarrée (*bootstrapped*). En PHP traditionnel (PHP-FPM), même si les processus sont réutilisés, l'application est réinitialisée et détruite intégralement à chaque requête.

<a name="php-traditionnel-vs-mode-worker"></a>
#### PHP traditionnel vs Mode Worker

**PHP traditionnel (PHP-FPM)**

En PHP classique, chaque requête HTTP suit le cycle complet suivant :

1. Le serveur web reçoit la requête et la transmet à un processus PHP-FPM libre.
2. PHP charge les fichiers requis (ou lit le bytecode depuis OPcache).
3. Le framework démarre : autoloader, conteneur de dépendances, configuration, services, routes.
4. Les connexions aux bases de données et au cache sont établies.
5. La requête est traitée et la réponse est envoyée.
6. Les ressources et connexions non persistantes sont libérées.
7. L'état complet de l'application est détruit avant la requête suivante.

Cette architecture « *shared nothing* » est simple et isolée, mais devient coûteuse sur les applications à fort trafic puisque les étapes 2 à 4 se répètent pour chaque requête.

**Mode Worker (FrankenPHP)**

En mode Worker, le cycle de vie change en profondeur :

1. Le processus worker démarre et effectue **une seule fois** l'initialisation :
   - Chargement de tous les fichiers PHP en mémoire (OPcache) ;
   - Amorçage du framework via `Boot::worker()` (autoloader, `.env`, conteneur, services, écouteurs, `Dispatcher`) ;
   - Établissement des connexions persistantes (base de données, cache).
2. Pour **chaque requête entrante** :
   - Vérification de santé et réutilisation des connexions actives (`DatabaseManager`, `Cache`) ;
   - Réinitialisation de l'état de requête du `Dispatcher` et d'`ExceptionManager` ;
   - Rechargement des définitions de routes (afin que les contraintes de domaine/sous-domaine correspondent bien à la requête courante) ;
   - Exécution du pipeline middleware/contrôleur et envoi de la réponse ;
   - Fermeture de session, rollback éventuel des transactions SQL oubliées, réinitialisation des surcharges de configuration et destruction des services liés à la requête (`request`, `response`, `context`, `session`, etc.).
3. Le worker reste actif en mémoire, prêt pour la requête suivante.

Cette approche élimine le coût de démarrage à chaque requête et permet généralement des gains de performance de **2x à 3x** sur les applications pilotées par base de données.

<a name="gestion-de-l-etat"></a>
### Comment BlitzPHP gère l'état entre les requêtes

Le défi majeur d'un processus persistant est d'empêcher les données d'une requête de fuiter vers la requête suivante. BlitzPHP isole l'état à travers plusieurs mécanismes :

- **Réinitialisation des services (`Services::resetForWorkerMode()`)** : tous les services non listés dans `persistent_services` (`request`, `response`, `session`, `cookie`, `context`, `router`, `routes`, `timer`, `viewer`, etc.) sont détruits à la fin de chaque requête et recréés proprement à la suivante.
- **Réinitialisation du `Dispatcher` et des middlewares** : `$app->resetForWorkerMode()` remet à zéro la requête, la réponse, le routeur, la file de middlewares, le contrôleur, les minutions et les nonces Kint.
- **Réinitialisation des configurations (`Services::config()->reset()`)** : les éventuelles modifications de configuration effectuées à la volée pendant une requête sont annulées en fin de requête.
- **Exécution des fonctions différées (`defer()`)** : les callbacks enregistrés via `defer()` sont exécutés juste après l'envoi de la réponse par FrankenPHP (avant la réinitialisation des services), puis le service `defer` est détruit avec les autres services non persistants.
- **Persistance et contrôle de santé des connexions** : les connexions base de données et cache (`Redis`, `Memcached`) sont vérifiées (`ping()`) au début de chaque requête et rétablies automatiquement si elles ont expiré.

<a name="demarrage"></a>
## Mise en route

<a name="installation"></a>
### Installation

1. Installez FrankenPHP selon la <a href="https://frankenphp.dev/" target="_blank">documentation officielle</a> (binaire statique ou image Docker).
2. Générez les fichiers de modèle du mode Worker à l'aide de la commande [Klinge](/docs/{version}/klinge) :

```shell
php klinge worker:install
```

Cette commande crée deux fichiers à la racine de votre projet :

- **`Caddyfile`** : configuration FrankenPHP activant le mode worker.
- **`public/frankenphp-worker.php`** : point d'entrée du worker gérant la boucle des requêtes HTTP.

3. Publiez et adaptez le fichier de configuration `app/Config/worker.php` si nécessaire :

```shell
php klinge config:publish worker
```

> **Note**  
> Utilisez l'option `--force` (`-f`) avec `php klinge worker:install --force` si vous souhaitez écraser des fichiers existants.

<a name="demarrer-le-worker"></a>
### Démarrer le worker

Lancez FrankenPHP à l'aide du `Caddyfile` généré :

```shell
frankenphp run
```

Pour l'exécuter en arrière-plan (mode daemon) :

```shell
frankenphp start
```

<a name="desinstallation"></a>
### Désinstallation

Pour supprimer les fichiers générés (`Caddyfile` et `public/frankenphp-worker.php`) :

```shell
php klinge worker:uninstall
```

Passez `--force` (`-f`) pour éviter la demande de confirmation interactive.

<a name="benchmarks"></a>
## Performances attendues

Le mode Worker offre typiquement un gain de **2x à 3x** sur les applications utilisant une base de données :

<div class="overflow-auto">

Scénario | Gain attendu
-------- | ------------
Endpoints JSON simples | Amélioration modérée (10–30 %) car le temps d'amorçage initial est déjà faible.
Requêtes base de données | Gain typique de **2x à 3x** grâce à la réutilisation des connexions PDO et à l'absence de ré-amorçage.
Applications avec beaucoup de services/configurations | Gains les plus importants puisque l'initialisation complète est effectuée une seule fois.

</div>

> **Note**  
> La toute première requête traitée par un worker est légèrement plus lente que les suivantes car elle établit les connexions persistantes et chauffe certains services paresseux.

<a name="configuration"></a>
## Configuration

La configuration du mode Worker est gérée via `app/Config/worker.php` :

<div class="overflow-auto">

Option | Type | Description
------ | ---- | -----------
`persistent_services` | `list<string>` | Services conservés entre les requêtes. Tous les autres services sont détruits après chaque requête.
`reset_event_listeners` | `list<string>` | Noms d'événements dont les écouteurs doivent être purgés entre deux requêtes. Défaut : `[]`.
`force_garbage_collection` | `bool` | Exécute `gc_collect_cycles()` après chaque requête pour libérer les références circulaires. Défaut : `true`.

</div>

<a name="services-persistants"></a>
### Services persistants (`persistent_services`)

Par défaut, BlitzPHP conserve les services suivants entre les requêtes :

<div class="overflow-auto">

Service | Rôle
------- | ----
`autoloader` | Configuration PSR-4 des namespaces (statique).
`locator` | Localisation des fichiers du framework.
`container` | Conteneur d'injection de dépendances PHP-DI.
`config` | Gestionnaire de configuration (réinitialisé via `reset()` en fin de requête).
`event` | Gestionnaire d'événements applicatifs.
`cache` | Gestionnaire de cache (maintient les connexions Redis/Memcached).
`lock` | Gestionnaire de verrous atomiques.
`BlitzPHP\Router\Dispatcher` | Orchestrateur principal (réinitialisé à chaque requête).
`BlitzPHP\Debug\ExceptionManager` | Gestionnaire d'exceptions Whoops (réinitialisé à chaque requête).

</div>

> **Note**  
> Le service `routes` n'est volontairement **pas** persistant par défaut, afin que les routes restreintes à un nom d'hôte ou un sous-domaine puissent être évaluées sur la requête courante.

> **Attention**  
> N'ajoutez pas de service personnalisé dans `persistent_services` (comme `context`, `session` ou `request`) sans vous assurer qu'il gère strictement son isolation entre requêtes, sous peine de fuite de données entre utilisateurs.

<a name="reinitialiser-les-ecouteurs-d-evenements"></a>
### Réinitialiser des écouteurs d'événements (`reset_event_listeners`)

Les écouteurs enregistrés au démarrage de l'application (`app/Listeners/` ou `event:init`) ne sont chargés qu'une seule fois. En revanche, si un contrôleur, un middleware ou un écouteur sur `pre_system` enregistre dynamiquement un autre écouteur pendant une requête, ces callbacks vont s'accumuler à chaque requête :

```php
// Exécuté à chaque requête : l'écouteur sur 'mon_evenement' s'empilerait indéfiniment
service('event')->on('pre_system', static function (): void {
    service('event')->on('mon_evenement', [MonService::class, 'executer']);
});
```

Pour purger ces écouteurs dynamiques entre chaque requête, ajoutez le nom de l'événement dans `reset_event_listeners` :

```php
<?php

return [
    // ...

    'reset_event_listeners' => [
        'mon_evenement',
    ],
];
```

<a name="optimisation-et-opcache"></a>
## Optimisation et OPcache

Les options de cache de démarrage de `app/Config/optimize.php` (`config_cache_enabled` et `locator_cache_enabled`) **ne doivent PAS être activées** en mode Worker. Elles ont été conçues pour PHP classique ; en mode Worker, le processus persistant maintient déjà ces données en mémoire et l'activation de ces options est bloquée au démarrage (`Boot::worker()`).

<a name="reglages-opcache"></a>
### Réglages OPcache recommandés

```ini
opcache.enable=1
opcache.memory_consumption=256
opcache.max_accelerated_files=20000
opcache.validate_timestamps=0 ; En production uniquement
```

<a name="bonnes-pratiques"></a>
## Considérations importantes

<a name="gestion-de-la-memoire-et-etat"></a>
### Gestion de l'état et de la mémoire

- **Évitez les propriétés statiques mutables** pour stocker des données propres à une requête.
- **Utilisez `context()`** pour les métadonnées de requête : le service `context` est automatiquement détruit entre deux requêtes.
- **Libérez vos ressources** (descripteurs de fichiers, curseurs volumineux) dès que possible.
- **Redémarrez FrankenPHP après un déploiement** : en production (sans directive `watch`), le code PHP déjà chargé en mémoire n'est pas rechargé automatiquement.

<a name="gestion-des-erreurs"></a>
### Gestion des erreurs

Lorsqu'une requête déclenche une exception non interceptée, `ExceptionManager` affiche la réponse d'erreur adaptée sans appeler `exit()` (`allowQuit(false)`), puis la boucle du worker nettoie l'état et continue de traiter les requêtes suivantes sans redémarrer le processus.

> **Attention**  
> Si vous écrivez un gestionnaire d'exceptions personnalisé, n'y appelez jamais `exit()` ou `die()` : cela terminerait immédiatement le worker FrankenPHP et forcerait le serveur à en démarrer un nouveau.

<a name="sessions-et-cache"></a>
### Sessions et Cache

Avec plusieurs workers concurrents, les pilotes basés sur les fichiers peuvent subir des conflits de verrouillage sur disque. En production, préférez **Redis** ou **Memcached** pour les [sessions](/docs/{version}/session), le [cache](/docs/{version}/cache) et les [verrous atomiques](/docs/{version}/verrous).

<a name="connexions-base-de-donnees"></a>
### Connexions aux bases de données

Les connexions gérées par `DatabaseManager` sont automatiquement sécurisées entre les requêtes :

- Les connexions persistent pour la performance et sont testées (`ping()`) en début de requête puis rétablies automatiquement si le serveur SQL a coupé la connexion.
- À la fin de chaque requête, `DatabaseManager::cleanupForWorkerMode()` vérifie si une transaction est restée ouverte, journalise une erreur dans `storage/logs/` et effectue automatiquement un rollback (ou ferme la connexion si le rollback échoue).
