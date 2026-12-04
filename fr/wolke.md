---
title: Démarrer
---

<a name="introduction"></a>
## Introduction

**Wolke** (`blitz-php/wolke`) est l'ORM orienté objet du framework BlitzPHP. Inspiré d'Eloquent, il offre une implémentation du patron *Active Record* expressive et intuitive pour interagir avec votre base de données en manipulant des classes PHP plutôt qu'en écrivant manuellement des requêtes SQL.

Contrairement aux [Repositories](/docs/{version}/repositories) de `blitz-php/database` (`BlitzPHP\Database\Model`) qui sont orientés table et retournent des tableaux ou des objets simples, **Wolke** modélise chaque table de votre base de données par une **entité** dédiée (stockée dans `app/Entities/`). Chaque entité étend `BlitzPHP\Wolke\Entity` et dispose de son propre constructeur de requêtes (`BlitzPHP\Wolke\Builder`), de relations typées, de mutateurs, de casts et d'événements de cycle de vie.

<a name="installation"></a>
## Installation

Le package `blitz-php/wolke` nécessite **PHP 8.2+** et s'appuie sur `blitz-php/database`. Installez-le via Composer :

```shell
composer require blitz-php/wolke
```

Si ce n'est pas déjà fait, assurez-vous que vos connexions à la base de données sont configurées dans `app/Config/database.php` (consultez la documentation [Base de données](/docs/{version}/base-de-donnees)).

<a name="utilisation-autonome"></a>
### Utilisation autonome (hors application BlitzPHP)

Si vous utilisez `blitz-php/wolke` en dehors d'un cycle de requête complet de BlitzPHP, vous devez associer un résolveur de connexion (`BlitzPHP\Contracts\Database\ConnectionResolverInterface`) et, si vous utilisez les événements/observateurs, un répartiteur d'événements (`BlitzPHP\Wolke\Contracts\Dispatcher`) à la classe `BlitzPHP\Wolke\Model` :

```php
use BlitzPHP\Database\DatabaseManager;
use BlitzPHP\Wolke\Model;
use BlitzPHP\Wolke\Observers\Dispatcher;

Model::setConnectionResolver(new DatabaseManager());
Model::setEventDispatcher(new Dispatcher());
```

<a name="generer-et-inspecter-des-entites"></a>
## Générer et inspecter des entités

<a name="generer-une-entite"></a>
### Générer une entité (`make:entity`)

Pour démarrer rapidement, utilisez la commande [Klinge](/docs/{version}/klinge) `make:entity` afin de créer une nouvelle classe d'entité dans le répertoire `app/Entities/` :

```shell
php klinge make:entity Flight
```

Vous pouvez également demander à Klinge de générer en même temps les fichiers associés (migration, seeder, contrôleur, validation) grâce aux options de la commande :

<div class="overflow-auto">

| Option | Raccourci | Description |
| --- | --- | --- |
| `--all` | `-a` | Génère l'entité ainsi que sa migration, son seeder et son contrôleur de ressources |
| `--controller` | `-c` | Crée un contrôleur pour l'entité |
| `--migration` | `-m` | Crée le fichier de [migration](/docs/{version}/migrations) associé |
| `--seed` | `-s` | Crée le fichier [seeder](/docs/{version}/seeders) associé |
| `--resource` | `-r` | Indique que le contrôleur généré doit être un contrôleur de ressources |
| `--api` | | Indique que le contrôleur généré doit être un contrôleur de ressource API |
| `--validation` | `-v` | Crée les classes de [validation](/docs/{version}/validation) (`Create*Validation`, `Update*Validation`) |
| `--pivot` | `-p` | Génère une entité pivot étendant `BlitzPHP\Wolke\Relations\Pivot` |
| `--morph-pivot` | | Génère une entité pivot polymorphe étendant `BlitzPHP\Wolke\Relations\MorphPivot` |
| `--namespace` | `-n` | Définit l'espace de noms racine (par défaut `APP_NAMESPACE`) |
| `--suffix` | | Ajoute `Entity` au nom de la classe (ex: `User` devient `UserEntity`) |
| `--force` | | Écrase le fichier d'entité s'il existe déjà |

</div>

```shell
# Génère l'entité Post avec sa migration, son seeder et un contrôleur de ressources API
php klinge make:entity Post -m -s --api
```

Voici le squelette généré dans `app/Entities/Flight.php` :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;

class Flight extends Entity
{
}
```

> **Note**  
> Dans Wolke, `BlitzPHP\Wolke\Entity` étend directement `BlitzPHP\Wolke\Model`. Cette séparation permet de respecter la terminologie de BlitzPHP (où `App\Models` est réservé aux repositories `BlitzPHP\Database\Model` et `App\Entities` aux entités Wolke). Toutes les méthodes statiques de `Model` sont donc disponibles sur vos classes `Entity`.

<a name="inspecter-une-entite"></a>
### Inspecter une entité (`entity:show`)

La commande Klinge `entity:show` (propulsée par `BlitzPHP\Wolke\ModelInspector`) vous permet d'afficher un résumé complet d'une entité directement dans votre terminal : table associée, connexion, colonnes de la base de données, casts, attributs virtuels, relations, événements et observateurs enregistrés :

```shell
php klinge entity:show Flight
```

Options disponibles :

- `--group` : spécifie le groupe de connexion à interroger ;
- `--json` : exporte les informations de l'entité au format JSON.

<a name="conventions-des-entites"></a>
## Conventions des entités

<a name="noms-de-tables"></a>
### Noms de tables

Par défaut, Wolke déduit le nom de la table en convertissant le nom de la classe en *snake_case* au pluriel. Ainsi, une entité `Flight` correspondra à la table `flights`, et une entité `AirTrafficController` à la table `air_traffic_controllers`.

Si le nom de votre table ne suit pas cette convention, définissez la propriété `$table` :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;

class Flight extends Entity
{
    /**
     * La table associée à l'entité.
     */
    protected string $table = 'my_flights';
}
```

<a name="cles-primaires"></a>
### Clés primaires

Wolke suppose par défaut que chaque table possède une colonne de clé primaire nommée `id`, de type entier (`int`) et auto-incrémentée (`$incrementing = true`).

Vous pouvez personnaliser ces trois comportements sur votre entité :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;

class Flight extends Entity
{
    /**
     * La clé primaire associée à la table.
     */
    protected string $primaryKey = 'flight_id';

    /**
     * Indique si l'ID de l'entité est auto-incrémenté.
     */
    public bool $incrementing = false;

    /**
     * Le type de la clé primaire.
     */
    protected string $keyType = 'string';
}
```

> **Note**  
> Wolke ne prend pas en charge les clés primaires composites natives sur une entité. Chaque entité doit posséder une clé primaire unique identifiée par `$primaryKey`.

<a name="uuid-et-ulid"></a>
### Identifiants UUID et ULID

Au lieu d'entiers auto-incrémentés, vous pouvez utiliser des **UUID** (UUID v7 générés via `Text::uuid7()`) ou des **ULID** (générés en minuscules via `Text::ulid()`) comme clés primaires en ajoutant respectivement le trait `BlitzPHP\Wolke\Concerns\HasUuids` ou `BlitzPHP\Wolke\Concerns\HasUlids` :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Concerns\HasUuids;
use BlitzPHP\Wolke\Entity;

class Article extends Entity
{
    use HasUuids;
}
```

Ces traits configurent automatiquement `$incrementing = false` et `$keyType = 'string'` sur la clé primaire et remplissent la colonne lors de la création de l'entité.

Si vous souhaitez que d'autres colonnes (en plus ou à la place de la clé primaire) reçoivent automatiquement un UUID ou un ULID, surchargez la méthode `uniqueIds()` :

```php
public function uniqueIds(): array
{
    return ['id', 'discount_code'];
}
```

Vous pouvez également personnaliser la génération de l'identifiant en surchargeant `newUniqueId()` :

```php
use BlitzPHP\Utilities\String\Text;

public function newUniqueId(): string
{
    return (string) Text::uuid4();
}
```

<a name="horodatages"></a>
### Horodatages (Timestamps)

Par défaut, Wolke s'attend à ce que les colonnes `created_at` et `updated_at` existent sur votre table et les met automatiquement à jour lors des opérations de création et de modification.

Pour désactiver cette gestion automatique, définissez `$timestamps` à `false` :

```php
class Flight extends Entity
{
    public array|bool $timestamps = false;
}
```

Pour personnaliser le nom des colonnes d'horodatage, définissez les constantes `CREATED_AT` et `UPDATED_AT` sur l'entité (ou affectez `null` à l'une d'elles pour la désactiver individuellement) :

```php
class Flight extends Entity
{
    public const CREATED_AT = 'creation_date';
    public const UPDATED_AT = 'updated_date';
}
```

Pour personnaliser le format de stockage des dates en base de données, modifiez `$dateFormat` (par défaut `'Y-m-d H:i:s'`) :

```php
protected string $dateFormat = 'U';
```

Vous pouvez mettre à jour uniquement la colonne `updated_at` d'une entité avec `touch()`, sans déclencher d'événements avec `touchQuietly()`, ou désactiver temporairement les horodatages dans un bloc de code via `withoutTimestamps()` :

```php
$flight->touch();

Flight::withoutTimestamps(function () use ($flight) {
    $flight->name = 'Vol modifié sans toucher updated_at';
    $flight->save();
});
```

<a name="connexions-aux-bases-de-donnees"></a>
### Connexions aux bases de données

Par défaut, toutes les entités utilisent le groupe de connexion par défaut configuré dans `app/Config/database.php`. Pour cibler une autre connexion sur une entité spécifique, définissez `$connection` :

```php
class Flight extends Entity
{
    protected ?string $connection = 'sqlite';
}
```

Vous pouvez aussi spécifier la connexion dynamiquement lors d'une requête grâce à `on()` :

```php
$flights = Flight::on('analytics')->where('active', 1)->get();
```

<a name="valeurs-d-attributs-par-defaut"></a>
### Valeurs d'attributs par défaut

Pour définir des valeurs par défaut sur les attributs d'une entité nouvellement instanciée, initialisez la propriété `$attributes` :

```php
class Flight extends Entity
{
    protected array $attributes = [
        'options' => '[]',
        'delayed' => false,
    ];
}
```

<a name="mode-strict"></a>
### Mode strict

Pendant le développement, Wolke permet d'activer des garde-fous pour détecter rapidement les erreurs silencieuses (problèmes N+1, attributs ignorés lors de l'assignation en masse, lecture de colonnes non sélectionnées) :

```php
use BlitzPHP\Wolke\Model;

// Active les trois vérifications strictes en une fois
Model::shouldBeStrict(! on_prod());

// Ou individuellement :
Model::preventLazyLoading();
Model::preventSilentlyDiscardingAttributes();
Model::preventAccessingMissingAttributes();
```

En cas de violation, Wolke lève respectivement `LazyLoadingViolationException`, `MassAssignmentException` ou `MissingAttributeException`. Vous pouvez également personnaliser la réaction via `Model::handleLazyLoadingViolationUsing(...)`, `Model::handleDiscardedAttributeViolationUsing(...)` et `Model::handleMissingAttributeViolationUsing(...)`.

<a name="recuperation-des-entites"></a>
## Récupération des entités

Une fois votre entité et sa table créées, vous pouvez commencer à interroger la base de données. Chaque entité Wolke agit comme un puissant [Query Builder](/docs/{version}/query-builder) retournant des instances typées ou une [Collection Wolke](/docs/{version}/wolke-collections).

```php
use App\Entities\Flight;

foreach (Flight::all() as $flight) {
    echo $flight->name;
}
```

<a name="contraintes-supplementaires"></a>
### Construction de requêtes

La méthode `all()` récupère toutes les lignes de la table. Pour filtrer ou trier les résultats, démarrez une requête avec `query()` ou appelez directement les méthodes du `Builder` de manière statique :

```php
$flights = Flight::where('active', 1)
    ->orderBy('name')
    ->limit(10)
    ->get();
```

Toutes les méthodes du [Query Builder](/docs/{version}/query-builder) (`where`, `orWhere`, `whereIn`, `whereNull`, `orderBy`, `latest`, `oldest`, `groupBy`, `join`, `select`, `count`, `max`, `min`, `avg`, `sum`, etc.) sont disponibles sur `BlitzPHP\Wolke\Builder`.

```php
// Récupérer les vols les plus récents
$latestFlights = Flight::latest()->get();

// Exclure certains modèles des résultats
$otherFlights = Flight::except($flight)->get();
```

Vous pouvez aussi hydrater manuellement des entités à partir d'une requête SQL brute via `fromQuery()` ou d'un tableau associatif via `hydrate()` :

```php
$flights = Flight::fromQuery('SELECT * FROM flights WHERE delayed = ?', [1]);
```

<a name="proxy-d-ordre-superieur-du-builder"></a>
### Proxy d'ordre supérieur du Builder (`HigherOrderBuilderProxy`)

La classe `BlitzPHP\Wolke\Builder` expose les propriétés magiques `orWhere`, `whereNot` et `orWhereNot` retournant une instance de `BlitzPHP\Wolke\HigherOrderBuilderProxy`. Cela permet d'appliquer élégamment une condition ou une [portée locale](#portees-locales) avec une négation ou un `OR` sans écrire de closure :

```php
// Équivalent à ->where(fn ($q) => $q->popular())->orWhere(fn ($q) => $q->active())
$users = User::popular()->orWhere->active()->get();

// Équivalent à ->whereNot(fn ($q) => $q->verified())
$unverified = User::whereNot->verified()->get();
```

<a name="actualiser-les-entites"></a>
### Actualiser les entités (`fresh` et `refresh`)

Si vous avez déjà une instance d'entité en mémoire, vous pouvez la recharger depuis la base de données :

- `fresh()` retourne une **nouvelle instance** fraîche depuis la base de données (l'instance courante reste inchangée) :

```php
$flight = Flight::where('number', 'FR 900')->first();

$freshFlight = $flight->fresh();
```

- `refresh()` **réhydrate l'instance courante** avec les données fraîches de la base de données ainsi que ses relations déjà chargées :

```php
$flight = Flight::where('number', 'FR 900')->first();

$flight->number = 'FR 456';
$flight->refresh();

$flight->number; // 'FR 900'
```

<a name="recuperation-d-entites-uniques"></a>
### Récupérer une entité unique ou des agrégats

En plus des méthodes retournant des collections, vous pouvez récupérer un seul enregistrement (ou `null` s'il n'existe pas) avec `find`, `first` ou `firstWhere` :

```php
// Par clé primaire
$flight = Flight::find(1);

// Plusieurs entités par leurs clés primaires
$flights = Flight::find([1, 2, 3]);

// Premier résultat correspondant aux contraintes
$flight = Flight::where('active', 1)->first();

// Raccourci pour where(...)->first()
$flight = Flight::firstWhere('active', 1);
```

Si vous souhaitez exécuter une action alternative ou instancier une entité lorsqu'aucun résultat n'est trouvé :

```php
$flight = Flight::findOr(1, fn () => throw new \RuntimeException('Vol introuvable'));

$flight = Flight::where('legs', '>', 3)->firstOr(function () {
    // ...
});
```

Pour récupérer une valeur de colonne unique ou vérifier qu'il n'existe qu'un seul enregistrement correspondant :

```php
// Valeur d'une seule colonne
$name = Flight::where('id', 1)->value('name');

// S'assure qu'il y a exactement 1 enregistrement correspondant
// Lève ModelNotFoundException si 0, ou MultipleRecordsFoundException si > 1
$flight = Flight::where('active', 1)->sole();
$flight = Flight::findSole(1);
$name   = Flight::where('id', 1)->soleValue('name');
```

<a name="exceptions-not-found"></a>
#### Exceptions lorsque l'entité est introuvable

Les méthodes `findOrFail()`, `firstOrFail()` et `valueOrFail()` lèvent une exception `BlitzPHP\Wolke\Exceptions\ModelNotFoundException` si aucun résultat n'est trouvé :

```php
$flight = Flight::findOrFail(1);

$flight = Flight::where('legs', '>', 3)->firstOrFail();
```

<a name="traitement-par-lots-et-curseurs"></a>
### Traitement par lots (`chunk`, `lazy`, `cursor`)

Lorsque vous devez traiter des milliers d'enregistrements sans saturer la mémoire PHP, utilisez `chunk()`, `chunkById()`, `each()`, `lazy()`, `lazyById()` ou `cursor()` :

```php
use BlitzPHP\Wolke\Collection;

// Traite les résultats par paquets de 200
Flight::chunk(200, function (Collection $flights) {
    foreach ($flights as $flight) {
        // ...
    }
});

// Recommandé si vous modifiez les lignes pendant l'itération
Flight::where('departed', true)
    ->chunkById(200, function (Collection $flights) {
        $flights->each->update(['departed' => false]);
    }, column: 'id');
```

Les méthodes `lazy()`, `lazyById()` et `cursor()` retournent une `BlitzPHP\Utilities\Iterable\LazyCollection` :

```php
foreach (Flight::where('destination', 'Paris')->lazy() as $flight) {
    // Charge par paquets de 1000 en arrière-plan
}

foreach (Flight::where('destination', 'Paris')->cursor() as $flight) {
    // Un seul modèle hydraté à la fois en mémoire
}
```

<a name="constructeur-de-requete-personnalise"></a>
### Constructeur de requête personnalisé (`Builder`)

Pour organiser des requêtes métier complexes, vous pouvez créer une sous-classe de `BlitzPHP\Wolke\Builder` et l'associer à votre entité soit via l'attribut PHP 8 `#[UseWolkeBuilder]`, soit via la propriété statique `$builder` ou la méthode `newWolkeBuilder()`. L'utilisation du trait `BlitzPHP\Wolke\HasBuilder` améliore également l'autocomplétion de votre IDE :

```php
<?php

namespace App\Builders;

use BlitzPHP\Wolke\Builder;

/**
 * @template TModel of \App\Entities\Flight
 * @extends Builder<TModel>
 */
class FlightBuilder extends Builder
{
    public function active(): static
    {
        return $this->where('active', true);
    }
}
```

```php
<?php

namespace App\Entities;

use App\Builders\FlightBuilder;
use BlitzPHP\Wolke\Attributes\UseWolkeBuilder;
use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\HasBuilder;

#[UseWolkeBuilder(FlightBuilder::class)]
class Flight extends Entity
{
    /** @use HasBuilder<FlightBuilder<static>> */
    use HasBuilder;
}
```

Vous pouvez dès lors appeler `Flight::query()->active()->get()` ou `Flight::active()->get()`.

<a name="insertion-mise-a-jour-et-suppression"></a>
## Insertion, mise à jour et suppression

<a name="insertions"></a>
### Insertions

Pour créer un nouvel enregistrement en base de données, instanciez l'entité, renseignez ses attributs, puis appelez `save()` :

```php
<?php

namespace App\Controllers;

use App\Entities\Flight;

class FlightController extends AppController
{
    public function store()
    {
        $flight = new Flight();
        $flight->name = $this->request->post('name');
        $flight->save();

        return redirect()->to('/flights');
    }
}
```

Vous pouvez aussi utiliser la méthode `create()`, qui sauvegarde et retourne immédiatement l'entité créée (sous réserve d'autoriser les attributs via `$fillable` ou `$guarded`) :

```php
$flight = Flight::create([
    'name' => 'London to Paris',
]);
```

Méthodes complémentaires pour l'insertion :

- `saveOrFail()` : sauvegarde dans une transaction de base de données ;
- `forceCreate(array $attributes)` : crée une entité en contournant la protection d'assignation en masse ;
- `fillAndInsert(array $values)` / `fillAndInsertOrIgnore(array $values)` / `fillAndInsertGetId(array $values)` : insère plusieurs lignes en masse via une seule requête SQL tout en appliquant les valeurs par défaut, les casts, les identifiants uniques (`HasUuids`/`HasUlids`) et les horodatages de l'entité.

<a name="assignation-en-masse"></a>
### Assignation en masse (`$fillable` et `$guarded`)

Lorsque vous passez un tableau associatif à `new Flight($data)`, `fill($data)`, `create($data)` ou `update($data)`, Wolke protège votre entité contre les vulnérabilités d'assignation en masse (grâce au trait `BlitzPHP\Wolke\Concerns\GuardsAttributes`).

Par défaut, `$guarded` vaut `['*']` et `$fillable` vaut `[]`, ce qui signifie que **tous les attributs sont protégés**. Vous devez explicitement autoriser les attributs assignables en masse via `$fillable` (liste blanche) ou définir les attributs protégés via `$guarded` (liste noire) :

```php
class Flight extends Entity
{
    /**
     * Les attributs assignables en masse.
     *
     * @var list<string>
     */
    protected array $fillable = ['name', 'number'];
}
```

Ou inversement :

```php
class Flight extends Entity
{
    /**
     * Les attributs non assignables en masse.
     *
     * @var list<string>
     */
    protected array $guarded = ['price'];
}
```

Si vous souhaitez rendre tous les attributs assignables en masse :

```php
protected array $fillable = ['*'];
// ou
protected array $guarded = [];
```

> **Attention**  
> Ne combinez jamais `$fillable` et `$guarded` avec des valeurs non vides sur une même entité. Choisissez l'une ou l'autre approche. Vous pouvez aussi contourner ponctuellement la protection avec `$flight->forceFill($attributes)` ou `Model::unguarded(fn () => ...)`.

<a name="mises-a-jour"></a>
### Mises à jour

Pour mettre à jour une entité existante, récupérez-la, modifiez ses propriétés et appelez `save()` :

```php
$flight = Flight::find(1);
$flight->name = 'Paris to London';
$flight->save();
```

Ou utilisez `update()` directement sur l'instance :

```php
$flight->update(['name' => 'Paris to London']);
```

Vous pouvez également exécuter une mise à jour en masse directement depuis le constructeur de requête :

```php
Flight::where('active', 1)
    ->where('destination', 'San Diego')
    ->update(['delayed' => 1]);
```

> **Attention**  
> Lors d'une mise à jour de masse via `Builder::update()`, les entités ne sont pas hydratées : les événements `saving`, `updating`, `saved` et `updated` ne sont donc pas déclenchés.

Pour incrémenter ou décrémenter une colonne numérique sur une entité existante :

```php
$flight->increment('passengers');
$flight->decrement('available_seats', 2);
```

<a name="creation-conditionnelle-et-upsert"></a>
### Création conditionnelle et `upsert`

Wolke propose plusieurs méthodes pratiques pour rechercher, créer ou mettre à jour en une seule opération :

```php
// Récupère le premier vol correspondant ou l'instancie sans le sauvegarder
$flight = Flight::firstOrNew(
    ['name' => 'Tokyo to Sydney'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);

// Récupère le premier vol correspondant ou le crée en base
$flight = Flight::firstOrCreate(
    ['name' => 'London to Paris'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);

// Met à jour un vol existant ou le crée s'il n'existe pas
$flight = Flight::updateOrCreate(
    ['departure' => 'Oakland', 'destination' => 'San Diego'],
    ['price' => 99, 'discounted' => 1]
);

// Incrémente un compteur s'il existe ou crée l'enregistrement avec la valeur initiale
$metric = FlightMetric::incrementOrCreate(
    ['route' => 'CDG-JFK'],
    column: 'count',
    default: 1,
    step: 1
);
```

La méthode `createOrFirst()` tente directement l'insertion et, en cas d'exception `UniqueConstraintViolationException`, récupère l'enregistrement existant (en utilisant un point de sauvegarde de transaction si une transaction est déjà active).

Pour insérer ou mettre à jour plusieurs enregistrements en une seule requête SQL, utilisez `upsert()` :

```php
Flight::upsert(
    [
        ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
        ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150],
    ],
    uniqueBy: ['departure', 'destination'],
    update: ['price']
);
```

<a name="suivi-des-modifications"></a>
### Suivi des modifications (`isDirty`, `isClean`, `wasChanged`)

Wolke conserve l'état original et les modifications de vos entités :

- `isDirty()` / `isClean()` : vérifient si des attributs ont été modifiés **avant** l'appel à `save()` ;
- `wasChanged()` : vérifie si des attributs ont été modifiés **lors du dernier** appel à `save()` ;
- `getDirty()`, `getChanges()`, `getOriginal()`, `getRawOriginal()`, `getPrevious()`, `discardChanges()`.

```php
$user = User::create([
    'first_name' => 'Taylor',
    'last_name'  => 'Otwell',
]);

$user->first_name = 'Dimitri';

$user->isDirty();               // true
$user->isDirty('first_name');   // true
$user->isDirty('last_name');    // false
$user->isClean('last_name');    // true
$user->getOriginal('first_name'); // 'Taylor'

$user->save();

$user->wasChanged();            // true
$user->wasChanged('first_name'); // true
$user->getChanges();            // ['first_name' => 'Dimitri', 'updated_at' => ...]
$user->getPrevious();           // ['first_name' => 'Taylor', ...]
```

<a name="suppressions"></a>
### Suppressions

Pour supprimer une entité existante, appelez `delete()` (ou `deleteOrFail()` dans une transaction) :

```php
$flight = Flight::find(1);
$flight->delete();
```

Pour supprimer une ou plusieurs entités directement par leurs clés primaires :

```php
Flight::destroy(1);
Flight::destroy(1, 2, 3);
Flight::destroy([1, 2, 3]);
```

> **Note**  
> `destroy()` charge chaque entité et appelle `delete()` individuellement afin que les événements `deleting` et `deleted` soient bien déclenchés. Pour supprimer rapidement sans hydrater les entités, utilisez une requête de suppression : `Flight::where('active', 0)->delete()`.

<a name="clonage-et-comparaison"></a>
### Clonage (`replicate`) et comparaison (`is`)

Pour dupliquer une entité existante dans une nouvelle instance (sans clé primaire, horodatages ni identifiants uniques), utilisez `replicate()` :

```php
$shipping = Address::create(['type' => 'shipping', 'line_1' => '123 Rue Principale']);

$billing = $shipping->replicate()->fill(['type' => 'billing']);
$billing->save();
```

Vous pouvez exclure des attributs supplémentaires du clonage en passant un tableau à `replicate(['secret_token'])`.

Pour vérifier si deux instances représentent la même ligne en base de données (même clé primaire, même table et même connexion), utilisez `is()` et `isNot()` :

```php
if ($post->is($anotherPost)) {
    // ...
}
```

<a name="suppression-douce"></a>
## Suppression douce (Soft Deletes)

En plus de supprimer physiquement des enregistrements, Wolke propose la suppression douce (*soft delete*) via le trait `BlitzPHP\Wolke\SoftDeletes`. Les lignes supprimées ne sont pas effacées de la base de données : leur colonne `deleted_at` reçoit simplement l'horodatage courant.

<a name="activation-de-soft-deletes"></a>
### Activation sur une entité

Ajoutez le trait `BlitzPHP\Wolke\SoftDeletes` à votre entité (et assurez-vous que votre table possède la colonne `deleted_at`, par exemple via `$table->softDeletes()` dans votre migration) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;
use BlitzPHP\Wolke\SoftDeletes;

class Flight extends Entity
{
    use SoftDeletes;
}
```

Le trait `SoftDeletes` applique automatiquement la portée globale `BlitzPHP\Wolke\SoftDeletingScope` et ajoute le cast `'datetime'` sur la colonne `deleted_at` (personnalisable via `public const DELETED_AT = '...';`).

Désormais, `$flight->delete()` renseigne `deleted_at` et déclenche l'événement `trashed`. Les requêtes suivantes excluront automatiquement les enregistrements supprimés de façon douce.

<a name="interroger-les-entites-supprimees"></a>
### Interroger les entités supprimées

```php
// Vérifier si une instance est dans la corbeille
if ($flight->trashed()) {
    // ...
}

// Inclure les entités supprimées dans les résultats
$flights = Flight::withTrashed()->where('account_id', 1)->get();

// Récupérer uniquement les entités supprimées
$trashedFlights = Flight::onlyTrashed()->where('airline_id', 1)->get();

// Forcer l'exclusion explicite des entités supprimées
$activeFlights = Flight::withoutTrashed()->get();
```

<a name="restauration-et-suppression-definitive"></a>
### Restauration et suppression définitive

```php
// Restaurer une entité ou une requête
$flight->restore();
Flight::withTrashed()->where('airline_id', 1)->restore();

// Restaurer si existant dans la corbeille, sinon créer
$flight = Flight::restoreOrCreate(['number' => 'FR 900']);
$flight = Flight::createOrRestore(['number' => 'FR 900']);

// Supprimer définitivement de la base de données
$flight->forceDelete();
Flight::forceDestroy([1, 2, 3]);
```

<a name="portees-scopes"></a>
## Portées de requêtes (Scopes)

Les portées (*scopes*) vous permettent de factoriser des contraintes de requêtes réutilisables sur vos entités.

<a name="portees-globales"></a>
### Portées globales

Une portée globale s'applique automatiquement à **toutes** les requêtes exécutées sur une entité.

Créez une classe implémentant `BlitzPHP\Wolke\Contracts\Scope` :

```php
<?php

namespace App\Entities\Scopes;

use BlitzPHP\Wolke\Builder;
use BlitzPHP\Wolke\Contracts\Scope;
use BlitzPHP\Wolke\Model;

class AncientScope implements Scope
{
    /**
     * Applique la portée à un constructeur de requête Wolke donné.
     */
    public function apply(Builder $builder, Model $model): void
    {
        $builder->where('created_at', '<', date('Y-m-d H:i:s', strtotime('-2000 years')));
    }
}
```

Attachez ensuite cette portée à votre entité avec l'attribut PHP 8 `BlitzPHP\Wolke\Attributes\ScopedBy` (ou via `static::addGlobalScope()` dans `booted()`) :

```php
<?php

namespace App\Entities;

use App\Entities\Scopes\AncientScope;
use BlitzPHP\Wolke\Attributes\ScopedBy;
use BlitzPHP\Wolke\Entity;

#[ScopedBy([AncientScope::class])]
class User extends Entity
{
}
```

Vous pouvez aussi enregistrer une portée globale anonyme à l'aide d'une closure dans `booted()` :

```php
use BlitzPHP\Wolke\Builder;

protected static function booted(): void
{
    static::addGlobalScope('ancient', function (Builder $builder) {
        $builder->where('created_at', '<', date('Y-m-d H:i:s', strtotime('-2000 years')));
    });
}
```

<a name="supprimer-des-portees-globales"></a>
#### Supprimer des portées globales

```php
// Supprimer une portée globale spécifique
User::withoutGlobalScope(AncientScope::class)->get();
User::withoutGlobalScope('ancient')->get();

// Supprimer toutes les portées globales
User::withoutGlobalScopes()->get();

// Supprimer certaines portées globales uniquement
User::withoutGlobalScopes([AncientScope::class, 'other'])->get();

// Supprimer toutes les portées sauf celles spécifiées
User::withoutGlobalScopesExcept([AncientScope::class])->get();
```

<a name="portees-locales"></a>
### Portées locales

Les portées locales permettent de définir des ensembles de contraintes réutilisables à la demande sur vos entités.

Utilisez l'attribut PHP 8 `BlitzPHP\Wolke\Attributes\Scope` sur une méthode `protected` de votre entité (ou préfixez le nom de la méthode par `scope`, par exemple `scopePopular`) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Attributes\Scope;
use BlitzPHP\Wolke\Builder;
use BlitzPHP\Wolke\Entity;

class User extends Entity
{
    /**
     * Restreint la requête aux utilisateurs populaires.
     */
    #[Scope]
    protected function popular(Builder $query): void
    {
        $query->where('votes', '>', 100);
    }

    /**
     * Restreint la requête aux utilisateurs actifs d'un type donné.
     */
    #[Scope]
    protected function ofType(Builder $query, string $type): void
    {
        $query->where('type', $type);
    }
}
```

Appelez ensuite vos portées directement dans vos requêtes (y compris en les chaînant avec `orWhere` ou `whereNot` via `HigherOrderBuilderProxy`) :

```php
$users = User::popular()->ofType('admin')->orderBy('created_at')->get();

// Ou via la méthode scopes()
$users = User::scopes(['popular', 'ofType' => 'admin'])->get();
```

<a name="evenements-et-observateurs"></a>
## Événements et Observateurs

<a name="evenements-du-cycle-de-vie"></a>
### Événements du cycle de vie

Les entités Wolke (via le trait `BlitzPHP\Wolke\Concerns\HasEvents`) déclenchent de nombreux événements tout au long de leur cycle de vie :

<div class="overflow-auto">

| Événement | Moment du déclenchement | Annulable (retour `false`) |
| --- | --- | --- |
| `retrieved` | Après hydratation d'une entité existante depuis la base | Non |
| `creating` | Avant l'insertion d'une nouvelle entité | Oui |
| `created` | Après l'insertion d'une nouvelle entité | Non |
| `updating` | Avant la mise à jour d'une entité existante | Oui |
| `updated` | Après la mise à jour d'une entité existante | Non |
| `saving` | Avant toute insertion ou mise à jour | Oui |
| `saved` | Après toute insertion ou mise à jour | Non |
| `deleting` | Avant la suppression d'une entité | Oui |
| `deleted` | Après la suppression d'une entité | Non |
| `trashed` | Après une suppression douce (`SoftDeletes`) | Non |
| `forceDeleting` | Avant une suppression physique forcée (`SoftDeletes`) | Oui |
| `forceDeleted` | Après une suppression physique forcée (`SoftDeletes`) | Non |
| `restoring` | Avant la restauration d'une entité (`SoftDeletes`) | Oui |
| `restored` | Après la restauration d'une entité (`SoftDeletes`) | Non |
| `replicating` | Lors du clonage via `replicate()` | Non |

</div>

Vous pouvez écouter ces événements directement dans la méthode `booted()` de votre entité via les méthodes statiques correspondantes (`creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `softDeleted`, `restoring`, `restored`, `forceDeleting`, `forceDeleted`, `replicating`, `retrieved`) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;

class User extends Entity
{
    protected static function booted(): void
    {
        static::creating(function (User $user) {
            if (empty($user->role)) {
                $user->role = 'member';
            }
        });

        static::deleting(function (User $user) {
            if ($user->isAdmin()) {
                return false; // Annule la suppression
            }
        });
    }
}
```

Vous pouvez également associer des classes d'événements personnalisées via `$dispatchesEvents` :

```php
protected array $dispatchesEvents = [
    'saved'   => \App\Events\UserSaved::class,
    'deleted' => \App\Events\UserDeleted::class,
];
```

Enfin, pour transformer les attributs juste avant l'insertion ou la mise à jour SQL, une entité peut définir les méthodes `beforeCreate(array $attributes): array` et `beforeUpdate(array $dirty): array`.

<a name="observateurs"></a>
### Observateurs (Observers)

Si vous écoutez plusieurs événements sur une même entité, regroupez vos écouteurs dans une classe **Observer**. Générez un observateur dans `app/Observers/` avec Klinge :

```shell
php klinge make:observer UserObserver --observe=User
```

La classe générée porte l'attribut `BlitzPHP\Wolke\Attributes\Observe` et expose les méthodes correspondant aux événements du cycle de vie :

```php
<?php

namespace App\Observers;

use App\Entities\User;
use BlitzPHP\Wolke\Attributes\Observe;

#[Observe(User::class)]
class UserObserver
{
    public function created(User $user): void
    {
        // ...
    }

    public function updated(User $user): void
    {
        // ...
    }

    public function deleted(User $user): void
    {
        // ...
    }
}
```

Enregistrez l'observateur sur votre entité à l'aide de l'attribut `BlitzPHP\Wolke\Attributes\ObservedBy` ou de la méthode statique `observe()` :

```php
<?php

namespace App\Entities;

use App\Observers\UserObserver;
use BlitzPHP\Wolke\Attributes\ObservedBy;
use BlitzPHP\Wolke\Entity;

#[ObservedBy([UserObserver::class])]
class User extends Entity
{
}
```

Ou manuellement :

```php
User::observe(UserObserver::class);
```

<a name="desactiver-les-evenements"></a>
### Désactiver les événements temporairement

Pour exécuter une opération sans déclencher d'événements ni d'observateurs, utilisez les variantes `*Quietly()` ou `Model::withoutEvents()` :

```php
$user->saveQuietly();
$user->updateQuietly(['name' => 'Sans événement']);
$user->deleteQuietly();
$user->restoreQuietly();
$user->forceDeleteQuietly();
$user->touchQuietly();

$user = User::createQuietly(['name' => 'Silencieux']);

// Ou pour un bloc complet :
$user = User::withoutEvents(function () {
    return User::findOrFail(1)->delete();
});
```
