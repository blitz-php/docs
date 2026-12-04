---
title: Authentification
---

<a name="introduction"></a>
## Introduction

Le système d'authentification de Schild repose sur une architecture découplée qui sépare l'interface publique (`BlitzPHP\Schild\Auth`), la fabrique d'authentificateurs (`Authentication`), les pilotes d'authentification implémentant `AuthenticatorInterface` et l'objet de retour standardisé `Result`.

<a name="architecture-auth-authentication-result"></a>
## Fonctionnement de `Auth`, `Authentication` et `Result`

<a name="la-classe-auth"></a>
### La classe `Auth`

La classe `BlitzPHP\Schild\Auth` (accessible via `auth()` ou `service('auth')`) agit comme point d'entrée unique. Elle s'appuie sur `BlitzPHP\Schild\Authentication\Authentication` pour instancier et mettre en cache l'authentificateur demandé selon la clé `auth.authenticators` et l'alias `auth.default_authenticator`.

```php
<?php

// Utilise l'authentificateur par défaut ('session')
$auth = auth();

// Sélectionne explicitement l'authentificateur 'tokens'
$tokensAuth = auth('tokens');

// Ou via setAuthenticator()
auth()->setAuthenticator('session');

// Récupérer l'instance de AuthenticatorInterface sous-jacente
$authenticator = auth('session')->getAuthenticator();
```

Toutes les méthodes spécifiques d'un authentificateur (comme `attempt()`, `check()`, `login()`, `loginById()`, `logout()`, `remember()`, `forget()`, `recordActiveDate()`) sont relayées dynamiquement par `Auth::__call()` vers l'authentificateur actif.

<a name="la-classe-result"></a>
### La classe `Result`

Les opérations de vérification d'identifiants (`attempt()` et `check()`) retournent systématiquement une instance de `BlitzPHP\Schild\Result`. Cet objet expose trois méthodes :

- `isOK(): bool` : indique si l'authentification ou la vérification a réussi.
- `reason(): ?string` : fournit le message explicatif de l'échec lorsque `isOK()` vaut `false`.
- `extraInfo(): string|User|null` : en cas de succès d'authentification, contient l'entité `BlitzPHP\Schild\Entities\User` correspondante ; lors d'une validation de mot de passe qui échoue, peut contenir une chaîne de suggestion.

```php
<?php

$result = auth()->attempt([
    'email'    => 'john@example.com',
    'password' => 'Secret123!',
]);

if (! $result->isOK()) {
    return redirect()->back()->withErrors($result->reason());
}

/** @var \BlitzPHP\Schild\Entities\User $user */
$user = $result->extraInfo();
```

<a name="authentificateurs"></a>
## Authentificateurs

Tous les authentificateurs implémentent `BlitzPHP\Schild\Authentication\AuthenticatorInterface` et étendent généralement `BlitzPHP\Schild\Authentication\Authenticators\BaseAuthenticator`. Les authentificateurs disponibles par défaut sont configurés dans `app/Config/auth.php` :

```php
'authenticators' => [
    'tokens'  => \BlitzPHP\Schild\Authentication\Authenticators\AccessTokens::class,
    'session' => \BlitzPHP\Schild\Authentication\Authenticators\Session::class,
    'hmac'    => \BlitzPHP\Schild\Authentication\Authenticators\HmacSha256::class,
    // 'jwt'  => \BlitzPHP\Schild\Authentication\Authenticators\JWT::class,
],
```

<a name="authentificateur-session"></a>
### L'authentificateur `Session`

`BlitzPHP\Schild\Authentication\Authenticators\Session` est l'authentificateur par défaut pour les applications Web. Il gère l'état de l'utilisateur connecté entre les requêtes HTTP en stockant ses informations dans la [session](/docs/{version}/session) sous la clé configurée dans `auth.session.field` (`'user'` par défaut).

Lors de son cycle de vie, l'authentificateur `Session` distingue quatre états internes :

- **Inconnu** (`STATE_UNKNOWN`) : l'état n'a pas encore été évalué pour la requête courante.
- **Anonyme** (`STATE_ANONYMOUS`) : aucun utilisateur connecté ni jeton *Remember Me* valide (`$authenticator->isAnonymous()` retourne `true`).
- **En attente** (`STATE_PENDING`) : l'utilisateur a passé la première étape (inscription ou mot de passe) mais doit finaliser une [action d'authentification](/docs/{version}/schild-actions) comme l'activation par email ou le 2FA (`$authenticator->isPending()` retourne `true`, tandis que `loggedIn()` retourne `false`).
- **Connecté** (`STATE_LOGGED_IN`) : l'utilisateur est entièrement authentifié (`$authenticator->loggedIn()` retourne `true`).

En cas d'état `STATE_PENDING`, vous pouvez récupérer l'utilisateur en attente et le message associé :

```php
<?php

/** @var \BlitzPHP\Schild\Authentication\Authenticators\Session $sessionAuth */
$sessionAuth = auth('session')->getAuthenticator();

if ($sessionAuth->isPending()) {
    $pendingUser = $sessionAuth->getPendingUser();
    $message     = $sessionAuth->getPendingMessage();
}
```

<a name="chaine-d-authentification"></a>
### La chaîne d'authentification (`ChainAuth`)

Si votre application accepte plusieurs mécanismes d'authentification sur les mêmes routes (par exemple une session Web **ou** un jeton API `Bearer` **ou** une signature HMAC), vous pouvez utiliser la chaîne d'authentification.

Dans `app/Config/auth.php`, définissez l'ordre de priorité dans `authentication_chain` :

```php
'authentication_chain' => [
    'session',
    'tokens',
    'hmac',
    // 'jwt',
],
```

Lorsque le middleware `ChainAuth` (`auth:chain` ou `chain`) s'exécute, il teste chaque alias de `authentication_chain` dans l'ordre via `auth($alias)->loggedIn()`. Dès qu'un authentificateur valide l'utilisateur :

1. Il bascule l'authentificateur actif global sur cet alias via `auth()->setAuthenticator($alias)`.
2. Il met à jour `last_active` si `auth.record_active_date` vaut `true`.
3. Il laisse la requête poursuivre vers le contrôleur.

Si aucun authentificateur de la chaîne ne réussit, le middleware redirige vers la route `login`.

<a name="methodes-d-authentification"></a>
## Méthodes d'authentification

<a name="attempt-et-check"></a>
### `attempt()` et `check()`

La méthode `check(array $credentials): Result` vérifie que les identifiants fournis correspondent à un utilisateur existant et que le mot de passe est valide, **sans** connecter l'utilisateur ni créer de session :

```php
<?php

$result = auth()->check([
    'email'    => 'john@example.com',
    'password' => 'Secret123!',
]);

if ($result->isOK()) {
    // Les identifiants sont valides, mais l'utilisateur n'est pas connecté
    $user = $result->extraInfo();
}
```

> **Note**  
> Lors de l'appel à `check()`, si la configuration de hachage (`hash_algorithm`, `hash_cost`, etc.) a changé depuis le dernier enregistrement du mot de passe, Schild re-hache automatiquement le mot de passe de l'utilisateur en base de données.

La méthode `attempt(array $credentials): Result` effectue la vérification via `check()`, puis réalise l'ensemble du processus de connexion :

1. Si `check()` échoue : enregistre la tentative échouée dans la table `auth_logins` et déclenche l'événement `schild:failedLogin`.
2. Si l'utilisateur est [banni](/docs/{version}/schild-bannir-les-utilisateurs) (`$user->isBanned()`) : annule la connexion et retourne un `Result` en échec avec le motif du bannissement.
3. Met à jour `last_used_at` sur l'identité `email_password` de l'utilisateur.
4. Démarre une éventuelle [action post-authentification](/docs/{version}/schild-actions) configurée pour `'login'`.
5. Régénère l'identifiant de session, ajoute les en-têtes `noCache()`, enregistre la tentative réussie dans `auth_logins` et émet le cookie *Remember Me* si demandé.
6. Si aucune action n'est requise, finalise la connexion et déclenche l'événement `schild:login`.

Les clés acceptées dans `$credentials` dépendent de `auth.valid_fields` (par défaut `['email']`, auquel s'ajoute `'password'`).

<a name="login-et-loginbyid"></a>
### `login()` et `loginById()`

Pour connecter un utilisateur manuellement sans mot de passe (par exemple après une authentification OAuth ou dans un test) :

```php
<?php

// Connecter une entité User existante
auth()->login($user);

// Ou connecter directement via l'ID utilisateur
auth()->loginById(42);
```

> **Attention**  
> Avec l'authentificateur `Session`, `login()` lève une `BlitzPHP\Schild\Exceptions\LogicException` si un utilisateur est déjà en session ou si une action d'authentification est en attente pour cet utilisateur. Dans un flux personnalisé avec actions, utilisez plutôt `$authenticator->startLogin($user)` puis `$authenticator->completeLogin($user)`.

<a name="logout"></a>
### `logout()`

La méthode `logout()` déconnecte l'utilisateur courant :

```php
<?php

auth()->logout();
```

Avec l'authentificateur `Session`, `logout()` supprime les clés de session, régénère l'ID de session (tout en préservant le mécanisme de session pour permettre les messages flash), purge les jetons *Remember Me* de l'utilisateur dans `auth_remember_tokens`, déclenche l'événement `schild:logout` et réinitialise l'état interne à anonyme.

<a name="remember-et-forget"></a>
### `remember()` et `forget()`

Pour activer la reconnexion persistante (« Se souvenir de moi »), chaînez `remember()` avant `attempt()` :

```php
<?php

$remember = $this->request->boolean('remember');

$result = auth('session')->remember($remember)->attempt($credentials);
```

Lorsque `auth.session.allow_remembering` est activé dans `app/Config/auth.php`, Schild génère un couple *sélecteur / validateur* (`selector:validator`), stocke le hachage SHA-256 du validateur en base de données (`auth_remember_tokens`) avec sa date d'expiration (`auth.session.remember_length`, 30 jours par défaut), et place un cookie `HttpOnly` nommé selon `auth.session.remember_cookie_name` (`'remember'` par défaut).

À chaque reconnexion automatique via ce cookie, le validateur est régénéré par sécurité. Schild effectue également de manière probabiliste (20 % des requêtes d'émission) une purge des jetons expirés.

Pour invalider tous les jetons *Remember Me* d'un utilisateur (sur tous ses appareils), utilisez `forget()` :

```php
<?php

// Pour l'utilisateur actuellement connecté
auth()->forget();

// Ou pour un utilisateur spécifique
auth()->forget($user);
```

<a name="connexion-par-lien-magique"></a>
## Connexion par lien magique (`MagicLinkController`)

Schild propose nativement une connexion sans mot de passe par lien magique envoyé par e-mail (utile aussi bien comme alternative à la réinitialisation de mot de passe que comme méthode de connexion principale).

Ce comportement est contrôlé dans `app/Config/auth.php` :

```php
'allow_magic_link_logins' => true,
'magic_link_lifetime'     => HOUR, // Durée de validité en secondes
```

Le flux géré par `BlitzPHP\Schild\Controllers\MagicLinkController` se déroule en trois étapes :

1. **Formulaire (`GET /login/magic-link`, route `magic-link`)** : affiche le formulaire de saisie d'adresse email (`auth.views.magic-link-login`).
2. **Envoi du lien (`POST /login/magic-link`)** :
   - Valide l'email et recherche l'utilisateur correspondant via le `user_provider`.
   - Supprime les anciens jetons `magic-link` de cet utilisateur dans `auth_identities`.
   - Génère un jeton aléatoire de 20 caractères (`Text::random(20)`) enregistré avec une date d'expiration basée sur `auth.magic_link_lifetime`.
   - Envoie l'email (`auth.views.magic-link-email`) contenant le lien vers `verify-magic-link?token=...`, puis affiche la vue `magic-link-message`.
3. **Vérification (`GET /login/verify-magic-link`, route `verify-magic-link`)** :
   - Rejette les robots (`$this->request->userAgent()->isRobot()`).
   - Recherche l'identité par secret et la supprime immédiatement (lien à usage unique).
   - Vérifie si le jeton existe et n'est pas expiré ; en cas d'échec, enregistre la tentative et déclenche l'événement `schild:magicLink.failedLogin`.
   - Vérifie les actions en attente (activation de compte ou action `login` comme la 2FA).
   - Connecte l'utilisateur via `loginById()`, enregistre la tentative réussie dans `auth_logins`, déclenche l'événement `schild:magicLogin` et redirige vers `auth.loginRedirect`.

> **Note**  
> Pour que les liens magiques fonctionnent, assurez-vous que votre configuration d'[envoi d'email](/docs/{version}/email) (`app/Config/mail.php`) est correctement renseignée.

<a name="middlewares-d-authentification"></a>
## Middlewares d'authentification

Schild enregistre automatiquement ses middlewares dans `BlitzPHP\Schild\Config\Registrar::middlewares()`. Voici les middlewares dédiés à l'authentification :

<div class="overflow-auto">

| Alias         | Classe                                               | Rôle                                                                                          |
|---------------|------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| `auth`        | `BlitzPHP\Schild\Middlewares\AuthMiddleware`         | Middleware générique déléguant au garde configuré (ex. `auth:session`, `auth:tokens`, `auth:jwt`). |
| `guest`       | `BlitzPHP\Schild\Middlewares\Guest`                  | Autorise uniquement les visiteurs non connectés ; redirige vers `/` sinon.                    |
| `auth-rates`  | `BlitzPHP\Schild\Middlewares\AuthRates`              | Limite à **10 requêtes par minute** par adresse IP (retourne HTTP 429 en cas de dépassement). |
| `force-reset` | `BlitzPHP\Schild\Middlewares\ForcePasswordReset`     | Redirige l'utilisateur connecté vers `forcePasswordResetRedirect` si `requiresPasswordReset()`. |
| `session`     | `BlitzPHP\Schild\Middlewares\SessionAuth`            | Garde Session (rétrocompatibilité : préférez `auth:session`).                                 |
| `tokens`      | `BlitzPHP\Schild\Middlewares\TokenAuth`              | Garde AccessTokens (rétrocompatibilité : préférez `auth:tokens`).                             |
| `hmac`        | `BlitzPHP\Schild\Middlewares\HmacAuth`               | Garde HMAC-SHA256 (rétrocompatibilité : préférez `auth:hmac`).                                |
| `chain`       | `BlitzPHP\Schild\Middlewares\ChainAuth`              | Garde chaîne d'authentification (rétrocompatibilité : préférez `auth:chain`).                 |
| `jwt`         | `BlitzPHP\Schild\Middlewares\JWTAuth`                | Garde JWT (rétrocompatibilité : préférez `auth:jwt`).                                         |

</div>

<a name="detail-des-middlewares"></a>
### Fonctionnement détaillé

- **`AuthMiddleware` (`auth`)** : utilise le paramètre `guard` passé au middleware (par exemple `'auth:session'` ou `'auth:tokens'`), sinon `auth.default_authenticator`, sinon `'session'`. Vous pouvez enregistrer ou remplacer des gardes personnalisés via `AuthMiddleware::guard('mon_garde', MonMiddleware::class)` ou la clé `auth.guards` dans `app/Config/auth.php`.
- **`SessionAuth`** : vérifie `$authenticator->loggedIn()`. Si l'utilisateur est connecté :
  - met à jour `last_active` si `auth.record_active_date` vaut `true` ;
  - déconnecte immédiatement l'utilisateur s'il est banni (`isBanned()`) ;
  - vérifie `isActivated()` et lance l'action d'inscription ou déconnecte l'utilisateur s'il est inactif.
  Si `$authenticator->isPending()`, il redirige vers `auth-action-show`. Sinon, il mémorise l'URL courante en session (`beforeLoginUrl` et `intendedUrl`) et redirige vers la route `login`.
- **`Guest` (`guest`)** : accepte un paramètre optionnel d'authentificateur (`guest:session`). Si l'utilisateur est déjà connecté, il est redirigé vers `'/'`.
- **`AuthRates` (`auth-rates`)** : utilise le service `throttler` avec un plafond de 10 tentatives par minute par IP (`$request->clientIp()`). Idéal sur les routes `POST` de connexion, d'inscription et de lien magique.

```php
<?php

// Exemple d'application combinée des middlewares sur vos routes
$routes->post('login', 'LoginController::loginAction', ['middleware' => 'auth-rates']);
$routes->get('dashboard', 'DashboardController::index', ['middleware' => ['auth:session', 'force-reset']]);
$routes->get('api/profile', 'Api\ProfileController::show', ['middleware' => 'auth:chain']);
```

<a name="validation-des-mots-de-passe"></a>
## Validation et sécurité des mots de passe

<a name="service-passwords"></a>
### Le service `Passwords`

Le service `passwords` (`BlitzPHP\Schild\Authentication\Passwords`) centralise le hachage, la vérification et la validation des mots de passe :

```php
<?php

$passwords = service('passwords');

// Hacher un mot de passe selon la config (auth.hash_algorithm, hash_cost, etc.)
$hash = $passwords->hash('MonMotDePasseFort!2026');

// Vérifier un mot de passe contre un hash
$valide = $passwords->verify('MonMotDePasseFort!2026', $hash);

// Vérifier si un hash doit être régénéré suite à un changement de configuration
$aRehacher = $passwords->needsRehash($hash);

// Valider un mot de passe par rapport à tous les validateurs configurés
$result = $passwords->check('MonMotDePasseFort!2026', $user);
if (! $result->isOK()) {
    echo $result->reason();    // Raison de l'échec
    echo $result->extraInfo(); // Suggestion pour l'utilisateur
}
```

La méthode statique `Passwords::getMaxLengthRule()` retourne `'max:72'` lorsque `auth.hash_algorithm` vaut `PASSWORD_BCRYPT` (limite technique de Bcrypt en octets), et `'max:255'` pour les autres algorithmes.

<a name="validateurs-de-mot-de-passe"></a>
### Validateurs de mot de passe

Lors de l'appel à `Passwords::check($password, $user)`, le mot de passe est testé successivement par chaque classe déclarée dans `auth.password_validators`. Dès qu'un validateur échoue, la vérification s'arrête et retourne son `Result`.

Quatre validateurs sont fournis nativement dans `BlitzPHP\Schild\Authentication\Passwords` :

- **`CompositionValidator`** : vérifie que la longueur du mot de passe (en UTF-8 via `mb_strlen`) est supérieure ou égale à `auth.minimum_password_length` (8 caractères par défaut, conformément aux directives NIST).
- **`NothingPersonalValidator`** : empêche la présence d'informations personnelles dans le mot de passe :
  - compare avec le `username`, l'`email` (ainsi que sa partie locale et son domaine) et les champs supplémentaires configurés dans `auth.personal_fields` (ex. `['firstname', 'lastname']`) ;
  - vérifie le taux de similarité entre le mot de passe et le nom d'utilisateur via `similar_text()` contre le seuil `auth.max_similarity` (50 % par défaut ; définissez à `0` pour désactiver cette vérification de similarité).
- **`DictionaryValidator`** : compare le mot de passe à un dictionnaire interne (`_dictionary.txt`) regroupant environ 65 000 mots de passe courants compilés par InfoSec.
- **`PwnedValidator`** : vérifie de manière sécurisée (via le modèle *k-Anonymity*, en n'envoyant que les 5 premiers caractères du hash SHA-1 à `https://api.pwnedpasswords.com/range/`) si le mot de passe a été exposé lors de fuites de données connues. Nécessite le package `blitz-php/http-client` et est commenté par défaut dans `app/Config/auth.php`.

Pour créer votre propre validateur de mot de passe, implémentez `BlitzPHP\Schild\Authentication\Passwords\ValidatorInterface` (en étendant `BaseValidator`) et ajoutez la classe dans `auth.password_validators` :

```php
<?php

namespace App\Authentication\Passwords;

use BlitzPHP\Schild\Authentication\Passwords\BaseValidator;
use BlitzPHP\Schild\Authentication\Passwords\ValidatorInterface;
use BlitzPHP\Schild\Entities\User;
use BlitzPHP\Schild\Result;

class NoSpacesValidator extends BaseValidator implements ValidatorInterface
{
    public function check(string $password, ?User $user = null): Result
    {
        if (str_contains($password, ' ')) {
            return new Result([
                'success'   => false,
                'reason'    => 'Le mot de passe ne doit pas contenir d\'espaces.',
                'extraInfo' => 'Supprimez les espaces de votre mot de passe.',
            ]);
        }

        return new Result(['success' => true]);
    }
}
```

<a name="regles-de-validation-schild"></a>
### Règles de validation `StrongPassword` et `CurrentPassword`

Schild fournit deux règles de [validation](/docs/{version}/validation) auto-découvertes dans `BlitzPHP\Schild\Rules`, utilisables directement dans vos formulaires personnalisés (changement de mot de passe, création de compte admin, etc.) :

1. **`StrongPassword`** (nom de règle `strong_password` ou `Rule::strongPassword()`) :
   - Vérifie d'abord la complexité (`Rule::password(1)->strong()` : majuscules, minuscules, chiffres et symboles).
   - Exécute ensuite `service('passwords')->check($value, $user)` avec l'ensemble des validateurs configurés dans `auth.password_validators`.
   - Accepte un paramètre optionnel `guard` (par exemple `strong_password:session`) pour récupérer l'utilisateur connecté s'il existe ; sinon, il construit une entité `User` temporaire à partir de la requête HTTP pour alimenter `NothingPersonalValidator`.

2. **`CurrentPassword`** (nom de règle `current_password` ou `Rule::currentPassword()`) :
   - Vérifie que la valeur saisie correspond au mot de passe actuel de l'utilisateur connecté (et procède au re-hachage si nécessaire).
   - Accepte un paramètre optionnel `guard` (par exemple `current_password:session`).

```php
<?php

use BlitzPHP\Validation\Rule;
use BlitzPHP\Validation\Validator;

$validated = Validator::validate($this->request->post(), [
    'old_password' => ['required', Rule::currentPassword()],
    'new_password' => ['required', 'min:8', Rule::strongPassword()],
    // Ou sous forme de chaîne :
    // 'old_password' => 'required|current_password:session',
    // 'new_password' => 'required|min:8|strong_password:session',
]);
```
