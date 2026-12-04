---
title: Bannir les utilisateurs
---

<a name="introduction"></a>
## Introduction

BlitzPHP Schild permet de restreindre l'accès d'un compte utilisateur de deux manières complémentaires :
- **Le bannissement** (`Bannable`) : bloque un utilisateur déjà existant (temporairement ou définitivement) en enregistrant un statut `'banned'` et un motif facultatif dans les colonnes `status` et `status_message` de la table `users`.
- **La désactivation** (`Activatable`) : gère l'état d'activation du compte via la colonne booléenne `active` de la table `users` (utilisée notamment lors de l'inscription avec vérification d'e-mail).

<a name="le-trait-bannable"></a>
## Le trait Bannable

L'entité `BlitzPHP\Schild\Entities\User` utilise le trait `BlitzPHP\Schild\Traits\Bannable`, qui fournit quatre méthodes pour gérer le bannissement d'un compte :

<div class="overflow-auto">

| Méthode | Signature | Description |
|---------|-----------|-------------|
| `ban()` | `ban(?string $message = null): self` | Marque l'utilisateur comme banni (`status = 'banned'`) avec un motif optionnel (`status_message`) et enregistre en base de données. |
| `unBan()` | `unBan(): self` | Lève le bannissement (`status = null`, `status_message = null`) et enregistre en base de données. |
| `isBanned()` | `isBanned(): bool` | Retourne `true` si l'utilisateur est actuellement banni (`$this->status === 'banned'`). |
| `getBanMessage()` | `getBanMessage(): ?string` | Retourne le motif du bannissement stocké dans `status_message` (ou `null`). |

</div>

<a name="bannir-et-debannir-un-utilisateur"></a>
### Bannir et débannir un utilisateur

```php
$user = auth()->getProvider()->findById(15);

// Bannir sans message personnalisé
$user->ban();

// Bannir avec un motif explicite
$user->ban('Compte suspendu pour violation des conditions d\'utilisation.');

// Vérifier le statut et lire le motif
if ($user->isBanned()) {
    echo $user->getBanMessage() ?? lang('Auth.bannedUser');
}

// Débannir l'utilisateur
$user->unBan();
```

> **Note**  
> Les méthodes `ban()` et `unBan()` appellent directement `auth()->getProvider()->modify($this->id, ...)` : vous n'avez pas besoin d'appeler `$user->save()` par la suite.

<a name="activation-et-desactivation-avec-activatable"></a>
## Activation et désactivation avec Activatable

L'entité `User` utilise également le trait `BlitzPHP\Schild\Traits\Activatable`, qui contrôle l'état d'activation du compte via la colonne `active` :

<div class="overflow-auto">

| Méthode | Retour | Description |
|---------|--------|-------------|
| `$user->isActivated()` | `bool` | Retourne `true` si aucune action d'activation n'est configurée dans `auth.actions.register` ou si `$user->active` vaut `true`. |
| `$user->isNotActivated()` | `bool` | Inverse de `isActivated()`. Retourne `true` si le compte nécessite une activation et n'est pas encore activé. |
| `$user->activate()` | `void` | Passe la colonne `active` à `1` en base de données. |
| `$user->deactivate()` | `void` | Passe la colonne `active` à `0` en base de données. |

</div>

> **Attention**  
> `isActivated()` vérifie d'abord si la valeur configurée dans `auth.actions.register` contient la chaîne `'Activator'` (comme `\BlitzPHP\Schild\Authentication\Actions\EmailActivator::class`). Si aucune action d'activation n'est configurée à l'inscription, `isActivated()` retourne toujours `true` et `isNotActivated()` retourne `false`, même si la colonne `active` vaut `0`.

```php
$user = auth()->getProvider()->findById(15);

if ($user->isNotActivated()) {
    $user->activate();
}

// Désactiver manuellement un compte
$user->deactivate();
```

Vous pouvez aussi activer un utilisateur depuis le modèle via `auth()->getProvider()->activate($user)`.

<a name="reaction-lors-de-la-connexion-et-des-requetes"></a>
## Réaction lors de la connexion et des requêtes

Schild vérifie automatiquement le statut de bannissement et d'activation à deux moments clés : lors de la tentative de connexion (`attempt()`) et lors de chaque requête protégée par un middleware d'authentification.

<a name="lors-de-la-tentative-de-connexion"></a>
### Lors de la tentative de connexion

Tous les authentificateurs natifs (`Session`, `AccessTokens`, `HmacSha256`, `JWT`) vérifient `$user->isBanned()` dans leur méthode `attempt()` :

- **Authentificateur `Session`** : si `$user->isBanned()` est `true`, la connexion est refusée sans ouvrir de session et `attempt()` retourne un `BlitzPHP\Schild\Result` en échec avec comme raison `$user->getBanMessage() ?? lang('Auth.bannedUser')`. Dans `LoginController`, l'utilisateur est redirigé vers `login` avec cette erreur dans `$errors`.
- **Authentificateurs `AccessTokens`, `HmacSha256` et `JWT`** : si `$user->isBanned()` est `true`, la tentative est journalisée dans `auth_token_logins` (si `record_login_attempt >= RECORD_LOGIN_ATTEMPT_FAILURE`), l'utilisateur n'est pas authentifié (`$this->user = null`), et un `Result` en échec est retourné avec `$user->getBanMessage() ?? lang('Auth.bannedUser')`.

<a name="lors-des-requetes-suivantes-middlewares"></a>
### Lors des requêtes suivantes (middlewares)

Si un utilisateur est déjà connecté lorsque son compte est banni (ou désactivé) par un administrateur, les middlewares Schild réagissent immédiatement dès la requête suivante :

- **`SessionAuth`** (`auth:session` ou `session`) :
  - Si `$user->isBanned()`, déconnecte immédiatement l'utilisateur (`$authenticator->logout()`) et le redirige vers `config('auth.logoutRedirect')` avec le message `$user->getBanMessage() ?? lang('Auth.logOutBannedUser')`.
  - Si `! $user->isActivated()`, redirige vers `auth-action-show` si une action d'inscription s'applique, sinon déconnecte l'utilisateur avec `lang('Auth.activationBlocked')`.
- **`TokenAuth`** (`auth:tokens` ou `tokens`) et **`HmacAuth`** (`auth:hmac` ou `hmac`) :
  - Si l'utilisateur est banni, `attempt()` échoue et le middleware retourne une réponse JSON `401 Unauthorized` (`lang('Auth.badToken')`).
  - Si `! $user->isActivated()`, le middleware déconnecte l'utilisateur et retourne une réponse JSON `403 Forbidden` (`lang('Auth.activationBlocked')`).
- **`JWTAuth`** (`auth:jwt` ou `jwt`) :
  - Si l'utilisateur est banni, `attempt()` échoue et le middleware retourne une réponse JSON avec le code `StatusCode::INVALID_TOKEN` (`498`) et le corps `['error' => $result->reason()]`.

> **Note**  
> Lorsque vous bannissez un utilisateur, pensez également à révoquer ses jetons API et ses cookies « Se souvenir de moi » afin d'éviter toute persistance indésirable :
> ```php
> $user->ban('Activité suspecte détectée.');
> auth('session')->forget($user);
> // Si votre entité User utilise HasAccessTokens / HasHmacTokens :
> $user->revokeAllAccessTokens();
> $user->revokeAllHmacTokens();
> ```

<a name="gestion-dans-les-controleurs-et-les-vues"></a>
## Gestion dans les contrôleurs et les vues

<a name="controleur-d-administration"></a>
### Contrôleur d'administration

Voici un exemple de contrôleur d'administration permettant de lister, bannir, débannir, activer et désactiver des utilisateurs :

```php
<?php

namespace App\Controllers\Admin;

use App\Controllers\AppController;
use BlitzPHP\Http\Redirection;

class UsersController extends AppController
{
    public function index()
    {
        $users = auth()->getProvider()
            ->withGroups()
            ->orderBy('id', 'desc')
            ->findAll();

        return view('admin/users/index', compact('users'));
    }

    public function ban(int $id): Redirection
    {
        $user = auth()->getProvider()->findById($id);

        if ($user === null) {
            return redirect()->back()->withErrors('Utilisateur introuvable.');
        }

        // Empêcher un administrateur de se bannir lui-même
        if ($user->id === user_id()) {
            return redirect()->back()->withErrors('Vous ne pouvez pas bannir votre propre compte.');
        }

        $reason = trim((string) $this->request->post('reason')) ?: null;

        $user->ban($reason);
        auth('session')->forget($user);

        return redirect()->back()->with('message', "L'utilisateur {$user->username} a été banni.");
    }

    public function unban(int $id): Redirection
    {
        $user = auth()->getProvider()->findById($id);

        if ($user === null) {
            return redirect()->back()->withErrors('Utilisateur introuvable.');
        }

        $user->unBan();

        return redirect()->back()->with('message', "L'utilisateur {$user->username} a été débanni.");
    }
}
```

Déclarez ces routes dans `app/Config/routes.php` en les protégeant avec les middlewares d'authentification et d'autorisation appropriés :

```php
$routes->group('admin', ['middleware' => ['auth:session', 'permission:users.edit']], function ($routes) {
    $routes->get('users', [\App\Controllers\Admin\UsersController::class, 'index'], ['as' => 'admin.users.index']);
    $routes->post('users/(:num)/ban', [\App\Controllers\Admin\UsersController::class, 'ban/$1'], ['as' => 'admin.users.ban']);
    $routes->post('users/(:num)/unban', [\App\Controllers\Admin\UsersController::class, 'unban/$1'], ['as' => 'admin.users.unban']);
});
```

<a name="affichage-dans-les-vues"></a>
### Affichage dans les vues

Dans votre vue d'administration `app/Views/admin/users/index.php`, vous pouvez afficher le statut de chaque compte et proposer les actions correspondantes :

```php
<table>
    <thead>
        <tr>
            <th>Identifiant</th>
            <th>Email</th>
            <th>Statut</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        <?php foreach ($users as $user) : ?>
            <tr>
                <td><?= esc($user->username) ?></td>
                <td><?= esc($user->email) ?></td>
                <td>
                    <?php if ($user->isBanned()) : ?>
                        <span class="badge bg-danger">
                            Banni<?= $user->getBanMessage() ? ' : ' . esc($user->getBanMessage()) : '' ?>
                        </span>
                    <?php elseif ($user->isNotActivated()) : ?>
                        <span class="badge bg-warning">En attente d'activation</span>
                    <?php else : ?>
                        <span class="badge bg-success">Actif</span>
                    <?php endif ?>
                </td>
                <td>
                    <?php if ($user->isBanned()) : ?>
                        <form action="<?= url_to('admin.users.unban', $user->id) ?>" method="post">
                            <?= csrf_field() ?>
                            <button type="submit">Débannir</button>
                        </form>
                    <?php else : ?>
                        <form action="<?= url_to('admin.users.ban', $user->id) ?>" method="post">
                            <?= csrf_field() ?>
                            <input type="text" name="reason" placeholder="Motif du bannissement">
                            <button type="submit">Bannir</button>
                        </form>
                    <?php endif ?>
                </td>
            </tr>
        <?php endforeach ?>
    </tbody>
</table>
```

<a name="gestion-en-ligne-de-commande-avec-klinge"></a>
## Gestion en ligne de commande avec Klinge

Schild fournit la commande `php klinge schild:user` pour administrer les comptes depuis le terminal :

```shell
# Lister tous les utilisateurs (ou filtrer par nom / email)
php klinge schild:user list
php klinge schild:user list -n johndoe
php klinge schild:user list -e john@example.com

# Activer un utilisateur
php klinge schild:user activate -n johndoe
php klinge schild:user activate -e john@example.com

# Désactiver un utilisateur
php klinge schild:user deactivate -n johndoe
php klinge schild:user deactivate -e john@example.com

# Supprimer un utilisateur (par ID, nom ou email)
php klinge schild:user delete -i 15
php klinge schild:user delete -n johndoe
php klinge schild:user delete -e john@example.com
```

> **Note**  
> La commande native `schild:user` propose les actions `create`, `activate`, `deactivate`, `changename`, `changeemail`, `delete`, `password`, `list`, `addgroup` et `removegroup`. Si vous souhaitez bannir/débannir avec un motif directement depuis le terminal, vous pouvez créer une [commande Klinge personnalisée](/docs/{version}/klinge-creer-une-commande) qui appelle `$user->ban($message)` ou `$user->unBan()`.
