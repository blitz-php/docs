---
title: Authentification JWT
---

<a name="introduction"></a>
## Introduction

L'authentificateur **JWT (JSON Web Token)** de BlitzPHP Schild offre une authentification entièrement sans état (*stateless*) basée sur des jetons signés (JWS). Contrairement aux Access Tokens qui nécessitent un enregistrement dans la table `auth_identities`, un JWT est auto-porteur : il contient l'identifiant du sujet (`sub`), sa date d'émission (`iat`), son expiration (`exp`) ainsi que d'éventuels *claims* personnalisés, le tout vérifié cryptographiquement à chaque requête.

<a name="prerequis-et-installation"></a>
## Prérequis et installation

L'authentification JWT s'appuie sur la bibliothèque `firebase/php-jwt` et, pour les algorithmes asymétriques (RSA/ECDSA), sur l'extension PHP `ext-openssl`.

Installez la dépendance requise via Composer :

```shell
composer require firebase/php-jwt
```

Activez ensuite l'authentificateur `jwt` dans `app/Config/auth.php` :

```php
// app/Config/auth.php
return [
    // Optionnel : définir 'jwt' comme authentificateur par défaut pour une API 100 % JWT
    'default_authenticator' => 'jwt',

    'authenticators' => [
        'tokens'  => \BlitzPHP\Schild\Authentication\Authenticators\AccessTokens::class,
        'session' => \BlitzPHP\Schild\Authentication\Authenticators\Session::class,
        'hmac'    => \BlitzPHP\Schild\Authentication\Authenticators\HmacSha256::class,
        'jwt'     => \BlitzPHP\Schild\Authentication\Authenticators\JWT::class,
    ],

    'authentication_chain' => [
        'session',
        'tokens',
        'hmac',
        'jwt',
    ],
];
```

> **Note**  
> Lors de l'installation initiale avec `php klinge schild:setup`, choisir le profil `api-jwt`, `api-full`, `web + api-jwt` ou `web + api-full` publie automatiquement `app/Config/auth-jwt.php`, active `jwt` dans `app/Config/auth.php` et peut générer une clé secrète aléatoire.

<a name="configuration-de-auth-jwt-php"></a>
## Configuration (`app/Config/auth-jwt.php`)

La configuration JWT est centralisée dans `app/Config/auth-jwt.php` :

<div class="overflow-auto">

| Clé | Défaut | Description |
|-----|--------|-------------|
| `authenticator_header` | `'Authorization'` | Nom de l'en-tête HTTP contenant le JWT. |
| `default_claims` | `['iss' => config('app.name', '<Émetteur du JWT>')]` | Claims automatiquement ajoutés à la charge utile de chaque JWT généré. |
| `keys` | `['default' => [...]]` | Groupes de clés (*keysets*) symétriques ou asymétriques utilisés pour signer et vérifier les JWT. |
| `time_to_live` | `HOUR` (`3600`) | Durée de validité par défaut d'un jeton en secondes. |
| `record_login_attempt` | `RECORD_LOGIN_ATTEMPT_FAILURE` | Niveau de journalisation dans `auth_token_logins` (`RECORD_LOGIN_ATTEMPT_NONE`, `RECORD_LOGIN_ATTEMPT_FAILURE`, `RECORD_LOGIN_ATTEMPT_ALL`). |

</div>

<a name="cles-symetriques-et-asymetriques"></a>
### Clés symétriques et asymétriques

Dans le tableau `keys`, chaque entrée correspond à un nom de groupe de clés (*keyset*, par défaut `'default'`). **La première clé du groupe est utilisée pour signer les nouveaux jetons**, tandis que toutes les clés du groupe sont acceptées pour la vérification lors du décodage (en s'appuyant sur le `kid`).

<a name="cle-symetrique"></a>
#### 1. Clé symétrique (`HS256`, `HS384`, `HS512`)

Générez un secret aléatoire d'au moins 256 bits (32 octets) pour `HS256`, 384 bits pour `HS384` ou 512 bits pour `HS512` :

```shell
php -r "echo base64_encode(random_bytes(32)) . PHP_EOL;"
```

```php
// app/Config/auth-jwt.php
'keys' => [
    'default' => [
        [
            'kid'    => 'key-2026-01', // Facultatif s'il n'y a qu'une seule clé
            'alg'    => 'HS256',
            'secret' => env('auth.jwt_secret'),
        ],
    ],
],
```

<a name="cle-asymetrique"></a>
#### 2. Clé asymétrique (`RS256`, `RS384`, `RS512`, `ES256`, etc.)

Si d'autres microservices doivent vérifier le JWT à l'aide de la clé publique sans connaître la clé privée de signature, utilisez une paire de clés RSA/ECDSA :

```php
// app/Config/auth-jwt.php
'keys' => [
    'default' => [
        [
            'kid'        => 'rsa-2026-01',
            'alg'        => 'RS256',
            'public'     => file_get_contents(storage_path('keys/jwt-public.pem')),
            'private'    => file_get_contents(storage_path('keys/jwt-private.pem')),
            'passphrase' => env('auth.jwt_passphrase', ''),
        ],
    ],
],
```

<a name="rotation-des-cles-avec-kid"></a>
### Rotation des clés avec `kid`

Pour effectuer une rotation de clé sans invalider brutalement les jetons encore valides :
1. Ajoutez la nouvelle clé **en première position** du groupe `keys['default']` avec un nouveau `'kid'` (ex. `'key-2026-02'`).
2. Conservez l'ancienne clé en deuxième position avec son `'kid'` d'origine (`'key-2026-01'`).
3. Les nouveaux JWT seront signés avec la nouvelle clé, tandis que `FirebaseAdapter` utilisera le `kid` présent dans l'en-tête du jeton pour retrouver la clé correspondante lors du décodage.
4. Une fois `time_to_live` écoulé, retirez l'ancienne clé.

<a name="jwtmanager-et-firebaseadapter"></a>
## JwtManager et FirebaseAdapter

La génération et la vérification des jetons sont assurées par le service `jwtManager` (`BlitzPHP\Schild\Authentication\Jwt\JwtManager`), qui délègue les opérations cryptographiques à `BlitzPHP\Schild\Authentication\Jwt\FirebaseAdapter` (implémentant `BlitzPHP\Schild\Authentication\Jwt\JwtAdapterInterface`).

```php
$jwtManager = service('jwtManager');
```

<a name="methodes-de-jwtmanager"></a>
### Méthodes de `JwtManager`

<div class="overflow-auto">

| Méthode | Description |
|---------|-------------|
| `generateToken(User $user, array $claims = [], ?int $ttl = null, $keyset = 'default', ?array $headers = null): string` | Génère un JWT signé pour `$user` en définissant automatiquement `'sub' => (string) $user->id`. |
| `issue(array $claims, ?int $ttl = null, $keyset = 'default', ?array $headers = null): string` | Émet un JWT signé à partir d'un tableau de claims libres, fusionne `default_claims` et calcule `iat` et `exp`. |
| `parse(string $encodedToken, $keyset = 'default'): stdClass` | Décode, vérifie la signature et les dates (`exp`, `nbf`, `iat`), et retourne la charge utile (`stdClass`). |

</div>

Exemple d'utilisation directe de `JwtManager` :

```php
$jwtManager = service('jwtManager');

// Générer un JWT pour un utilisateur avec des claims personnalisés et un TTL de 2 heures
$token = $jwtManager->generateToken(
    user: $user,
    claims: [
        'username' => $user->username,
        'groups'   => $user->getGroups(),
    ],
    ttl: 2 * HOUR,
);

// Décoder et vérifier un JWT manuellement
try {
    $payload = $jwtManager->parse($token);
    $userId  = $payload->sub;
} catch (\BlitzPHP\Schild\Exceptions\InvalidTokenException $e) {
    // Jeton expiré, pas encore valide (nbf/iat) ou signature invalide
}
```

> **Note**  
> `FirebaseAdapter::decode()` convertit les erreurs de `firebase/php-jwt` en exceptions Schild explicites : `InvalidTokenException::expiredToken()`, `InvalidTokenException::beforeValidToken()`, `InvalidTokenException::invalidToken()`, ou `InvalidArgumentException` si le `keyset` est mal configuré.

<a name="authentificateur-jwt-et-middleware-jwtauth"></a>
## Authentificateur `JWT` et middleware `JWTAuth`

<a name="le-middleware-jwtauth"></a>
### Le middleware `JWTAuth`

Le middleware `BlitzPHP\Schild\Middlewares\JWTAuth` est enregistré sous l'alias `'jwt'` (et utilisable via `'auth:jwt'` si `AuthMiddleware` est utilisé).

À chaque requête sur une route protégée :
1. Il extrait le jeton depuis l'en-tête `auth-jwt.authenticator_header` (`Authorization` par défaut, avec ou sans préfixe `Bearer `) via `JWT::getTokenFromRequest()`.
2. Il exécute `$authenticator->attempt(['token' => $token])`, qui :
   - Décode le JWT via `JwtManager::parse()`.
   - Vérifie la présence du claim `sub` et recherche l'utilisateur via `UserModel::findById($userId)`.
   - Vérifie que l'utilisateur n'est pas banni (`$user->isBanned()`).
   - Journalise la tentative dans `auth_token_logins` selon `auth-jwt.record_login_attempt`.
3. En cas d'échec, le middleware retourne immédiatement une réponse JSON `['error' => $result->reason()]` avec le code statut `StatusCode::INVALID_TOKEN` (`498`).
4. En cas de succès, si `auth.record_active_date` vaut `true`, il met à jour `last_active` sur l'utilisateur.

Application sur vos routes dans `app/Config/routes.php` :

```php
$routes->group('api', ['namespace' => 'App\Controllers\Api'], function ($routes) {
    // Endpoint public de connexion pour obtenir un JWT
    $routes->post('auth/login', 'JwtAuthController::login', ['middleware' => 'auth-rates']);

    // Routes protégées par JWT
    $routes->group('', ['middleware' => 'jwt'], function ($routes) {
        $routes->get('profile', 'ProfileController::show');
        $routes->get('dashboard', 'DashboardController::index');
    });
});
```

<a name="en-tete-authorization-bearer"></a>
### Envoi du JWT par le client

Le client transmet le JWT obtenu dans l'en-tête HTTP `Authorization` :

```http
GET /api/profile HTTP/1.1
Host: api.exemple.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

<a name="gestion-des-claims-personnalises"></a>
## Gestion des claims personnalisés et exemple complet

<a name="endpoint-de-connexion-jwt"></a>
### Endpoint de connexion délivrant un JWT

Voici un exemple complet de contrôleur API délivrant un JWT enrichi de claims personnalisés :

```php
<?php

namespace App\Controllers\Api;

use BlitzPHP\Controllers\RestController;
use BlitzPHP\Schild\Validation\ValidationRules;
use BlitzPHP\Validation\Validator;

class JwtAuthController extends RestController
{
    public function login()
    {
        ['rules' => $rules, 'alias' => $alias, 'messages' => $messages] = ValidationRules::login();

        $validation = Validator::make($this->request->post(), $rules)
            ->alias($alias)
            ->messages($messages);

        if ($validation->fails()) {
            return $this->respondValidationErrors($validation->errors()->toArray());
        }

        $credentials             = array_filter($this->request->only(parametre('auth.valid_fields')));
        $credentials['password'] = $this->request->post('password');

        // Vérifie les identifiants sans ouvrir de session PHP
        $result = auth('session')->check($credentials);

        if (! $result->isOK()) {
            return $this->respondUnauthorized($result->reason());
        }

        $user = $result->extraInfo();

        if ($user->isBanned()) {
            return $this->respondForbidden($user->getBanMessage() ?? lang('Auth.bannedUser'));
        }

        if ($user->isNotActivated()) {
            return $this->respondForbidden(lang('Auth.activationBlocked'));
        }

        $ttl = (int) config('auth-jwt.time_to_live', HOUR);

        $jwt = service('jwtManager')->generateToken(
            user: $user,
            claims: [
                'username' => $user->username,
                'groups'   => $user->getGroups(),
                'tenant'   => 'default',
            ],
            ttl: $ttl,
        );

        return $this->respondSuccess([
            'access_token' => $jwt,
            'token_type'   => 'Bearer',
            'expires_in'   => $ttl,
        ]);
    }
}
```

<a name="lire-les-claims-personnalises-dans-un-controleur"></a>
### Lire les claims personnalisés dans un contrôleur protégé

Après le passage du middleware `JWTAuth`, l'authentificateur `jwt` conserve la charge utile décodée, accessible via `getPayload()` :

```php
<?php

namespace App\Controllers\Api;

use BlitzPHP\Controllers\RestController;
use BlitzPHP\Schild\Authentication\Authenticators\JWT;

class ProfileController extends RestController
{
    public function show()
    {
        /** @var JWT $authenticator */
        $authenticator = auth('jwt')->getAuthenticator();

        $user    = $authenticator->getUser(); // ou auth('jwt')->user()
        $payload = $authenticator->getPayload();

        return $this->respondSuccess([
            'id'       => $user->id,
            'email'    => $user->email,
            'username' => $payload->username ?? $user->username,
            'groups'   => $payload->groups ?? [],
            'tenant'   => $payload->tenant ?? null,
            'issued'   => $payload->iat ?? null,
            'expires'  => $payload->exp ?? null,
        ]);
    }
}
```

<a name="utiliser-plusieurs-keysets"></a>
### Utiliser plusieurs groupes de clés (*keysets*)

Si vous devez isoler les clés entre plusieurs contextes (par exemple `'default'` pour l'API mobile et `'partners'` pour des intégrations externes), définissez plusieurs clés dans `app/Config/auth-jwt.php` et sélectionnez le *keyset* via `$jwtManager->generateToken(..., keyset: 'partners')` et `$authenticator->setKeyset('partners')`.

<a name="bonnes-pratiques-jwt"></a>
### Bonnes pratiques

- **Ne placez jamais de secrets dans les claims** : le payload d'un JWS est simplement encodé en Base64Url et peut être lu par n'importe qui. Ne stockez ni mot de passe, ni donnée confidentielle non chiffrée dans les claims.
- **Privilégiez un `time_to_live` court** : un JWT est valide jusqu'à son timestamp `exp`. Utilisez une durée de vie limitée (15 à 60 minutes) plutôt que des jetons valables plusieurs mois.
- **Note sur la révocation** : comme le JWT est sans état, il ne peut pas être « révoqué » individuellement en base par défaut. Toutefois, `JWT::check()` interroge toujours `UserModel::findById($userId)` et `JWT::attempt()` vérifie `$user->isBanned()`, ce qui bloque immédiatement tout utilisateur supprimé ou banni.
