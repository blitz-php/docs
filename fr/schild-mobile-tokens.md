---
title: Authentification mobile avec tokens
---

<a name="introduction"></a>
## Introduction

Les applications mobiles natives (Android, iOS, Flutter, React Native) ainsi que les clients externes ou certaines SPA ne reposent généralement pas sur les cookies de session PHP ni sur les jetons CSRF. Pour ce type d'architecture sans état (*stateless*), BlitzPHP Schild s'appuie sur les **Access Tokens** (`AccessTokens` authenticator + middleware `TokenAuth`) :

1. L'utilisateur s'authentifie une première fois via un endpoint API avec ses identifiants (`email` ou `username` + `password`) et le nom de son appareil (`device_name`).
2. Le serveur valide les identifiants, génère un jeton personnel unique et renvoie le `raw_token` au format JSON.
3. L'application mobile stocke ce jeton de manière sécurisée et l'envoie dans l'en-tête `Authorization: Bearer <raw_token>` à chaque requête suivante.
4. À la déconnexion, l'application appelle un endpoint qui révoque ce jeton précis sans déconnecter les autres appareils de l'utilisateur.

<a name="configuration-prealable"></a>
## Configuration préalable

<a name="entite-modele-et-configuration"></a>
### Entité, modèle et configuration

Assurez-vous que votre entité utilisateur inclut le trait `HasAccessTokens` (voir [Protection d'une API avec des tokens](/docs/{version}/schild-tokens#activer-les-traits-sur-l-entite-user)) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Schild\Authentication\Traits\HasAccessTokens;
use BlitzPHP\Schild\Entities\User as ShieldUser;

class User extends ShieldUser
{
    use HasAccessTokens;
}
```

Vérifiez dans `app/Config/auth.php` que votre `user_provider` pointe vers `\App\Models\UserModel::class` et que `'tokens'` est activé dans `authenticators`. Dans `app/Config/auth-token.php`, ajustez la durée d'inactivité et le niveau de journalisation :

```php
// app/Config/auth-token.php
return [
    'record_login_attempt' => RECORD_LOGIN_ATTEMPT_ALL,
    'authenticator_header' => [
        'tokens' => 'Authorization',
        'hmac'   => 'Authorization',
    ],
    'unused_token_lifetime' => 30 * DAY,
];
```

> **Note**  
> Si votre API est consommée par une application web (SPA Vue, React, Angular) hébergée sur un autre domaine, pensez à configurer la [politique CORS](/docs/{version}/cors) afin d'autoriser l'en-tête `Authorization`.

<a name="endpoints-d-authentification-api"></a>
## Création des endpoints d'authentification API

<a name="definition-des-routes"></a>
### Définition des routes

Dans `app/Config/routes.php`, séparez les routes publiques (connexion, inscription) des routes protégées par le middleware `tokens` (ou `auth:tokens`) :

```php
$routes->group('api', ['namespace' => 'App\Controllers\Api'], function ($routes) {
    // Routes publiques (avec limitation de débit contre les attaques par force brute)
    $routes->group('', ['middleware' => 'auth-rates'], function ($routes) {
        $routes->post('login', 'AuthController::login');
        $routes->post('register', 'AuthController::register');
    });

    // Routes protégées par Access Token
    $routes->group('', ['middleware' => 'tokens'], function ($routes) {
        $routes->get('me', 'AuthController::me');
        $routes->post('logout', 'AuthController::logout');
        $routes->post('logout-all', 'AuthController::logoutAll');
        $routes->post('token/refresh', 'AuthController::refresh');
        $routes->get('tokens', 'AuthController::tokens');
        $routes->delete('tokens/(:num)', 'AuthController::revokeToken/$1');
    });
});
```

<a name="controleur-d-authentification-mobile"></a>
### Contrôleur d'authentification mobile

Voici un exemple complet de contrôleur API étendant `BlitzPHP\Controllers\RestController` (voir [API REST](/docs/{version}/rest)) :

```php
<?php

namespace App\Controllers\Api;

use App\Entities\User;
use BlitzPHP\Controllers\RestController;
use BlitzPHP\Schild\Validation\ValidationRules;
use BlitzPHP\Utilities\DateTime\Date;
use BlitzPHP\Validation\Validator;

class AuthController extends RestController
{
    /**
     * Inscription et délivrance immédiate d'un token mobile.
     */
    public function register()
    {
        if (! parametre('auth.allow_registration')) {
            return $this->respondForbidden(lang('Auth.registerDisabled'));
        }

        ['rules' => $rules, 'alias' => $alias, 'messages' => $messages] = ValidationRules::register();
        $rules['device_name'] = ['required', 'string', 'max:100'];

        $validation = Validator::make($this->request->post(), $rules)
            ->alias($alias)
            ->messages($messages);

        if ($validation->fails()) {
            return $this->respondValidationErrors($validation->errors()->toArray());
        }

        $users = auth()->getProvider();

        /** @var User $user */
        $user = $users->newUserEntity(
            collect($validation->valid())->except('email', 'password', 'device_name')->all()
        );
        $user->setEmail($this->request->post('email'));
        $user->setPassword($this->request->post('password'));
        $user->save();
        $user->saveEmailIdentity();

        $users->addToDefaultGroup($user);
        $user->activate();

        $token = $user->generateAccessToken(
            name: $this->request->post('device_name'),
            scopes: ['*'],
            expiresAt: Date::now()->addDays(30),
        );

        return $this->respondCreated([
            'token'      => $token->raw_token,
            'token_type' => 'Bearer',
            'expires_at' => $token->expires?->toIso8601String(),
            'user'       => [
                'id'       => $user->id,
                'username' => $user->username,
                'email'    => $user->email,
            ],
        ]);
    }

    /**
     * Connexion sans session et délivrance d'un raw_token.
     */
    public function login()
    {
        ['rules' => $rules, 'alias' => $alias, 'messages' => $messages] = ValidationRules::login();
        $rules['device_name'] = ['required', 'string', 'max:100'];

        $validation = Validator::make($this->request->post(), $rules)
            ->alias($alias)
            ->messages($messages);

        if ($validation->fails()) {
            return $this->respondValidationErrors($validation->errors()->toArray());
        }

        $credentials             = array_filter($this->request->only(parametre('auth.valid_fields')));
        $credentials['password'] = $this->request->post('password');

        // Utiliser check() plutôt que attempt() évite d'ouvrir une session PHP avec cookie
        $result = auth('session')->check($credentials);

        if (! $result->isOK()) {
            return $this->respondUnauthorized($result->reason());
        }

        /** @var User $user */
        $user = $result->extraInfo();

        if ($user->isBanned()) {
            return $this->respondForbidden($user->getBanMessage() ?? lang('Auth.bannedUser'));
        }

        if ($user->isNotActivated()) {
            return $this->respondForbidden(lang('Auth.activationBlocked'));
        }

        $token = $user->generateAccessToken(
            name: $this->request->post('device_name'),
            scopes: ['*'],
            expiresAt: Date::now()->addDays(30),
        );

        return $this->respondSuccess([
            'token'      => $token->raw_token,
            'token_type' => 'Bearer',
            'expires_at' => $token->expires?->toIso8601String(),
            'user'       => [
                'id'       => $user->id,
                'username' => $user->username,
                'email'    => $user->email,
            ],
        ]);
    }

    /**
     * Retourne le profil de l'utilisateur authentifié.
     */
    public function me()
    {
        $user = auth('tokens')->user();

        return $this->respondSuccess([
            'id'          => $user->id,
            'username'    => $user->username,
            'email'       => $user->email,
            'groups'      => $user->getGroups(),
            'last_active' => $user->last_active?->toIso8601String(),
        ]);
    }

    /**
     * Révoque uniquement le token de l'appareil courant.
     */
    public function logout()
    {
        /** @var User $user */
        $user  = auth('tokens')->user();
        $token = $user->currentAccessToken();

        if ($token !== null) {
            $user->revokeAccessTokenBySecret($token->secret);
        }

        return $this->respondSuccess(message: lang('Auth.successLogout'));
    }

    /**
     * Révoque les tokens de tous les appareils de l'utilisateur.
     */
    public function logoutAll()
    {
        /** @var User $user */
        $user = auth('tokens')->user();
        $user->revokeAllAccessTokens();

        return $this->respondSuccess(message: 'Toutes les sessions mobiles ont été déconnectées.');
    }

    /**
     * Liste les appareils/tokens actifs de l'utilisateur.
     */
    public function tokens()
    {
        /** @var User $user */
        $user   = auth('tokens')->user();
        $tokens = array_map(static fn ($token) => [
            'id'           => $token->id,
            'name'         => $token->name,
            'scopes'       => $token->scopes,
            'last_used_at' => $token->last_used_at?->toIso8601String(),
            'expires'      => $token->expires?->toIso8601String(),
        ], $user->accessTokens());

        return $this->respondSuccess($tokens);
    }

    /**
     * Révoque un appareil spécifique à distance.
     */
    public function revokeToken(int $id)
    {
        /** @var User $user */
        $user  = auth('tokens')->user();
        $token = $user->getAccessTokenById($id);

        if ($token === null) {
            return $this->respondNotFound('Jeton introuvable.');
        }

        $user->revokeAccessTokenBySecret($token->secret);

        return $this->respondSuccess(message: 'Appareil déconnecté.');
    }
}
```

> **Note**  
> Dans la méthode `login()`, l'utilisation de `auth('session')->check($credentials)` vérifie les identifiants sans créer de session PHP ni déposer de cookie de session, ce qui garantit un comportement 100 % stateless pour votre API mobile.

<a name="stockage-et-envoi-cote-client"></a>
## Stockage et envoi côté client

<a name="stockage-securise-sur-mobile-et-spa"></a>
### Stockage sécurisé sur mobile et SPA

Le `raw_token` donne un accès direct au compte de l'utilisateur jusqu'à son expiration ou sa révocation. Il doit donc être stocké dans un espace protégé par le système d'exploitation :
- **iOS** : Keychain Services.
- **Android** : Android Keystore / `EncryptedSharedPreferences`.
- **Flutter** : `flutter_secure_storage`.
- **React Native** : `react-native-keychain` ou `expo-secure-store`.
- **SPA Web** : privilégiez un stockage en mémoire (ou un BFF avec cookie `HttpOnly`) plutôt que `localStorage` si votre application manipule des données sensibles, afin de limiter l'exposition aux failles XSS.

<a name="envoi-dans-l-en-tete-authorization"></a>
### Envoi dans l'en-tête `Authorization`

Toutes les requêtes authentifiées doivent transmettre le jeton brut dans l'en-tête HTTP défini par `auth-token.authenticator_header.tokens` (`Authorization` par défaut) avec le préfixe `Bearer` :

```http
GET /api/me HTTP/1.1
Host: api.exemple.com
Authorization: Bearer <raw_token>
Accept: application/json
```

Exemple avec `fetch` côté client :

```javascript
const response = await fetch('https://api.exemple.com/api/me', {
    method: 'GET',
    headers: {
        'Accept': 'application/json',
        'Authorization': `Bearer ${rawToken}`,
    },
});

if (response.status === 401) {
    // Le token est invalide, expiré ou révoqué : rediriger vers l'écran de connexion
}
```

Exemple avec `curl` pour tester votre endpoint :

```shell
curl -X POST https://api.exemple.com/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"SecretPassword123!","device_name":"iPhone 15"}'

curl -X GET https://api.exemple.com/api/me \
  -H "Authorization: Bearer VOTRE_RAW_TOKEN" \
  -H "Accept: application/json"
```

<a name="rotation-des-tokens-et-bonnes-pratiques"></a>
## Rotation des tokens et bonnes pratiques

<a name="rotation-periodique-des-tokens"></a>
### Rotation périodique des tokens

Pour limiter l'impact d'une fuite éventuelle de jeton sans contraindre l'utilisateur à ressaisir son mot de passe, vous pouvez implémenter un endpoint de rotation (`POST /api/token/refresh`) qui révoque le jeton courant et en génère un nouveau avec les mêmes scopes :

```php
public function refresh()
{
    /** @var User $user */
    $user         = auth('tokens')->user();
    $currentToken = $user->currentAccessToken();

    $name   = $currentToken?->name ?? 'mobile-app';
    $scopes = $currentToken?->scopes ?? ['*'];

    if ($currentToken !== null) {
        $user->revokeAccessTokenBySecret($currentToken->secret);
    }

    $newToken = $user->generateAccessToken(
        name: $name,
        scopes: $scopes,
        expiresAt: Date::now()->addDays(30),
    );

    return $this->respondSuccess([
        'token'      => $newToken->raw_token,
        'token_type' => 'Bearer',
        'expires_at' => $newToken->expires?->toIso8601String(),
    ]);
}
```

<a name="bonnes-pratiques-de-securite"></a>
### Bonnes pratiques de sécurité

- **Exigez HTTPS en production** : un `raw_token` transmis en clair dans un en-tête `Authorization` sur HTTP non chiffré peut être intercepté sur le réseau. Activez `force_https => true` dans `app/Config/rest.php` ou forcez HTTPS au niveau de votre serveur web.
- **Nommez chaque jeton par appareil** : passez un `device_name` explicite (ex. `Pixel 8 - App v2.1`) lors de `generateAccessToken()` afin de permettre à l'utilisateur d'identifier et de révoquer un appareil perdu ou volé.
- **Définissez des scopes minimaux** : n'accordez pas systématiquement `['*']` si une application tierce ou un module n'a besoin que de permissions restreintes (ex. `['catalog.read']`).
- **Définissez une expiration** : combinez un `expiresAt` explicite lors de la génération avec `unused_token_lifetime` dans `app/Config/auth-token.php`.
- **Protégez la route de connexion** : appliquez le middleware `auth-rates` sur `/api/login` et `/api/register` pour limiter les tentatives par adresse IP.
- **Révoquez les jetons lors d'événements sensibles** : appelez `$user->revokeAllAccessTokens()` lorsqu'un utilisateur change son mot de passe ou est banni.
