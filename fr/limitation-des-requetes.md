---
title: Limitation des requêtes
---

<a name="introduction"></a>
## Introduction

BlitzPHP intègre un système complet de limitation de requêtes (*rate limiting*) pour protéger vos routes, formulaires et API contre les abus, les attaques par force brute ou la saturation de ressources.

L'architecture repose sur trois briques principales :

- **`BlitzPHP\RateLimiter\Throttler`** : le service applicatif de haut niveau (enregistré dans le conteneur via `service('throttler')`), indépendant de HTTP et utilisable dans les contrôleurs, middlewares, commandes CLI ou jobs.
- **`BlitzPHP\RateLimiter\Limit`** et **`BlitzPHP\RateLimiter\RateLimitResult`** : des objets valeurs immuables décrivant respectivement la configuration d'une limite et le résultat d'une tentative.
- **`BlitzPHP\Middlewares\ThrottleRequests`** : un middleware PSR-15 prêt à l'emploi pour protéger vos routes et groupes de routes, avec prise en charge de multiples stratégies, d'identifiants flexibles, de coûts par requête et de blocage temporaire.

<a name="strategies-de-limitation"></a>
## Stratégies de limitation

Le `Throttler` délègue le comptage des requêtes à une stratégie implémentant `BlitzPHP\Contracts\RateLimiter\Limiter` (et étendant `BlitzPHP\RateLimiter\Strategies\BaseStrategy`). Trois stratégies intégrées sont disponibles :

<div class="overflow-auto">

| Alias | Classe | Fonctionnement | Cas d'usage |
| --- | --- | --- | --- |
| `token_bucket` *(défaut)* | `BlitzPHP\RateLimiter\Strategies\TokenBucket` | Un seau de jetons de capacité `$limit` se recharge progressivement au taux `$limit / $window` jetons/seconde. | Usage général et API : absorbe de petits pics de trafic tout en garantissant un débit moyen maîtrisé. |
| `sliding_window` | `BlitzPHP\RateLimiter\Strategies\SlidingWindow` | Fenêtre glissante pondérée selon le temps écoulé depuis le début de la fenêtre (`1 - ($elapsed / $window)`). | Évite l'effet de rafale aux frontières d'une fenêtre fixe tout en restant plus souple et équitable. |
| `fixed_window` | `BlitzPHP\RateLimiter\Strategies\FixedWindow` | Découpe le temps en intervalles fixes alignés (`intdiv($now, $window) * $window`). | Comptage simple et performant avec coût mémoire minimal. |

</div>

Vous pouvez enregistrer une stratégie personnalisée étendant `BlitzPHP\RateLimiter\Strategies\BaseStrategy` via `BaseStrategy::extends()` :

```php
use BlitzPHP\RateLimiter\Strategies\BaseStrategy;

BaseStrategy::extends('ma_strategie', App\RateLimiter\CustomStrategy::class);
```

<a name="definir-des-limites-avec-limit"></a>
## Définir des limites (`Limit`) et des limiteurs nommés

La classe `BlitzPHP\RateLimiter\Limit` fournit une API fluide et immuable pour exprimer vos quotas :

```php
use BlitzPHP\RateLimiter\Limit;

// 60 requêtes par minute (valeur par défaut)
Limit::perMinute(60);

// 10 requêtes toutes les 5 secondes
Limit::perSecond(10, 5);

// 5 tentatives toutes les 15 minutes
Limit::perMinute(5, 15);

// 500 requêtes par heure, ou 1000 toutes les 6 heures
Limit::perHour(500);
Limit::perHour(1000, 6);

// 1000 requêtes par jour
Limit::perDay(1000);

// Aucune restriction
Limit::unlimited();
```

Utilisez la méthode immuable `by(string $key)` pour associer une clé unique (IP, identifiant utilisateur, clé API) à une limite :

```php
Limit::perMinute(60)->by('user:' . $userId);
```

<a name="enregistrer-un-limiteur-nomme"></a>
### Enregistrer un limiteur nommé

Vous pouvez déclarer des limiteurs nommés réutilisables avec `$throttler->for()`, par exemple dans un point d'initialisation de votre application :

```php
use BlitzPHP\Http\Request;
use BlitzPHP\RateLimiter\Limit;

$throttler = service('throttler');

// Limiteur dynamique basé sur l'utilisateur authentifié
$throttler->for('api', function (Request $request) {
    $user = function_exists('auth') ? auth()->user() : null;

    if ($user && $user->isAdmin()) {
        return Limit::unlimited();
    }

    return $user
        ? Limit::perMinute(300)->by('api:user:' . $user->id)
        : Limit::perMinute(60)->by('api:ip:' . $request->clientIp());
});

// Limiteur statique
$throttler->for('login', Limit::perMinute(5, 15)->by('login'));
```

<a name="middleware-throttlerequests"></a>
## Le middleware `ThrottleRequests`

Le middleware `BlitzPHP\Middlewares\ThrottleRequests` protège vos routes HTTP en appliquant les quotas configurés, en ajoutant les en-têtes standard de limitation sur les réponses réussies et en renvoyant automatiquement une réponse HTTP `429 Too Many Requests` en cas de dépassement.

<a name="appliquer-le-middleware-sur-les-routes"></a>
### Appliquer le middleware sur les routes et groupes

Vous pouvez configurer `ThrottleRequests` soit par syntaxe positionnelle, soit via le helper statique `ThrottleRequests::with(...)` (recommandé) :

```php
use BlitzPHP\Facades\Route;
use BlitzPHP\Middlewares\ThrottleRequests;

// Syntaxe positionnelle : maxAttempts, decayMinutes
Route::middleware(ThrottleRequests::class . ':60,1')
    ->get('/articles', [ArticleController::class, 'index']);

// Syntaxe nommée (recommandée)
Route::middleware(ThrottleRequests::with(
    maxAttempts: 5,
    decayMinutes: 15,
    strategy: 'sliding_window',
    identifier: 'ip',
    blockDuration: 30
))->post('/login', [AuthController::class, 'login']);

// Appliquer sur un groupe de routes API
Route::prefix('api')->middleware([
    ThrottleRequests::with(maxAttempts: 120, decayMinutes: 1, identifier: 'api_key'),
])->group(function () {
    Route::get('/users', [ApiUserController::class, 'index']);
    Route::post('/orders', [ApiOrderController::class, 'store']);
});
```

Pour utiliser un limiteur nommé enregistré via `Throttler::for()`, passez le paramètre `limiter` :

```php
Route::middleware(ThrottleRequests::with(limiter: 'api'))
    ->get('/profile', [ProfileController::class, 'show']);
```

> **Note**  
> L'ordre de priorité de résolution de la configuration dans `ThrottleRequests` est le suivant :  
> 1. L'attribut de route `throttler` (`$request->getAttribute('throttler')`) s'il désigne un limiteur nommé ;  
> 2. Le limiteur nommé indiqué via le paramètre `limiter` ;  
> 3. Les paramètres directs du middleware (`maxAttempts`, `decayMinutes`, etc.).

<a name="options-de-throttlerequests-with"></a>
### Options de `ThrottleRequests::with()`

<div class="overflow-auto">

| Paramètre | Type | Défaut | Description |
| --- | --- | --- | --- |
| `maxAttempts` | `int` | `60` | Nombre maximal de requêtes (ou de jetons) autorisé dans la fenêtre. |
| `decayMinutes` | `int` | `1` | Durée de la fenêtre en minutes. |
| `prefix` | `string` | `''` | Préfixe ajouté à la clé de cache (`throttle:[prefix:]hash`) pour isoler des groupes de limites. |
| `userBased` | `bool` | `false` | Force l'utilisation de l'identifiant utilisateur (`auth()->id()`) avec repli sur l'IP. |
| `blockDuration` | `int` | `0` | Durée de blocage temporaire en minutes après dépassement (`0` = désactivé). |
| `strategy` | `string` | `'token_bucket'` | Stratégie à utiliser : `'token_bucket'`, `'sliding_window'` ou `'fixed_window'`. |
| `identifier` | `string` | `'ip'` | Type d'identification du client : `'ip'`, `'user'`, `'api_key'`, `'route'` ou `'combined'`. |
| `cost` | `int\|string` | `1` | Coût en jetons d'une requête, ou `'auto'` selon la méthode HTTP (`GET`/`HEAD`/`OPTIONS` = `1`, `POST`/`PUT`/`PATCH` = `2`, `DELETE` = `3`). |
| `limiter` | `?string` | `null` | Nom d'un limiteur enregistré via `Throttler::for()`. |

</div>

<a name="identification-des-clients"></a>
### Modes d'identification des clients

`ThrottleRequests` reconnaît cinq modes d'identification intégrés :

- **`ip`** *(défaut)* : utilise l'adresse IP du client (`ip:<adresse>`).
- **`user`** : utilise l'ID de l'utilisateur authentifié (`user:<id>`), avec repli automatique sur l'IP si le visiteur n'est pas connecté.
- **`api_key`** : recherche l'en-tête `X-API-Key`, puis le jeton `Bearer`, et enfin l'adresse IP (hachés avec `xxh3`).
- **`route`** : combine le chemin de la route et l'adresse IP (`route:<hash>`).
- **`combined`** : combine l'ID utilisateur (si connecté), l'adresse IP et le chemin de la route (`combined:<hash>`).

> **Note**  
> Par défaut, les adresses IP locales `127.0.0.1` et `::1` sont ignorées par le middleware (`shouldSkip()`).

<a name="personnalisation-programmatique-du-middleware"></a>
### Callbacks et personnalisation sur l'instance

Si vous instanciez ou configurez le middleware programmatiquement, vous disposez des méthodes fluides suivantes :

```php
$middleware
    ->withIdentifier(fn (Request $request) => 'tenant:' . $request->header('X-Tenant-ID'))
    ->withCost(fn (Request $request) => str_starts_with($request->path(), '/api/export') ? 5 : 1)
    ->skipWhen(fn (Request $request) => $request->header('X-Internal-Secret') === config('app.internal_secret'))
    ->onBlocked(function (string $blockKey, int $durationMinutes) {
        logger()->warning('Client bloqué par le rate limiter', [
            'key'      => $blockKey,
            'duration' => $durationMinutes,
        ]);
    })
    ->setErrorMessages([
        'too_many_requests' => 'Trop de requêtes. Merci de patienter quelques instants.',
        'blocked'           => 'Votre accès est temporairement bloqué suite à un trop grand nombre de requêtes.',
    ]);
```

<a name="en-tetes-http-et-reponses-429"></a>
## En-têtes HTTP et gestion des réponses `429`

À chaque requête autorisée, `ThrottleRequests` ajoute les en-têtes standards issus de `RateLimitResult::toHeaders()` :

- **`X-RateLimit-Limit`** : le quota maximal configuré pour la fenêtre.
- **`X-RateLimit-Remaining`** : le nombre de requêtes (ou jetons) restants après cette requête.
- **`X-RateLimit-Reset`** : le timestamp Unix indiquant la réinitialisation du compteur (ou le moment où le seau sera à nouveau plein).

Lorsque la limite est dépassée, le middleware lève une `BlitzPHP\Exceptions\RateLimitExceededException` (code HTTP `429`) et la convertit en réponse HTTP `429` :

- **`Retry-After`** : nombre de secondes à patienter avant de pouvoir effectuer une nouvelle requête.
- **`X-RateLimit-Exceeded`** : `'true'` lors d'un simple dépassement.
- **`X-RateLimit-Limit`**, **`X-RateLimit-Remaining`**, **`X-RateLimit-Reset`** : rappel des compteurs actuels.
- Si `blockDuration > 0`, un blocage temporaire est activé et la réponse inclut également **`X-RateLimit-Blocked: true`** et **`X-RateLimit-Block-Reset`** (timestamp Unix de fin de blocage).

Le format du corps de la réponse `429` s'adapte à l'en-tête `Accept` :

- Si `Accept` contient `application/json`, une réponse JSON est renvoyée (`Content-Type: application/json`) :

```json
{
    "error": true,
    "message": "Too Many Requests."
}
```

- Sinon, le message est renvoyé en texte brut (`Content-Type: text/plain`).

<a name="utilisation-directe-du-throttler"></a>
## Utilisation directe du service `Throttler`

Vous pouvez interagir directement avec `BlitzPHP\RateLimiter\Throttler` via `service('throttler')` (ou par injection de dépendances sur `BlitzPHP\Contracts\RateLimiter\RateLimiterInterface`), par exemple pour limiter des actions sensibles dans un contrôleur, un job ou une commande CLI.

<a name="configuration-du-service"></a>
### Configuration du service

Le service `throttler` lit par défaut `config('security.throttler', [])`. Vous pouvez aussi lui passer des options lors de l'appel (ex. choisir une stratégie ou un gestionnaire de cache dédié) :

```php
// Instance partagée avec configuration par défaut (stratégie token_bucket sur le cache applicatif)
$throttler = service('throttler');

// Instance non partagée avec stratégie et préfixe personnalisés
$throttler = service('throttler', [
    'strategy' => 'sliding_window',
    'prefix'   => 'auth:',
], shared: false);
```

Pour changer temporairement de stratégie sans modifier l'instance partagée, utilisez `withStrategy()` (qui retourne un clone configuré avec la stratégie demandée) :

```php
$fixedThrottler = service('throttler')->withStrategy('fixed_window');
```

<a name="limiter-une-action-avec-attempt"></a>
### Exécuter une action sous quota (`attempt`)

La méthode `attempt()` vérifie le quota, exécute le callback s'il reste des tentatives disponibles, puis incrémente le compteur. Si le quota est dépassé, le callback n'est pas exécuté et `attempt()` retourne `false` :

```php
$key = 'send-otp:' . $user->id;

$sent = service('throttler')->attempt(
    key: $key,
    maxAttempts: 3,
    callback: function () use ($user) {
        // Envoi du code OTP par SMS...
        return true;
    },
    decaySeconds: 300,
);

if ($sent === false) {
    $seconds = service('throttler')->availableIn($key);

    return $this->response->withStatus(429)->json([
        'message' => "Veuillez patienter {$seconds} secondes avant de demander un nouveau code.",
    ]);
}
```

<a name="controle-manuel-des-compteurs"></a>
### Contrôle manuel des compteurs

`Throttler` fournit un ensemble complet de méthodes pour inspecter et manipuler manuellement les compteurs :

```php
$throttler = service('throttler');
$key       = 'login:' . $this->request->clientIp();

// Vérifier si la limite (5 tentatives / 15 min) est déjà atteinte sans consommer de jeton
if ($throttler->tooManyAttempts($key, maxAttempts: 5, decaySeconds: 900)) {
    $seconds = $throttler->availableIn($key);

    throw new \BlitzPHP\Exceptions\RateLimitExceededException(
        retryAfter: $seconds,
        message: "Trop de tentatives. Réessayez dans {$seconds} secondes."
    );
}

// Vérifier les identifiants...
if (! $auth->attempt($credentials)) {
    // Enregistrer une tentative échouée (ou hitIf() selon une condition)
    $throttler->hit($key, decaySeconds: 900);

    return redirect()->back()->withError('Identifiants invalides.');
}

// Réinitialiser le compteur après une connexion réussie
$throttler->clear($key); // Alias de reset() / resetAttempts()
```

Autres méthodes utiles disponibles sur `Throttler` :

- **`increment(string $key, int $decaySeconds = 60, int $amount = 1): int`** : consomme `$amount` jetons (dont `hit()` est un raccourci pour `amount = 1`).
- **`decrement(string $key, int $decaySeconds = 60, int $amount = 1): int`** : restitue `$amount` jetons.
- **`hitIf(string $key, callable $condition, int $decaySeconds = 60): bool`** : n'incrémente que si `$condition()` retourne `true`.
- **`attempts(string $key): int`** / **`hasAttempts(string $key): bool`** : consulte le nombre de tentatives déjà enregistrées.
- **`remaining(string $key, int $maxAttempts): int`** *(alias `retriesLeft()`)* : retourne le nombre de tentatives restantes.
- **`availableIn(string $key): int`** : retourne le nombre de secondes avant qu'une nouvelle tentative redevienne possible.
- **`info(string $key, int $maxAttempts): array`** : retourne un tableau récapitulatif `['attempts', 'remaining', 'limit', 'available_in', 'is_limited']`.

```php
$stats = service('throttler')->info('api:user:42', maxAttempts: 100);
/*
[
    'attempts'     => 12,
    'remaining'    => 88,
    'limit'        => 100,
    'available_in' => 0,
    'is_limited'   => false,
]
*/
```

<a name="lever-manuellement-une-ratelimitexceededexception"></a>
### Lever manuellement `RateLimitExceededException`

Si vous gérez la limitation manuellement dans un contrôleur ou un service, vous pouvez lever `BlitzPHP\Exceptions\RateLimitExceededException`. Cette exception étend `HttpException` avec le code HTTP `429` et ajoute automatiquement l'en-tête `Retry-After` :

```php
use BlitzPHP\Exceptions\RateLimitExceededException;

throw new RateLimitExceededException(
    retryAfter: 60,
    headers: [
        'X-RateLimit-Limit'     => '10',
        'X-RateLimit-Remaining' => '0',
    ],
    message: 'Quota dépassé. Veuillez réessayer dans une minute.'
);
```
