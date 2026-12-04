---
title: Personnalisation
---

<a name="introduction"></a>
## Introduction

Bien que BlitzPHP Schild soit prêt à l'emploi dès son installation, presque tous ses composants peuvent être adaptés aux besoins spécifiques de votre application : les vues HTML et les modèles d'e-mails, l'entité et le modèle utilisateur, les routes, les contrôleurs, les règles de validation, ainsi que les services et les gardes d'authentification.

<a name="surcharge-des-vues"></a>
## Surcharge des vues

Toutes les vues utilisées par Schild sont référencées sous la clé `views` du fichier de configuration `app/Config/auth.php`. Par défaut, elles pointent vers les vues fournies dans le package `BlitzPHP\Schild\Views` :

```php
// app/Config/auth.php
return [
    'views' => [
        'login'                       => '\BlitzPHP\Schild\Views\login',
        'register'                    => '\BlitzPHP\Schild\Views\register',
        'layout'                      => '\BlitzPHP\Schild\Views\layout',
        'action_email_2fa'            => '\BlitzPHP\Schild\Views\email_2fa_show',
        'action_email_2fa_verify'     => '\BlitzPHP\Schild\Views\email_2fa_verify',
        'action_email_2fa_email'      => '\BlitzPHP\Schild\Views\Email\email_2fa_email',
        'action_email_activate_show'  => '\BlitzPHP\Schild\Views\email_activate_show',
        'action_email_activate_email' => '\BlitzPHP\Schild\Views\Email\email_activate_email',
        'magic-link-login'            => '\BlitzPHP\Schild\Views\magic_link_form',
        'magic-link-message'          => '\BlitzPHP\Schild\Views\magic_link_message',
        'magic-link-email'            => '\BlitzPHP\Schild\Views\Email\magic_link_email',
    ],
    // ...
];
```

Pour remplacer n'importe quelle vue, créez votre propre fichier dans `app/Views/` et mettez à jour la clé correspondante dans `app/Config/auth.php` :

```php
// app/Config/auth.php
return [
    'views' => [
        'login'  => 'Auth/login',
        'layout' => 'layouts/auth',
        // Conservez les autres vues par défaut si vous ne les remplacez pas
        'register' => '\BlitzPHP\Schild\Views\register',
        // ...
    ],
];
```

> **Note**  
> Si vous utilisez le package `blitz-php/parametres`, les valeurs de `app/Config/auth.php` sont lues via `parametre('auth.views.*')` et `config('auth.views.*')`. Pensez à ne modifier que les clés que vous souhaitez surcharger dans `app/Config/auth.php`.

<a name="personnaliser-le-layout"></a>
### Personnaliser le layout

Si la mise en page par défaut vous convient fonctionnellement mais que vous souhaitez utiliser le design de votre application (Tailwind CSS, autre thème Bootstrap, barre de navigation, etc.), vous pouvez uniquement remplacer la clé `layout` :

```php
<!-- app/Views/layouts/auth.php -->
<!doctype html>
<html lang="fr">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title><?= $this->show('title') ?> - Mon Application</title>
    <?= $this->show('pageStyles') ?>
</head>
<body>
    <main class="container">
        <?= $this->renderView() ?>
    </main>

    <?= $this->show('pageScripts') ?>
</body>
</html>
```

Les vues internes de Schild utilisent les sections `title`, `content`, `pageStyles` et `pageScripts`, ainsi que la méthode `$this->renderView()` du layout pour injecter le contenu principal.

<a name="personnaliser-une-vue-de-formulaire-ou-d-email"></a>
### Personnaliser une vue de formulaire ou d'e-mail

Voici un exemple de vue de connexion personnalisée dans `app/Views/Auth/login.php` :

```php
<?= $this->extend(config('auth.views.layout')) ?>

<?= $this->section('title', lang('Auth.login')) ?>

<?= $this->section('content') ?>
    <h1><?= lang('Auth.login') ?></h1>

    <?php if ($error = $errors->line('default')) : ?>
        <div class="alert alert-danger"><?= esc($error) ?></div>
    <?php elseif ($errors->count()) : ?>
        <div class="alert alert-danger">
            <?php foreach ($errors->all() as $error) : ?>
                <p><?= esc($error) ?></p>
            <?php endforeach ?>
        </div>
    <?php endif ?>

    <?php if (session('message') !== null) : ?>
        <div class="alert alert-success"><?= esc(session('message')) ?></div>
    <?php endif ?>

    <form action="<?= url_to('login') ?>" method="post">
        <?= csrf_field() ?>

        <div>
            <label for="email"><?= lang('Auth.email') ?></label>
            <input id="email" type="email" name="email" value="<?= old('email') ?>" required>
        </div>

        <div>
            <label for="password"><?= lang('Auth.password') ?></label>
            <input id="password" type="password" name="password" required>
        </div>

        <?php if (config('auth.session.allow_remembering')) : ?>
            <label>
                <input type="checkbox" name="remember">
                <?= lang('Auth.rememberMe') ?>
            </label>
        <?php endif ?>

        <button type="submit"><?= lang('Auth.login') ?></button>
    </form>

    <?php if (config('auth.allow_magic_link_logins')) : ?>
        <p><a href="<?= url_to('magic-link') ?>"><?= lang('Auth.useMagicLink') ?></a></p>
    <?php endif ?>

    <?php if (config('auth.allow_registration')) : ?>
        <p><a href="<?= url_to('register') ?>"><?= lang('Auth.register') ?></a></p>
    <?php endif ?>
<?= $this->endSection() ?>
```

De la même manière, les vues d'e-mails (`action_email_2fa_email`, `action_email_activate_email`, `magic-link-email`) reçoivent les variables contextuelles nécessaires (`$user`, `$ipAddress`, `$userAgent`, `$date`, ainsi que `$code` pour les actions 2FA/activation ou `$token` pour le lien magique).

<a name="surcharger-le-moteur-de-rendu-via-viewable"></a>
### Surcharger le moteur de rendu via Viewable

Les contrôleurs et actions de Schild utilisent le trait `BlitzPHP\Schild\Traits\Viewable` qui encapsule l'appel à `view()` :

```php
trait Viewable
{
    protected function view(string $view, array $data = [], array $options = []): View
    {
        return view($view, $data, $options);
    }
}
```

Si vous intégrez un moteur de templates tiers (ou un wrapper Inertia / Twig) dans vos propres contrôleurs étendant ceux de Schild, vous pouvez redéfinir la méthode `view()` dans votre contrôleur sans avoir à réécrire toute la logique d'authentification.

<a name="personnalisation-de-l-entite-et-du-modele-utilisateur"></a>
## Personnalisation de l'entité et du modèle utilisateur

Par défaut, Schild persiste les utilisateurs avec `BlitzPHP\Schild\Models\UserModel` et retourne des instances de `BlitzPHP\Schild\Entities\User`. Pour ajouter des colonnes métier, des relations Wolke, des accesseurs ou modifier la logique de recherche lors de la connexion, vous devez créer votre propre modèle (et éventuellement votre propre entité).

<a name="generer-un-modele-et-une-entite-avec-klinge"></a>
### Générer un modèle et une entité avec Klinge

Schild met à disposition le générateur `schild:model` (classe `BlitzPHP\Schild\Commands\Generators\UserModelGenerator`) :

```shell
# Générer app/Models/UserModel.php utilisant l'entité User par défaut
php klinge schild:model

# Générer le modèle ET une entité personnalisée app/Entities/User.php
php klinge schild:model --with-entity

# Générer un modèle avec une entité portant un autre nom
php klinge schild:model --with-entity=Utilisateur

# Spécifier un namespace complet pour l'entité
php klinge schild:model --with-entity="App\Modules\Auth\Entities\Admin"
```

Options disponibles sur `php klinge schild:model [name]` :

<div class="overflow-auto">

| Option / Argument | Description |
|-------------------|-------------|
| `name` | Nom de la classe du modèle (par défaut `UserModel`). |
| `--namespace` | Namespace racine de génération (par défaut `APP_NAMESPACE`, soit `App`). |
| `--suffix` | Ajoute le suffixe `Model` au nom de la classe (ex. `User` devient `UserModel`). |
| `--force` | Force le remplacement du fichier modèle s'il existe déjà. |
| `--with-entity` | Crée ou réutilise une entité personnalisée (nom de classe simple ou FQCN). |

</div>

> **Attention**  
> Ne nommez jamais votre classe modèle `SchildUserModel` : le générateur bloque ce nom afin d'éviter tout conflit avec l'alias de la classe parente `BlitzPHP\Schild\Models\UserModel as ShieldUserModel`.

<a name="personnaliser-l-entite-user"></a>
### Personnaliser l'entité User

L'entité générée dans `app/Entities/User.php` étend `BlitzPHP\Schild\Entities\User`. Vous pouvez y ajouter vos champs `$fillable`, vos `$casts`, vos relations et vos propres méthodes :

```php
<?php

declare(strict_types=1);

namespace App\Entities;

use BlitzPHP\Schild\Authentication\Traits\HasAccessTokens;
use BlitzPHP\Schild\Authentication\Traits\HasHmacTokens;
use BlitzPHP\Schild\Entities\User as ShieldUser;

class User extends ShieldUser
{
    // Ajoutez ces traits si vous utilisez les Access Tokens ou HMAC
    use HasAccessTokens;
    use HasHmacTokens;

    /**
     * {@inheritDoc}
     */
    protected array $fillable = [
        'username',
        'firstname',
        'lastname',
        'phone',
    ];

    /**
     * {@inheritDoc}
     */
    protected array $casts = [
        'id'          => '?integer',
        'active'      => 'boolean',
        'permissions' => 'array',
        'groups'      => 'array',
        'last_active' => 'datetime',
    ];

    /**
     * {@inheritDoc}
     */
    protected array $appends = [
        'email',
    ];

    public function fullName(): string
    {
        return trim("{$this->firstname} {$this->lastname}");
    }
}
```

> **Note**  
> Conservez toujours `'email'` dans `$appends`, ainsi que les casts de base (`'active' => 'boolean'`, `'permissions' => 'array'`, `'groups' => 'array'`, `'last_active' => 'datetime'`), car Schild s'appuie sur ces attributs pour le chargement des identités, groupes et autorisations.

<a name="personnaliser-le-modele-usermodel"></a>
### Personnaliser le modèle UserModel

Dans `app/Models/UserModel.php`, liez `$returnType` à votre entité personnalisée et adaptez si besoin `$fillable` ou `fetchByCredentials()` :

```php
<?php

namespace App\Models;

use App\Entities\User;
use BlitzPHP\Database\Builder\BaseBuilder;
use BlitzPHP\Schild\Models\UserModel as ShieldUserModel;

/**
 * @method User|null findById($id, bool $withPassword = false)
 * @method User|null findByCredentials(array $credentials)
 */
class UserModel extends ShieldUserModel
{
    protected string $returnType = User::class;

    protected array $fillable = [
        'username',
        'firstname',
        'lastname',
        'phone',
        'status',
        'status_message',
        'active',
        'last_active',
    ];

    /**
     * Permet la connexion par numéro de téléphone ou matricule en plus de l'email/username.
     */
    protected function fetchByCredentials(array $credentials, BaseBuilder $builder): ?BaseBuilder
    {
        if (isset($credentials['phone'])) {
            $builder->where('phone', $credentials['phone']);
            unset($credentials['phone']);
        }

        return parent::fetchByCredentials($credentials, $builder);
    }
}
```

Déclarez ensuite votre modèle dans `app/Config/auth.php` sous la clé `user_provider` :

```php
// app/Config/auth.php
return [
    // ...
    'user_provider' => \App\Models\UserModel::class,
    // ...
];
```

<a name="chargement-optimise-des-donnees-utilisateur"></a>
#### Chargement optimisé des données utilisateur

`UserModel` propose plusieurs méthodes fluides pour précharger les données associées lors d'une requête `find*` et éviter le problème de requêtes N+1 :

```php
$userModel = model(\App\Models\UserModel::class);

$users = $userModel
    ->withIdentities()
    ->withGroups()
    ->withPermissions()
    ->findAll();
```

- `withIdentities()` : charge les enregistrements `UserIdentity` liés en une seule requête.
- `withGroups()` : précharge les groupes de chaque utilisateur.
- `withPermissions()` : précharge les permissions directes de chaque utilisateur.

<a name="personnaliser-les-tables-et-le-groupe-de-base-de-donnees"></a>
### Personnaliser les tables et le groupe de base de données

Si vos conventions de nommage exigent d'autres noms de tables ou une connexion de base de données dédiée, modifiez `tables` et `db_group` dans `app/Config/auth.php` :

```php
// app/Config/auth.php
return [
    'db_group' => null, // Ou le nom d'un groupe défini dans app/Config/database.php

    'tables' => [
        'users'             => 'users',
        'identities'        => 'auth_identities',
        'logins'            => 'auth_logins',
        'token_logins'      => 'auth_token_logins',
        'remember_tokens'   => 'auth_remember_tokens',
        'groups_users'      => 'auth_groups_users',
        'permissions_users' => 'auth_permissions_users',
    ],
];
```

> **Attention**  
> Modifiez le tableau `tables` **avant** d'exécuter les migrations (`php klinge migrate --namespace="BlitzPHP\Schild"`), afin que les tables soient créées avec les noms souhaités.

<a name="routes-personnalisees-et-surcharge-des-controleurs"></a>
## Routes personnalisées et surcharge des contrôleurs

<a name="personnalisation-des-routes"></a>
### Personnalisation des routes

Dans `app/Config/routes.php`, la méthode `service('auth')->routes($routes, $config)` (ou `auth()->routes($routes, $config)`) enregistre les groupes de routes suivants :

<div class="overflow-auto">

| Clé de groupe | Méthode & URI | Contrôleur par défaut | Nom de route |
|---------------|---------------|-----------------------|--------------|
| `register` | `GET /register` | `RegisterController::registerView` | `register` |
| `register` | `POST /register` | `RegisterController::registerAction` | — |
| `login` | `GET /login` | `LoginController::loginView` | `login` |
| `login` | `POST /login` | `LoginController::loginAction` | — |
| `magic-link` | `GET /login/magic-link` | `MagicLinkController::loginView` | `magic-link` |
| `magic-link` | `POST /login/magic-link` | `MagicLinkController::loginAction` | — |
| `magic-link` | `GET /login/verify-magic-link` | `MagicLinkController::verify` | `verify-magic-link` |
| `logout` | `GET /logout` | `LoginController::logoutAction` | `logout` |
| `auth-actions` | `GET /auth/a/show` | `ActionController::show` | `auth-action-show` |
| `auth-actions` | `POST /auth/a/handle` | `ActionController::handle` | `auth-action-handle` |
| `auth-actions` | `POST /auth/a/verify` | `ActionController::verify` | `auth-action-verify` |

</div>

Vous pouvez filtrer, préfixer ou rediriger ces routes vers un autre namespace grâce au second paramètre `$config` :

```php
// Exclure certaines routes pour les définir manuellement
auth()->routes($routes, ['except' => ['login', 'register']]);

// N'inclure que les routes de connexion et de déconnexion
auth()->routes($routes, ['only' => ['login', 'logout']]);

// Préfixer toutes les routes d'authentification (ex: /espace-membre/login)
auth()->routes($routes, ['prefix' => 'espace-membre']);

// Pointer vers vos propres contrôleurs dans App\Controllers\Auth
auth()->routes($routes, ['namespace' => 'App\Controllers\Auth']);
```

> **Attention**  
> Les options `'only'` et `'except'` sont mutuellement exclusives : les passer simultanément déclenche une `InvalidArgumentException`.

<a name="surcharger-les-controleurs-schild"></a>
### Surcharger les contrôleurs Schild

Schild s'appuie sur quatre contrôleurs principaux dans `BlitzPHP\Schild\Controllers` :
- `LoginController` (`loginView`, `loginAction`, `logoutAction`, `processValidate`)
- `RegisterController` (`registerView`, `registerAction`, `getUserProvider`, `processValidate`)
- `MagicLinkController` (`loginView`, `loginAction`, `displayMessage`, `verify`, `processValidate`)
- `ActionController` (`_remap`, `show`, `handle`, `verify`)

Si vous ne souhaitez remplacer qu'un ou deux contrôleurs (par exemple `LoginController` et `RegisterController`), excluez-les avec `'except'` puis déclarez vos routes personnalisées :

```php
// app/Config/routes.php
auth()->routes($routes, ['except' => ['login', 'register']]);

$routes->get('connexion', [\App\Controllers\Auth\LoginController::class, 'loginView'], ['as' => 'login']);
$routes->post('connexion', [\App\Controllers\Auth\LoginController::class, 'loginAction']);

$routes->get('inscription', [\App\Controllers\Auth\RegisterController::class, 'registerView'], ['as' => 'register']);
$routes->post('inscription', [\App\Controllers\Auth\RegisterController::class, 'registerAction']);
```

> **Note**  
> Conservez les noms de routes (`'as' => 'login'`, `'as' => 'register'`, etc.) car les vues, middlewares (`SessionAuth`) et contrôleurs internes utilisent `url_to('login')` et `redirect()->route('login')`.

Voici un exemple de contrôleur de connexion personnalisé étendant `BlitzPHP\Schild\Controllers\LoginController` :

```php
<?php

namespace App\Controllers\Auth;

use BlitzPHP\Http\Redirection;
use BlitzPHP\Schild\Controllers\LoginController as ShieldLoginController;

class LoginController extends ShieldLoginController
{
    public function loginAction(): Redirection
    {
        $response = parent::loginAction();

        if (auth()->loggedIn()) {
            // Exemple : journaliser ou enrichir la session après connexion
            session()->set('last_login_ip', $this->request->ip());
        }

        return $response;
    }
}
```

<a name="personnalisation-des-redirections"></a>
### Personnalisation des redirections

Les redirections post-authentification sont configurées dans `app/Config/auth.php` sous deux niveaux :
1. Le tableau `redirects` accepte une URL absolue, un nom de route ou un chemin URI :

```php
// app/Config/auth.php
return [
    'redirects' => [
        'register'          => '/bienvenue',
        'login'             => '/tableau-de-bord',
        'logout'            => 'login',
        'force_reset'       => '/mot-de-passe/modifier',
        'permission_denied' => '/acces-refuse',
        'group_denied'      => '/acces-refuse',
    ],
];
```

2. Pour une logique dynamique (par exemple rediriger un administrateur vers `/admin` et un client vers `/compte`), modifiez les closures `loginRedirect`, `logoutRedirect`, `registerRedirect`, `forcePasswordResetRedirect`, `permissionDeniedRedirect` ou `groupDeniedRedirect` dans `app/Config/auth.php` :

```php
// app/Config/auth.php
'loginRedirect' => static function (): string {
    $session = session();

    if ($beforeUrl = $session->getTempdata('beforeLoginUrl')) {
        return call_user_func(config('auth.getUrl'), $beforeUrl);
    }

    $user = auth()->user();

    if ($user !== null && $user->inGroup('admin', 'superadmin')) {
        return site_url('admin/dashboard');
    }

    return site_url('compte');
},
```

<a name="champs-d-inscription-supplementaires-et-validation"></a>
## Champs d'inscription supplémentaires et validation

La validation des formulaires d'inscription et de connexion est gérée par `BlitzPHP\Schild\Validation\ValidationRules`.

Par défaut, `ValidationRules::register()` vérifie d'abord s'il existe une clé `register` dans votre fichier `app/Config/validation.php` (`config('validation.register')`). Si elle n'est pas définie, Schild applique automatiquement les règles construites à partir de :
- `auth.username_validation_rules` + unicité sur la table `users.username` ;
- `auth.email_validation_rules` + unicité sur la table `auth_identities.secret` ;
- `auth.minimum_password_length` + `Rule::password()->strong()` ;
- `password_confirmation` (`required`, `same:password`).

De la même manière, `ValidationRules::login()` vérifie d'abord `config('validation.login')` avant d'utiliser `auth.valid_fields`.

<a name="etape-1-ajouter-les-colonnes-en-base"></a>
### Étape 1 : Ajouter les colonnes en base de données

Créez une migration pour ajouter vos colonnes supplémentaires à la table `users` :

```shell
php klinge make:migration AddProfileFieldsToUsers
```

```php
<?php

use BlitzPHP\Database\Migration\Migration;
use BlitzPHP\Database\Migration\Structure;

return new class extends Migration
{
    public function up(): void
    {
        $this->modify('users', function (Structure $table) {
            $table->string('firstname', 100)->nullable()->after('username');
            $table->string('lastname', 100)->nullable()->after('firstname');
        });
    }

    public function down(): void
    {
        $this->modify('users', function (Structure $table) {
            $table->dropColumn(['firstname', 'lastname']);
        });
    }
};
```

<a name="etape-2-configurer-les-regles-de-validation"></a>
### Étape 2 : Configurer les règles de validation

Dans `app/Config/validation.php`, définissez les clés `register` (et éventuellement `login`) en respectant le format attendu par `ValidationRules` (`label`, `rules` en tableau, et `messages` optionnel) :

```php
<?php
// app/Config/validation.php

use BlitzPHP\Schild\Validation\ValidationRules;
use BlitzPHP\Validation\Rule;

return [
    'register' => [
        'firstname' => [
            'label' => 'Prénom',
            'rules' => ['required', 'string', 'min:2', 'max:100'],
        ],
        'lastname' => [
            'label' => 'Nom',
            'rules' => ['required', 'string', 'min:2', 'max:100'],
        ],
        'username' => [
            'label' => lang('Auth.username'),
            'rules' => [
                'required',
                'min:3',
                'max:30',
                'regex:/\A[a-zA-Z0-9\.]+\z/',
                Rule::unique('users', 'username'),
            ],
        ],
        'email' => [
            'label' => lang('Auth.email'),
            'rules' => [
                'required',
                'max:254',
                'email',
                Rule::unique('auth_identities', 'secret'),
            ],
        ],
        'password' => [
            'label'    => lang('Auth.password'),
            'rules'    => ['required', 'min:8', Rule::password()->strong()],
            'messages' => [
                'required' => lang('Auth.errorPasswordEmpty'),
            ],
        ],
        'password_confirmation' => ValidationRules::passwordConfirmation(),
    ],
];
```

> **Note**  
> `RegisterController::registerAction()` appelle `$users->newUserEntity(collect($validation->valid())->except('email', 'password')->all())`. Tout champ validé dans `register` (ici `firstname` et `lastname`) est donc automatiquement transmis à votre entité `User` et enregistré en base de données, à condition qu'il soit déclaré dans `$fillable` sur `App\Entities\User` (et `App\Models\UserModel`).

<a name="etape-3-proteger-les-donnees-personnelles-dans-les-mots-de-passe"></a>
### Étape 3 : Protéger les données personnelles dans les mots de passe

Si vous utilisez `NothingPersonalValidator` dans `auth.password_validators`, ajoutez vos nouveaux champs dans `personal_fields` dans `app/Config/auth.php` afin d'empêcher les utilisateurs de choisir un mot de passe contenant leur prénom ou leur nom :

```php
// app/Config/auth.php
return [
    'personal_fields' => ['firstname', 'lastname'],
    'max_similarity'  => 50,
];
```

<a name="services-et-extensions-personnalises"></a>
## Services et extensions personnalisés

<a name="surcharger-les-services-schild"></a>
### Surcharger les services Schild

La classe `BlitzPHP\Schild\Config\Services` déclare trois services principaux :
- `auth(bool $shared = true): Auth`
- `passwords(bool $shared = true): Passwords`
- `jwtManager(bool $shared = true): JwtManager`

Pour remplacer l'un de ces services (par exemple injecter votre propre gestionnaire de mots de passe ou un `JwtManager` configuré avec une autre horloge ou un autre adaptateur `JwtAdapterInterface`), redéfinissez la méthode statique correspondante dans `app/Config/Services.php` (pour plus de détails sur le fonctionnement des services, consultez la [documentation sur la prestation de services](/docs/{version}/services)).

```php
<?php

namespace App\Config;

use BlitzPHP\Schild\Authentication\Jwt\JwtManager;
use BlitzPHP\Schild\Config\Services as SchildServices;

class Services extends SchildServices
{
    public static function jwtManager(bool $shared = true): JwtManager
    {
        if ($shared) {
            return static::sharedInstance('jwtManager');
        }

        return new JwtManager(
            jwtAdapter: new \App\Auth\CustomJwtAdapter(),
        );
    }
}
```

<a name="ajouter-un-authentificateur-ou-un-garde-personnalise"></a>
### Ajouter un authentificateur ou un garde personnalisé

1. **Authentificateur personnalisé** : créez une classe implémentant `BlitzPHP\Schild\Authentication\AuthenticatorInterface` (vous pouvez étendre `BlitzPHP\Schild\Authentication\Authenticators\BaseAuthenticator`), puis enregistrez-la dans `app/Config/auth.php` :

```php
// app/Config/auth.php
return [
    'authenticators' => [
        'tokens'  => \BlitzPHP\Schild\Authentication\Authenticators\AccessTokens::class,
        'session' => \BlitzPHP\Schild\Authentication\Authenticators\Session::class,
        'hmac'    => \BlitzPHP\Schild\Authentication\Authenticators\HmacSha256::class,
        'api_key' => \App\Auth\ApiKeyAuthenticator::class,
    ],
];
```

Vous pourrez alors l'utiliser partout via `auth('api_key')`.

2. **Garde personnalisé pour `AuthMiddleware`** : lorsque vous utilisez le middleware générique `auth:<guard>` (`BlitzPHP\Schild\Middlewares\AuthMiddleware`), vous pouvez enregistrer ou remplacer un garde via `AuthMiddleware::guard()` (par exemple dans le fichier de démarrage de votre application) :

```php
use BlitzPHP\Schild\Middlewares\AuthMiddleware;

AuthMiddleware::guard('api_key', \App\Middlewares\ApiKeyAuth::class);
```

3. **Validateur de mot de passe personnalisé** : implémentez `BlitzPHP\Schild\Authentication\Passwords\ValidatorInterface` et ajoutez votre classe au tableau `password_validators` dans `app/Config/auth.php`.
