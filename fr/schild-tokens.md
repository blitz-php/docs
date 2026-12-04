---
title: Protection d’une API avec des tokens
---

<a name="introduction"></a>
## Introduction

BlitzPHP Schild intègre deux systèmes d'authentification sans état (*stateless*) reposant sur des jetons enregistrés dans la table `auth_identities` :

1. **Les Access Tokens (Bearer)** : des jetons aléatoires à envoyer dans l'en-tête HTTP `Authorization: Bearer <token>`, hachés en SHA-256 côté base de données et dotés de scopes (permissions fines) et d'une durée de validité configurable.
2. **Les jetons HMAC-SHA256** : une authentification cryptographique destinée aux communications serveur-à-serveur ou aux API critiques, dans laquelle le client signe le corps de chaque requête avec une clé secrète partagée (`Authorization: HMAC-SHA256 <key>:<signature>`).

<a name="preparation-et-configuration"></a>
## Préparation et configuration

<a name="activer-les-traits-sur-l-entite-user"></a>
### Activer les traits sur l'entité User

L'entité de base `BlitzPHP\Schild\Entities\User` n'inclut pas par défaut les traits de gestion des jetons d'accès et HMAC. Pour permettre à vos utilisateurs de générer, vérifier et révoquer des jetons, créez une entité et un modèle personnalisés (voir [Personnalisation](/docs/{version}/schild-personnalisation)) :

```shell
php klinge schild:model --with-entity
```

Ajoutez ensuite les traits `HasAccessTokens` et/ou `HasHmacTokens` dans `app/Entities/User.php` :

```php
<?php

declare(strict_types=1);

namespace App\Entities;

use BlitzPHP\Schild\Authentication\Traits\HasAccessTokens;
use BlitzPHP\Schild\Authentication\Traits\HasHmacTokens;
use BlitzPHP\Schild\Entities\User as ShieldUser;

class User extends ShieldUser
{
    use HasAccessTokens;
    use HasHmacTokens;
}
```

Assurez-vous également que votre modèle est déclaré dans `app/Config/auth.php` :

```php
// app/Config/auth.php
return [
    'user_provider' => \App\Models\UserModel::class,

    'authenticators' => [
        'tokens'  => \BlitzPHP\Schild\Authentication\Authenticators\AccessTokens::class,
        'session' => \BlitzPHP\Schild\Authentication\Authenticators\Session::class,
        'hmac'    => \BlitzPHP\Schild\Authentication\Authenticators\HmacSha256::class,
    ],
];
```

<a name="configuration-de-auth-token-php"></a>
### Configuration de `app/Config/auth-token.php`

Si vous n'avez pas encore publié les fichiers de configuration de Schild, exécutez `php klinge schild:setup` en sélectionnant `api-token` ou `api-full`. Le fichier `app/Config/auth-token.php` regroupe les paramètres des Access Tokens et de l'authentification HMAC :

<div class="overflow-auto">

| Clé | Défaut | Description |
|-----|--------|-------------|
| `record_login_attempt` | `RECORD_LOGIN_ATTEMPT_FAILURE` | Niveau de journalisation dans `auth_token_logins` (`RECORD_LOGIN_ATTEMPT_NONE`, `RECORD_LOGIN_ATTEMPT_FAILURE`, `RECORD_LOGIN_ATTEMPT_ALL`). |
| `authenticator_header.tokens` | `'Authorization'` | En-tête HTTP lu par `AccessTokens` et `TokenAuth`. |
| `authenticator_header.hmac` | `'Authorization'` | En-tête HTTP lu par `HmacSha256` et `HmacAuth`. |
| `unused_token_lifetime` | `YEAR` | Durée (en secondes) au-delà de laquelle un jeton inutilisé est considéré expiré. |
| `secret2_storage_limit` | `255` | Taille maximale autorisée pour le champ `secret2` contenant la clé HMAC chiffrée. |
| `hmac_secret_key_byte_size` | `32` | Taille en octets de la clé secrète HMAC générée avant encodage Base64. |
| `hmac_encryption_keys` | `['k1' => ['key' => '']]` | Tableau des clés de chiffrement HMAC (noms alphanumériques `[a-zA-Z0-9_]` de 8 caractères max). |
| `hmac_encryption_current_key` | `'k1'` | Identifiant de la clé active dans `hmac_encryption_keys` pour les nouveaux chiffrements. |
| `hmac_encryption_default_driver` | `'OpenSSL'` | Pilote de chiffrement par défaut (`'OpenSSL'` ou `'Sodium'`). |
| `hmac_encryption_default_digest` | `'SHA512'` | Algorithme de hachage par défaut (`'SHA512'` ou `'SHA256'`). |

</div>

<a name="protection-par-access-tokens"></a>
## Protection par Access Tokens (Bearer)

<a name="generer-un-access-token"></a>
### Générer un Access Token

Le trait `BlitzPHP\Schild\Authentication\Traits\HasAccessTokens` permet de générer un jeton personnel via `generateAccessToken()` :

```php
use BlitzPHP\Utilities\DateTime\Date;

$user = auth()->user(); // ou $userProvider->findById($id)

// Jeton avec accès complet ('*') et sans date d'expiration
$token = $user->generateAccessToken('api-integration');

// Jeton avec scopes restreints et expiration à 30 jours
$token = $user->generateAccessToken(
    name: 'application-partenaire',
    scopes: ['users.read', 'orders.create'],
    expiresAt: Date::now()->addDays(30),
);

// Récupérer le jeton en clair (disponible uniquement à la création !)
$rawToken = $token->raw_token;
```

> **Attention**  
> Schild génère une chaîne aléatoire de 64 caractères pour `$rawToken`, mais ne stocke en base de données (`auth_identities.secret`) que son empreinte `hash('sha256', $rawToken)`. La propriété `$token->raw_token` n'est disponible qu'au moment de la génération : transmettez-la au client immédiatement et ne la conservez jamais en clair côté serveur.

<a name="l-entite-accesstoken"></a>
### L'entité AccessToken

`generateAccessToken()` (tout comme `generateHmacToken()`) retourne une instance de `BlitzPHP\Schild\Entities\AccessToken`. Cette entité dispose des propriétés et méthodes suivantes :
- `id`, `user_id`, `name`, `secret`, `expires` (`Date|null`), `last_used_at` (`Date|null`), `extra` / `scopes` (`array`).
- `$token->user(): ?User` : retourne l'utilisateur propriétaire du jeton.
- `$token->can(string $scope): bool` : retourne `true` si `scopes` contient `'*'` ou `$scope`.
- `$token->cant(string $scope): bool` : inverse de `can()`.

<a name="methodes-de-gestion-du-trait-hasaccesstokens"></a>
### Méthodes de gestion des Access Tokens

<div class="overflow-auto">

| Méthode sur `$user` | Description |
|---------------------|-------------|
| `generateAccessToken(string $name, array $scopes = ['*'], ?Date $expiresAt = null): AccessToken` | Génère un nouveau jeton et expose `$token->raw_token`. |
| `accessTokens(): array` | Retourne tous les `AccessToken` de l'utilisateur. |
| `getAccessToken(?string $rawToken): ?AccessToken` | Retrouve un jeton de l'utilisateur à partir du jeton brut. |
| `getAccessTokenById(int $id): ?AccessToken` | Retrouve un jeton par son ID s'il appartient à l'utilisateur. |
| `currentAccessToken(): ?AccessToken` | Retourne le jeton utilisé pour la requête courante. |
| `setAccessToken(?AccessToken $accessToken): self` | Définit le jeton actif sur l'entité utilisateur. |
| `tokenCan(string $scope): bool` | Vérifie si le jeton courant accorde le scope demandé. |
| `tokenCant(string $scope): bool` | Vérifie si le jeton courant n'accorde pas le scope demandé. |
| `revokeAccessToken(string $rawToken): void` | Révoque le jeton correspondant au jeton brut donné. |
| `revokeAccessTokenBySecret(string $secretToken): void` | Révoque un jeton à partir de son hash stocké en base (`$token->secret`). |
| `revokeAllAccessTokens(): void` | Révoque tous les Access Tokens de l'utilisateur. |
| `isAccessTokenExpired(AccessToken $accessToken): bool` | Vérifie si la date d'expiration du jeton est dépassée. |
| `updateAccessTokenExpiration(int $id, Date $expiresAt): bool` | Met à jour la date d'expiration d'un jeton par son ID. |
| `removeAccessTokenExpiration(int $id): bool` | Supprime la date d'expiration d'un jeton par son ID. |
| `canAccessTokenExpire(AccessToken $accessToken): bool` | Indique si le jeton possède une date d'expiration définie. |

</div>

<a name="le-middleware-tokenauth"></a>
### Le middleware `TokenAuth` et vérification des scopes

Le middleware `BlitzPHP\Schild\Middlewares\TokenAuth` (enregistré sous l'alias `'tokens'` ou via `'auth:tokens'`) protège vos routes API :

1. Il lit le jeton dans l'en-tête configuré par `auth-token.authenticator_header.tokens` (`Authorization` par défaut, au format `Bearer <raw_token>`).
2. Il appelle `auth('tokens')->getAuthenticator()->attempt(['token' => ...])`, qui valide le hash SHA-256, vérifie l'expiration (`expires`) et la durée d'inactivité (`unused_token_lifetime`), met à jour `last_used_at` et rejette les comptes bannis.
3. Si un argument de scope est passé au middleware (par exemple `'tokens:orders.create'`), il vérifie `$user->tokenCant($scope)`. En cas d'échec, il renvoie `401 Unauthorized` (`['message' => lang('Auth.badToken')]`).
4. Si `auth.record_active_date` vaut `true`, il met à jour `last_active` sur l'utilisateur.
5. Si le compte n'est pas activé (`! $user->isActivated()`), il renvoie `403 Forbidden` (`['message' => lang('Auth.activationBlocked')]`).

Exemple de configuration dans `app/Config/routes.php` :

```php
$routes->group('api', ['namespace' => 'App\Controllers\Api', 'middleware' => 'tokens'], function ($routes) {
    $routes->get('profile', 'ProfileController::show');

    // Vérification d'un scope spécifique directement dans le middleware
    $routes->get('orders', 'OrdersController::index', ['middleware' => 'tokens:orders.read']);
    $routes->post('orders', 'OrdersController::store', ['middleware' => 'tokens:orders.create']);
});
```

Vous pouvez aussi vérifier les scopes manuellement à l'intérieur d'un contrôleur :

```php
public function destroy(int $id)
{
    $user = auth('tokens')->user();

    if ($user->tokenCant('orders.delete')) {
        return $this->respondForbidden('Ce jeton ne dispose pas du scope orders.delete.');
    }

    // ...
}
```

<a name="utilisation-directe-de-l-authentificateur-accesstokens"></a>
### Utilisation directe de l'authentificateur `AccessTokens`

Vous pouvez interagir directement avec `BlitzPHP\Schild\Authentication\Authenticators\AccessTokens` via `auth('tokens')` :

```php
$authenticator = auth('tokens')->getAuthenticator();

// Extraire le jeton Bearer depuis l'en-tête Authorization
$bearer = $authenticator->getBearerToken();

// Vérifier un jeton manuellement sans connecter l'utilisateur
$result = $authenticator->check(['token' => $rawToken]);
if ($result->isOK()) {
    $user = $result->extraInfo();
}
```

<a name="protection-par-hmac-sha256"></a>
## Protection par HMAC-SHA256

L'authentification HMAC-SHA256 garantit à la fois l'identité du client et l'intégrité du corps de la requête HTTP : même si une requête est interceptée, son contenu ne peut pas être altéré sans invalider la signature.

<a name="configurer-les-cles-de-chiffrement-hmac"></a>
### Configurer les clés de chiffrement HMAC

Les clés secrètes HMAC des utilisateurs sont stockées chiffrées dans `auth_identities.secret2` par `BlitzPHP\Schild\Authentication\HMAC\HmacEncrypter`. Avant de générer des jetons HMAC, renseignez au moins une clé de chiffrement dans `app/Config/auth-token.php` (ou via une variable d'environnement) :

```php
// app/Config/auth-token.php
return [
    'hmac_secret_key_byte_size' => 32,

    'hmac_encryption_keys' => [
        'k1' => [
            'key' => env('auth.hmac_encryption_key_k1', 'votre-cle-secrete-de-chiffrement-32-octets'),
            // 'driver' => 'OpenSSL', // optionnel
            // 'digest' => 'SHA512',  // optionnel
        ],
    ],

    'hmac_encryption_current_key'    => 'k1',
    'hmac_encryption_default_driver' => 'OpenSSL',
    'hmac_encryption_default_digest' => 'SHA512',
];
```

> **Attention**  
> Si `hmac_encryption_keys['k1']['key']` est vide, l'instanciation de `HmacEncrypter` ou la génération d'un jeton HMAC échouera lors du chiffrement. Consultez la [documentation sur le chiffrement](/docs/{version}/chiffrement) pour générer une clé sécurisée.

<a name="generer-et-gerer-des-jetons-hmac"></a>
### Générer et gérer des jetons HMAC

Avec le trait `BlitzPHP\Schild\Authentication\Traits\HasHmacTokens` sur votre entité `User` :

```php
use BlitzPHP\Utilities\DateTime\Date;

$token = $user->generateHmacToken(
    name: 'webhook-paiement',
    scopes: ['payments.notify'],
    expiresAt: Date::now()->addYear(),
);

// Clé publique (identifiant de la clé, 32 caractères hexadécimaux)
$publicKey = $token->secret;

// Clé secrète en clair (encodée en base64, disponible uniquement à la création !)
$secretKey = $token->raw_secret_key;
```

Le trait `HasHmacTokens` expose les mêmes capacités que `HasAccessTokens`, adaptées aux jetons HMAC :
- `hmacTokens(): array`, `getHmacToken(?string $key): ?AccessToken`, `getHmacTokenById(int $id): ?AccessToken`
- `revokeHmacToken(string $key): void`, `revokeAllHmacTokens(): void`
- `hmacTokenCan(string $scope): bool`, `hmacTokenCant(string $scope): bool`
- `currentHmacToken(): ?AccessToken`, `setHmacToken(?AccessToken $accessToken): self`
- `isHmacTokenExpired()`, `updateHmacTokenExpiration()`, `removeHmacTokenExpiration()`, `canHmacTokenExpire()`

<a name="proteger-des-routes-avec-hmacauth"></a>
### Protéger des routes avec `HmacAuth`

Utilisez le middleware `BlitzPHP\Schild\Middlewares\HmacAuth` (alias `'hmac'` ou `'auth:hmac'`) dans `app/Config/routes.php` :

```php
$routes->post('api/webhooks/payment', 'WebhookController::payment', [
    'middleware' => 'hmac:payments.notify',
]);
```

Le client doit calculer le condensat HMAC-SHA256 sur le corps brut de la requête et envoyer l'en-tête suivant :

```text
Authorization: HMAC-SHA256 <publicKey>:<signature>
```

Exemple de client PHP signant une requête JSON :

```php
$payload = json_encode(['event' => 'payment.succeeded', 'amount' => 4900], JSON_THROW_ON_ERROR);
$signature = hash_hmac('sha256', $payload, $secretKey);

$response = service('http')
    ->withHeaders([
        'Authorization' => "HMAC-SHA256 {$publicKey}:{$signature}",
        'Content-Type'  => 'application/json',
    ])
    ->post('https://api.exemple.com/api/webhooks/payment', $payload);
```

Côté serveur, `HmacSha256::check()` extrait `$userToken` et `$signature`, déchiffre `secret2` via `HmacEncrypter`, recalcule `hash_hmac('sha256', $credentials['body'], $secretKey)` et vérifie la correspondance stricte ainsi que la durée `unused_token_lifetime`.

<a name="gestion-et-rotation-des-cles-hmac-en-cli"></a>
### Rotation et gestion des clés HMAC avec `php klinge schild:hmac`

`HmacEncrypter` préfixe les valeurs stockées sous la forme `$b6$<nom_cle>$<donnees_chiffrees>`. Lorsqu'une rotation de clé est nécessaire :

1. Ajoutez la nouvelle clé dans `app/Config/auth-token.php` (par exemple `'k2'`) tout en conservant `'k1'` pour permettre le déchiffrement des anciens jetons.
2. Définissez `'hmac_encryption_current_key' => 'k2'`.
3. Exécutez la commande de ré-chiffrement :

```shell
php klinge schild:hmac reencrypt
```

Actions disponibles sur `php klinge schild:hmac <action>` :

<div class="overflow-auto">

| Action | Description |
|--------|-------------|
| `reencrypt` | Déchiffre chaque clé secrète HMAC avec son ancienne clé puis la rechiffre avec `hmac_encryption_current_key`. |
| `encrypt` | Chiffre d'éventuelles clés secrètes HMAC stockées en clair (cas exceptionnel). |
| `decrypt` | Déchiffre toutes les clés secrètes HMAC en base de données. |
| `invalidateAll` | Marque immédiatement tous les jetons HMAC de tous les utilisateurs comme expirés (`expires = now`). |

</div>

<a name="chaine-d-authentification-pour-api-hybrides"></a>
## Chaîne d'authentification pour API hybrides

Si votre application doit accepter plusieurs méthodes d'authentification sur les mêmes routes (par exemple des Access Tokens, des jetons HMAC et/ou des sessions web ou JWT), utilisez le middleware `chain` (`BlitzPHP\Schild\Middlewares\ChainAuth`) et configurez `authentication_chain` dans `app/Config/auth.php` :

```php
// app/Config/auth.php
return [
    'authentication_chain' => [
        'tokens',
        'hmac',
        // 'jwt',
        // 'session',
    ],
];
```

```php
// app/Config/routes.php
$routes->group('api', ['middleware' => 'chain'], function ($routes) {
    $routes->get('resources', 'Api\ResourcesController::index');
});
```

`ChainAuth` teste chaque authentificateur dans l'ordre défini jusqu'à ce que l'un d'entre eux valide la requête, puis configure `auth()->setAuthenticator($alias)` pour que `auth()->user()` retourne l'utilisateur authentifié.
