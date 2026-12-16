---
title: File d'attente
---

<a name="introduction"></a>
## Introduction

Lors du traitement de requêtes HTTP, certaines tâches prennent du temps : envoi d'e-mails, génération de PDF, traitement d'images ou d'exports, appels à des API externes ou traitement de webhooks. Les exécuter de manière synchrone ralentit inutilement la réponse renvoyée à l'utilisateur.

Le composant officiel `blitz-php/queue` fournit une API unifiée de files d'attente (*queues*) permettant de différer l'exécution de ces tâches (*jobs*) en arrière-plan, avec gestion des tentatives, des délais de réessai (*backoff*), des files nommées, du stockage des échecs et d'un worker CLI dédié.

<a name="installation"></a>
## Installation

Installez le package via Composer :

```bash
composer require blitz-php/queue
```

Si vous prévoyez d'utiliser des pilotes complémentaires (selon votre configuration), vous pouvez également installer leurs dépendances suggérées :

- Extension PHP `ext-redis` pour `RedisDriver` ;
- `predis/predis` pour `PredisDriver` ;
- `php-amqplib/php-amqplib` pour `RabbitMQDriver`.

<a name="migrations"></a>
### Migrations de la base de données

Pour utiliser le pilote `database` (pilote par défaut) et conserver l'historique des jobs échoués en base de données, exécutez la migration `CreateQueueTables` incluse dans le package :

```bash
php klinge migrate --all
```

Cette migration crée les trois tables suivantes :

<div class="overflow-auto">

| Table | Rôle |
| --- | --- |
| `queue_jobs` | Stocke les jobs en attente, différés (`available_at`) ou réservés (`reserved_at`). |
| `queue_failed_jobs` | Conserve les jobs définitivement en échec (avec `uuid`, `connection`, `queue`, `payload`, `exception`, `failed_at`). |
| `queue_job_batches` | Suit l'état des lots de jobs (*batching*). |

</div>

<a name="configuration"></a>
## Configuration

La configuration de la file d'attente se trouve dans `app/Config/queue.php` (et est lue via `config('queue.*')`). Vous pouvez publier le fichier de configuration par défaut (ou uniquement certaines clés) avec Klinge :

```bash
# Publier toute la configuration queue.php
php klinge config:publish queue

# Ou publier uniquement les clés souhaitées (repli automatique sur les défauts du package)
php klinge config:publish queue --config=default,failed
```

Voici la structure complète du fichier `app/Config/queue.php` :

```php
<?php

use BlitzPHP\Queue\Drivers\DatabaseDriver;
use BlitzPHP\Queue\Drivers\FailoverDriver;
use BlitzPHP\Queue\Drivers\NullDriver;
use BlitzPHP\Queue\Drivers\SyncDriver;

return [
    // Connexion par défaut ('database', 'sync', 'null', 'failover', etc.)
    'default' => env('queue.connection', 'database'),

    // Définitions des connexions disponibles
    'connections' => [
        'database' => [
            'connection'   => env('queue.database.group', 'default'),
            'shared'       => true,
            'skip_locked'  => true,
            'table'        => env('queue.database.table', 'queue_jobs'),
            'queue'        => env('queue.defaultQueue', 'default'),
            'retry_after'  => (int) env('queue.retryAfter', 90),
            'after_commit' => false,
        ],

        'sync' => [
            'driver'       => 'sync',
            'after_commit' => false,
        ],

        'null' => [
            'driver' => 'null',
        ],

        'failover' => [
            'driver'      => 'failover',
            'connections' => ['database', 'sync'],
        ],

        'redis' => [
            'driver'   => 'redis',
            'host'     => env('redis.host', '127.0.0.1'),
            'password' => env('redis.password', null),
            'port'     => env('redis.port', 6379),
            'database' => env('redis.database', 0),
        ],

        'predis' => [
            'driver'   => 'predis',
            'scheme'   => 'tcp',
            'host'     => env('redis.host', '127.0.0.1'),
            'password' => env('redis.password', null),
            'port'     => env('redis.port', 6379),
            'database' => env('redis.database', 0),
        ],

        'rabbitmq' => [
            'driver'   => 'rabbitmq',
            'host'     => env('rabbitmq.host', '127.0.0.1'),
            'port'     => env('rabbitmq.port', 5672),
            'user'     => env('rabbitmq.user', 'guest'),
            'password' => env('rabbitmq.password', 'guest'),
            'vhost'    => env('rabbitmq.vhost', '/'),
        ],
    ],

    // Association entre noms de pilotes et classes ConnectorInterface
    'drivers' => [
        'database' => DatabaseDriver::class,
        'sync'     => SyncDriver::class,
        'null'     => NullDriver::class,
        'failover' => FailoverDriver::class,
        // 'redis'    => \BlitzPHP\Queue\Drivers\RedisDriver::class,
        // 'predis'   => \BlitzPHP\Queue\Drivers\PredisDriver::class,
        // 'rabbitmq' => \BlitzPHP\Queue\Drivers\RabbitMQDriver::class,
    ],

    // Persister les jobs définitivement en échec
    'keep_failed_jobs' => true,

    // Stockage des jobs échoués
    'failed' => [
        'driver'   => env('queue.failed_driver', 'database-uuids'),
        'database' => env('db.connection', 'default'),
        'table'    => 'queue_failed_jobs',
        // Pour le driver 'file' :
        // 'path'  => storage_path('logs/failed_jobs.json'),
        // 'limit' => 100,
    ],

    // Stockage des lots de jobs (batching)
    'batching' => [
        'database' => env('db.connection', 'default'),
        'table'    => 'queue_job_batches',
    ],
];
```

La configuration est représentée en interne par le DTO `BlitzPHP\Queue\DTO\Config` (`Config::auto()` / `Config::fromArray()`).

<a name="pilotes-disponibles"></a>
## Pilotes disponibles

Les pilotes implémentent `BlitzPHP\Contracts\Queue\Queue` et `BlitzPHP\Queue\Drivers\ConnectorInterface` en étendant `BlitzPHP\Queue\Queue` :

<div class="overflow-auto">

| Pilote | Classe | Comportement |
| --- | --- | --- |
| `database` | `BlitzPHP\Queue\Drivers\DatabaseDriver` | Persiste les jobs en SQL (`queue_jobs`). Supporte `FOR UPDATE SKIP LOCKED` (MySQL 8.0.1+, MariaDB 10.6+, PostgreSQL 9.5+) et `READPAST` (SQL Server) pour éviter les doubles prélèvements entre workers concurrents. |
| `sync` | `BlitzPHP\Queue\Drivers\SyncDriver` | Exécute le job immédiatement et de manière synchrone dans le processus courant (idéal en développement local ou en test). |
| `failover` | `BlitzPHP\Queue\Drivers\FailoverDriver` | Tente d'enfiler le job successivement sur chaque connexion listée dans `'connections'` en cas de panne de la connexion principale, et émet l'événement `queue.failed-over`. |
| `null` | `BlitzPHP\Queue\Drivers\NullDriver` | Accepte les jobs sans les stocker ni les exécuter (utile pour désactiver les files dans certains environnements). |

</div>

> **Attention**  
> Dans `DatabaseDriver`, le paramètre `retry_after` (par défaut `90` secondes) détermine au bout de combien de temps un job réservé est considéré comme expiré et peut être repris par un autre worker. Assurez-vous que `retry_after` soit toujours **supérieur** au `--timeout` maximal de vos jobs afin d'éviter qu'un job encore en cours d'exécution ne soit repris par un second worker.

Vous pouvez résoudre le gestionnaire `BlitzPHP\Queue\Manager` via `service('queue')` (ou `\BlitzPHP\Queue\Config\Services::queue()`) et cibler une connexion spécifique avec `driver()` :

```php
$queue = service('queue');

// Taille de la file par défaut
$total = $queue->size('emails');

// Cibler explicitement une connexion
$pending = $queue->driver('database')->pendingSize('emails');
```

<a name="creer-et-envoyer-des-jobs"></a>
## Créer et envoyer des jobs

<a name="structure-d-un-job"></a>
### Structure d'un job (`BlitzPHP\Queue\Job`)

Un job métier étend la classe abstraite `BlitzPHP\Queue\Job`, qui inclut déjà les trois traits essentiels :

- **`BlitzPHP\Queue\Traits\Dispatchable`** : méthodes statiques `dispatch()`, `dispatchOn()`, `dispatchLater()`, `dispatchLaterOn()`, `dispatchSync()`.
- **`BlitzPHP\Queue\Traits\InteractsWithQueue`** : interaction avec le worker pendant l'exécution (`attempts()`, `delete()`, `fail()`, `release()`).
- **`BlitzPHP\Queue\Traits\SerializesModels`** : sérialisation propre des entités et collections Wolke ORM.

Implémentez la méthode `handle()`, dont les paramètres peuvent être injectés automatiquement par le [conteneur de dépendances](/docs/{version}/conteneur) :

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Entities\Order;
use App\Services\InvoiceService;
use BlitzPHP\Queue\Job;
use Throwable;

class GenerateInvoicePdfJob extends Job
{
    /**
     * Nombre maximal de tentatives avant échec définitif.
     */
    protected int $maxTries = 3;

    /**
     * Délai d'attente (en secondes) avant une nouvelle tentative.
     */
    protected int $backoff = 60;

    /**
     * File logique cible (vide = file par défaut de la connexion).
     */
    protected string $queue = 'pdfs';

    public function __construct(
        public readonly Order $order,
    ) {
    }

    public function handle(InvoiceService $invoices): void
    {
        $invoices->generatePdf($this->order);
    }

    /**
     * Exécuté lorsque le job échoue définitivement.
     */
    public function failed(Throwable $e): void
    {
        logger()->error('Échec de génération de facture', [
            'order_id' => $this->order->id,
            'error'    => $e->getMessage(),
        ]);
    }
}
```

> **Note**  
> Gardez vos classes de job légères : déléguez la logique métier à des services ou actions afin de pouvoir la tester facilement hors du worker.

<a name="options-du-job"></a>
### Options et propriétés avancées d'un job

Lors de la construction du payload (`BlitzPHP\Queue\Queue::createObjectPayload()`), les propriétés ou méthodes suivantes peuvent être définies sur un job :

- **`$maxTries` / `$tries` ou `maxTries()` / `tries()`** : nombre maximal de tentatives autorisées.
- **`$backoff` ou `backoff()`** : délai en secondes avant retry (entier ou tableau de délais progressifs comme `[10, 60, 300]`, ou tableau de `DateTimeInterface`).
- **`$maxExceptions`** : nombre maximal d'exceptions tolérées avant échec définitif (suivi en cache via l'UUID du job).
- **`$timeout`** : durée maximale d'exécution du job en secondes (prioritaire sur `--timeout` du worker).
- **`$retryUntil` ou `retryUntil()`** : date/timestamp limite au-delà duquel le job n'est plus retenté.
- **`$failOnTimeout = true`** : marque immédiatement le job en échec en cas de dépassement de délai (`TimeoutExceededException`).
- **`$shouldBeEncrypted = true`** : chiffre le payload sérialisé via `EncrypterInterface` avant stockage.
- **`$deleteWhenMissingModels = true`** : supprime silencieusement le job si une entité Wolke sérialisée n'existe plus en base au moment de l'exécution (`ModelNotFoundException`).
- **`$withoutRelations = true`** : empêche `SerializesModels` de recharger automatiquement les relations déjà chargées sur les entités Wolke.
- **`displayName()`** : personnalise le nom affiché dans les logs et la console du worker.

<a name="envoyer-des-jobs-dispatch"></a>
### Envoyer des jobs (`Dispatchable`)

Utilisez les méthodes statiques de `Dispatchable` depuis n'importe quel contrôleur ou service :

```php
use App\Jobs\GenerateInvoicePdfJob;

// Envoi immédiat dans la file configurée sur le job (ou la file par défaut)
GenerateInvoicePdfJob::dispatch($order);

// Envoi sur une file spécifique
GenerateInvoicePdfJob::dispatchOn('high-priority', $order);

// Envoi différé de 120 secondes (accepte aussi DateInterval ou DateTimeInterface)
GenerateInvoicePdfJob::dispatchLater(120, $order);
GenerateInvoicePdfJob::dispatchLater(now()->addMinutes(10), $order);

// Envoi différé sur une file spécifique
GenerateInvoicePdfJob::dispatchLaterOn('pdfs', 120, $order);

// Exécution synchrone immédiate (sans passer par la file)
GenerateInvoicePdfJob::dispatchSync($order);
```

Depuis une instance déjà créée du job, vous pouvez également appeler `$job->push()`, `$job->pushOn('pdfs')`, `$job->pushLater(60)`, `$job->pushLaterOn('pdfs', 60)` ou `$job->execute()`.

Pour envoyer un lot de jobs en une seule opération (notamment optimisé en une insertion multiple par `DatabaseDriver::bulk()`), passez par le gestionnaire :

```php
service('queue')->bulk([
    new GenerateInvoicePdfJob($order1),
    new GenerateInvoicePdfJob($order2),
], queue: 'pdfs');
```

<a name="closures-en-file-d-attente"></a>
### Closures en file d'attente (`CallQueuedClosure`)

Vous pouvez aussi envoyer une closure directement dans la file grâce à `BlitzPHP\Queue\CallQueuedClosure` (basée sur `SerializableClosure`) :

```php
use BlitzPHP\Queue\CallQueuedClosure;

service('queue')->push(function () use ($userId) {
    // Traitement asynchrone...
});

// Ou en configurant le nom et un callback d'échec
$closureJob = CallQueuedClosure::create(function () use ($userId) {
    // Traitement...
})
    ->name('sync-user-' . $userId)
    ->onFailure(function (Throwable $e) {
        logger()->error($e->getMessage());
    });

service('queue')->pushOn('maintenance', $closureJob);
```

<a name="interagir-avec-la-file"></a>
### Interagir avec la file dans `handle()` (`InteractsWithQueue`)

À l'intérieur de `handle()`, le trait `InteractsWithQueue` vous permet de piloter le cycle de vie du job en cours :

```php
public function handle(): void
{
    if ($this->attempts() > 3) {
        $this->fail('Nombre maximal de tentatives métier dépassé.');
        return;
    }

    try {
        // Appel d'un service externe...
    } catch (TemporaryUnavailableException $e) {
        // Relâche le job dans la file pour un nouvel essai dans 30 secondes
        $this->release(30);
        return;
    }

    // Optionnel : supprimer manuellement le job (automatique si handle() se termine normalement)
    $this->delete();
}
```

> **Note**  
> Pour vos tests unitaires, `InteractsWithQueue` met à disposition `$job->withFakeQueueInteractions()` (qui attache un `FakeJob` permettant d'appeler `delete()`, `release()` et `fail()` hors d'un worker réel).

<a name="serialisation-des-modeles"></a>
### Sérialisation des entités Wolke (`SerializesModels`)

Grâce au trait `SerializesModels` (et `SerializesAndRestoresModelIdentifiers`), si votre job reçoit une entité Wolke (`QueueableEntity`) ou une `BlitzPHP\Wolke\Collection` (`QueueableCollection`), l'objet complet n'est **pas** sérialisé dans le payload JSON : seul un `ModelIdentifier` (classe, clé(s) primaire(s), connexion et relations chargées) est enregistré.

Lorsqu'un worker prélève le job, l'entité (et ses relations) est automatiquement rechargée à jour depuis la base de données.

<a name="execution-du-worker"></a>
## Exécution du worker (`queue:work`)

Pour démarrer le traitement des jobs en arrière-plan, lancez la commande Klinge `queue:work` :

```bash
# Traiter les jobs sur la connexion et la file par défaut
php klinge queue:work

# Cibler une connexion et plusieurs files par ordre de priorité
php klinge queue:work database --queue=high,default,emails
```

<a name="options-de-queue-work"></a>
### Options de `php klinge queue:work`

Les options de la commande `BlitzPHP\Queue\Commands\Work` sont encapsulées dans `BlitzPHP\Queue\DTO\WorkerOptions` (anciennement `BlitzPHP\Queue\WorkerOptions`) :

<div class="overflow-auto">

| Argument / Option | Description | Défaut |
| --- | --- | --- |
| `connection` *(arg)* | Nom de la connexion de file à traiter (clé de `queue.connections`). | `config('queue.default')` |
| `--name` | Nom du worker (utilisé notamment pour `Worker::popUsing()`). | `'default'` |
| `--queue` | Noms des files à écouter, séparés par des virgules (priorité de gauche à droite). | Valeur de la connexion (`'default'`) |
| `--once` | Ne traite que le prochain job disponible puis s'arrête. | `false` |
| `--stop-when-empty` | Traite tous les jobs disponibles et s'arrête dès que la file est vide. | `false` |
| `--tries` | Nombre de tentatives avant de marquer un job en échec. | `1` |
| `--backoff` | Secondes d'attente avant de relancer un job ayant levé une exception. | `0` |
| `--timeout` | Durée maximale d'exécution d'un job en secondes (`SIGALRM`). | `60` |
| `--sleep` | Secondes d'attente entre deux vérifications lorsque la file est vide. | `3` |
| `--rest` | Secondes de pause après chaque job traité avec succès. | `0` |
| `--memory` | Limite mémoire en mégaoctets avant arrêt propre du worker (code de sortie `12`). | `128` |
| `--max-jobs` | Nombre maximal de jobs à traiter avant arrêt. | `0` *(illimité)* |
| `--max-time` | Durée de vie maximale du worker en secondes avant arrêt. | `0` *(illimité)* |
| `--force` | Poursuit l'exécution même si l'application est en mode maintenance (`php klinge down`). | `false` |
| `--json` | Formate la sortie console du worker en JSON structuré. | `false` |

</div>

```bash
# Traiter un seul job pour déboguer
php klinge queue:work --once

# Exécuter les jobs avec 3 tentatives, 10s de backoff, limite mémoire 256 Mo et sortie JSON
php klinge queue:work database --tries=3 --backoff=10 --memory=256 --json
```

<a name="signaux-et-controle-des-workers"></a>
### Signaux POSIX, pause et arrêt propre

Lorsque l'extension PHP `pcntl` est chargée (`Worker::supportsAsyncSignals()`), le `BlitzPHP\Queue\Worker` active la gestion asynchrone des signaux (`pcntl_async_signals(true)`) :

- **`SIGTERM`**, **`SIGQUIT`**, **`SIGINT`** : demande un arrêt propre après la fin du job en cours (`$shouldQuit = true`).
- **`SIGUSR2`** : met le worker en pause (`$paused = true`).
- **`SIGCONT`** : reprend l'exécution du worker (`$paused = false`).
- **`SIGALRM`** : interrompt un job qui dépasse son délai d'exécution (`timeout`), émet l'événement `queue.job.timeout` et termine le processus (`WorkerStopReason::TimedOut`).

Le gestionnaire `BlitzPHP\Queue\Manager` permet également de mettre en pause ou de reprendre une file via le cache applicatif (sans signal OS) :

```php
$queue = service('queue');

// Mettre en pause indéfiniment ou pour 10 minutes
$queue->pause('database', 'emails');
$queue->pauseFor('database', 'emails', 600);

// Vérifier l'état et reprendre
if ($queue->isPaused('database', 'emails')) {
    $queue->resume('database', 'emails');
}
```

Le worker surveille également les clés de cache `blitzphp-queue-restart` et `blitzphp-queue-stop` (sauf si `$queue->withoutInterruptionPolling()` est appelé) pour redémarrer ou s'arrêter proprement après le job en cours.

<a name="commandes-controle-workers"></a>
### Commandes de contrôle des workers et des files

```bash
# Redémarrer proprement tous les workers après leur job en cours (idéal après un déploiement)
php klinge queue:restart

# Arrêter proprement tous les workers en cours d'exécution
php klinge queue:stop

# Arrêter uniquement un worker nommé (lancé avec --name=emails)
php klinge queue:stop --name=emails

# Mettre en pause le prélèvement d'une file (indéfiniment ou pendant N secondes)
php klinge queue:pause database --queue=emails
php klinge queue:pause database --queue=emails --duration=600

# Reprendre le traitement d'une file mise en pause
php klinge queue:resume database --queue=emails

# Supprimer tous les jobs en attente d'une file (demande confirmation sauf avec --force)
php klinge queue:clear database --queue=emails --force
```

<a name="gestion-des-echecs"></a>
## Gestion des jobs échoués

Lorsqu'un job épuise ses tentatives (`$maxTries` ou `--tries`), dépasse `maxExceptions`, expire après `retryUntil()`, ou appelle manuellement `$this->fail($exception)`, les actions suivantes se produisent :

1. La méthode `failed(Throwable $e)` du job est invoquée (si elle existe).
2. L'événement `queue.job.failed` (`QueueEventManager::JOB_FAILED`) est émis.
3. Si `queue.keep_failed_jobs` vaut `true`, la commande `queue:work` enregistre le job échoué via le service `service('queueFailer')` (`BlitzPHP\Queue\Failed\FailedJobProviderInterface`).

<a name="fournisseurs-de-jobs-echoues"></a>
### Fournisseurs disponibles (`Failed\*`)

Le fournisseur est configuré dans `queue.failed.driver` :

<div class="overflow-auto">

| Driver | Classe | Description |
| --- | --- | --- |
| `database-uuids` *(défaut)* | `BlitzPHP\Queue\Failed\DatabaseUuidFailedJobProvider` | Stocke les échecs dans `queue_failed_jobs`, indexés par l'UUID du payload. |
| `database` | `BlitzPHP\Queue\Failed\DatabaseFailedJobProvider` | Stocke les échecs dans `queue_failed_jobs`, indexés par clé auto-incrémentée. |
| `file` | `BlitzPHP\Queue\Failed\FileFailedJobProvider` | Stocke les échecs dans un fichier JSON (`path`, plafonné par `limit`, défaut `100`). |
| `null` | `BlitzPHP\Queue\Failed\NullFailedJobProvider` | Ne persiste aucun échec. |

</div>

Vous pouvez interroger ou nettoyer les jobs échoués par programme via `service('queueFailer')` :

```php
$failer = service('queueFailer');

// Lister tous les jobs échoués
$failedJobs = $failer->all();

// Compter les échecs sur une file
$count = $failer->count(connection: 'database', queue: 'emails');

// Consulter un job échoué par son ID/UUID puis le supprimer
$job = $failer->find($uuid);
$failer->forget($uuid);

// Purger les échecs de plus de 7 jours (PrunableFailedJobProvider)
$deleted = $failer->prune(now()->subDays(7));

// Vider les échecs datant de plus de 24 heures (ou tout vider si null)
$failer->flush(24);
```

<a name="commandes-jobs-echoues"></a>
### Commandes de gestion des jobs échoués

Vous pouvez consulter, relancer ou nettoyer les jobs échoués depuis la ligne de commande avec Klinge :

```bash
# Lister tous les jobs échoués (avec filtres optionnels et export JSON)
php klinge queue:failed
php klinge queue:failed --connection=database --queue=emails
php klinge queue:failed --json

# Relancer un ou plusieurs jobs échoués (ID, UUID, liste CSV, plage, file ou tout relancer)
php klinge queue:retry 5
php klinge queue:retry 5,6,7
php klinge queue:retry --range=1-10
php klinge queue:retry --queue=emails
php klinge queue:retry all

# Supprimer un job échoué spécifique par son ID ou UUID
php klinge queue:forget 5

# Supprimer tous les jobs échoués (ou uniquement ceux de plus de N heures)
php klinge queue:flush --force
php klinge queue:flush --hours=48 --force

# Purger les jobs échoués expirés (par défaut 24 heures)
php klinge queue:prune-failed --hours=24
```

<a name="evenements-de-file-d-attente"></a>
## Événements de la file d'attente

Tout au long du cycle de vie des jobs et du worker, `BlitzPHP\Queue\Events\QueueEventManager` émet des instances de `BlitzPHP\Queue\Events\QueueEvent` sur le gestionnaire d'événements applicatif.

Vous pouvez enregistrer des écouteurs directement depuis `service('queue')` (`Manager`) ou via `service('event')` en utilisant les constantes de `QueueEventManager` :

```php
use BlitzPHP\Queue\Events\QueueEvent;
use BlitzPHP\Queue\Events\QueueEventManager;

$queue = service('queue');

$queue->before(function (QueueEvent $event) {
    logger()->info('Démarrage du job', [
        'job_id'   => $event->getJobId(),
        'queue'    => $event->queue,
        'attempts' => $event->getAttempts(),
    ]);
});

$queue->after(function (QueueEvent $event) {
    // Job traité avec succès
});

$queue->exceptionOccurred(function (QueueEvent $event) {
    logger()->warning('Exception dans le job : ' . $event->getExceptionMessage());
});

$queue->failing(function (QueueEvent $event) {
    // Job définitivement en échec : envoyer une alerte Slack / email
});

$queue->starting(function (QueueEvent $event) {
    // Démarrage du worker daemon
});

$queue->stopping(function (QueueEvent $event) {
    // Arrêt du worker (raison disponible dans $event->metadata('reason'))
});
```

<a name="liste-des-evenements"></a>
### Liste complète des événements (`QueueEventManager`)

<div class="overflow-auto">

| Constante | Nom d'événement | Déclenchement |
| --- | --- | --- |
| `JOB_QUEUEING` | `queue.job.queuing` | Juste avant l'insertion d'un job dans la file. |
| `JOB_QUEUED` | `queue.job.queued` | Juste après l'insertion d'un job dans la file. |
| `JOB_POPPING` | `queue.job.popping` | Avant qu'un worker ne tente de prélever un job. |
| `JOB_POPPED` | `queue.job.popped` | Après qu'un job a été prélevé par le worker. |
| `JOB_PROCESSING` | `queue.job.processing` | Juste avant l'exécution de la méthode `handle()` du job. |
| `JOB_PROCESSED` | `queue.job.processed` | Après l'exécution réussie du job. |
| `JOB_ATTEMPTED` | `queue.job.attempted` | Dans le bloc `finally` de chaque tentative (succès ou erreur). |
| `JOB_EXCEPTION_OCCURED` | `queue.job.exception-occured` | Lorsqu'une exception non capturée survient pendant le job. |
| `JOB_RELEASED_AFTER_EXCEPTION` | `queue.job.release-after-exception` | Lorsqu'un job est relâché dans la file après une exception. |
| `JOB_FAILED` | `queue.job.failed` | Lorsqu'un job échoue définitivement. |
| `JOB_TIMEOUT` | `queue.job.timeout` | Lorsqu'un job dépasse son timeout (`SIGALRM`). |
| `JOB_LOOPING` | `queue.job.looping` | À chaque itération de la boucle du daemon. |
| `QUEUE_PAUSED` | `queue.paused` | Lorsqu'une file est mise en pause via `Manager::pause()`. |
| `QUEUE_RESUMED` | `queue.resumed` | Lorsqu'une file est reprise via `Manager::resume()`. |
| `QUEUE_CLEARED` | `queue.cleared` | Lorsqu'une file est vidée. |
| `QUEUE_FAILED_OVER` | `queue.failed-over` | Lorsqu'une connexion bascule vers une connexion de secours (`FailoverDriver`). |
| `WORKER_STARTING` | `queue.worker.starting` | Au démarrage de la boucle `Worker::daemon()`. |
| `WORKER_STOPPING` | `queue.worker.stopping` | À l'arrêt du worker (avec `status`, `options` et `WorkerStopReason`). |
| `HANDLER_CONNECTION_ESTABLISHED` | `queue.handler.connection.established` | À l'ouverture de la connexion au backend. |
| `HANDLER_CONNECTION_FAILED` | `queue.handler.connection.failed` | En cas d'échec de connexion au backend. |

</div>

<a name="supervision-en-production"></a>
## Supervision en production (Supervisor)

Les workers de file d'attente sont des processus PHP persistants qui peuvent s'arrêter lorsqu'ils atteignent leur limite mémoire (`--memory`), leur durée maximale (`--max-time`), ou suite à un signal de redémarrage. En production sous Linux, utilisez **Supervisor** pour les maintenir actifs et lancer plusieurs processus en parallèle.

Installez Supervisor puis créez un fichier `/etc/supervisor/conf.d/blitzphp-worker.conf` :

```ini
[program:blitzphp-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/mon-app/klinge queue:work database --queue=high,default --sleep=3 --tries=3 --backoff=10 --max-time=3600 --memory=128
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=4
redirect_stderr=true
stdout_logfile=/var/www/mon-app/storage/logs/worker.log
stopwaitsecs=3600
```

> **Attention**  
> Assurez-vous que `stopwaitsecs` soit supérieur ou égal au nombre de secondes maximal nécessaire pour terminer un job en cours (`--timeout`), afin que Supervisor laisse le temps au worker de finir son job proprement avant de le tuer.

Rechargez ensuite Supervisor pour démarrer les workers :

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start blitzphp-worker:*
```

Lors d'un déploiement, vous pouvez signaler aux workers de redémarrer proprement avec `php klinge queue:restart` (ou de s'arrêter avec `php klinge queue:stop`), ou encore utiliser `sudo supervisorctl restart blitzphp-worker:*`.
