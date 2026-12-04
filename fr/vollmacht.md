---
title: Vollmacht
---

<a name="introduction"></a>
## Introduction

**Vollmacht** (`blitz-php/vollmacht`) est le serveur OAuth2 officiel pour BlitzPHP. Inspiré de *Laravel Passport* et construit au-dessus de la bibliothèque standard `league/oauth2-server`, il s'intègre nativement avec [Schild](/docs/{version}/schild) afin de réutiliser vos utilisateurs, vos entités et votre système d'authentification sans duplication.

> **Note**  
> *Vollmacht* signifie **« procuration »** ou **« mandat »** en allemand. Ce package permet à vos utilisateurs de délivrer une procuration sécurisée (sous forme de jetons d'accès OAuth2) à des applications tierces, des applications mobiles, des SPA JavaScript ou des services externes, sans jamais exposer leurs identifiants.

Vollmacht prend en charge :
- **Authorization Code Grant** (avec et sans **PKCE** pour les SPA et applications mobiles) ;
- **Personal Access Tokens (PAT)** pour les intégrations API générées directement par vos utilisateurs ;
- **Client Credentials Grant** pour les communications machine-à-machine ;
- **Refresh Tokens** pour le renouvellement sécurisé des jetons d'accès ;
- **Device Authorization Flow (RFC 8628)** pour les appareils sans navigateur complet (TV connectées, outils CLI, IoT) ;
- **Password Grant** et **Implicit Grant** (désactivés par défaut, activables à la demande) ;
- **Authentification SPA par cookie chiffré** (`CreateFreshApiToken` et `TransientToken`) ;
- **Gestion fine des permissions (scopes)** avec prise en charge optionnelle de l'héritage hiérarchique.

> **Note**  
> Si vous avez simplement besoin de jetons Bearer personnels ou de signatures HMAC-SHA256 sans serveur OAuth2 complet, consultez plutôt la documentation [Protection d'une API avec des tokens](/docs/{version}/schild-tokens) de Schild.

<a name="prerequis-et-installation"></a>
## Prérequis et installation

Vollmacht requiert **PHP 8.2** ou supérieur ainsi que les extensions et dépendances suivantes (installées automatiquement par Composer) :

- Extensions PHP : `ext-json` et `ext-openssl` (indispensable pour la génération et la lecture des clés RSA) ;
- `blitz-php/schild` (`^1.7.1-rc`) ;
- `league/oauth2-server` (`^9.0`) ;
- `firebase/php-jwt` (`^7.0.5`) ;
- `spatie/crypto` (`^2.1`).

Installez le package dans votre application BlitzPHP via Composer :

```bash
composer require blitz-php/vollmacht
```

<a name="installation-avec-klinge"></a>
### Installation avec Klinge

Exécutez la commande d'installation fournie pour [Klinge](/docs/{version}/klinge) :

```bash
php klinge vollmacht:install
```

Cette commande enchaîne automatiquement les étapes suivantes :
1. Génération de la paire de clés RSA (`oauth-private.key` et `oauth-public.key`) via `php klinge vollmacht:keys`.
2. Publication du fichier de configuration `app/Config/vollmacht.php` via `php klinge publish --namespace="BlitzPHP\\Vollmacht"`.
3. Proposition d'exécuter les [migrations](/docs/{version}/migrations) de Vollmacht (`php klinge migrate --namespace="BlitzPHP\\Vollmacht"`).
4. Proposition de créer le client *Personal Access* par défaut (`php klinge vollmacht:client --name="..." --personal`).

La commande `vollmacht:install` accepte les mêmes options de génération de clés que `vollmacht:keys` :

```bash
# Régénérer les clés existantes avec une taille personnalisée
php klinge vollmacht:install --force --length=4096
```

> **Attention**  
> La commande d'installation officielle est `php klinge vollmacht:install` (la commande `vollmacht:publish` n'existe pas). Si vous souhaitez uniquement publier la configuration manuellement sans exécuter les autres étapes, utilisez `php klinge publish --namespace="BlitzPHP\\Vollmacht"`.

<a name="migrations-et-tables"></a>
### Migrations et tables

Si vous n'avez pas lancé les migrations pendant l'installation interactive, exécutez-les manuellement :

```bash
php klinge migrate --namespace="BlitzPHP\\Vollmacht"
```

Les migrations de Vollmacht créent cinq tables dédiées dans votre base de données :

<div class="overflow-auto">

| Table | Entité par défaut | Rôle |
| --- | --- | --- |
| `oauth_clients` | `BlitzPHP\Vollmacht\Entities\Client` | Applications clientes OAuth2 (identifiant UUID par défaut, secret haché, types d'octroi, URI de redirection). |
| `oauth_access_tokens` | `BlitzPHP\Vollmacht\Entities\Token` | Jetons d'accès émis, scopes accordés, état de révocation et date d'expiration. |
| `oauth_auth_codes` | `BlitzPHP\Vollmacht\Entities\AuthCode` | Codes d'autorisation temporaires générés lors du flux *Authorization Code*. |
| `oauth_refresh_tokens` | `BlitzPHP\Vollmacht\Entities\RefreshToken` | Jetons de rafraîchissement liés aux jetons d'accès. |
| `oauth_device_codes` | `BlitzPHP\Vollmacht\Entities\DeviceCode` | Codes de vérification pour le flux *Device Authorization*. |

</div>

<a name="cles-de-chiffrement-rsa"></a>
### Clés de chiffrement RSA

Vollmacht utilise une paire de clés RSA asymétriques pour signer et vérifier les jetons d'accès JWT émis par `league/oauth2-server`. Pour générer ou régénérer ces clés indépendamment de `vollmacht:install` :

```bash
php klinge vollmacht:keys
```

Options disponibles :
- `--force` : écrase les fichiers `oauth-public.key` et `oauth-private.key` s'ils existent déjà ;
- `--length=4096` : définit la taille en bits de la clé privée RSA (4096 par défaut).

Par défaut, les clés sont enregistrées dans `STORAGE_PATH` (résolu via `Vollmacht::keyPath()`). Sous Linux/macOS, la commande applique automatiquement les permissions `0660` sur la clé publique et `0600` sur la clé privée.

> **Attention**  
> Ne versionnez jamais `oauth-private.key` et `oauth-public.key` dans Git. Ajoutez-les à votre fichier `.gitignore`.

Si vous déployez votre application sur une plateforme sans système de fichiers persistant (Docker, PaaS, serverless), vous pouvez fournir directement le contenu des clés via des variables d'environnement :

```ini
vollmacht.private_key="-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----"
vollmacht.public_key="-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----"
```

`BlitzPHP\Vollmacht\Providers\VollmachtProvider` remplace automatiquement les séquences littérales `\n` par de véritables sauts de ligne lors de la construction des clés cryptographiques.

Vous pouvez également définir un répertoire personnalisé pour les clés depuis un fournisseur de services via `Vollmacht::loadKeysFrom()` ou via la clé `keys_path` de `app/Config/vollmacht.php` :

```php
use BlitzPHP\Vollmacht\Vollmacht;

Vollmacht::loadKeysFrom(storage_path('oauth-keys'));
```

Si votre environnement d'hébergement impose des permissions de fichiers particulières sur les clés, vous pouvez désactiver la vérification stricte des permissions effectuée par `league/oauth2-server` :

```php
Vollmacht::$validateKeyPermissions = false;
```

<a name="configuration"></a>
## Configuration

<a name="fichier-de-configuration-vollmacht-php"></a>
### Fichier de configuration `app/Config/vollmacht.php`

Le fichier publié dans `app/Config/vollmacht.php` centralise les réglages du serveur OAuth2 :

<div class="overflow-auto">

| Clé | Valeur par défaut | Description |
| --- | --- | --- |
| `views.authorization` | `'\BlitzPHP\Vollmacht\Views\authorize'` | Vue affichée pour l'écran de consentement OAuth2. |
| `views.device-authorization` | `'\BlitzPHP\Vollmacht\Views\device-authorize'` | Vue d'approbation pour le flux *Device Authorization*. |
| `views.device-user-code` | `'\BlitzPHP\Vollmacht\Views\device-user-code'` | Vue du formulaire de saisie du code utilisateur sur `/oauth/device`. |
| `record_login_attempt` | `RECORD_LOGIN_ATTEMPT_FAILURE` | Niveau de journalisation des connexions API (`RECORD_LOGIN_ATTEMPT_NONE`, `RECORD_LOGIN_ATTEMPT_FAILURE`, `RECORD_LOGIN_ATTEMPT_ALL`). |
| `private_key` | `env('vollmacht.private_key')` | Contenu PEM de la clé privée RSA (si non chargée depuis un fichier). |
| `public_key` | `env('vollmacht.public_key')` | Contenu PEM de la clé publique RSA (si non chargée depuis un fichier). |
| `keys_path` | `STORAGE_PATH` | Dossier contenant `oauth-private.key` et `oauth-public.key`. |
| `algorithm` | `env('vollmacht.algorithm', 'HS256')` | Algorithme de signature utilisé pour le cookie JWT SPA (`ApiTokenCookieFactory`). |
| `access_token_lifetime` | `YEAR` | Durée de vie des jetons d'accès (en secondes). |
| `refresh_token_lifetime` | `YEAR` | Durée de vie des jetons de rafraîchissement (en secondes). |
| `auth_codes_lifetime` | `10 * MINUTE` | Durée de vie indicative des codes d'autorisation (en secondes). |
| `personal_access_token_lifetime` | `YEAR` | Durée de vie des *Personal Access Tokens* (en secondes). |
| `scopes` | `[]` | Tableau associatif `['scope' => 'Description']` des scopes disponibles. |
| `default_scopes` | `[]` | Liste des scopes appliqués par défaut lorsqu'aucun scope n'est demandé. |
| `middlewares.api` | `[]` | Middlewares additionnels appliqués aux routes API JSON de Vollmacht. |
| `middlewares.web` | `['auth:session']` | Middlewares appliqués aux écrans d'autorisation Web (`/oauth/authorize`, `/oauth/device/authorize`). |
| `device_code_grant_enabled` | `true` | Active ou désactive le *Device Authorization Flow* et ses routes. |
| `registers_json_api_routes` | `true` | Enregistre ou non les routes JSON `/oauth/clients`, `/oauth/personal-access-tokens` et `/oauth/scopes`. |
| `routes.enable` | `true` | Configuration des routes (`enable`, `prefix`, `namespace`). |
| `routes.prefix` | `'oauth'` | Préfixe URL des routes enregistrées par `BlitzPHP\Vollmacht\Routes`. |
| `routes.namespace` | `'BlitzPHP\Vollmacht\Controllers'` | Espace de noms des contrôleurs utilisés pour les routes OAuth2. |

</div>

> **Note**  
> `VollmachtProvider` s'appuie sur le helper `parametre('vollmacht.*')` du package [Paramètres](/docs/{version}/parametres), qui retombe automatiquement sur `config('vollmacht.*')`. Notez toutefois que `VollmachtProvider::setupConfiguration()` lit `parametre('vollmacht.enable')` pour initialiser `Vollmacht::$registersRoutes`, tandis que `app/Config/vollmacht.php` expose `routes.enable`. Pour désactiver proprement les routes par défaut, appelez `Vollmacht::ignoreRoutes()`.

Vous pouvez également personnaliser la connexion de base de données utilisée par les entités Vollmacht (`Client`, `Token`, `AuthCode`, `RefreshToken`, `DeviceCode`) en ajoutant la clé `'connection'` dans `app/Config/vollmacht.php`, ainsi que les clés `'user_entity'`, `'provider'`, `'client_entity'`, `'token_entity'`, `'auth_code_entity'`, `'refresh_token_entity'` et `'device_code_entity'` pour surcharger les entités par défaut.

<a name="configuration-de-l-entite-user"></a>
### Configuration de l'entité `User`

Pour permettre à vos utilisateurs de posséder des applications OAuth2, de générer des *Personal Access Tokens* et d'être authentifiés par Vollmacht, votre entité `User` (dans `app/Entities/User.php`) doit étendre l'entité utilisateur de Schild, implémenter l'interface `BlitzPHP\Vollmacht\Contracts\OAuthenticatable` et utiliser le trait `BlitzPHP\Vollmacht\HasApiTokens` :

```php
<?php

declare(strict_types=1);

namespace App\Entities;

use BlitzPHP\Schild\Entities\User as SchildUser;
use BlitzPHP\Vollmacht\Contracts\OAuthenticatable;
use BlitzPHP\Vollmacht\HasApiTokens;

class User extends SchildUser implements OAuthenticatable
{
    use HasApiTokens;
}
```

> **Attention**  
> Le namespace exact du trait est **`BlitzPHP\Vollmacht\HasApiTokens`** (et non `BlitzPHP\Vollmacht\Traits\HasApiTokens`, qui provoquerait une erreur fatale *Trait not found*).

Vérifiez également que votre modèle utilisateur personnalisé est bien déclaré dans `app/Config/auth.php` (voir [Personnalisation de Schild](/docs/{version}/schild-personnalisation)) et, si nécessaire, dans `app/Config/vollmacht.php` (`'user_entity' => \App\Entities\User::class`).

Le trait `HasApiTokens` ajoute notamment les méthodes suivantes à votre entité utilisateur :
- `$user->oauthApps()` : relation polymorphique (`MorphMany`) vers les clients OAuth2 appartenant à l'utilisateur ;
- `$user->tokens()` : relation (`HasMany`) vers les jetons d'accès de l'utilisateur filtrés selon son fournisseur ;
- `$user->createToken(string $name, array $scopes = []): PersonalAccessTokenResult` : crée un nouveau *Personal Access Token* ;
- `$user->currentAccessToken()` / `$user->token()` : retourne le jeton actuellement associé à l'utilisateur authentifié (`AccessToken`, `TransientToken` ou `null`) ;
- `$user->tokenCan(string $scope): bool` / `$user->tokenCant(string $scope): bool` : vérifie si le jeton courant dispose d'un scope donné ;
- `$user->withAccessToken(?ScopeAuthorizable $accessToken)` : attache manuellement un jeton à l'utilisateur.

<a name="configuration-programmatique-via-vollmacht"></a>
### Configuration programmatique via `Vollmacht`

La classe `BlitzPHP\Vollmacht\Vollmacht` expose de nombreuses méthodes et propriétés statiques utilisables dans un fournisseur de services applicatif (par exemple dans `app/Providers/AppServiceProvider.php`) :

```php
<?php

namespace App\Providers;

use BlitzPHP\Container\AbstractProvider;
use BlitzPHP\Vollmacht\Vollmacht;
use DateInterval;

class AppServiceProvider extends AbstractProvider
{
    public function boot(): void
    {
        // Durées de vie des jetons
        Vollmacht::tokensExpireIn(new DateInterval('P15D'));
        Vollmacht::refreshTokensExpireIn(new DateInterval('P30D'));
        Vollmacht::personalAccessTokensExpireIn(new DateInterval('P6M'));
        Vollmacht::clientCredentialsTokensExpireIn(new DateInterval('PT2H'));

        // Déclaration des scopes
        Vollmacht::tokensCan([
            'profile:read' => 'Consulter les informations de profil',
            'orders:read'  => 'Lire les commandes',
            'orders:write' => 'Créer et modifier des commandes',
        ]);

        Vollmacht::defaultScopes(['profile:read']);
    }
}
```

Vous pouvez aussi remplacer les entités utilisées par Vollmacht si vous avez besoin d'étendre leur comportement (par exemple pour surcharger `Client::skipsAuthorization()`) :

```php
use App\Entities\OAuth\Client;
use BlitzPHP\Vollmacht\Vollmacht;

Vollmacht::useClientModel(Client::class);
Vollmacht::useTokenModel(\App\Entities\OAuth\Token::class);
Vollmacht::useAuthCodeModel(\App\Entities\OAuth\AuthCode::class);
Vollmacht::useRefreshTokenModel(\App\Entities\OAuth\RefreshToken::class);
Vollmacht::useDeviceCodeModel(\App\Entities\OAuth\DeviceCode::class);
```

Par défaut, les clients sont identifiés par des UUID (`Vollmacht::$clientUuids = true`).

<a name="enregistrement-des-routes-et-de-l-authentificateur"></a>
### Enregistrement des routes et de l'authentificateur

Vollmacht enregistre automatiquement ses composants au démarrage de BlitzPHP :

1. **Intégration Schild (`BlitzPHP\Vollmacht\Config\Registrar::auth()`)** : enregistre l'authentificateur `'vollmacht' => BlitzPHP\Vollmacht\Authenticators\TokenAuthenticator::class` et le guard `BlitzPHP\Vollmacht\Middlewares\TokenAuth::class`. Vous pouvez ainsi protéger vos routes simplement avec le middleware `'auth:vollmacht'` et accéder à l'utilisateur via `auth('vollmacht')->user()`.
2. **Routes OAuth2 (`BlitzPHP\Vollmacht\Routes`)** : si `Vollmacht::$registersRoutes` vaut `true`, `VollmachtProvider::registerRoutes()` appelle `Routes::all()`, qui enregistre les groupes `Routes::publicly()`, `Routes::web()`, `Routes::api()` (si `Vollmacht::$registersJsonApiRoutes` est `true`) et `Routes::device()` (si `Vollmacht::$deviceCodeGrantEnabled` est `true`).

Si vous souhaitez enregistrer manuellement uniquement certains groupes de routes ou appliquer vos propres middlewares/préfixes, appelez `Vollmacht::ignoreRoutes()` puis invoquez sélectivement `Routes::publicly()`, `Routes::web()`, `Routes::api()` ou `Routes::device()` dans `app/Config/routes.php`.

Voici l'ensemble des routes enregistrées par défaut (avec le préfixe `/oauth`) :

<div class="overflow-auto">

| Méthode | URI | Nom de route | Contrôleur / Action | Groupe |
| --- | --- | --- | --- | --- |
| `POST` | `/oauth/token` | `vollmacht.token` | `AccessTokenController::issueToken` | `publicly` |
| `GET` | `/oauth/authorize` | `vollmacht.authorizations.authorize` | `AuthorizationController::authorize` | `web` (`auth:session`) |
| `POST` | `/oauth/authorize` | `vollmacht.authorizations.approve` | `AuthorizationController::approve` | `web` (`auth:session`) |
| `DELETE` | `/oauth/authorize` | `vollmacht.authorizations.deny` | `AuthorizationController::deny` | `web` (`auth:session`) |
| `POST` | `/oauth/token/refresh` | `vollmacht.token.refresh` | `TransientTokenController::refresh` | `web` (`auth:session`) |
| `GET` | `/oauth/clients` | `vollmacht.clients.index` | `ClientController::forUser` | `api` (`api`, `auth:vollmacht`) |
| `POST` | `/oauth/clients` | `vollmacht.clients.store` | `ClientController::store` | `api` (`api`, `auth:vollmacht`) |
| `PUT` | `/oauth/clients/(:uuid)` | `vollmacht.clients.update` | `ClientController::update/$1` | `api` (`api`, `auth:vollmacht`) |
| `DELETE` | `/oauth/clients/(:uuid)` | `vollmacht.clients.destroy` | `ClientController::destroy/$1` | `api` (`api`, `auth:vollmacht`) |
| `GET` | `/oauth/personal-access-tokens` | `vollmacht.personal.tokens.index` | `PersonalAccessTokenController::forUser` | `api` (`api`, `auth:vollmacht`) |
| `POST` | `/oauth/personal-access-tokens` | `vollmacht.personal.tokens.store` | `PersonalAccessTokenController::store` | `api` (`api`, `auth:vollmacht`) |
| `DELETE` | `/oauth/personal-access-tokens/(:uuid)` | `vollmacht.personal.tokens.destroy` | `PersonalAccessTokenController::destroy/$1` | `api` (`api`, `auth:vollmacht`) |
| `GET` | `/oauth/scopes` | `vollmacht.scopes.index` | `ScopeController::all` | `api` |
| `POST` | `/oauth/device/code` | `vollmacht.device.code` | `DeviceCodeController::process` | `device` |
| `GET` | `/oauth/device` | `vollmacht.device` | `DeviceCodeController::form` | `device` (`web`) |
| `GET` | `/oauth/device/authorize` | `vollmacht.device.authorizations.authorize` | `DeviceAuthorizationController::authorize` | `device` (`auth:session`) |
| `POST` | `/oauth/device/authorize` | `vollmacht.device.authorizations.approve` | `DeviceAuthorizationController::approve` | `device` (`auth:session`) |
| `DELETE` | `/oauth/device/authorize` | `vollmacht.device.authorizations.deny` | `DeviceAuthorizationController::deny` | `device` (`auth:session`) |

</div>

<a name="gestion-des-clients-oauth2"></a>
## Gestion des clients OAuth2

<a name="creer-des-clients-avec-klinge"></a>
### Créer des clients avec Klinge (`vollmacht:client`)

La commande `php klinge vollmacht:client` crée des clients OAuth2 adaptés à chaque type d'octroi :

```bash
# Client Authorization Code confidentiel (application web tierce)
php klinge vollmacht:client --name="Portail Partenaire" --redirect-uri="https://partenaire.exemple.com/callback"

# Client Authorization Code public (SPA ou application mobile avec PKCE, sans secret)
php klinge vollmacht:client --name="Application Mobile" --public --redirect-uri="myapp://callback"

# Client Personal Access (nécessaire pour $user->createToken())
php klinge vollmacht:client --name="Tokens Personnels" --personal

# Client Machine-to-Machine (Client Credentials)
php klinge vollmacht:client --name="Worker Facturation" --client

# Client Device Authorization Flow (TV, CLI, IoT)
php klinge vollmacht:client --name="CLI Officielle" --device

# Client Password Grant
php klinge vollmacht:client --name="App Interne" --password

# Client Implicit Grant
php klinge vollmacht:client --name="Legacy SPA" --implicit --redirect-uri="https://spa.exemple.com/callback"
```

<div class="overflow-auto">

| Option | Description |
| --- | --- |
| `--name` | Nom du client affiché à l'utilisateur sur l'écran d'autorisation. |
| `--personal` | Crée un client pour les *Personal Access Tokens*. |
| `--password` | Crée un client pour le *Password Grant*. |
| `--client` | Crée un client pour le *Client Credentials Grant*. |
| `--implicit` | Crée un client pour l'*Implicit Grant*. |
| `--device` | Crée un client pour le *Device Authorization Grant*. |
| `--provider` | Nom du fournisseur d'utilisateurs associé. |
| `--redirect-uri` | URI(s) de redirection autorisée(s) après consentement (séparées par des virgules). |
| `--public` | Crée un client public sans secret (idéal pour PKCE). |

</div>

> **Attention**  
> Pour les clients confidentiels, le **Client Secret** en clair (`$client->plainSecret`) n'est affiché qu'une seule fois au moment de la création. Conservez-le immédiatement dans un gestionnaire de secrets ou vos variables d'environnement.

<a name="gerer-les-clients-par-programme"></a>
### Gérer les clients par programme (`ClientRepository`)

Lorsque vos utilisateurs créent leurs propres applications OAuth2 depuis un tableau de bord, injectez ou résolvez `BlitzPHP\Vollmacht\Repositories\ClientRepository` :

```php
use BlitzPHP\Vollmacht\Repositories\ClientRepository;

$clients = service(ClientRepository::class);

// Créer un client Authorization Code rattaché à un utilisateur
$client = $clients->createAuthorizationCodeGrantClient(
    name: 'Mon Intégration',
    redirectUris: ['https://app.exemple.com/oauth/callback'],
    confidential: true,
    user: $user,
    enableDeviceFlow: false,
);

// Le secret en clair est disponible uniquement juste après la création
$clientId     = $client->getKey();
$plainSecret  = $client->plainSecret;
```

`ClientRepository` met à disposition une méthode dédiée par type de client :
- `createAuthorizationCodeGrantClient(string $name, array $redirectUris, bool $confidential = true, ?OAuthenticatable $user = null, bool $enableDeviceFlow = false): Client`
- `createPersonalAccessGrantClient(string $name, ?string $provider = null): Client`
- `createPasswordGrantClient(string $name, ?string $provider = null, bool $confidential = false): Client`
- `createClientCredentialsGrantClient(string $name): Client`
- `createImplicitGrantClient(string $name, array $redirectUris): Client`
- `createDeviceAuthorizationGrantClient(string $name, bool $confidential = true, ?OAuthenticatable $user = null): Client`
- `find(string|int $id): ?Client` et `findActive(string|int $id): ?Client`
- `regenerateSecret(Client $client): bool` (génère un nouveau secret de 40 caractères, accessible via `$client->plainSecret`)
- `update(Client $client, string $name, array $redirectUris): bool`
- `delete(Client $client): void` (révoque le client ainsi que ses jetons d'accès et de rafraîchissement).

Pour lister les applications appartenant à un utilisateur, utilisez la relation polymorphique `oauthApps()` définie par `HasApiTokens` :

```php
$apps = $user->oauthApps()->where('revoked', false)->orderBy('name')->get();
```

<a name="api-json-de-gestion-des-clients"></a>
### API JSON de gestion des clients

Lorsque `vollmacht.registers_json_api_routes` vaut `true` (valeur par défaut), Vollmacht expose les routes suivantes protégées par `['api', 'auth:vollmacht']` via `BlitzPHP\Vollmacht\Controllers\ClientController` :
- `GET /oauth/clients` : liste les clients non révoqués de l'utilisateur authentifié ;
- `POST /oauth/clients` : crée un nouveau client Authorization Code (`name`, `redirect`, `confidential`) et retourne `plain_secret` si le client est confidentiel ;
- `PUT /oauth/clients/{uuid}` : met à jour `name` et `redirect` ;
- `DELETE /oauth/clients/{uuid}` : révoque le client et ses jetons.

> **Note**  
> `ClientController` (tout comme `PersonalAccessTokenController` et `ScopeController`) est conservé pour la rétrocompatibilité mais marqué `@deprecated` à terme. Pour de nouveaux projets, il est recommandé de définir vos propres contrôleurs en vous appuyant sur `$user->oauthApps()` et `ClientRepository`, et de désactiver `registers_json_api_routes` si vous n'utilisez pas les endpoints par défaut.

<a name="hachage-des-secrets-clients"></a>
### Hachage des secrets clients (`vollmacht:hash`)

L'entité `BlitzPHP\Vollmacht\Entities\Client` hache automatiquement l'attribut `secret` lors de son affectation (via `castAttributeAsHashedString`). Si vous avez migré des clients existants dont les secrets étaient stockés en clair en base de données, exécutez :

```bash
php klinge vollmacht:hash

# Sans demande de confirmation
php klinge vollmacht:hash --force
```

La commande parcourt tous les clients non nuls et hache les secrets qui ne le sont pas encore (ou nécessitent un rehachage) via le service `hashing`.

<a name="purge-des-jetons-et-codes"></a>
### Purge des jetons et codes (`vollmacht:purge`)

Avec le temps, les tables `oauth_access_tokens`, `oauth_auth_codes`, `oauth_refresh_tokens` et `oauth_device_codes` accumulent des enregistrements révoqués ou expirés. Nettoyez-les régulièrement avec :

```bash
# Purge les éléments révoqués ET expirés depuis plus de 168 heures (7 jours)
php klinge vollmacht:purge

# Purge uniquement les éléments révoqués
php klinge vollmacht:purge --revoked

# Purge uniquement les éléments expirés depuis plus de 24 heures
php klinge vollmacht:purge --expired --hours=24
```

Vous pouvez automatiser ce nettoyage via la [planification des tâches](/docs/{version}/planification-des-taches) de BlitzPHP :

```php
$schedule->command('vollmacht:purge')->daily();
```

<a name="types-d-octroi-grants-oauth2"></a>
## Types d'octroi (Grants) OAuth2

<a name="authorization-code-grant"></a>
### Authorization Code Grant

Le flux *Authorization Code* est le flux standard recommandé pour les applications tierces disposant d'un backend confidentiel capable de conserver un `client_secret`.

<a name="1-redirection-vers-oauth-authorize"></a>
#### 1. Redirection vers `/oauth/authorize`

L'application tierce redirige l'utilisateur vers votre endpoint `/oauth/authorize` (géré par `AuthorizationController::authorize`) :

```php
$query = http_build_query([
    'client_id'     => $clientId,
    'redirect_uri'  => 'https://partenaire.exemple.com/callback',
    'response_type' => 'code',
    'scope'         => 'profile:read orders:read',
    'state'         => $state, // Chaîne aléatoire vérifiée au retour contre les attaques CSRF
    // Optionnel : 'prompt' => 'consent' | 'login' | 'none'
]);

return redirect('https://api.votre-app.com/oauth/authorize?' . $query);
```

L'écran de consentement affiché à l'utilisateur utilise la vue configurée dans `vollmacht.views.authorization` (par défaut `\BlitzPHP\Vollmacht\Views\authorize`, située dans `src/Views/authorize.php`). Elle reçoit les variables `$client`, `$user`, `$scopes`, `$request` et `$authToken`.

Comportement du paramètre `prompt` (supporté nativement par `AuthorizationController`) :
- `prompt=none` : refuse immédiatement avec une erreur `login_required` ou `consent_required` si l'utilisateur n'est pas connecté ou n'a pas déjà accordé les scopes demandés ;
- `prompt=login` : déconnecte la session courante et force l'utilisateur à se réauthentifier ;
- `prompt=consent` : force l'affichage de l'écran de consentement même si le client a déjà reçu l'approbation.

Si vous souhaitez approuver automatiquement certains clients internes (*first-party*) sans afficher l'écran de consentement, étendez `BlitzPHP\Vollmacht\Entities\Client` et surchargez `skipsAuthorization()` :

```php
<?php

namespace App\Entities\OAuth;

use BlitzPHP\Schild\Entities\User;
use BlitzPHP\Vollmacht\Entities\Client as VollmachtClient;

class Client extends VollmachtClient
{
    public function skipsAuthorization(User $user, array $scopes): bool
    {
        return $this->firstParty();
    }
}
```

Enregistrez ensuite votre entité avec `Vollmacht::useClientModel(Client::class);`.

<a name="2-echange-du-code-contre-un-jeton-post-oauth-token"></a>
#### 2. Échange du code contre un jeton (`POST /oauth/token`)

Une fois l'autorisation approuvée, l'utilisateur est redirigé vers `redirect_uri?code=...&state=...`. L'application tierce échange ce code côté serveur auprès de `AccessTokenController::issueToken` :

```php
use BlitzPHP\Facades\Http;

$response = Http::asForm()->post('https://api.votre-app.com/oauth/token', [
    'grant_type'    => 'authorization_code',
    'client_id'     => $clientId,
    'client_secret' => $clientSecret,
    'redirect_uri'  => 'https://partenaire.exemple.com/callback',
    'code'          => $code,
]);

$tokens = $response->json();
// Contient : token_type, expires_in, access_token, refresh_token
```

<a name="authorization-code-grant-avec-pkce"></a>
### Authorization Code Grant avec PKCE

Pour les **SPA JavaScript** et les **applications mobiles natives**, il est impossible de stocker un `client_secret` en toute sécurité. Créez dans ce cas un client public avec `--public` et utilisez **PKCE** (*Proof Key for Code Exchange*) :

```bash
php klinge vollmacht:client --name="App Mobile" --public --redirect-uri="myapp://callback"
```

1. **Avant la redirection**, le client génère une chaîne aléatoire `code_verifier` (43 à 128 caractères) et calcule son empreinte SHA-256 encodée en Base64URL (`code_challenge`).
2. **Redirection vers `/oauth/authorize`** en incluant `code_challenge` et `code_challenge_method=S256` :

```text
GET /oauth/authorize?client_id=<uuid>&redirect_uri=myapp%3A%2F%2Fcallback&response_type=code&scope=profile%3Aread&state=<state>&code_challenge=<challenge>&code_challenge_method=S256
```

3. **Échange du code sur `POST /oauth/token`** en fournissant `code_verifier` à la place de `client_secret` :

```php
$response = Http::asForm()->post('https://api.votre-app.com/oauth/token', [
    'grant_type'    => 'authorization_code',
    'client_id'     => $clientId,
    'redirect_uri'  => 'myapp://callback',
    'code_verifier' => $codeVerifier,
    'code'          => $code,
]);
```

<a name="personal-access-tokens"></a>
### Personal Access Tokens

Les *Personal Access Tokens* (PAT) permettent à vos utilisateurs de créer directement des jetons Bearer longue durée (par exemple pour des scripts CLI, des webhooks ou des intégrations tierces) sans passer par une redirection OAuth2.

Assurez-vous d'abord qu'un client `personal_access` existe :

```bash
php klinge vollmacht:client --name="Personal Access Client" --personal
```

Générez ensuite un jeton depuis votre code applicatif via la méthode `createToken()` fournie par `HasApiTokens` (qui s'appuie sur `PersonalAccessTokenFactory` et `PersonalAccessGrant`) :

```php
$result = $user->createToken('CLI Production', ['orders:read', 'orders:write']);

// Jeton JWT Bearer à transmettre au client
$jwt = $result->accessToken;

// Autres propriétés disponibles sur PersonalAccessTokenResult
$tokenId   = $result->accessTokenId;
$tokenType = $result->tokenType; // 'Bearer'
$expiresIn = $result->expiresIn;
$token     = $result->token; // Instance de BlitzPHP\Vollmacht\Entities\Token (ou $result->getToken())
```

Pour révoquer un jeton personnel ou tous les jetons d'un utilisateur :

```php
// Révoquer un jeton spécifique
$token = $user->tokens()->find($tokenId);
$token?->revoke();

// Révoquer le jeton utilisé pour la requête courante
auth('vollmacht')->user()->currentAccessToken()?->revoke();
```

Lorsque `registers_json_api_routes` vaut `true`, `PersonalAccessTokenController` expose également les routes JSON suivantes (protégées par `auth:vollmacht`) :
- `GET /oauth/personal-access-tokens` : liste les PAT actifs de l'utilisateur ;
- `POST /oauth/personal-access-tokens` : valide `name` et `scopes` puis crée un PAT ;
- `DELETE /oauth/personal-access-tokens/(:uuid)` : révoque un PAT appartenant à l'utilisateur.

<a name="client-credentials-grant"></a>
### Client Credentials Grant

Le flux *Client Credentials* est destiné aux communications **machine-à-machine** (microservices, tâches planifiées, scripts d'administration) où aucun utilisateur final n'est impliqué.

Créez d'abord un client dédié :

```bash
php klinge vollmacht:client --name="Service Facturation" --client
```

Le service consommateur demande un jeton d'accès à `POST /oauth/token` :

```php
$response = Http::asForm()->post('https://api.votre-app.com/oauth/token', [
    'grant_type'    => 'client_credentials',
    'client_id'     => $clientId,
    'client_secret' => $clientSecret,
    'scope'         => 'orders:read',
]);

$accessToken = $response->json('access_token');
```

Vous pouvez configurer une durée de vie spécifique pour ces jetons :

```php
Vollmacht::clientCredentialsTokensExpireIn(new DateInterval('PT1H'));
```

> **Attention**  
> Les jetons `client_credentials` ne sont associés à **aucun utilisateur Schild**. Par conséquent, n'utilisez pas `'auth:vollmacht'` pour protéger les routes destinées aux appels machine-à-machine : utilisez impérativement le middleware `BlitzPHP\Vollmacht\Middlewares\EnsureClientIsResourceOwner`.

```php
use BlitzPHP\Facades\Route;
use BlitzPHP\Vollmacht\Middlewares\EnsureClientIsResourceOwner;

Route::post('/internal/invoices/sync', 'Internal\InvoiceController::sync')
    ->middleware(EnsureClientIsResourceOwner::using('orders:read'));
```

Dans vos contrôleurs ou services, vous pouvez récupérer le client OAuth2 authentifié via `TokenAuthenticator::client()` :

```php
$client = auth('vollmacht')->getAuthenticator()->client();
```

<a name="refresh-tokens"></a>
### Refresh Tokens

Les flux *Authorization Code*, *Device Authorization* et *Password Grant* délivrent un `refresh_token` en complément du `access_token`. Lorsque le jeton d'accès expire, le client peut en obtenir un nouveau sans redemander l'approbation de l'utilisateur :

```php
$response = Http::asForm()->post('https://api.votre-app.com/oauth/token', [
    'grant_type'    => 'refresh_token',
    'refresh_token' => $refreshToken,
    'client_id'     => $clientId,
    'client_secret' => $clientSecret,
    'scope'         => '', // Optionnel : permet de demander un sous-ensemble des scopes initiaux
]);
```

Par défaut, Vollmacht révoque chaque `refresh_token` dès qu'il est utilisé et en émet un nouveau (rotation des jetons de rafraîchissement). Vous pouvez modifier ce comportement et sa durée de validité :

```php
Vollmacht::refreshTokensExpireIn(new DateInterval('P30D'));
Vollmacht::$revokeRefreshTokenAfterUse = true; // true par défaut
```

<a name="device-authorization-flow"></a>
### Device Authorization Flow (RFC 8628)

Le *Device Authorization Flow* permet d'authentifier des appareils dépourvus de clavier pratique ou de navigateur complet (téléviseurs, bornes, outils CLI, objets connectés). Il est activé par défaut (`vollmacht.device_code_grant_enabled = true`).

Créez un client compatible :

```bash
php klinge vollmacht:client --name="Mon Outil CLI" --device
```

Le flux se déroule en trois étapes :

1. **Demande de code par l'appareil (`POST /oauth/device/code`)** : l'appareil appelle `DeviceCodeController::process` avec son `client_id` (et `scope` optionnel). Le serveur renvoie :
   - `device_code` : code secret utilisé par l'appareil pour le *polling* ;
   - `user_code` : code court lisible à afficher à l'utilisateur ;
   - `verification_uri` (ex. `https://api.votre-app.com/oauth/device`) et `verification_uri_complete` ;
   - `expires_in` (10 minutes) et `interval` (5 secondes entre chaque tentative de *polling*).

```php
$response = Http::asForm()->post('https://api.votre-app.com/oauth/device/code', [
    'client_id' => $clientId,
    'scope'     => 'profile:read',
]);
```

2. **Validation par l'utilisateur dans un navigateur** : l'utilisateur se rend sur `/oauth/device` (`DeviceCodeController::form`), saisit le `user_code` puis est redirigé vers `/oauth/device/authorize` (`DeviceAuthorizationController::authorize`, protégé par `auth:session`) pour approuver ou refuser l'accès (`approve` / `deny`).

3. **Interrogation périodique (*polling*) par l'appareil (`POST /oauth/token`)** : pendant que l'utilisateur approuve la demande, l'appareil interroge `/oauth/token` à la fréquence indiquée par `interval` :

```php
$response = Http::asForm()->post('https://api.votre-app.com/oauth/token', [
    'grant_type'  => 'urn:ietf:params:oauth:grant-type:device_code',
    'client_id'   => $clientId,
    'device_code' => $deviceCode,
]);
```

Tant que l'utilisateur n'a pas approuvé, le serveur répond `authorization_pending` (ou `slow_down` si le *polling* est trop rapide). Dès l'approbation, `access_token` et `refresh_token` sont renvoyés.

<a name="password-grant-et-implicit-grant"></a>
### Password Grant et Implicit Grant

Conformément aux recommandations OAuth 2.1, le *Password Grant* et l'*Implicit Grant* sont **désactivés par défaut**. Si vous devez néanmoins les activer pour assurer la compatibilité avec une application existante, appelez dans le `boot()` de votre fournisseur de services :

```php
use BlitzPHP\Vollmacht\Vollmacht;

Vollmacht::enablePasswordGrant();
Vollmacht::enableImplicitGrant();
```

<a name="password-grant"></a>
#### Password Grant

Créez un client avec `php klinge vollmacht:client --password`, puis demandez un jeton via `POST /oauth/token` :

```php
$response = Http::asForm()->post('https://api.votre-app.com/oauth/token', [
    'grant_type'    => 'password',
    'client_id'     => $clientId,
    'client_secret' => $clientSecret,
    'username'      => 'alice@exemple.com',
    'password'      => 'secret',
    'scope'         => '*',
]);
```

Par défaut, `BlitzPHP\Vollmacht\Bridge\UserRepository` recherche l'utilisateur sur la colonne `email` et vérifie le mot de passe via le service `hashing` (`$user->getAuthPassword()`). Vous pouvez personnaliser cette logique en définissant une ou plusieurs de ces méthodes sur votre modèle/entité utilisateur :
- `findAndValidateForPassport(string $username, string $password, ClientEntityInterface $clientEntity)` : remplace entièrement la recherche et la validation ;
- `findForPassport(string $username, ClientEntityInterface $clientEntity)` : personnalise uniquement la recherche (ex. par `username` ou `phone`) ;
- `validateForPassportPasswordGrant(string $password): bool` : personnalise la vérification du mot de passe.

<a name="implicit-grant"></a>
#### Implicit Grant

Créez un client avec `php klinge vollmacht:client --implicit --redirect-uri="..."` et redirigez vers `/oauth/authorize` avec `response_type=token`. Le jeton d'accès sera retourné directement dans le fragment d'URL (`#access_token=...`). Pour les nouvelles applications SPA, privilégiez toujours **Authorization Code + PKCE** ou l'**authentification par cookie SPA**.

<a name="scopes-et-protection-des-routes"></a>
## Scopes et protection des routes

<a name="definir-les-scopes"></a>
### Définir les scopes

Les *scopes* permettent de restreindre précisément les actions qu'un jeton est autorisé à effectuer au nom d'un utilisateur ou d'un client.

Définissez-les soit dans `app/Config/vollmacht.php`, soit via `Vollmacht::tokensCan()` :

```php
use BlitzPHP\Vollmacht\Vollmacht;

Vollmacht::tokensCan([
    'profile:read'  => 'Consulter le profil utilisateur',
    'orders:read'   => 'Consulter les commandes',
    'orders:write'  => 'Créer et modifier des commandes',
    'orders:delete' => 'Supprimer des commandes',
]);

// Scopes accordés automatiquement lorsqu'aucun scope n'est demandé
Vollmacht::defaultScopes(['profile:read']);
```

Notez que le scope joker `'*'` accorde tous les droits. Toutefois, `ScopeRepository::finalizeScopes()` le rejette automatiquement pour les flux avec consentement utilisateur (`authorization_code`, `implicit`, `device_code`) et ne l'autorise que pour `password`, `personal_access` et `client_credentials`.

Lorsqu'un client demande l'endpoint public `GET /oauth/scopes` (si `registers_json_api_routes` est actif), `ScopeController::all` retourne la collection d'instances `BlitzPHP\Vollmacht\Scope` (propriétés `id` et `description`).

<a name="scopes-herites"></a>
### Scopes hérités (`ResolvesInheritedScopes`)

Si vous activez l'héritage des scopes, un scope parent accorde automatiquement les sous-scopes séparés par `:` :

```php
Vollmacht::$withInheritedScopes = true;
```

Avec cette option active, un jeton possédant le scope `orders` sera également autorisé pour `orders:read` et `orders:read:details` (via le trait `BlitzPHP\Vollmacht\Traits\ResolvesInheritedScopes`).

<a name="proteger-les-routes-avec-les-middlewares"></a>
### Protéger les routes avec les middlewares

Vollmacht fournit plusieurs middlewares prêts à l'emploi dans `BlitzPHP\Vollmacht\Middlewares` :

<div class="overflow-auto">

| Middleware / Alias | Classe | Rôle |
| --- | --- | --- |
| `'auth:vollmacht'` | `TokenAuth` + `TokenAuthenticator` | Authentifie la requête par jeton Bearer (ou cookie SPA) et charge l'utilisateur Schild. |
| `CheckToken` | `BlitzPHP\Vollmacht\Middlewares\CheckToken` | Vérifie que le jeton possède **tous** les scopes spécifiés (lève `MissingScopeException` sinon). |
| `CheckTokenForAnyScope` | `BlitzPHP\Vollmacht\Middlewares\CheckTokenForAnyScope` | Vérifie que le jeton possède **au moins un** des scopes spécifiés. |
| `EnsureClientIsResourceOwner` | `BlitzPHP\Vollmacht\Middlewares\EnsureClientIsResourceOwner` | Valide un jeton machine-à-machine (*Client Credentials*) et ses scopes éventuels. |
| `CreateFreshApiToken` | `BlitzPHP\Vollmacht\Middlewares\CreateFreshApiToken` | Attache le cookie JWT SPA aux réponses HTTP `GET` des utilisateurs connectés par session. |

</div>

`CheckToken`, `CheckTokenForAnyScope` et `EnsureClientIsResourceOwner` étendent la classe abstraite `BlitzPHP\Vollmacht\Middlewares\ValidateToken` et disposent de la méthode statique `using(...)` pour déclarer facilement les scopes requis dans `app/Config/routes.php` :

```php
use BlitzPHP\Facades\Route;
use BlitzPHP\Vollmacht\Middlewares\CheckToken;
use BlitzPHP\Vollmacht\Middlewares\CheckTokenForAnyScope;
use BlitzPHP\Vollmacht\Middlewares\EnsureClientIsResourceOwner;

Route::prefix('api')->middleware('auth:vollmacht')->group(function (): void {
    // Requiert uniquement d'être authentifié
    Route::get('me', 'Api\AccountController::me');

    // Requiert TOUS les scopes listés
    Route::post('orders', 'Api\OrderController::store')
        ->middleware(CheckToken::using('orders:read', 'orders:write'));

    // Requiert AU MOINS UN des scopes listés
    Route::get('orders', 'Api\OrderController::index')
        ->middleware(CheckTokenForAnyScope::using(['orders:read', 'orders:write']));
});

// Route machine-à-machine (Client Credentials)
Route::post('api/webhooks/sync', 'Api\SyncController::run')
    ->middleware(EnsureClientIsResourceOwner::using('orders:write'));
```

Si vous préférez utiliser des alias courts dans vos routes, vous pouvez déclarer `CheckToken` et `CheckTokenForAnyScope` dans `app/Config/middlewares.php` (voir [Middleware](/docs/{version}/middleware)).

<a name="verifier-les-scopes-dans-le-code"></a>
### Vérifier les scopes dans le code

Dans vos contrôleurs ou services, vous pouvez inspecter les permissions du jeton courant directement depuis l'utilisateur authentifié :

```php
$user = auth('vollmacht')->user();

if ($user->tokenCan('orders:write')) {
    // Le jeton autorise la création/modification de commandes
}

if ($user->tokenCant('orders:delete')) {
    return response()->json(['message' => 'Scope insuffisant'], 403);
}

// Accéder à l'instance du jeton courant (AccessToken ou TransientToken)
$token = $user->currentAccessToken(); // ou $user->token()
```

<a name="authentification-spa-avec-cookie"></a>
## Authentification SPA / JavaScript avec cookie

Si votre interface JavaScript (Vue, React, [Inertia](/docs/{version}/inertia), etc.) est servie sur le même domaine (ou sous-domaine) que votre API BlitzPHP, il n'est pas nécessaire de stocker des jetons OAuth2 dans `localStorage`. Vollmacht peut émettre automatiquement un **cookie JWT chiffré et `HttpOnly`** pour les utilisateurs déjà authentifiés par session Schild.

<a name="activer-createfreshapitoken"></a>
### Activer le middleware `CreateFreshApiToken`

Ajoutez `BlitzPHP\Vollmacht\Middlewares\CreateFreshApiToken` au groupe de middlewares de vos routes Web (dans `app/Config/middlewares.php` ou directement sur vos routes Web) :

```php
use BlitzPHP\Vollmacht\Middlewares\CreateFreshApiToken;

// Utilise le guard par défaut, ou un guard spécifique avec ::using()
Route::middleware(['web', CreateFreshApiToken::using('session')])->group(function (): void {
    Route::get('/dashboard', 'DashboardController::index');
});
```

Lorsqu'un utilisateur connecté effectue une requête `GET` sur une route protégée par ce middleware, `ApiTokenCookieFactory` génère un JWT signé contenant :
- `sub` : l'identifiant de l'utilisateur ;
- `csrf` : le jeton CSRF de la session courante ;
- `exp` : la date d'expiration basée sur la configuration `cookie`.

Ce JWT est placé dans un cookie `HttpOnly` nommé `blitz_vollmacht_token` (personnalisable via `Vollmacht::cookie('mon_cookie')`).

<a name="appels-api-depuis-le-frontend-et-csrf"></a>
### Appels API depuis le frontend et protection CSRF

Lorsque votre frontend JavaScript envoie des requêtes vers vos routes API protégées par `'auth:vollmacht'`, `TokenAuthenticator` détecte le cookie `blitz_vollmacht_token` en l'absence d'en-tête `Authorization: Bearer`, le déchiffre, vérifie la signature JWT ainsi que la correspondance avec l'en-tête **`X-CSRF-TOKEN`** ou **`X-XSRF-TOKEN`**, puis connecte l'utilisateur.

Assurez-vous donc que votre client HTTP JavaScript (Axios, `fetch`) transmet les cookies (`withCredentials: true`) et l'en-tête `X-CSRF-TOKEN` (ou `X-XSRF-TOKEN`) :

```js
axios.defaults.withCredentials = true;
axios.defaults.headers.common['X-CSRF-TOKEN'] = document
    .querySelector('meta[name="csrf-token"]')
    .getAttribute('content');
```

Une route spéciale `POST /oauth/token/refresh` (`TransientTokenController::refresh`) permet également de régénérer le cookie manuellement si besoin. Lorsqu'un utilisateur se déconnecte (`schild:logout`), `VollmachtProvider::deleteCookieOnLogout()` supprime automatiquement le cookie.

Options de personnalisation disponibles sur `Vollmacht` :
- `Vollmacht::cookie('nom_cookie')` : change le nom du cookie JWT ;
- `Vollmacht::ignoreCsrfToken()` : désactive la vérification CSRF dans le cookie JWT (déconseillé en production) ;
- `Vollmacht::withCookieSerialization()` / `Vollmacht::withoutCookieSerialization()` : active ou désactive la désérialisation lors du déchiffrement du cookie ;
- `Vollmacht::withCookieEncryption()` / `Vollmacht::withoutCookieEncryption()` : active ou désactive le déchiffrement applicatif du cookie ;
- `Vollmacht::encryptTokensUsing(fn (EncrypterInterface $encrypter) => ...)` : personnalise la clé de signature du cookie JWT.

<a name="particularite-de-transienttoken"></a>
### Particularité de `TransientToken`

Un utilisateur authentifié via le cookie SPA reçoit une instance de `BlitzPHP\Vollmacht\TransientToken` plutôt qu'un `AccessToken` persistant :
- `$user->currentAccessToken()->transient()` retourne `true` ;
- `can(string $scope)` retourne toujours `true` (et `cant()` toujours `false`), car l'utilisateur agit directement depuis sa propre session applicative.

<a name="tests-avec-vollmacht"></a>
## Tests avec Vollmacht

Dans vos suites de tests [Kahlan](/docs/{version}/tests), la méthode `Vollmacht::actingAs()` permet de simuler un utilisateur authentifié avec un ensemble précis de scopes, sans avoir à générer un véritable jeton JWT en base de données :

```php
<?php

use App\Entities\User;
use BlitzPHP\Vollmacht\Vollmacht;

describe('API Commandes', function (): void {
    it('autorise la création de commande avec le scope orders:write', function (): void {
        $user = User::factory()->create();

        Vollmacht::actingAs($user, ['orders:read', 'orders:write']);

        expect(auth('vollmacht')->user()->id)->toBe($user->id);
        expect(auth('vollmacht')->user()->tokenCan('orders:write'))->toBe(true);
        expect(auth('vollmacht')->user()->tokenCant('orders:delete'))->toBe(true);
    });
});
```

Signature complète de `Vollmacht::actingAs()` :

```php
Vollmacht::actingAs(
    OAuthenticatable $user,
    array $scopes = [],
    ?Client $client = null,
): OAuthenticatable
```

En interne, `Vollmacht::actingAs()` instancie un `BlitzPHP\Vollmacht\AccessToken` contenant `oauth_client_id`, `oauth_user_id` et `oauth_scopes`, l'attache à l'utilisateur via `withAccessToken()`, puis appelle `auth('vollmacht')->login($user)`.

> **Note**  
> Vollmacht ne fournit pas de méthode `actingAsClient()` pour les routes protégées par `EnsureClientIsResourceOwner`. Pour tester une route *Client Credentials*, obtenez un véritable jeton via `POST /oauth/token` avec un client de test créé en base de données, ou utilisez les doublures Kahlan (`Double` / `allow`) sur `League\OAuth2\Server\ResourceServer`.

<a name="reference-rapide-de-la-classe-vollmacht"></a>
## Référence rapide de la classe `Vollmacht`

<div class="overflow-auto">

| Méthode / Propriété | Description |
| --- | --- |
| `Vollmacht::tokensCan(array $scopes)` | Déclare les scopes disponibles (`['id' => 'Description']`). |
| `Vollmacht::defaultScopes(array\|string\|null $scopes = null)` | Définit ou récupère les scopes appliqués par défaut. |
| `Vollmacht::scopes()` / `Vollmacht::scopeIds()` | Retourne les `Scope` déclarés ou uniquement leurs identifiants. |
| `Vollmacht::hasScope(string $id)` / `Vollmacht::validScopes(array $scopes)` | Vérifie l'existence d'un scope ou filtre une liste de scopes valides. |
| `Vollmacht::tokensExpireIn($date = null)` | Définit ou lit la durée de vie des *Access Tokens* (`P1Y` par défaut). |
| `Vollmacht::refreshTokensExpireIn($date = null)` | Définit ou lit la durée de vie des *Refresh Tokens* (`P1Y` par défaut). |
| `Vollmacht::personalAccessTokensExpireIn($date = null)` | Définit ou lit la durée de vie des *Personal Access Tokens* (`P1Y` par défaut). |
| `Vollmacht::clientCredentialsTokensExpireIn($date = null)` | Définit ou lit la durée de vie des jetons *Client Credentials*. |
| `Vollmacht::enablePasswordGrant()` / `Vollmacht::enableImplicitGrant()` | Active les types d'octroi *Password* et *Implicit*. |
| `Vollmacht::loadKeysFrom(string $path)` / `Vollmacht::keyPath(string $file)` | Définit ou résout le dossier contenant les clés RSA. |
| `Vollmacht::ignoreRoutes()` | Désactive l'enregistrement automatique des routes OAuth2. |
| `Vollmacht::actingAs(OAuthenticatable $user, array $scopes = [], ?Client $client = null)` | Authentifie un utilisateur avec un jeton simulé pour les tests. |
| `Vollmacht::cookie(?string $cookie = null)` | Définit ou lit le nom du cookie JWT SPA (`blitz_vollmacht_token`). |
| `Vollmacht::ignoreCsrfToken(bool $ignore = true)` | Désactive la vérification CSRF pour le cookie JWT SPA. |
| `Vollmacht::encryptTokensUsing(?Closure $callback)` | Personnalise la clé de chiffrement/signature des jetons cookies. |
| `Vollmacht::useClientModel(...)` / `useTokenModel(...)` / `useAuthCodeModel(...)` / `useRefreshTokenModel(...)` / `useDeviceCodeModel(...)` | Remplace les entités Wolke utilisées par défaut. |
| `Vollmacht::$withInheritedScopes` | Active (`true`) ou désactive (`false`, défaut) l'héritage des scopes séparés par `:`. |
| `Vollmacht::$revokeRefreshTokenAfterUse` | Révoque (`true`, défaut) ou conserve le *Refresh Token* après utilisation. |
| `Vollmacht::$validateKeyPermissions` | Active (`true`, défaut) ou désactive la vérification des permissions des clés RSA. |

</div>
