---
title: Actions
---

<a name="introduction"></a>
## Introduction

Les **Actions d'authentification** de Schild sont des étapes intermédiaires optionnelles qui s'exécutent juste après une inscription (`register`) ou une connexion (`login`), avant que la session de l'utilisateur ne soit définitivement validée.

Elles permettent par exemple d'imposer :

- L'activation d'un nouveau compte par vérification d'email (`EmailActivator`) ;
- Une authentification à deux facteurs par email lors de la connexion (`Email2FA`) ;
- Tout autre flux personnalisé (vérification par SMS, code TOTP, acceptation de conditions, etc.).

<a name="configuration-dans-auth-php"></a>
## Configuration dans `app/Config/auth.php`

Les actions actives sont déclarées dans la clé `'actions'` de votre fichier `app/Config/auth.php` :

```php
'actions' => [
    'register' => \BlitzPHP\Schild\Authentication\Actions\EmailActivator::class,
    'login'    => \BlitzPHP\Schild\Authentication\Actions\Email2FA::class,
],
```

Par défaut, les deux entrées valent `null` (aucune action post-authentification n'est déclenchée).

Les vues et modèles d'emails associés sont également configurables dans la clé `'views'` de `app/Config/auth.php` :

```php
'views' => [
    // ...
    'action_email_2fa'            => '\BlitzPHP\Schild\Views\email_2fa_show',
    'action_email_2fa_verify'     => '\BlitzPHP\Schild\Views\email_2fa_verify',
    'action_email_2fa_email'      => '\BlitzPHP\Schild\Views\Email\email_2fa_email',
    'action_email_activate_show'  => '\BlitzPHP\Schild\Views\email_activate_show',
    'action_email_activate_email' => '\BlitzPHP\Schild\Views\Email\email_activate_email',
],
```

> **Note**  
> L'activation par email et la 2FA par email utilisent le service `mail` de BlitzPHP. Assurez-vous que votre fichier `app/Config/mail.php` (`from.address`, `from.name` et transport SMTP) est correctement configuré.

<a name="actions-integrees"></a>
## Actions intégrées

Schild embarque deux implémentations prêtes à l'emploi dans le namespace `BlitzPHP\Schild\Authentication\Actions` :

<a name="emailactivator"></a>
### `EmailActivator` (action d'inscription)

`BlitzPHP\Schild\Authentication\Actions\EmailActivator` vérifie l'adresse email d'un utilisateur juste après son inscription :

1. `createIdentity(User $user)` supprime d'éventuelles anciennes identités de type `email_activate` (`Session::ID_TYPE_EMAIL_ACTIVATE`) et génère un code aléatoire à 6 caractères (`Text::random(6)`) dans `auth_identities` (`name = 'register'`).
2. `show()` envoie l'email contenant le code à `$user->email` (avec l'adresse IP, le User-Agent et la date) et affiche le formulaire de saisie du code (`action_email_activate_show`).
3. `handle(Request $request)` n'est pas utilisé et lève une `PageNotFoundException`.
4. `verify(Request $request)` compare le code soumis (`token`) via `$authenticator->checkAction($identity, $postedToken)`. En cas de succès, il active l'utilisateur (`$user->activate()`), finalise la connexion et redirige vers `auth.registerRedirect` avec le message `lang('Auth.registerSuccess')`.

> **Attention**  
> Par convention, toute classe d'action utilisée pour `'register'` doit avoir un nom se terminant par **`Activator`** (par exemple `CustomSmsActivator`). Le trait `Activatable` utilisé par `User` détermine si l'activation est requise en vérifiant la présence de `'Activator'` dans le nom de la classe configurée sous `auth.actions.register`.

<a name="email2fa"></a>
### `Email2FA` (action de connexion)

`BlitzPHP\Schild\Authentication\Actions\Email2FA` ajoute une double authentification par email après une connexion réussie par mot de passe ou lien magique :

1. `show()` génère une nouvelle identité temporaire (`Session::ID_TYPE_EMAIL_2FA`, code à 6 caractères) pour l'utilisateur en attente (`$authenticator->getPendingUser()`) et affiche un écran lui demandant de confirmer son adresse email (`action_email_2fa`).
2. `handle(Request $request)` vérifie que l'adresse email soumise correspond bien à `$user->email`, envoie le code par email (`action_email_2fa_email`) puis affiche l'écran de saisie du code (`action_email_2fa_verify`).
3. `verify(Request $request)` vérifie le code via `$authenticator->checkAction($identity, $postedToken)` et, s'il est valide, redirige vers `auth.loginRedirect`.

<a name="cycle-de-vie-et-actioncontroller"></a>
## Cycle de vie et `ActionController`

Le mécanisme d'actions s'appuie sur le contrôleur `BlitzPHP\Schild\Controllers\ActionController`, exposé sur les trois routes suivantes (enregistrées par `auth()->routes($routes)`) :

- `GET auth/a/show` (nom `auth-action-show`) → `ActionController::show()`
- `POST auth/a/handle` (nom `auth-action-handle`) → `ActionController::handle()`
- `POST auth/a/verify` (nom `auth-action-verify`) → `ActionController::verify()`

À chaque requête sur `ActionController`, la méthode `_remap()` récupère l'instance d'action active depuis la session via `$authenticator->getAction()`. Si aucune action n'est en attente, une `PageNotFoundException` est levée. Notez également que `ActionController::verify()` bloque les requêtes provenant de robots (`$this->request->userAgent()->isRobot()`).

Voici le déroulement complet du cycle de vie :

1. **Démarrage de l'action** :
   - Lors de l'inscription (`RegisterController::registerAction`), Schild appelle `$authenticator->startLogin($user)` puis `$authenticator->startUpAction('register', $user)`.
   - Lors de la connexion (`Session::attempt` ou `MagicLinkController::verify`), Schild appelle `startUpAction('login', $user)` (ou `setAuthAction()`).
2. **Passage à l'état en attente (`STATE_PENDING`)** :
   - `startUpAction()` résout la classe d'action via le conteneur de dépendances (`service('container')->make($actionClass)`).
   - Si l'action s'applique à l'utilisateur, elle appelle `$action->createIdentity($user)` puis `setAuthAction()`, qui place `auth_action` et `auth_action_message` dans la session utilisateur.
   - À ce stade, `$authenticator->isPending()` vaut `true` et `$authenticator->loggedIn()` vaut `false`.
   - Le contrôleur redirige vers la route `auth-action-show`.
3. **Protection pendant l'attente** :
   - Tant que l'action n'est pas validée, le middleware `SessionAuth` détecte `isPending()` et redirige systématiquement vers `auth-action-show`.
   - De même, si un utilisateur inactif tente d'accéder à une route protégée alors qu'un `*Activator` est configuré, `SessionAuth` relance `startUpAction('register', $user)` et redirige vers `auth-action-show`.
4. **Finalisation (`checkAction()`)** :
   - Lorsque `$authenticator->checkAction($identity, $token)` réussit, Schild supprime l'identité d'action en base, nettoie `auth_action` et `auth_action_message` de la session, puis appelle `completeLogin($user)` (qui passe l'état à `STATE_LOGGED_IN` et émet l'événement `schild:login`).

<a name="actions-conditionnelles"></a>
## Actions conditionnelles (`ConditionalActionInterface`)

Par défaut, une action configurée dans `auth.actions` s'applique à tous les utilisateurs. Si vous souhaitez ne l'appliquer qu'à certains utilisateurs (par exemple uniquement aux administrateurs ou aux utilisateurs ayant activé le 2FA dans leurs préférences), faites implémenter à votre classe l'interface `BlitzPHP\Schild\Authentication\Actions\ConditionalActionInterface` :

```php
<?php

namespace App\Authentication\Actions;

use BlitzPHP\Schild\Authentication\Actions\ConditionalActionInterface;
use BlitzPHP\Schild\Authentication\Actions\Email2FA;
use BlitzPHP\Schild\Entities\User;

class AdminOnlyEmail2FA extends Email2FA implements ConditionalActionInterface
{
    /**
     * Détermine si l'action doit être exigée pour cet utilisateur.
     * Doit être déterministe et sans effets de bord.
     */
    public function appliesTo(User $user): bool
    {
        return $user->inGroup('admin', 'superadmin');
    }
}
```

Déclarez ensuite votre classe dans `app/Config/auth.php` :

```php
'actions' => [
    'register' => null,
    'login'    => \App\Authentication\Actions\AdminOnlyEmail2FA::class,
],
```

> **Note**  
> Dans le cas d'une action `register`, même si `appliesTo($user)` retourne `false` après activation, un utilisateur encore inactif (`! $user->active`) continuera d'être pris en charge par l'action d'inscription jusqu'à son activation.

<a name="creer-une-action-personnalisee"></a>
## Créer une action personnalisée

Pour créer votre propre action post-authentification, implémentez `BlitzPHP\Schild\Authentication\Actions\ActionInterface`. L'interface impose cinq méthodes :

- `show()` : affiche la vue initiale à l'utilisateur.
- `handle(Request $request)` : traite la soumission du premier écran (si le flux comporte plusieurs étapes).
- `verify(Request $request)` : vérifie le code ou la confirmation soumise et appelle `$authenticator->checkAction()`.
- `getType(): string` : retourne l'identifiant unique du type d'identité stocké dans `auth_identities` (ex. `'sms_2fa'`).
- `createIdentity(User $user): string` : génère et enregistre le secret temporaire en base de données.

Voici un exemple complet d'action de double authentification personnalisée (simulée par SMS) :

```php
<?php

namespace App\Authentication\Actions;

use BlitzPHP\Http\Request;
use BlitzPHP\Schild\Authentication\Actions\ActionInterface;
use BlitzPHP\Schild\Authentication\Authenticators\Session;
use BlitzPHP\Schild\Entities\User;
use BlitzPHP\Schild\Exceptions\RuntimeException;
use BlitzPHP\Schild\Models\UserIdentityModel;
use BlitzPHP\Schild\Traits\Viewable;
use BlitzPHP\Utilities\String\Text;

class Sms2FA implements ActionInterface
{
    use Viewable;

    private string $type = 'sms_2fa';

    public function getType(): string
    {
        return $this->type;
    }

    public function createIdentity(User $user): string
    {
        $identityModel = model(UserIdentityModel::class);
        $identityModel->deleteIdentitiesByType($user, $this->type);

        return $identityModel->createCodeIdentity(
            $user,
            [
                'type'  => $this->type,
                'name'  => 'login',
                'extra' => 'Veuillez saisir le code reçu par SMS.',
            ],
            static fn (): string => Text::random(6, 'numeric'),
        );
    }

    public function show()
    {
        /** @var Session $authenticator */
        $authenticator = auth('session')->getAuthenticator();
        $user          = $authenticator->getPendingUser();

        if ($user === null) {
            throw new RuntimeException("Impossible d'obtenir l'utilisateur en attente.");
        }

        $code = $this->createIdentity($user);

        // Envoyez ici le $code par SMS via votre fournisseur (Twilio, Vonage, etc.)

        return $this->view('auth/sms_2fa_verify', ['user' => $user]);
    }

    public function handle(Request $request)
    {
        return redirect()->route('auth-action-show');
    }

    public function verify(Request $request)
    {
        /** @var Session $authenticator */
        $authenticator = auth('session')->getAuthenticator();
        $user          = $authenticator->getPendingUser();

        if ($user === null) {
            throw new RuntimeException("Impossible d'obtenir l'utilisateur en attente.");
        }

        $identity = model(UserIdentityModel::class)->getIdentityByType($user, $this->type);
        $token    = (string) $request->post('token');

        if ($identity === null || ! $authenticator->checkAction($identity, $token)) {
            return redirect()->route('auth-action-show')->withErrors('Code SMS invalide.');
        }

        return redirect()->to(call_user_func(config('auth.loginRedirect')));
    }
}
```

Il ne vous reste plus qu'à enregistrer `Sms2FA::class` dans `app/Config/auth.php` sous `'actions' => ['login' => Sms2FA::class]`.
