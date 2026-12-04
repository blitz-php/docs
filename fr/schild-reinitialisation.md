---
title: Réinitialisation du mot de passe
---

<a name="introduction"></a>
## Introduction

BlitzPHP Schild adopte par défaut une approche moderne et sécurisée de récupération d'accès basée sur les **liens magiques (Magic Links)** plutôt qu'un formulaire classique « Mot de passe oublié » exposant un jeton de réinitialisation. En complément, Schild intègre un mécanisme complet de **réinitialisation forcée de mot de passe** permettant d'obliger un utilisateur, un groupe d'utilisateurs ou l'ensemble de votre base à définir un nouveau mot de passe dès leur prochaine connexion.

<a name="recuperation-par-lien-magique"></a>
## Récupération par lien magique (Magic Link)

<a name="configuration-du-lien-magique"></a>
### Configuration

Dans `app/Config/auth.php`, deux options contrôlent le fonctionnement des liens magiques :

```php
// app/Config/auth.php
return [
    // Active ou désactive la connexion sans mot de passe par e-mail
    'allow_magic_link_logins' => true,

    // Durée de validité d'un lien magique en secondes (1 heure par défaut)
    'magic_link_lifetime' => HOUR,
];
```

Les vues associées peuvent être personnalisées sous la clé `views` de `app/Config/auth.php` :
- `magic-link-login` (`\BlitzPHP\Schild\Views\magic_link_form`) : formulaire de demande du lien ;
- `magic-link-message` (`\BlitzPHP\Schild\Views\magic_link_message`) : page de confirmation d'envoi ;
- `magic-link-email` (`\BlitzPHP\Schild\Views\Email\magic_link_email`) : modèle d'e-mail contenant le lien `verify-magic-link`.

> **Note**  
> Pour que les liens magiques puissent être envoyés, assurez-vous que votre configuration d'e-mail (`app/Config/mail.php`) est correctement renseignée (adresse d'expéditeur `from.address` et transport SMTP/Mail). Reportez-vous à la [documentation sur l'envoi d'email](/docs/{version}/email).

<a name="deroulement-du-flux-magic-link"></a>
### Déroulement du flux Magic Link

`BlitzPHP\Schild\Controllers\MagicLinkController` orchestre l'ensemble du processus sur trois routes :

1. **`GET /login/magic-link`** (route nommée `magic-link`) : affiche le formulaire de saisie de l'adresse e-mail si `auth.allow_magic_link_logins` est à `true`.
2. **`POST /login/magic-link`** :
   - Valide le format de l'e-mail via `ValidationRules::email()`.
   - Recherche l'utilisateur via `$provider->findByCredentials(['email' => $email])`.
   - Supprime toute identité précédente de type `Session::ID_TYPE_MAGIC_LINK` (`'magic-link'`) pour cet utilisateur.
   - Génère un jeton aléatoire de 20 caractères (`Text::random(20)`) et l'enregistre dans `auth_identities` avec sa date d'expiration (`magic_link_lifetime`).
   - Envoie l'e-mail contenant le lien `url_to('verify-magic-link') . '?token=' . $token`.
3. **`GET /login/verify-magic-link`** (route nommée `verify-magic-link`) :
   - Rejette les robots (`$this->request->userAgent()->isRobot()`).
   - Récupère l'identité via `UserIdentityModel::getIdentityBySecret(Session::ID_TYPE_MAGIC_LINK, $token)` et la supprime immédiatement en base afin que le lien soit à usage unique.
   - Vérifie si le jeton n'est pas expiré. En cas d'échec, enregistre la tentative dans `auth_logins` et émet l'événement `schild:magicLink.failedLogin`.
   - Si une action d'authentification est en attente (ex. activation ou 2FA), redirige vers `auth-action-show` en conservant l'information via `setPendingLoginMethod(Session::ID_TYPE_MAGIC_LINK)`.
   - Sinon, connecte l'utilisateur avec `loginById()`, enregistre un marqueur temporaire en session (`magicLogin`) et émet l'événement `schild:magicLogin`, puis redirige vers `auth.loginRedirect`.

<a name="inciter-l-utilisateur-a-changer-son-mot-de-passe"></a>
### Inciter l'utilisateur à changer son mot de passe après connexion

Lorsqu'un utilisateur se connecte via un lien magique, l'authentificateur `Session` stocke la clé temporaire `magicLogin` en session (`session()->setTempdata('magicLogin', true)`). Vous pouvez détecter cette connexion dans vos vues ou contrôleurs pour afficher un bandeau l'invitant à modifier son mot de passe :

```php
<?php if (session()->getTempdata('magicLogin')) : ?>
    <div class="alert alert-info">
        Vous êtes connecté via un lien magique. Pensez à
        <a href="<?= url_to('password.edit') ?>">mettre à jour votre mot de passe</a>.
    </div>
<?php endif ?>
```

Vous pouvez également réagir automatiquement à l'événement `schild:magicLogin` pour déclencher une logique personnalisée (voir la [documentation sur les événements Schild](/docs/{version}/schild-evenements)).

<a name="reinitialisation-forcee-du-mot-de-passe"></a>
## Réinitialisation forcée du mot de passe

La réinitialisation forcée permet d'exiger qu'un ou plusieurs utilisateurs changent leur mot de passe avant de pouvoir continuer à naviguer sur les pages protégées de l'application.

<a name="le-trait-resettable"></a>
### Le trait Resettable sur l'entité User

L'entité `BlitzPHP\Schild\Entities\User` utilise le trait `BlitzPHP\Schild\Traits\Resettable`. L'indicateur de réinitialisation forcée est stocké dans la colonne booléenne `force_reset` de la table `auth_identities` pour l'identité `email_password` (`Session::ID_TYPE_EMAIL_PASSWORD`) de l'utilisateur.

Le trait `Resettable` expose trois méthodes sur chaque instance `User` :

<div class="overflow-auto">

| Méthode | Retour | Description |
|---------|--------|-------------|
| `$user->requiresPasswordReset()` | `bool` | Indique si l'utilisateur doit réinitialiser son mot de passe (`force_reset === true`). |
| `$user->forcePasswordReset()` | `void` | Passe `force_reset` à `1` pour cet utilisateur (sans effet s'il est déjà forcé). |
| `$user->undoForcePasswordReset()` | `void` | Annule l'obligation en repassant `force_reset` à `0`. |

</div>

Exemple d'utilisation sur un utilisateur :

```php
$user = auth()->getProvider()->findById(42);

// Forcer la réinitialisation à la prochaine requête
$user->forcePasswordReset();

// Vérifier l'état
if ($user->requiresPasswordReset()) {
    // ...
}

// Lever l'obligation une fois le mot de passe modifié
$user->undoForcePasswordReset();
```

<a name="reinitialisation-forcee-en-masse-ou-globale"></a>
### Réinitialisation forcée en masse ou globale

En cas d'incident de sécurité ou de changement de politique de mots de passe, la classe `BlitzPHP\Schild\Models\UserIdentityModel` fournit deux méthodes pour forcer la réinitialisation sur plusieurs comptes d'un seul coup :

```php
use BlitzPHP\Schild\Models\UserIdentityModel;

$identityModel = model(UserIdentityModel::class);

// Forcer la réinitialisation pour une liste d'identifiants utilisateurs
$identityModel->forceMultiplePasswordReset([12, 18, 25]);

// Forcer la réinitialisation pour TOUS les utilisateurs du site
$identityModel->forceGlobalPasswordReset();
```

<a name="le-middleware-forcepasswordreset"></a>
### Le middleware ForcePasswordReset

Schild inclut le middleware `BlitzPHP\Schild\Middlewares\ForcePasswordReset`, enregistré sous l'alias `'force-reset'`.

À chaque requête, ce middleware :
1. Récupère l'authentificateur `session` (`auth('session')->getAuthenticator()`).
2. Vérifie si l'utilisateur est connecté (`loggedIn()`) et s'il nécessite une réinitialisation (`requiresPasswordReset()`).
3. Le cas échéant, le redirige immédiatement vers l'URL retournée par `config('auth.forcePasswordResetRedirect')()`.

Commencez par définir l'URL de redirection dans `app/Config/auth.php` :

```php
// app/Config/auth.php
return [
    'redirects' => [
        // ...
        'force_reset' => 'password.reset', // Nom de route ou chemin URI '/password/reset'
    ],
];
```

Appliquez ensuite le middleware `'force-reset'` aux routes protégées de votre application dans `app/Config/routes.php` :

```php
// Routes protégées nécessitant un mot de passe à jour
$routes->group('', ['middleware' => ['auth:session', 'force-reset']], function ($routes) {
    $routes->get('dashboard', 'DashboardController::index');
    $routes->get('profil', 'ProfileController::show');
});

// Route de changement de mot de passe : protégée par 'auth:session', MAIS SANS 'force-reset' !
$routes->group('password', ['middleware' => 'auth:session'], function ($routes) {
    $routes->get('reset', 'PasswordController::edit', ['as' => 'password.reset']);
    $routes->post('reset', 'PasswordController::update');
});
```

> **Attention**  
> N'appliquez **jamais** le middleware `force-reset` sur la route définie dans `auth.redirects.force_reset` (ni sur les routes de connexion/déconnexion), sous peine de provoquer une boucle infinie de redirections HTTP.

<a name="flux-personnalise-de-reinitialisation-et-changement-de-mot-de-passe"></a>
## Flux personnalisé de changement de mot de passe

Schild vous laisse la liberté de concevoir votre propre formulaire de changement de mot de passe (par exemple après une réinitialisation forcée ou une connexion par lien magique).

<a name="controleur-de-mise-a-jour-du-mot-de-passe"></a>
### Contrôleur de mise à jour du mot de passe

Voici un exemple complet de contrôleur exploitant les validateurs Schild (`ValidationRules`, `Passwords`) et révoquant les anciens jetons « Se souvenir de moi » via `RememberModel` :

```php
<?php

namespace App\Controllers;

use BlitzPHP\Schild\Authentication\Passwords;
use BlitzPHP\Schild\Models\RememberModel;
use BlitzPHP\Schild\Validation\ValidationRules;
use BlitzPHP\Validation\Rule;
use BlitzPHP\Validation\Validator;

class PasswordController extends AppController
{
    public function edit()
    {
        return view('Auth/password_reset');
    }

    public function update()
    {
        $user = auth()->user();

        $validation = Validator::make($this->request->post(), [
            'password' => [
                'required',
                'min:' . config('auth.minimum_password_length', 8),
                Passwords::getMaxLengthRule(),
                Rule::password()->strong(),
            ],
            'password_confirmation' => ['required', 'same:password'],
        ]);

        if ($validation->fails()) {
            return redirect()->back()->withInput()->withErrors($validation->errors());
        }

        $newPassword = $this->request->post('password');

        // Vérification complémentaire avec les password_validators de app/Config/auth.php
        // (CompositionValidator, NothingPersonalValidator, DictionaryValidator, etc.)
        $passwordCheck = service('passwords')->check($newPassword, $user);
        if (! $passwordCheck->isOK()) {
            return redirect()->back()->withErrors($passwordCheck->reason());
        }

        // Enregistrement du nouveau mot de passe (haché automatiquement par saveEmailIdentity)
        $user->setPassword($newPassword);
        auth()->getProvider()->save($user);

        // Lever l'obligation de réinitialisation forcée si elle était active
        $user->undoForcePasswordReset();

        // Invalider les jetons persistants "Se souvenir de moi" sur tous les appareils
        model(RememberModel::class)->purgeRememberTokens($user);

        return redirect()->to('/dashboard')->with('message', lang('Auth.passwordChangeSuccess'));
    }
}
```

<a name="role-de-remembermodel-lors-d-une-reinitialisation"></a>
### Rôle de RememberModel lors d'une réinitialisation

La classe `BlitzPHP\Schild\Models\RememberModel` gère la table `auth_remember_tokens` utilisée par la fonctionnalité « Se souvenir de moi » de l'authentificateur `Session`.

Lorsqu'un utilisateur réinitialise ou modifie son mot de passe (en particulier après une compromission suspectée ou une réinitialisation forcée), il est essentiel d'invalider les cookies persistants existants afin qu'aucune session ancienne ne reste active :

- `model(RememberModel::class)->purgeRememberTokens($user)` (ou `auth('session')->forget($user)`) supprime tous les jetons `remember-me` de l'utilisateur sur l'ensemble de ses appareils.
- `model(RememberModel::class)->purgeOldRememberTokens()` supprime les jetons dont la date d'expiration est dépassée.

> **Note**  
> Si votre application propose également une API, pensez à révoquer les jetons d'accès de l'utilisateur (`$user->revokeAllAccessTokens()` ou `$user->revokeAllHmacTokens()`) lors d'une réinitialisation de sécurité.

<a name="flux-classique-par-jeton-de-reinitialisation"></a>
### Flux classique par jeton de réinitialisation (optionnel)

Si vous souhaitez absolument proposer un flux « Mot de passe oublié » par lien de réinitialisation dédié au lieu du Magic Link, vous pouvez vous appuyer sur `UserIdentityModel` pour stocker une identité temporaire personnalisée (par exemple `type = 'password_reset'`) avec un secret aléatoire haché et une date d'expiration (`expires`), l'envoyer par e-mail via `service('mail')`, puis valider ce jeton dans un contrôleur dédié avant d'appeler `$user->setPassword(...)`, `$userModel->save($user)` et `$identityModel->deleteIdentitiesByType($user, 'password_reset')`.

<a name="reinitialisation-en-ligne-de-commande"></a>
## Modification du mot de passe en ligne de commande

En tant qu'administrateur, vous pouvez également modifier directement le mot de passe d'un utilisateur depuis le terminal avec la commande `php klinge schild:user` :

```shell
# Par nom d'utilisateur
php klinge schild:user password -n johndoe

# Par adresse e-mail
php klinge schild:user password -e johndoe@example.com
```

La commande valide le nouveau mot de passe selon `ValidationRules::register()` avant de le hacher et de l'enregistrer en base de données.
