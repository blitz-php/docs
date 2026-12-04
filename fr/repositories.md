---
title: Repositories
---

<a name="introduction"></a>
## Introduction

Dans BlitzPHP, la couche base de données propose une implémentation du pattern Repository à travers la classe abstraite `BlitzPHP\Database\Model` (qui implémente l'interface `BlitzPHP\Contracts\Database\RepositoryInterface`).

Chaque modèle représente généralement une table de votre base de données et fournit un ensemble complet de méthodes pour effectuer les opérations courantes sans avoir à écrire manuellement des requêtes SQL :

- Connexion automatique au groupe de base de données configuré ;
- Opérations CRUD complètes (`find`, `findAll`, `create`, `modify`, `save`, `remove`, `purge`) ;
- Protection contre l'assignation de masse via `$fillable` et `$guarded` ;
- Gestion automatique des horodatages (`$useTimestamps`) et de la suppression logique (`$useSoftDeletes`) ;
- Validation automatique des données avant insertion ou mise à jour ;
- Callbacks et événements du cycle de vie (`beforeInsert`, `afterInsert`, `beforeFind`, etc.) ;
- Pagination, traitement par lots (`chunk`) et changement dynamique du format de retour ;
- Proxy transparent vers le [Query Builder](/docs/{version}/query-builder) et la connexion active.

> **Note**  
> Si vous recherchez un ORM orienté objet complet avec entités typées, relations et mutateurs, consultez la documentation de [Wolke - ORM](/docs/{version}/wolke). La classe `BlitzPHP\Database\Model` est quant à elle idéale pour une approche légère orientée table/repository.

<a name="creation-d-un-modele"></a>
## Création d'un modèle

<a name="generateur-klinge"></a>
### Générateur Klinge

Par convention, les modèles sont placés dans le répertoire `app/Models`. Vous pouvez générer rapidement un nouveau modèle à l'aide de la commande [Klinge](/docs/{version}/klinge) `make:model` :

```shell
php klinge make:model User
```

Cette commande accepte plusieurs options permettant de personnaliser le squelette généré :

<div class="overflow-auto">

| Option | Description | Valeur par défaut |
| --- | --- | --- |
| `--table` | Nom de la table associée au modèle | Pluriel en minuscules du nom de la classe |
| `--dbgroup` | Nom du groupe de connexion à utiliser (`$group`) | `null` (connexion par défaut) |
| `--return` | Type de retour des résultats (`array`, `object` ou `entity`) | `array` |
| `--namespace` | Namespace racine du modèle généré | `APP_NAMESPACE` (`App`) |
| `--suffix` | Ajoute `Model` au nom de la classe (ex: `User` devient `UserModel`) | Désactivé |
| `--force` | Force l'écrasement du fichier s'il existe déjà | Désactivé |

</div>

Par exemple, pour créer un modèle `UserModel` lié à la table `utilisateurs` et retournant des objets :

```shell
php klinge make:model User --suffix --table=utilisateurs --return=object
```

<a name="structure-de-base"></a>
### Structure de base

Voici un exemple minimal de modèle étendant `BlitzPHP\Database\Model` :

```php
<?php

namespace App\Models;

use BlitzPHP\Database\Model;

class UserModel extends Model
{
    protected string $table = 'users';

    protected string $primaryKey = 'id';

    protected string $returnType = 'array';

    protected array $fillable = [
        'name',
        'email',
        'password',
    ];

    protected bool $useTimestamps = true;
}
```

<a name="instanciation-et-injection-de-dependances"></a>
### Instanciation et injection de dépendances

Le constructeur de `BlitzPHP\Database\Model` attend une instance de `BlitzPHP\Contracts\Database\ConnectionResolverInterface` (et optionnellement une `BlitzPHP\Contracts\Database\ConnectionInterface`) :

```php
public function __construct(
    protected ConnectionResolverInterface $resolver,
    ?ConnectionInterface $db = null
)
```

Grâce au [conteneur d'injection de dépendances](/docs/{version}/conteneur), vous pouvez injecter directement vos modèles dans les constructeurs ou méthodes de vos [contrôleurs](/docs/{version}/controleurs) :

```php
<?php

namespace App\Controllers;

use App\Models\UserModel;

class UserController extends AppController
{
    public function __construct(protected UserModel $users)
    {
    }

    public function index()
    {
        $users = $this->users->findAll();

        return $this->view('users/index', compact('users'));
    }

    public function show(int $id)
    {
        $user = $this->users->find($id);

        return $this->view('users/show', compact('user'));
    }
}
```

Si vous devez instancier un modèle manuellement (par exemple dans un script, un test ou un service), utilisez le conteneur ou passez le gestionnaire de base de données :

```php
use App\Models\UserModel;
use BlitzPHP\Database\Config\Services;

// Via le conteneur de services
$users = service('container')->get(UserModel::class);

// Ou manuellement avec le DatabaseManager
$users = new UserModel(Services::dbManager());
```

<a name="configuration-du-modele"></a>
## Configuration du modèle

Vous pouvez personnaliser le comportement de votre modèle en surchargeant ses propriétés protégées. Le tableau ci-dessous récapitule l'ensemble des propriétés disponibles :

<div class="overflow-auto">

| Propriété | Type | Défaut | Description |
| --- | --- | --- | --- |
| `$table` | `string` | `''` | Nom de la table SQL associée au modèle |
| `$primaryKey` | `string` | `'id'` | Nom de la colonne clé primaire |
| `$returnType` | `string` | `'array'` | Type de retour des résultats (`'array'`, `'object'` ou un nom de classe) |
| `$group` | `?string` | `null` | Groupe de connexion défini dans `app/Config/database.php` |
| `$useAutoIncrement` | `bool` | `true` | Indique si la clé primaire est auto-incrémentée |
| `$dateFormat` | `string` | `'datetime'` | Format des dates pour les timestamps/soft deletes (`'datetime'`, `'date'` ou `'int'`) |
| `$useSoftDeletes` | `bool` | `false` | Active la suppression logique au lieu de la suppression physique |
| `$deletedField` | `string` | `'deleted_at'` | Colonne utilisée pour stocker la date de suppression logique |
| `$useTimestamps` | `bool` | `false` | Remplit automatiquement les colonnes de création et de mise à jour |
| `$createdField` | `string` | `'created_at'` | Colonne utilisée pour la date de création |
| `$updatedField` | `string` | `'updated_at'` | Colonne utilisée pour la date de mise à jour |
| `$fillable` | `list<string>` | `[]` | Liste blanche des champs autorisés lors de l'assignation de masse |
| `$guarded` | `list<string>` | `['id']` | Liste noire des champs protégés contre l'assignation de masse |
| `$rules` | `array<string, string>` | `[]` | Règles de validation appliquées lors de `create()` et `modify()` |
| `$messages` | `array<string, string>` | `[]` | Messages d'erreur de validation personnalisés |
| `$perPage` | `int` | `15` | Nombre d'éléments par page par défaut pour `paginate()` |
| `$allowCallbacks` | `bool` | `true` | Active ou désactive l'exécution des callbacks du cycle de vie |

</div>

<a name="details-sur-les-formats-de-date"></a>
### Format des dates (`$dateFormat`)

Lorsque `$useTimestamps` ou `$useSoftDeletes` est activé, le modèle formate automatiquement la date courante selon la valeur de `$dateFormat` :

- `'datetime'` : chaîne au format SQL `Y-m-d H:i:s` (par défaut) ;
- `'date'` : chaîne au format SQL `Y-m-d` ;
- `'int'` : timestamp Unix entier (`int`).

```php
protected bool $useTimestamps = true;
protected string $dateFormat  = 'datetime';
protected string $createdField = 'created_at';
protected string $updatedField = 'updated_at';
```

> **Note**  
> Si les données transmises à `create()` ou `modify()` contiennent déjà une valeur pour `$createdField` ou `$updatedField`, le modèle conserve votre valeur au lieu de l'écraser.

<a name="operations-crud-et-recuperation"></a>
## Opérations CRUD et récupération

<a name="recuperer-des-donnees"></a>
### Récupérer des données

<a name="find"></a>
#### `find($id = null)`

La méthode `find()` permet de récupérer un ou plusieurs enregistrements à partir de la clé primaire (`$primaryKey`) :

```php
// Récupère un seul enregistrement (retourne array|object|null)
$user = $userModel->find(1);

// Récupère plusieurs enregistrements par leurs IDs (retourne une Collection)
$users = $userModel->find([1, 2, 3]);

// Récupère tous les enregistrements si aucun ID n'est fourni (retourne une Collection)
$allUsers = $userModel->find();
```

Lorsque l'identifiant fourni est un entier ou une chaîne de caractères (différent de `0` / `'0'`), `find()` limite la requête à un seul résultat et retourne directement le premier élément (ou `null` s'il n'existe pas). Si vous passez un tableau d'identifiants ou `null`, elle retourne une instance de `BlitzPHP\Utilities\Iterable\Collection`.

<a name="findall"></a>
#### `findAll(?int $limit = null, int $offset = 0)`

La méthode `findAll()` récupère tous les enregistrements correspondant aux clauses précédemment chaînées sur le modèle et retourne une [Collection](/docs/{version}/collection). Vous pouvez lui passer une limite et un décalage (*offset*) :

```php
// Tous les utilisateurs
$users = $userModel->findAll();

// Les 10 premiers utilisateurs
$users = $userModel->findAll(10);

// 10 utilisateurs à partir du 21e (offset 20)
$users = $userModel->findAll(10, 20);

// Avec chaînage du Query Builder
$activeUsers = $userModel
    ->where('status', 'active')
    ->orderBy('created_at', 'DESC')
    ->findAll(20);
```

<a name="countallresults"></a>
#### `countAllResults(bool $reset = true)`

Compte le nombre d'enregistrements correspondant à la requête courante (en tenant compte automatiquement de la condition de suppression logique) :

```php
$totalActive = $userModel->where('status', 'active')->countAllResults();
```

<a name="inserer-des-donnees"></a>
### Insérer des données (`create`)

La méthode `create(array|object $data, bool $returnId = true)` insère un nouvel enregistrement dans la table :

```php
$userId = $userModel->create([
    'name'     => 'Alice Dupont',
    'email'    => 'alice@exemple.com',
    'password' => password_hash('secret', PASSWORD_DEFAULT),
]);

if ($userId === false) {
    // Échec de validation ou annulation par un callback beforeInsert
    $errors = $userModel->errors;
}
```

Par défaut (`$returnId = true`), `create()` retourne l'identifiant généré (`int`) et le mémorise dans `$lastInsertId`. Si vous passez `false` en second paramètre, la méthode retourne un booléen indiquant le succès de l'opération.

Vous pouvez à tout moment récupérer le dernier ID inséré avec `lastInsertId()` :

```php
$lastId = $userModel->lastInsertId();
```

<a name="mettre-a-jour-des-donnees"></a>
### Mettre à jour des données (`modify`)

La méthode `modify($id, array|object $data)` met à jour un ou plusieurs enregistrements existants :

```php
// Mise à jour par clé primaire
$updated = $userModel->modify(1, [
    'name' => 'Alice Martin',
]);

// Mise à jour de plusieurs enregistrements
$userModel->modify([1, 2, 3], [
    'status' => 'verified',
]);

// Mise à jour via une clause WHERE préalable (en passant null ou '' comme $id)
$userModel->where('role', 'guest')->modify(null, [
    'status' => 'expired',
]);
```

Quelques comportements importants de `modify()` :

- La clé primaire (`$primaryKey`) est automatiquement retirée du tableau `$data` pour éviter sa modification accidentelle ;
- Si `$id` est vide (`null`, `''`, `0`, `'0'`, `[]`), le modèle tente d'extraire la clé primaire depuis `$data` ;
- Par mesure de sécurité, si aucune clause `WHERE` n'est présente sur le builder (ni via `$id`, ni via un appel préalable à `where()`), une exception `BlitzPHP\Database\Exceptions\DatabaseException` est levée ;
- Si `$data` devient vide après filtrage `$fillable`/`$guarded`, la méthode retourne `true` sans exécuter de requête ;
- En cas d'échec de validation ou d'annulation par `beforeUpdate`, la méthode retourne `false`.

<a name="sauvegarder-des-donnees"></a>
### Sauvegarder intelligemment (`save`)

La méthode `save(array|object $data): bool` détermine automatiquement s'il faut insérer un nouvel enregistrement (via `create()`) ou mettre à jour un enregistrement existant (via `modify()`) :

```php
// Insertion (pas de clé primaire fournie)
$userModel->save([
    'name'  => 'Bob',
    'email' => 'bob@exemple.com',
]);

// Mise à jour (clé primaire présente)
$userModel->save([
    'id'    => 1,
    'name'  => 'Bob Modifié',
]);
```

La détection s'appuie sur la méthode interne `shouldUpdate()` :

1. Si la valeur de `$primaryKey` est absente ou vide dans `$data`, `save()` appelle `create()` ;
2. Si `$useAutoIncrement` vaut `true` et que la clé primaire est fournie, `save()` appelle `modify()` ;
3. Si `$useAutoIncrement` vaut `false` (par exemple avec des UUIDs), le modèle vérifie si un enregistrement avec cette clé existe déjà en base (`countAllResults() === 1`) pour décider entre `modify()` et `create()`.

> **Attention**  
> Si vous utilisez des clés primaires non auto-incrémentées (comme des UUIDs), pensez à définir `protected bool $useAutoIncrement = false;` afin que `save()` vérifie l'existence de la ligne avant de choisir entre insertion et mise à jour, et à retirer `'id'` de `$guarded` ou l'ajouter dans `$fillable`.

<a name="supprimer-des-donnees"></a>
### Supprimer des données (`remove` et `purge`)

La méthode `remove($id, bool $force = false): bool` supprime un ou plusieurs enregistrements :

```php
// Supprime l'enregistrement avec l'ID 1
$userModel->remove(1);

// Supprime plusieurs enregistrements
$userModel->remove([1, 2, 3]);

// Supprime via une clause WHERE préalable
$userModel->where('status', 'banned')->remove(null);
```

Comme pour `modify()`, si aucune condition `WHERE` n'est définie, une `DatabaseException` est levée pour éviter toute suppression accidentelle de toute la table.

Si `$useSoftDeletes` est activé sur le modèle, `remove()` effectue par défaut une suppression logique. Passez `true` comme second argument (`$force = true`) pour forcer une suppression physique définitive.

<a name="pagination"></a>
### Pagination (`paginate`)

La méthode `paginate(?int $limit = null, ?int $page = null, ?int $total = null): array` simplifie le découpage de vos résultats en pages :

```php
$page   = (int) $this->request->query('page', 1);
$result = $userModel->where('active', 1)->paginate(20, $page);

// Accès aux données et aux métadonnées de pagination
$users      = $result['data']; // Instance de Collection
$pagination = $result['pagination'];
```

Le tableau retourné contient deux clés :

- `'data'` : une `Collection` contenant les enregistrements de la page demandée ;
- `'pagination'` : un tableau associatif contenant :
  - `'total'` : nombre total d'enregistrements ;
  - `'per_page'` : nombre d'éléments par page ;
  - `'current_page'` : numéro de la page courante (au minimum `1`) ;
  - `'last_page'` : numéro de la dernière page ;
  - `'from'` : index du premier élément affiché ;
  - `'to'` : index du dernier élément affiché.

Si `$limit` est omis ou `null`, le modèle utilise la valeur de la propriété `$perPage` (`15` par défaut).

<a name="traitement-par-lots"></a>
### Traitement par lots (`chunk`)

Lorsque vous devez traiter un grand volume de lignes sans saturer la mémoire PHP, utilisez `chunk(int $size, Closure $callback): bool` :

```php
$userModel->where('active', 1)->chunk(200, function ($users, int $page) {
    foreach ($users as $user) {
        // Traiter chaque utilisateur...
    }

    // Retourner false interrompt le traitement des lots suivants
});
```

Si `$returnType` (ou le type défini via `asObject()`) correspond à une classe existante, chaque ligne du lot est automatiquement convertie vers cette classe via `mapInto()`.

<a name="suppression-logique"></a>
## Suppression logique (Soft Deletes)

La suppression logique consiste à marquer un enregistrement comme supprimé via un horodatage dans une colonne dédiée (par défaut `deleted_at`) plutôt que de l'effacer physiquement de la base de données.

Pour l'activer sur un modèle :

```php
class PostModel extends Model
{
    protected string $table = 'posts';

    protected bool $useSoftDeletes = true;
    protected string $deletedField = 'deleted_at';

    // Optionnel : format de date utilisé pour deleted_at
    protected string $dateFormat = 'datetime';
}
```

Une fois activée :

- Les méthodes `find()`, `findAll()` et `countAllResults()` ajoutent automatiquement `WHERE deleted_at IS NULL` ;
- La méthode `remove($id)` remplit `deleted_at` avec la date courante (et met également à jour `$updatedField` si `$useTimestamps` est `true` et `$updatedField` non vide).

<a name="filtrer-les-enregistrements-supprimes"></a>
### Filtrer les enregistrements supprimés

Vous pouvez modifier ponctuellement ce comportement pour la prochaine requête grâce aux méthodes fluides suivantes :

```php
// Inclure les éléments supprimés logiquement dans les résultats
$allPosts = $postModel->withDeleted()->findAll();

// Récupérer uniquement les éléments supprimés logiquement (corbeille)
$trashedPosts = $postModel->onlyDeleted()->findAll();

// Désactiver temporairement withDeleted()
$activePosts = $postModel->withDeleted(false)->findAll();
```

<a name="suppression-definitive-et-purge"></a>
### Suppression définitive et purge

Pour contourner la suppression logique et supprimer définitivement un enregistrement :

```php
// Suppression physique d'un enregistrement spécifique
$postModel->remove(5, force: true);

// Purge définitive de TOUS les enregistrements marqués comme supprimés
$deletedCount = $postModel->purge();
```

`purge()` retourne le nombre de lignes définitivement supprimées (ou `0` si `$useSoftDeletes` vaut `false`).

> **Note**  
> Les modificateurs temporaires comme `withDeleted()`, `onlyDeleted()`, `asArray()`, `asObject()`, `allowCallbacks()` et `withoutCallbacks()` sont automatiquement réinitialisés à leurs valeurs par défaut après l'exécution de la requête.

<a name="type-de-retour-dynamique"></a>
## Type de retour dynamique

Par défaut, `$returnType` est défini à `'array'`, ce qui signifie que chaque enregistrement est retourné sous forme de tableau associatif. Vous pouvez modifier ce comportement globalement sur le modèle :

```php
// Retourner des objets stdClass par défaut
protected string $returnType = 'object';

// Ou retourner des instances d'une classe spécifique
protected string $returnType = \App\Entities\User::class;
```

Vous pouvez également changer le type de retour pour une seule requête sans modifier la configuration globale du modèle :

```php
// Forcer un retour en tableau associatif pour cette requête
$user = $userModel->asArray()->find(1);

// Forcer un retour en stdClass pour cette requête
$users = $userModel->asObject()->findAll();

// Forcer un retour vers une classe personnalisée
$users = $userModel->asObject(\App\Entities\User::class)->findAll();
```

<a name="assignation-de-masse"></a>
## Assignation de masse (`$fillable` et `$guarded`)

Afin d'éviter qu'un utilisateur malveillant ne modifie des colonnes sensibles (comme `is_admin` ou `role`) en injectant des champs supplémentaires dans une requête HTTP, `create()`, `modify()` et `save()` filtrent les données avant toute opération en base.

- **`$fillable`** : si ce tableau n'est pas vide, **seules** les clés listées dans `$fillable` sont conservées ;
- **`$guarded`** : si `$fillable` est vide et que `$guarded` n'est pas vide, les clés listées dans `$guarded` sont **exclues** (par défaut `['id']`).

```php
class UserModel extends Model
{
    protected string $table = 'users';

    // Seuls ces champs pourront être insérés ou mis à jour via le modèle
    protected array $fillable = ['name', 'email', 'password'];
}
```

> **Note**  
> Si vous passez un objet à `create()`, `modify()` ou `save()`, le modèle le convertit automatiquement en tableau avant le filtrage : s'il dispose d'une méthode `toArray()`, celle-ci est appelée ; sinon, ses propriétés publiques et protégées sont extraites via `ReflectionClass` (les instances de `BlitzPHP\Utilities\DateTime\Date` sont converties selon `$dateFormat`).

<a name="validation-integree"></a>
## Validation intégrée

Vous pouvez définir des règles et messages de validation directement dans votre modèle via les propriétés `$rules` et `$messages`. La syntaxe suit celle du module de [Validation des données](/docs/{version}/validation) :

```php
class UserModel extends Model
{
    protected string $table = 'users';

    protected array $fillable = ['name', 'email', 'password'];

    protected array $rules = [
        'name'     => 'required|min:3|max:100',
        'email'    => 'required|email',
        'password' => 'required|min:8',
    ];

    protected array $messages = [
        'name.required'  => 'Le nom est obligatoire.',
        'email.email'    => 'Veuillez saisir une adresse email valide.',
        'password.min'   => 'Le mot de passe doit contenir au moins 8 caractères.',
    ];
}
```

Lors de l'appel à `create()` ou `modify()` (ainsi que `save()`), si `$rules` n'est pas vide, le validateur (`BlitzPHP\Validation\Validator`) est exécuté automatiquement après le filtrage `$fillable`/`$guarded`. Si la validation échoue :

1. La méthode retourne `false` sans exécuter de requête SQL ;
2. L'objet `BlitzPHP\Validation\ErrorBag` contenant les erreurs est accessible via `$model->errors`.

```php
if ($userModel->create($data) === false) {
    $errors = $userModel->errors; // BlitzPHP\Validation\ErrorBag|null

    if ($errors !== null) {
        return back()->withErrors($errors)->withInput();
    }
}
```

<a name="callbacks-et-evenements"></a>
## Callbacks et événements du cycle de vie

Les modèles peuvent déclencher des méthodes internes à différents moments clés de leur cycle de vie (par exemple pour hacher un mot de passe, générer un slug, journaliser une action ou nettoyer des données).

<a name="evenements-disponibles"></a>
### Événements disponibles

Voici la liste des propriétés de callback supportées par `BlitzPHP\Database\Model` :

- `$beforeInsert` / `$afterInsert`
- `$beforeUpdate` / `$afterUpdate`
- `$beforeDelete` / `$afterDelete`
- `$beforeFind` / `$afterFind`
- `$beforeBulkInsert` / `$afterBulkInsert`
- `$beforeBulkUpdate` / `$afterBulkUpdate`

<a name="declarer-et-implementer-un-callback"></a>
### Déclarer et implémenter un callback

Pour enregistrer un callback, ajoutez le nom de la méthode du modèle dans le tableau de l'événement souhaité :

```php
<?php

namespace App\Models;

use BlitzPHP\Database\Model;
use BlitzPHP\Utilities\String\Text;

class ArticleModel extends Model
{
    protected string $table = 'articles';

    protected array $fillable = ['title', 'slug', 'content'];

    protected array $beforeInsert = ['generateSlug'];
    protected array $beforeUpdate = ['generateSlug'];
    protected array $afterFind    = ['formatTitle'];

    protected function generateSlug(array $payload): array
    {
        if (isset($payload['data']['title']) && empty($payload['data']['slug'])) {
            $payload['data']['slug'] = Text::slug($payload['data']['title']);
        }

        return $payload;
    }

    protected function formatTitle(array $payload): array
    {
        // Pour find() en mode singleton ou findAll()
        if ($payload['singleton'] && is_array($payload['data'])) {
            $payload['data']['title'] = ucfirst($payload['data']['title']);
        }

        return $payload;
    }
}
```

<a name="structure-du-payload-et-annulation"></a>
### Structure du payload et annulation

Chaque méthode de callback reçoit un tableau associatif `$payload` dont le contenu dépend de l'événement :

<div class="overflow-auto">

| Événement | Clés présentes dans `$payload` |
| --- | --- |
| `beforeFind` | `method` (`'find'` ou `'findAll'`), `singleton` (`bool`), et selon la méthode : `id` ou `limit` et `offset` |
| `afterFind` | Mêmes clés que `beforeFind` + `data` (résultat ou `Collection`) |
| `beforeInsert` | `data` (tableau des données filtrées et horodatées) |
| `afterInsert` | `id` (`lastInsertId`), `data`, `result` |
| `beforeUpdate` | `id`, `data` |
| `afterUpdate` | `id`, `data`, `result` |
| `beforeDelete` | `id`, `force` (`bool`) |
| `afterDelete` | `id`, `result`, `force` |

</div>

- Pour **modifier** les données ou résultats en cours de route, retournez le tableau `$payload` mis à jour ;
- Pour **annuler** une opération dans un callback `before*` (`beforeFind`, `beforeInsert`, `beforeUpdate`, `beforeDelete`), retournez `false`. L'exécution des callbacks suivants et la requête SQL seront immédiatement interrompues.

<a name="desactiver-temporairement-les-callbacks"></a>
### Désactiver temporairement les callbacks

Vous pouvez désactiver les callbacks globalement via `protected bool $allowCallbacks = false;`, ou ponctuellement pour la prochaine opération :

```php
// Désactive les callbacks pour la prochaine opération uniquement
$userModel->withoutCallbacks()->create($data);

// Équivalent explicite
$userModel->allowCallbacks(false)->modify(1, $data);

// Réactive temporairement si $allowCallbacks = false sur le modèle
$userModel->allowCallbacks(true)->create($data);
```

<a name="proxy-vers-le-query-builder"></a>
## Proxy vers le Query Builder

La classe `Model` agit comme un proxy fluide vers le [Query Builder](/docs/{version}/query-builder) (`BlitzPHP\Database\Builder\BaseBuilder`) ainsi que vers la connexion (`BlitzPHP\Database\Connection\BaseConnection`).

<a name="appels-chaines-sur-le-modele"></a>
### Appels chaînés sur le modèle

Toute méthode du Query Builder appelée directement sur le modèle est transmise au builder courant :

```php
$users = $userModel
    ->select('id, name, email')
    ->where('active', 1)
    ->where('role', 'editor')
    ->orderBy('name', 'ASC')
    ->findAll();
```

Lorsque la méthode du Query Builder retourne une instance de `BaseBuilder`, le modèle retourne `$this` pour préserver le chaînage fluide avec ses propres méthodes (`find`, `findAll`, `paginate`, `modify`, `remove`, etc.). Si la méthode appelée n'existe pas sur le builder, le modèle délègue l'appel à `$this->db` (`BaseConnection`).

<a name="acceder-au-builder-query-builder-table"></a>
### Accéder au builder : `query()`, `builder()` et `table()`

Vous pouvez obtenir explicitement l'instance sous-jacente de `BaseBuilder` ou cibler une autre table (avec ou sans alias) :

```php
// Récupère le BaseBuilder pour la table par défaut du modèle
$builder = $userModel->query();
// ou
$builder = $userModel->builder();

// Récupère le BaseBuilder pour une autre table (avec alias optionnel)
$ordersBuilder = $userModel->builder('orders as o');

// Change la table active sur le modèle de manière fluide
$invoices = $userModel
    ->table('invoices as inv')
    ->where('inv.paid', true)
    ->findAll();
```

> **Note**  
> Les builders sont mis en cache par nom de table (ou alias) dans le modèle durant son cycle de vie, ce qui permet de travailler efficacement sur plusieurs tables ou alias si nécessaire.
