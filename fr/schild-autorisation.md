---
title: Autorisation
---

<a name="introduction"></a>
## Introduction

Schild propose un système d'autorisation souple combinant le contrôle d'accès basé sur les rôles (**groupes**) et des **permissions granulaires** (attribuées à des groupes via une matrice ou directement à un utilisateur spécifique).

L'ensemble du mécanisme repose sur :

- Le fichier de configuration `app/Config/auth-groups.php` ;
- Le trait `BlitzPHP\Schild\Authorization\Traits\Authorizable` intégré à l'entité `User` ;
- Les modèles `GroupModel` et `PermissionModel` (tables `auth_groups_users` et `auth_permissions_users`) ;
- L'utilitaire `PermissionMatcher` pour l'évaluation des permissions et des jokers (`*`) ;
- La classe utilitaire `Groups` et l'entité `Group` ;
- Les middlewares de route `group` et `permission`.

<a name="configuration-auth-groups"></a>
## Configuration (`app/Config/auth-groups.php`)

La définition des groupes, des permissions disponibles et de leur association se trouve dans `app/Config/auth-groups.php` :

```php
<?php

return [
    /**
     * Groupe attribué automatiquement aux nouveaux inscrits
     */
    'default_group' => 'user',

    /**
     * Liste des groupes disponibles dans l'application
     */
    'groups' => [
        'superadmin' => [
            'title'       => 'Super Admin',
            'description' => 'Contrôle total du site.',
        ],
        'admin' => [
            'title'       => 'Admin',
            'description' => 'Administrateurs quotidiens du site.',
        ],
        'developer' => [
            'title'       => 'Développeur',
            'description' => 'Programmeurs du site.',
        ],
        'user' => [
            'title'       => 'Utilisateur',
            'description' => 'Utilisateurs généraux du site. Souvent des clients.',
        ],
        'beta' => [
            'title'       => 'Utilisateur bêta',
            'description' => 'A accès aux fonctionnalités de niveau bêta.',
        ],
    ],

    /**
     * Permissions disponibles dans le système
     */
    'permissions' => [
        'admin.access'        => "Peut accéder à la zone d'administration du site",
        'admin.settings'      => 'Peut accéder aux paramètres principaux du site',
        'users.manage-admins' => "Peut gérer d'autres administrateurs",
        'users.create'        => 'Peut créer de nouveaux utilisateurs non-administrateurs',
        'users.edit'          => 'Peut modifier les utilisateurs non-administrateurs existants',
        'users.delete'        => 'Peut supprimer des utilisateurs non-administrateurs existants',
        'beta.access'         => 'Peut accéder aux fonctionnalités de niveau beta',
    ],

    /**
     * Matrice associant les permissions à chaque groupe
     */
    'matrix' => [
        'superadmin' => [
            'admin.*',
            'users.*',
            'beta.*',
        ],
        'admin' => [
            'admin.access',
            'users.create',
            'users.edit',
            'users.delete',
            'beta.access',
        ],
        'developer' => [
            'admin.access',
            'admin.settings',
            'users.create',
            'users.edit',
            'beta.access',
        ],
        'user' => [],
        'beta' => [
            'beta.access',
        ],
    ],
];
```

> **Note**  
> Toute permission attribuée directement à un utilisateur (via `addPermission()` ou `syncPermissions()`) doit impérativement être déclarée dans la clé `'permissions'` de `app/Config/auth-groups.php`, faute de quoi une `BlitzPHP\Schild\Exceptions\AuthorizationException` sera levée.

<a name="gestion-des-groupes-et-permissions"></a>
## Gestion des groupes et permissions sur `User`

L'entité `BlitzPHP\Schild\Entities\User` utilise le trait `BlitzPHP\Schild\Authorization\Traits\Authorizable`, qui met en cache localement les groupes et permissions de l'utilisateur afin de limiter les requêtes en base de données.

<a name="methodes-de-groupes"></a>
### Méthodes liées aux groupes

<a name="ingroup"></a>
#### `inGroup()`

Vérifie si l'utilisateur appartient à **au moins un** des groupes passés en argument (comparaison insensible à la casse) :

```php
<?php

$user = auth()->user();

if ($user->inGroup('admin')) {
    // L'utilisateur fait partie du groupe admin
}

if ($user->inGroup('admin', 'superadmin', 'developer')) {
    // L'utilisateur fait partie d'au moins un de ces groupes
}
```

<a name="getgroups"></a>
#### `getGroups()`

Retourne le tableau des alias de groupes dont l'utilisateur est membre :

```php
<?php

$groups = $user->getGroups(); // ex: ['admin', 'beta']
```

<a name="addgroup"></a>
#### `addGroup()`

Ajoute un ou plusieurs groupes à l'utilisateur et persiste les nouveaux ajouts dans `auth_groups_users`. Chaque nom de groupe est normalisé en minuscules et validé via `GroupModel::isValidGroup()`. Les doublons sont ignorés et une `AuthorizationException` est levée si un groupe n'existe pas dans `auth-groups.groups` :

```php
<?php

$user->addGroup('admin', 'beta');
```

<a name="removegroup"></a>
#### `removeGroup()`

Retire un ou plusieurs groupes de l'utilisateur et met à jour la base de données :

```php
<?php

$user->removeGroup('beta');
```

<a name="syncgroups"></a>
#### `syncGroups()`

Remplace l'ensemble des groupes de l'utilisateur par ceux fournis en paramètres (tous les autres groupes précédemment associés sont supprimés) :

```php
<?php

$user->syncGroups('developer', 'beta');
```

<a name="methodes-de-permissions"></a>
### Méthodes liées aux permissions

<a name="can"></a>
#### `can()`

Vérifie si l'utilisateur dispose d'au moins une des permissions demandées, en inspectant **à la fois** :

1. Les permissions attribuées directement à l'utilisateur (`auth_permissions_users`) ;
2. Les permissions héritées des groupes auxquels l'utilisateur appartient (`auth-groups.matrix`).

L'évaluation s'appuie sur `PermissionMatcher::matches()` et prend en charge les jokers (`*`) :

```php
<?php

if ($user->can('users.edit')) {
    // Autorisé directement ou via l'un de ses groupes
}

if ($user->can('users.create', 'users.edit')) {
    // Autorisé s'il possède au moins l'une des deux permissions
}
```

<a name="haspermission"></a>
#### `hasPermission()`

Vérifie uniquement si l'utilisateur possède la permission **directement** sur son compte, sans tenir compte de ses groupes ni des jokers :

```php
<?php

if ($user->hasPermission('users.delete')) {
    // Permission attribuée explicitement à cet utilisateur
}
```

<a name="getpermissions"></a>
#### `getPermissions()`

Retourne la liste des permissions attribuées directement à l'utilisateur :

```php
<?php

$directPermissions = $user->getPermissions();
```

<a name="addpermission"></a>
#### `addPermission()`

Attribue une ou plusieurs permissions directement à l'utilisateur dans `auth_permissions_users`. Chaque permission est vérifiée par rapport aux clés de `auth-groups.permissions` (lève `AuthorizationException::unknownPermission()` si inconnue) :

```php
<?php

$user->addPermission('users.edit', 'beta.access');
```

<a name="removepermission"></a>
#### `removePermission()`

Retire une ou plusieurs permissions directes de l'utilisateur :

```php
<?php

$user->removePermission('beta.access');
```

<a name="syncpermissions"></a>
#### `syncPermissions()`

Remplace toutes les permissions directes de l'utilisateur par la liste fournie :

```php
<?php

$user->syncPermissions('users.create', 'users.edit');
```

<a name="jokers-et-permissionmatcher"></a>
## Correspondance par jokers (`PermissionMatcher`)

La classe finale `BlitzPHP\Schild\Authorization\PermissionMatcher` compare une permission demandée à une liste de droits accordés (`grants`) :

```php
<?php

use BlitzPHP\Schild\Authorization\PermissionMatcher;

PermissionMatcher::matches('admin.settings', ['admin.*']);       // true
PermissionMatcher::matches('admin.users.edit', ['admin.*']);     // true
PermissionMatcher::matches('users.posts.edit', ['users.*.edit']); // true
```

Les règles de correspondance gérées par `PermissionMatcher` sont les suivantes :

- **Correspondance exacte** : `'users.edit'` correspond à `'users.edit'`.
- **Joker terminal (`prefix.*`)** : `'admin.*'` accorde toutes les permissions commençant par `'admin.'` (quel que soit le nombre de segments suivants).
- **Joker de segment intermédiaire** : `'users.*.edit'` accorde toute permission à 3 segments commençant par `users.` et se terminant par `.edit` (comme `'users.posts.edit'`).
- **Sécurité des motifs** : une permission ou un droit ne peut pas commencer par `*` (par exemple `'*'` ou `'*.edit'` sont rejetés), ni contenir un `*` collé à d'autres caractères dans un même segment (par exemple `'admin*'`).

<a name="chargement-anticipe"></a>
## Chargement anticipé avec `UserModel`

Lorsque vous récupérez une liste d'utilisateurs via `UserModel`, vous pouvez précharger leurs groupes et/ou leurs permissions en une seule requête supplémentaire grâce aux méthodes `withGroups()` et `withPermissions()` :

```php
<?php

$userModel = auth()->getProvider();

$users = $userModel
    ->withGroups()
    ->withPermissions()
    ->findAll();
```

En interne, `UserModel` s'appuie sur `GroupModel::getGroupsByUserIds()` et `PermissionModel::getPermissionsByUserIds()` puis peuple le cache via `setGroupsCache()` et `setPermissionsCache()`.

<a name="classe-groups-et-entite-group"></a>
## Classe utilitaire `Groups` et entité `Group`

Schild met à disposition la classe `BlitzPHP\Schild\Authorization\Groups` et l'entité `BlitzPHP\Schild\Entities\Group` pour consulter ou modifier dynamiquement les groupes et leurs permissions (persistés via `blitz-php/parametres`) :

```php
<?php

use BlitzPHP\Schild\Authorization\Groups;
use BlitzPHP\Schild\Entities\Group;

$groupsManager = new Groups();

// Récupérer les informations d'un groupe
$adminGroup = $groupsManager->info('admin');

if ($adminGroup !== null) {
    $permissions = $adminGroup->permissions();
    $canSettings = $adminGroup->can('admin.settings');

    // Ajouter ou retirer une permission au groupe
    $adminGroup->addPermission('admin.settings');
    $adminGroup->removePermission('users.delete');

    // Ou remplacer toutes les permissions du groupe
    $adminGroup->setPermissions(['admin.access', 'users.*']);
}

// Créer ou mettre à jour un groupe dynamiquement
$newGroup = new Group([
    'alias'       => 'moderator',
    'title'       => 'Modérateur',
    'description' => 'Peut modérer le contenu publié.',
]);
$groupsManager->save($newGroup);
```

<a name="modeles-groupmodel-et-permissionmodel"></a>
## Modèles `GroupModel` et `PermissionModel`

Les deux modèles héritent de `BlitzPHP\Schild\Models\BaseModel` :

- **`BlitzPHP\Schild\Models\GroupModel`** (table `auth.tables.groups_users`, champs remplissables `['user_id', 'group', 'created_at']`) : fournit `getForUser(User $user)`, `isValidGroup(string $group)`, `getGroupsByUserIds(array $userIds)`, `deleteAll($userId)` et `deleteNotIn($userId, $cache)`.
- **`BlitzPHP\Schild\Models\PermissionModel`** (table `auth.tables.permissions_users`, champs remplissables `['user_id', 'permission', 'created_at']`) : fournit `getForUser(User $user)`, `getPermissionsByUserIds(array $userIds)`, `deleteAll($userId)` et `deleteNotIn($userId, $cache)`.

<a name="middlewares-d-autorisation"></a>
## Middlewares `Group` et `Permission`

Schild enregistre automatiquement les alias `group` (`BlitzPHP\Schild\Middlewares\Group`) et `permission` (`BlitzPHP\Schild\Middlewares\Permission`) dans votre application. Ces deux middlewares étendent `AbstractAuthMiddleware` et réalisent les étapes suivantes :

1. Vérifient d'abord si l'utilisateur est connecté (`auth()->loggedIn()`). Si ce n'est pas le cas, l'URL courante est sauvegardée en session (`beforeLoginUrl` / `intendedUrl`) et l'utilisateur est redirigé vers la route `login`.
2. Vérifient ensuite l'autorisation :
   - `Group` appelle `auth()->user()->inGroup(...$this->arguments)` ;
   - `Permission` vérifie si `auth()->user()->can($permission)` est vrai pour **au moins une** des permissions passées dans `$this->arguments`.
3. En cas de refus, l'utilisateur est redirigé vers l'URL configurée dans `auth.groupDeniedRedirect` ou `auth.permissionDeniedRedirect` avec le message d'erreur `lang('Auth.notEnoughPrivilege')`.

Voici comment les appliquer sur vos routes ou groupes de routes :

```php
<?php

// Route réservée aux membres du groupe "admin" ou "superadmin"
$routes->get('admin', 'AdminController::index', ['middleware' => 'group:admin,superadmin']);

// Groupe de routes protégé par permission
$routes->group('users', ['middleware' => 'permission:users.create,users.edit'], static function ($routes) {
    $routes->get('new', 'UsersController::create');
    $routes->post('store', 'UsersController::store');
});

// Combinaison de plusieurs middlewares (ex. authentification + permission)
$routes->delete('users/(:num)', 'UsersController::delete/$1', [
    'middleware' => ['auth:session', 'permission:users.delete'],
]);
```

> **Note**  
> Vous pouvez personnaliser les destinations de redirection en cas d'accès refusé dans `app/Config/auth.php` via la clé `'redirects'` (`'permission_denied'` et `'group_denied'`), ou en personnalisant les closures `'permissionDeniedRedirect'` et `'groupDeniedRedirect'`.
