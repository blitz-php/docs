---
title: Prise en main
---

<a name="introduction"></a>
## Introduction

Une fois Schild installé et les migrations exécutées (voir le chapitre [Démarrer](/docs/{version}/schild)), vous pouvez immédiatement enregistrer les routes d'authentification, créer des utilisateurs et protéger vos pages à l'aide des middlewares et helpers fournis par le package.

<a name="routes-schild"></a>
## Enregistrer les routes Schild

Pour activer les écrans d'inscription, de connexion, de déconnexion, de lien magique et d'actions post-authentification, appelez la méthode `routes()` sur le helper `auth()` (ou `service('auth')`) dans votre fichier `app/Config/routes.php` (ou `routes/web.php`) :

```php
<?php

auth()->routes($routes);
```

La méthode `Auth::routes()` accepte un second argument optionnel `$config` permettant de personnaliser les routes enregistrées :

- `prefix` : ajoute un préfixe d'URI à toutes les routes Schild (par défaut `'/'`).
- `namespace` : modifie le namespace des contrôleurs ciblés (par défaut `'BlitzPHP\Schild\Controllers'`).
- `only` : n'enregistre que les groupes de routes spécifiés.
- `except` : enregistre toutes les routes sauf les groupes spécifiés.

```php
<?php

// Préfixer les routes avec /compte et exclure l'inscription
auth()->routes($routes, [
    'prefix' => 'compte',
    'except' => ['register'],
]);

// Ou n'activer que la connexion et la déconnexion avec vos propres contrôleurs
auth()->routes($routes, [
    'namespace' => 'App\Controllers\Auth',
    'only'      => ['login', 'logout'],
]);
```

> **Attention**  
> Les options `only` et `except` sont mutuellement exclusives. Si vous passez les deux simultanément dans `$config`, une `InvalidArgumentException` sera levée.

<a name="liste-des-routes-generees"></a>
### Liste des routes générées

Le tableau ci-dessous récapitule l'ensemble des routes déclarées par `BlitzPHP\Schild\Config\Registrar::routes()` :

<div class="overflow-auto">

| Clé (`only`/`except`) | Méthode | URI                        | Contrôleur et méthode               | Nom de route         |
|-----------------------|---------|----------------------------|-------------------------------------|----------------------|
| `register`            | `GET`   | `register`                 | `RegisterController::registerView`  | `register`           |
| `register`            | `POST`  | `register`                 | `RegisterController::registerAction`| —                    |
| `login`               | `GET`   | `login`                    | `LoginController::loginView`        | `login`              |
| `login`               | `POST`  | `login`                    | `LoginController::loginAction`      | —                    |
| `magic-link`          | `GET`   | `login/magic-link`         | `MagicLinkController::loginView`    | `magic-link`         |
| `magic-link`          | `POST`  | `login/magic-link`         | `MagicLinkController::loginAction`  | —                    |
| `magic-link`          | `GET`   | `login/verify-magic-link`  | `MagicLinkController::verify`       | `verify-magic-link`  |
| `logout`              | `GET`   | `logout`                   | `LoginController::logoutAction`     | `logout`             |
| `auth-actions`        | `GET`   | `auth/a/show`              | `ActionController::show`            | `auth-action-show`   |
| `auth-actions`        | `POST`  | `auth/a/handle`            | `ActionController::handle`          | `auth-action-handle` |
| `auth-actions`        | `POST`  | `auth/a/verify`            | `ActionController::verify`          | `auth-action-verify` |

</div>

<a name="inscription-connexion-et-deconnexion"></a>
## Inscription, connexion et déconnexion

Une fois les routes enregistrées, votre application dispose immédiatement des flux Web complets :

- **Inscription (`/register`)** : `RegisterController` valide les champs (`username`, `email`, `password`, `password_confirmation`), crée l'utilisateur ainsi que son identité `email_password`, l'ajoute au groupe par défaut défini dans `auth-groups.default_group`, puis lance une éventuelle action d'activation ou connecte directement l'utilisateur. Vous pouvez désactiver les inscriptions à tout moment en passant `'allow_registration' => false` dans `app/Config/auth.php`.
- **Connexion (`/login`)** : `LoginController` vérifie les identifiants selon les champs autorisés dans `auth.valid_fields` (`email` par défaut, et/ou `username`), prend en charge la case à cocher `remember` si `session.allow_remembering` vaut `true`, et redirige l'utilisateur vers l'URL demandée avant la connexion (stockée en session dans `beforeLoginUrl`) ou vers `redirects.login`.
- **Déconnexion (`/logout`)** : `LoginController::logoutAction()` déconnecte l'utilisateur, détruit les données de session, régénère l'identifiant de session, supprime ses jetons *Remember Me* et le redirige vers `redirects.logout` (par défaut `'login'`).

<a name="helpers-et-verification-de-session"></a>
## Helpers et vérification de session

Schild charge automatiquement deux fonctions globales définies dans `src/Config/helpers.php` :

- `auth(?string $alias = null): BlitzPHP\Schild\Auth` : retourne l'instance partagée du service `auth`, configurée le cas échéant avec l'alias d'authentificateur demandé (`'session'`, `'tokens'`, `'hmac'`, `'jwt'`, etc.).
- `user_id(): int|string|null` : retourne l'identifiant de l'utilisateur actuellement connecté, ou `null` si aucun utilisateur n'est authentifié.

Voici comment vérifier l'état de connexion et manipuler l'utilisateur courant dans vos contrôleurs ou vos vues :

```php
<?php

// Vérifier si un utilisateur est connecté
if (auth()->loggedIn()) {
    // Récupérer l'entité BlitzPHP\Schild\Entities\User courante
    $user = auth()->user();

    echo $user->id;       // Équivalent à user_id() ou auth()->id()
    echo $user->username;
    echo $user->email;
}

// Vérifier rapidement l'ID de l'utilisateur connecté
if ($id = user_id()) {
    // L'utilisateur #$id est connecté
}
```

Vous pouvez également utiliser un authentificateur spécifique à la volée en passant son alias à `auth()` :

```php
<?php

// Vérifier l'authentification via jeton d'accès personnel
if (auth('tokens')->loggedIn()) {
    $apiUser = auth('tokens')->user();
}
```

> **Note**  
> Dans un contrôleur, l'entité retournée par `auth()->user()` met également à disposition les méthodes `$user->lastLogin()` et `$user->previousLogin()` pour consulter l'historique de connexion (`BlitzPHP\Schild\Entities\Login`).

<a name="proteger-vos-routes"></a>
## Protéger vos routes

Schild enregistre automatiquement ses [middlewares](/docs/{version}/middleware) auprès de BlitzPHP via `BlitzPHP\Schild\Config\Registrar::middlewares()`. Vous pouvez ainsi protéger vos routes ou groupes de routes dès l'installation :

```php
<?php

// Routes accessibles uniquement aux utilisateurs connectés (garde par défaut)
$routes->group('compte', ['middleware' => 'auth'], static function ($routes) {
    $routes->get('profil', 'AccountController::profile');
    $routes->post('profil', 'AccountController::update');
});

// Routes réservées aux visiteurs non connectés
$routes->get('bienvenue', 'HomeController::welcome', ['middleware' => 'guest']);

// Cibler explicitement un garde / authentificateur
$routes->get('api/me', 'Api\UserController::me', ['middleware' => 'auth:tokens']);

// Restreindre par groupe ou par permission
$routes->get('admin', 'AdminController::index', ['middleware' => 'group:admin,superadmin']);
$routes->post('users/create', 'UsersController::store', ['middleware' => 'permission:users.create']);
```

Pour en savoir plus sur tous les middlewares disponibles et leur fonctionnement interne, consultez les chapitres [Authentification](/docs/{version}/schild-authentification#middlewares-d-authentification) et [Autorisation](/docs/{version}/schild-autorisation#middlewares-d-autorisation).

<a name="gestion-des-utilisateurs-en-cli"></a>
## Gestion des utilisateurs en CLI

Schild inclut la commande Klinge `schild:user` pour créer, activer, modifier ou supprimer des utilisateurs directement depuis votre terminal :

```bash
php klinge schild:user <action> [options]
```

Si vous omettez les options requises (`-n`, `-e`, `-g`, etc.), la commande vous invite de manière interactive à saisir les informations manquantes tout en appliquant les règles de validation configurées dans Schild.

<div class="overflow-auto">

| Action        | Description                                      | Exemples                                                                                       |
|---------------|--------------------------------------------------|------------------------------------------------------------------------------------------------|
| `create`      | Crée un nouvel utilisateur (avec mot de passe).  | `php klinge schild:user create -n john -e john@example.com -g admin`                           |
| `activate`    | Active un compte utilisateur (`active = 1`).     | `php klinge schild:user activate -e john@example.com`                                          |
| `deactivate`  | Désactive un compte utilisateur (`active = 0`).  | `php klinge schild:user deactivate -n john`                                                    |
| `changename`  | Modifie le nom d'utilisateur.                    | `php klinge schild:user changename -n john --new-name john.doe`                                |
| `changeemail` | Modifie l'adresse email de l'utilisateur.        | `php klinge schild:user changeemail -e john@example.com --new-email new@example.com`           |
| `password`    | Définit un nouveau mot de passe.                 | `php klinge schild:user password -n john`                                                      |
| `delete`      | Supprime définitivement un utilisateur.          | `php klinge schild:user delete -i 12` ou `php klinge schild:user delete -e john@example.com`   |
| `list`        | Liste les utilisateurs (filtrable par `-n`/`-e`).| `php klinge schild:user list` ou `php klinge schild:user list -n john`                         |
| `addgroup`    | Ajoute l'utilisateur à un groupe.                | `php klinge schild:user addgroup -n john -g admin`                                             |
| `removegroup` | Retire l'utilisateur d'un groupe.                | `php klinge schild:user removegroup -e john@example.com -g admin`                              |

</div>

Options disponibles sur `schild:user` :

- `-i` : identifiant numérique de l'utilisateur (`delete`).
- `-n` : nom d'utilisateur (`username`).
- `-e` : adresse email.
- `--new-name` : nouveau nom d'utilisateur (`changename`).
- `--new-email` : nouvelle adresse email (`changeemail`).
- `-g` : nom du groupe (`create`, `addgroup`, `removegroup`).

<a name="configuration-de-base"></a>
## Configuration de base (`app/Config/auth.php`)

Le fichier `app/Config/auth.php`, publié lors de l'installation, centralise la majorité des options de comportement de Schild. Voici les principales clés à connaître pour bien démarrer :

<div class="overflow-auto">

| Clé                       | Valeur par défaut                                  | Description                                                                                 |
|---------------------------|----------------------------------------------------|---------------------------------------------------------------------------------------------|
| `views`                   | Vues intégrées `\BlitzPHP\Schild\Views\*`          | Chemins vers les vues utilisées pour la connexion, l'inscription, le 2FA et les emails.     |
| `user_provider`           | `BlitzPHP\Schild\Models\UserModel::class`          | Modèle responsable de la persistance des utilisateurs.                                      |
| `redirects`               | `['register' => '/', 'login' => '/', ...]`         | URLs, routes nommées ou URIs de redirection après les actions d'authentification/refus.     |
| `actions`                 | `['register' => null, 'login' => null]`            | Classes d'actions exécutées après l'inscription ou la connexion (`EmailActivator`, `Email2FA`). |
| `default_authenticator`   | `'session'`                                        | Alias de l'authentificateur utilisé par défaut par `auth()` et le middleware `auth`.        |
| `authenticators`          | `['tokens', 'session', 'hmac']` (`jwt` commenté)   | Liste des authentificateurs disponibles et leurs classes associées.                         |
| `authentication_chain`    | `['session', 'tokens', 'hmac']`                    | Ordre de vérification utilisé par le middleware `ChainAuth` (`auth:chain`).                 |
| `allow_registration`      | `true`                                             | Active ou désactive la page et l'action d'inscription publique.                             |
| `record_active_date`      | `true`                                             | Met à jour la colonne `last_active` de l'utilisateur à chaque requête authentifiée.         |
| `allow_magic_link_logins` | `true`                                             | Autorise la connexion sans mot de passe via lien magique envoyé par email.                  |
| `magic_link_lifetime`     | `HOUR` (3600 secondes)                             | Durée de validité d'un lien magique en secondes.                                            |
| `session`                 | `['field' => 'user', 'allow_remembering' => true]` | Configuration de la session utilisateur et du cookie « Se souvenir de moi » (30 jours).     |
| `valid_fields`            | `['email']`                                        | Champs acceptés comme identifiants lors de la connexion (ex. `['email', 'username']`).      |
| `minimum_password_length` | `8`                                                | Longueur minimale requise pour les mots de passe.                                           |
| `password_validators`     | Composition, NothingPersonal, Dictionary           | Liste des classes chargées de contrôler la robustesse des mots de passe.                    |
| `hash_algorithm`          | `PASSWORD_DEFAULT`                                 | Algorithme PHP utilisé pour hacher les mots de passe (`hash_cost`, `hash_memory_cost`, etc.). |

</div>

> **Note**  
> Si vous souhaitez autoriser vos utilisateurs à se connecter aussi bien avec leur adresse email qu'avec leur nom d'utilisateur, décommentez `'username'` dans la clé `valid_fields` de `app/Config/auth.php` :
> ```php
> 'valid_fields' => [
>     'email',
>     'username',
> ],
> ```
