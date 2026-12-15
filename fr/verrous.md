---
title: Verrous atomiques
---

<a name="introduction"></a>
## Introduction

Les verrous atomiques permettent de manipuler des verrous distribués sans craindre les conditions de concurrence (*race conditions*). En garantissant qu'une seule opération critique s'exécute à la fois sur une même ressource — que ce soit entre plusieurs requêtes HTTP simultanées, plusieurs tâches planifiées (cron) ou plusieurs workers de file d'attente — vous évitez les traitements en double (double paiement, corruption d'état, chevauchement de jobs...).

Dans BlitzPHP, les verrous sont gérés par le module dédié `BlitzPHP\Lock`, accessible aussi bien via la fonction globale `lock()` que directement depuis le [cache](/docs/{version}/cache) (`cache()->lock()`).

<a name="configuration"></a>
## Configuration

La configuration dédiée aux verrous se trouve dans `app/Config/lock.php`. Les gestionnaires intégrés disponibles sont :

- **`file`** (par défaut) : utilise des fichiers `.lock` coordonnés par `flock()` avec gestion du TTL (convient à un déploiement mono-serveur).
- **`redis`** : utilise `SET NX EX` et des scripts Lua atomiques sur un serveur Redis ou un cluster Redis (recommandé en production distribuée multi-serveurs).
- **`memcached`** : utilise l'opération atomique `Memcached::add()`.
- **`array`** : stocke les verrous en mémoire pour les tests unitaires ou exécutions mono-processus.
- **`null`** : gestionnaire factice n'effectuant aucun verrouillage réel (environnement de développement ou gestionnaire de secours).

> **Attention**  
> Pour que les verrous protègent efficacement un déploiement multi-serveurs, vous devez configurer un gestionnaire partagé (`redis` ou `memcached`) relié au même serveur central pour tous les nœuds applicatifs.

Lorsque vous passez par `cache()->lock()` (ou `cache()->withoutOverlapping()`, `cache()->funnel()`), BlitzPHP adapte automatiquement le gestionnaire de verrous à partir de votre configuration `app/Config/cache.php` (y compris via `CacheHandler` pour les pilotes comme `apcu` ou les gestionnaires personnalisés).

<a name="gerer-les-verrous"></a>
## Gérer les verrous

Vous pouvez créer et manipuler un verrou à l'aide de la fonction globale `lock()` (ou via `cache()->lock()`) :

```php
$lock = lock('foo', 10);

if ($lock->get()) {
    // Verrou acquis pour 10 secondes...

    $lock->release();
}
```

La méthode `get()` accepte également une closure. Une fois la closure exécutée (même si une exception est levée), BlitzPHP libère automatiquement le verrou :

```php
lock('foo', 10)->get(function () {
    // Verrou acquis pour 10 secondes et libéré automatiquement...
});

// Équivalent via le cache :
cache()->lock('foo', 10)->get(function () {
    // ...
});
```

Si le verrou n'est pas immédiatement disponible au moment de l'appel, vous pouvez demander à BlitzPHP d'attendre jusqu'à un nombre maximal de secondes avec `block()`. Si le verrou ne peut toujours pas être acquis dans ce délai, une exception `BlitzPHP\Contracts\Lock\LockTimeoutException` est levée :

```php
use BlitzPHP\Contracts\Lock\LockTimeoutException;

$lock = lock('foo', 10);

try {
    $lock->block(5);

    // Verrou acquis après avoir attendu au maximum 5 secondes...
} catch (LockTimeoutException $e) {
    // Impossible d'acquérir le verrou dans le délai imparti...
} finally {
    $lock->release();
}
```

Vous pouvez simplifier l'exemple ci-dessus en passant une closure directement à `block()`. BlitzPHP tentera d'acquérir le verrou pendant la durée spécifiée et le libérera automatiquement après exécution de la closure :

```php
lock('foo', 10)->block(5, function () {
    // Verrou acquis pour 10 secondes après une attente maximale de 5 secondes...
});
```

Par défaut, lors d'un appel bloquant, BlitzPHP patiente `250` millisecondes entre chaque tentative d'acquisition. Vous pouvez ajuster cet intervalle grâce à `betweenBlockedAttemptsSleepFor()` :

```php
lock('foo', 10)
    ->betweenBlockedAttemptsSleepFor(100)
    ->block(5, function () {
        // ...
    });
```

<a name="prolongation-et-etat"></a>
### Prolongation, vérification et exécution synchronisée

Pour les traitements longs susceptibles de dépasser le TTL initial, vous pouvez prolonger la durée de vie du verrou avec `refresh()`, ou vérifier si vous le détenez encore avec `isAcquired()` (et `lock()->isLocked($nom)` pour inspecter l'état global d'une ressource) :

```php
$lock = lock('export:factures', 30);

if ($lock->get()) {
    try {
        foreach ($lots as $lot) {
            if ($lock->isAcquired()) {
                $lock->refresh(30); // Prolonge de 30 secondes supplémentaires
            }

            // Traitement du lot...
        }
    } finally {
        $lock->release();
    }
}
```

Si vous souhaitez exécuter une closure sous verrou bloquant en recevant `null` en cas de délai expiré (au lieu d'intercepter `LockTimeoutException`), utilisez `synchronized()` :

```php
$resultat = lock()->synchronized('rapport:mensuel', function () {
    return genererRapport();
}, ttl: 60, timeout: 5);
```

<a name="gerer-les-verrous-entre-plusieurs-processus"></a>
## Gérer les verrous entre plusieurs processus

Il arrive que vous souhaitiez acquérir un verrou dans un processus et le libérer dans un autre. Par exemple, vous pouvez poser un verrou lors d'une requête HTTP et ne le libérer qu'à la fin d'un job exécuté en [file d'attente](/docs/{version}/file-d-attente). Dans ce cas, transmettez le jeton propriétaire du verrou (`owner()`) au job afin qu'il puisse restaurer le verrou avec `restoreLock()`.

Dans l'exemple ci-dessous, nous envoyons un job en file d'attente si le verrou a bien été acquis, en lui passant le jeton retourné par `owner()` :

```php
$podcast = Podcast::find($id);

$lock = lock("processing:{$podcast->id}", 120);

if ($lock->get()) {
    ProcessPodcast::dispatch($podcast, $lock->owner());
}
```

Dans la méthode `handle()` du job `ProcessPodcast`, nous pouvons restaurer le verrou et le libérer à l'aide de son jeton propriétaire :

```php
<?php

namespace App\Jobs;

use App\Entities\Podcast;
use BlitzPHP\Queue\Job;

class ProcessPodcast extends Job
{
    public function __construct(
        public readonly Podcast $podcast,
        public readonly string $lockOwner,
    ) {
    }

    public function handle(): void
    {
        try {
            // Traitement du podcast...
        } finally {
            lock()->restoreLock("processing:{$this->podcast->id}", $this->lockOwner)->release();
        }
    }
}
```

Si vous devez libérer un verrou sans vérifier son propriétaire actuel (par exemple pour une opération d'administration), utilisez `forceRelease()` :

```php
lock('processing')->forceRelease();

// Ou directement depuis le gestionnaire :
lock()->forceRelease('processing');
```

<a name="limitation-de-concurrence"></a>
## Limitation de concurrence

Le système de verrous propose deux mécanismes de haut niveau pour contrôler les exécutions concurrentes.

<a name="sans-chevauchement"></a>
### Empêcher tout chevauchement (`withoutOverlapping`)

Utilisez `withoutOverlapping()` lorsque vous ne voulez autoriser qu'une seule exécution simultanée d'une closure à l'échelle de votre infrastructure :

```php
lock()->withoutOverlapping('sync:catalogue', function () {
    // Verrou acquis après une attente maximale de 10 secondes...
});
```

Par défaut, le verrou reste actif jusqu'à la fin de l'exécution de la closure et attend au maximum `10` secondes pour être acquis. Vous pouvez personnaliser ces durées avec les arguments nommés `lockFor` et `waitFor` :

```php
lock()->withoutOverlapping('sync:catalogue', function () {
    // Verrou maintenu au plus 120 secondes après une attente maximale de 5 secondes...
}, lockFor: 120, waitFor: 5);

// Équivalent via le cache :
cache()->withoutOverlapping('sync:catalogue', function () {
    // ...
}, lockFor: 120, waitFor: 5);
```

Si le verrou ne peut pas être acquis dans le délai `waitFor`, une exception `BlitzPHP\Contracts\Lock\LockTimeoutException` est levée.

<a name="entonnoir-de-concurrence"></a>
### Limiter le parallélisme (`funnel`)

Si vous souhaitez autoriser un parallélisme contrôlé (au plus $N$ exécutions simultanées), utilisez la méthode `funnel()` :

```php
lock()->funnel('api:externe')
    ->limit(3)
    ->releaseAfter(60)
    ->block(10)
    ->then(function () {
        // Emplacement de concurrence acquis (max 3 en parallèle)...
    }, function () {
        // Impossible d'obtenir un emplacement avant expiration du délai...
    });
```

- La clé passée à `funnel()` identifie la ressource limitée.
- `limit(int $maxLocks)` fixe le nombre maximal d'exécutions simultanées.
- `releaseAfter(int|DateInterval|DateTimeInterface $ttl)` fixe la durée de sécurité (en secondes) avant qu'un emplacement réservé ne soit automatiquement libéré.
- `block(int $seconds)` fixe la durée d'attente maximale pour obtenir un emplacement libre.
- `sleep(int $milliseconds)` ajuste la pause entre deux tentatives (par défaut `250` ms).

Si vous préférez gérer le dépassement de délai par exception plutôt que par un second callback, omettez le second argument de `then()`. Une exception `BlitzPHP\Contracts\Lock\LimiterTimeoutException` sera levée si aucun emplacement n'est disponible à temps :

```php
use BlitzPHP\Contracts\Lock\LimiterTimeoutException;

try {
    lock()->funnel('api:externe')
        ->limit(3)
        ->releaseAfter(60)
        ->block(10)
        ->then(function () {
            // Emplacement de concurrence acquis...
        });
} catch (LimiterTimeoutException $e) {
    // Aucun emplacement libre dans le délai imparti...
}
```

Vous pouvez cibler explicitement un autre gestionnaire de verrous via `store()` (ou directement sur `cache()->funnel(...)`) :

```php
lock()->store('redis')->funnel('api:externe')
    ->limit(3)
    ->block(10)
    ->then(function () {
        // Emplacement acquis via le gestionnaire "redis"...
    });
```

<a name="gestionnaires-personnalises"></a>
## Gestionnaires personnalisés

Pour implémenter votre propre gestionnaire de verrous (par exemple sur base de données ou DynamoDB), étendez `BlitzPHP\Lock\Handlers\BaseHandler` (qui implémente `BlitzPHP\Contracts\Lock\LockHandlerInterface`) :

```php
<?php

namespace App\Extensions;

use BlitzPHP\Lock\Handlers\BaseHandler;

class DatabaseLockHandler extends BaseHandler
{
    public function acquire(string $resource, int $ttl = 0, ?string $owner = null): bool
    {
        // ...
    }

    public function release(string $resource, string $owner): bool
    {
        // ...
    }

    public function forceRelease(string $resource): bool
    {
        // ...
    }

    public function refresh(string $resource, string $owner, ?int $ttl = null): bool
    {
        // ...
    }

    public function isLocked(string $resource): bool
    {
        // ...
    }

    public function getOwner(string $resource): ?string
    {
        // ...
    }
}
```

Enregistrez ensuite votre gestionnaire dans le tableau `valid_handlers` de votre fichier `app/Config/lock.php` :

```php
'handler' => 'database',

'valid_handlers' => [
    // ...
    'database' => \App\Extensions\DatabaseLockHandler::class,
],
```
