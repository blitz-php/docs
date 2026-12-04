---
title: Mutateurs et casts
---

<a name="introduction"></a>
## Introduction

Les **accesseurs**, **mutateurs** et **casts d'attributs** vous permettent de transformer les valeurs des attributs d'une entité Wolke lorsque vous les lisez ou les modifiez. Par exemple, vous pouvez utiliser un mutateur pour normaliser un email en minuscules avant son enregistrement, utiliser un cast `encrypted` pour chiffrer un secret en base de données, ou convertir automatiquement une colonne JSON en tableau ou en collection PHP.

<a name="accesseurs-et-mutateurs"></a>
## Accesseurs et mutateurs (`Attribute`)

<a name="definir-un-accesseur"></a>
### Définir un accesseur

Un **accesseur** transforme la valeur d'un attribut lorsque vous y accédez sur une entité. Dans Wolke, les accesseurs et mutateurs modernes sont définis par une méthode `protected` portant le nom en *camelCase* de l'attribut et retournant une instance de `BlitzPHP\Wolke\Casts\Attribute` :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Casts\Attribute;
use BlitzPHP\Wolke\Entity;

class User extends Entity
{
    /**
     * Récupère le prénom de l'utilisateur avec une majuscule initiale.
     */
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn (?string $value) => $value !== null ? ucfirst($value) : null,
        );
    }
}
```

Vous pouvez aussi utiliser le raccourci `Attribute::get(...)` :

```php
protected function firstName(): Attribute
{
    return Attribute::get(fn (?string $value) => $value !== null ? ucfirst($value) : null);
}
```

Lors de l'accès à `$user->first_name`, Wolke détecte la méthode `firstName(): Attribute` et exécute automatiquement la fonction `get`.

<a name="definir-un-mutateur"></a>
### Définir un mutateur

Un **mutateur** transforme la valeur d'un attribut avant son stockage dans `$this->attributes`. Fournissez le paramètre `set` à `Attribute::make()` (ou utilisez `Attribute::set(...)`) :

```php
protected function firstName(): Attribute
{
    return Attribute::make(
        get: fn (?string $value) => $value !== null ? ucfirst($value) : null,
        set: fn (string $value) => strtolower($value),
    );
}
```

Lorsque vous affectez `$user->first_name = 'ALICE'`, Wolke stocke `'alice'` dans les attributs internes de l'entité.

<a name="acceder-a-d-autres-attributs-et-muter-plusieurs-colonnes"></a>
### Accéder à d'autres attributs et muter plusieurs colonnes

Les callbacks `get` et `set` reçoivent en second paramètre le tableau brut `$attributes` de l'entité, ce qui vous permet de calculer un attribut virtuel à partir de plusieurs colonnes :

```php
protected function fullName(): Attribute
{
    return Attribute::get(
        fn (mixed $value, array $attributes) => trim(($attributes['first_name'] ?? '') . ' ' . ($attributes['last_name'] ?? ''))
    );
}
```

De même, un mutateur `set` peut retourner un tableau associatif pour mettre à jour plusieurs colonnes sous-jacentes en une seule affectation :

```php
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
        set: fn (Address $value) => [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ],
    );
}
```

<a name="mise-en-cache-des-attributs"></a>
### Mise en cache des valeurs (`shouldCache`, `withoutObjectCaching`)

Lorsque votre accesseur retourne un objet (comme un objet valeur `Address`), Wolke met automatiquement l'objet en cache dans `$attributeCastCache` afin que toutes les lectures et modifications sur `$user->address` pointent vers la même instance, et fusionne les modifications au moment de la sauvegarde.

Vous pouvez contrôler finement cette mise en cache :

- `shouldCache()` : active également la mise en cache pour les valeurs primitives coûteuses à calculer ;
- `withoutObjectCaching()` : désactive la mise en cache des objets retournés.

```php
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
        set: fn (Address $value) => [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ],
    )->withoutObjectCaching();
}

protected function hash(): Attribute
{
    return Attribute::get(
        fn (mixed $value, array $attributes) => hash('sha256', $attributes['payload'])
    )->shouldCache();
}
```

> **Note**  
> Par rétrocompatibilité, Wolke prend également en charge les anciennes méthodes de convention `get{Attribute}Attribute($value)` et `set{Attribute}Attribute($value)`. Toutefois, l'approche moderne basée sur `BlitzPHP\Wolke\Casts\Attribute` reste recommandée.

<a name="casts-d-attributs"></a>
## Casts d'attributs (`$casts` et `casts()`)

Le casting d'attributs convertit automatiquement les colonnes de votre base de données en types PHP natifs, objets, collections ou énumérations, sans avoir à écrire d'accesseurs manuels.

<a name="declarer-les-casts"></a>
### Déclarer les casts sur une entité

Vous pouvez déclarer vos casts soit via la propriété `$casts`, soit en surchargeant la méthode `casts(): array` (les deux sont fusionnées lors de l'initialisation de l'entité) :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Casts\AsCollection;
use BlitzPHP\Wolke\Entity;

class User extends Entity
{
    protected array $casts = [
        'is_admin' => 'boolean',
    ];

    /**
     * Définit les casts supplémentaires de l'entité.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'options'           => AsCollection::class,
        ];
    }
}
```

Wolke prend également en charge :

- **Les casts nullables** préfixés par `?` (ex. `'?int'`, `'?datetime'`) : retournent `null` si la valeur en base est `null` ;
- **La syntaxe sous forme de tableau** pour passer des arguments à un cast : `[AsCollection::class, CustomCollection::class]` (automatiquement convertie en `AsCollection:CustomCollection`) ;
- **Les casts à la volée** au moment de la requête via `Builder::withCasts(['is_subscribed' => 'boolean'])`.

<a name="casts-natifs-disponibles"></a>
### Casts natifs disponibles

Le tableau suivant récapitule tous les types primitifs pris en charge par Wolke dans `$casts` / `casts()` :

<div class="overflow-auto">

| Cast | Comportement à la lecture / écriture |
| --- | --- |
| `int`, `integer` | Convertit vers `int` |
| `real`, `float`, `double` | Convertit vers `float` (gère aussi `'Infinity'`, `'-Infinity'`, `'NaN'`) |
| `decimal:<digits>` | Formate le nombre décimal en chaîne avec `<digits>` décimales (ex: `'decimal:2'`) |
| `string` | Convertit vers `string` |
| `bool`, `boolean` | Convertit via `AsIntBool` (`0`/`1` en base, `bool` en PHP) |
| `array` | Décode / encode JSON en tableau associatif PHP |
| `json` | Décode / encode JSON en tableau associatif PHP |
| `json:unicode` | Identique à `json` avec le drapeau `JSON_UNESCAPED_UNICODE` lors de l'encodage |
| `object` | Décode JSON en objet `stdClass` |
| `collection` | Décode JSON en instance de `BlitzPHP\Utilities\Iterable\Collection` |
| `date` | Convertit en `BlitzPHP\Utilities\DateTime\Date` à `00:00:00` |
| `datetime` | Convertit en `BlitzPHP\Utilities\DateTime\Date` |
| `date:<format>`, `datetime:<format>` | Convertit en `Date` et formate avec `<format>` lors de la [sérialisation](/docs/{version}/wolke-serialisation) (ex: `'datetime:Y-m-d'`) |
| `timestamp` | Convertit en horodatage Unix (`int`) |
| `encrypted` | Chiffre à l'écriture et déchiffre à la lecture via le service `encrypter` |
| `encrypted:array`, `encrypted:json` | Chiffre un JSON (tableau PHP) |
| `encrypted:object` | Chiffre un JSON (`stdClass`) |
| `encrypted:collection` | Chiffre un JSON (`Collection`) |
| `hashed` | Hache automatiquement la valeur avec le service `hashing` si elle ne l'est pas déjà |

</div>

<a name="casts-json-et-classes-integrees"></a>
### Casts intégrés avancés (`BlitzPHP\Wolke\Casts\*`)

En plus des types primitifs, Wolke inclut plusieurs classes de cast prêtes à l'emploi dans le namespace `BlitzPHP\Wolke\Casts` :

<a name="as-array-object-et-as-collection"></a>
#### `AsArrayObject` et `AsCollection`

Si vous modifiez directement une clé imbriquée d'un attribut casté en `array` (`$user->options['key'] = 'value'`), PHP déclenche une erreur « *Indirect modification of overloaded property* ». Utilisez `AsArrayObject` (qui retourne `BlitzPHP\Wolke\Casts\ArrayObject`) ou `AsCollection` pour manipuler librement les données :

```php
use BlitzPHP\Wolke\Casts\AsArrayObject;
use BlitzPHP\Wolke\Casts\AsCollection;

protected function casts(): array
{
    return [
        'options'  => AsArrayObject::class,
        'settings' => AsCollection::class,
    ];
}
```

```php
// Fonctionne sans erreur grâce à ArrayObject
$user->options['theme'] = 'dark';
$user->save();
```

`AsCollection` propose deux méthodes statiques pratiques pour utiliser une sous-classe de `Collection` ou mapper chaque élément vers un DTO / objet valeur :

```php
// Mappe chaque élément JSON vers une instance de OptionItem
'options' => AsCollection::of(OptionItem::class),

// Utilise une classe de collection personnalisée avec mappage optionnel
'options' => AsCollection::using(CustomCollection::class, OptionItem::class),
```

<a name="as-fluent-as-stringable-as-int-bool"></a>
#### `AsFluent`, `AsStringable` et `AsIntBool`

- `AsFluent` : décode une colonne JSON en instance de `BlitzPHP\Utilities\Support\Fluent` ;
- `AsStringable` : convertit une chaîne en instance fluide de `BlitzPHP\Utilities\String\Stringable` ;
- `AsIntBool` : stocke un booléen sous forme d'entier (`0` ou `1`) en base de données et le restitue en `bool` PHP (utilisé automatiquement pour les casts `'bool'` et `'boolean'`).

```php
use BlitzPHP\Wolke\Casts\AsFluent;
use BlitzPHP\Wolke\Casts\AsStringable;

protected function casts(): array
{
    return [
        'metadata' => AsFluent::class,
        'slug'     => AsStringable::class,
    ];
}
```

<a name="personnalisation-encodeur-json"></a>
#### Personnaliser l'encodeur et le décodeur JSON (`Json`)

La classe `BlitzPHP\Wolke\Casts\Json` centralise l'encodage et le décodage JSON de Wolke. Vous pouvez remplacer le comportement global via `Json::encodeUsing()` et `Json::decodeUsing()` :

```php
use BlitzPHP\Wolke\Casts\Json;

Json::encodeUsing(fn ($value, int $flags) => json_encode($value, JSON_THROW_ON_ERROR | $flags));
```

<a name="mises-a-jour-json-partielles"></a>
#### Mises à jour partielles d'attributs JSON (`->`)

Vous pouvez mettre à jour une clé imbriquée d'une colonne JSON directement via la flèche `->` dans `update()` ou `setAttribute()` :

```php
$user->options = ['notifications' => ['email' => true]];
$user->save();

// Met à jour uniquement la clé imbriquée `notifications.email`
$user->update(['options->notifications->email' => false]);
```

<a name="casts-chiffres-et-haches"></a>
### Casts chiffrés et hachés

Les casts `encrypted`, `encrypted:array`, `encrypted:json`, `encrypted:object`, `encrypted:collection`, ainsi que `AsEncryptedArrayObject` et `AsEncryptedCollection`, s'appuient par défaut sur le service [Chiffrement](/docs/{version}/chiffrement) (`Services::encrypter()`).

```php
use BlitzPHP\Wolke\Casts\AsEncryptedArrayObject;
use BlitzPHP\Wolke\Casts\AsEncryptedCollection;

protected function casts(): array
{
    return [
        'api_secret' => 'encrypted',
        'tokens'     => AsEncryptedArrayObject::class,
        'keys'       => AsEncryptedCollection::class,
    ];
}
```

Vous pouvez surcharger le chiffreur utilisé par Wolke via `Model::encryptUsing($customEncrypter)`.

Le cast `'hashed'` s'appuie sur le service [Hashage](/docs/{version}/hashage) (`Services::hashing()`). Si la valeur assignée n'est pas déjà hachée (`! $hashing->isHashed($value)`), elle est automatiquement hachée avant le stockage :

```php
protected function casts(): array
{
    return [
        'password' => 'hashed',
    ];
}
```

<a name="casts-d-enumerations"></a>
### Casts d'énumérations PHP 8 (`Enum`)

Wolke prend en charge nativement le casting vers les énumérations PHP (`BackedEnum` et `UnitEnum`) :

```php
<?php

namespace App\Enums;

enum ServerStatus: string
{
    case Pending = 'pending';
    case Active  = 'active';
    case Stopped = 'stopped';
}
```

```php
use App\Enums\ServerStatus;
use BlitzPHP\Wolke\Casts\AsEnumArrayObject;
use BlitzPHP\Wolke\Casts\AsEnumCollection;

protected function casts(): array
{
    return [
        'status'   => ServerStatus::class,
        'statuses' => AsEnumCollection::of(ServerStatus::class),
        // Ou sous forme d'ArrayObject :
        // 'statuses' => AsEnumArrayObject::class . ':' . ServerStatus::class,
    ];
}
```

Lors de la lecture, la valeur en base est convertie en cas d'énumération. Lors de l'écriture, vous pouvez passer un cas de l'enum ou sa valeur brute.

<a name="casts-de-dates"></a>
### Casts de dates (`Date`)

Les colonnes `created_at`, `updated_at` (et `deleted_at` si `SoftDeletes` est utilisé), ainsi que tout attribut casté en `'date'` ou `'datetime'`, retournent une instance de `BlitzPHP\Utilities\DateTime\Date` (voir la documentation [Date](/docs/{version}/date)).

Vous pouvez personnaliser le format stocké en base de données sur l'entité :

```php
protected string $dateFormat = 'Y-m-d H:i:s';
```

Et personnaliser le format de sérialisation individuellement par cast :

```php
protected function casts(): array
{
    return [
        'birth_date'   => 'date:Y-m-d',
        'published_at' => 'datetime:d/m/Y H:i',
    ];
}
```

<a name="casts-personnalises"></a>
## Casts personnalisés

<a name="creer-une-classe-de-cast"></a>
### Implémenter `CastsAttributes`

Pour créer votre propre cast réutilisable, implémentez l'interface `BlitzPHP\Wolke\Contracts\CastsAttributes` avec les méthodes `get()` et `set()` :

```php
<?php

namespace App\Casts;

use BlitzPHP\Wolke\Contracts\CastsAttributes;
use BlitzPHP\Wolke\Model;

/**
 * @implements CastsAttributes<array, string>
 */
class JsonCast implements CastsAttributes
{
    /**
     * Transforme l'attribut depuis les valeurs de la base de données.
     */
    public function get(Model $model, string $key, mixed $value, array $attributes): mixed
    {
        return $value !== null ? json_decode($value, true) : null;
    }

    /**
     * Prépare l'attribut pour le stockage en base de données.
     */
    public function set(Model $model, string $key, mixed $value, array $attributes): mixed
    {
        return $value !== null ? json_encode($value) : null;
    }
}
```

Appliquez ensuite votre cast dans `$casts` ou `casts()` :

```php
protected function casts(): array
{
    return [
        'options' => \App\Casts\JsonCast::class,
    ];
}
```

> **Note**  
> Comme pour les mutateurs `Attribute`, les objets retournés par une classe implémentant `CastsAttributes` sont mis en cache par défaut. Pour désactiver ce cache sur votre classe de cast, déclarez la propriété `public bool $withoutObjectCaching = true;`.

<a name="casts-entrants-uniquement"></a>
### Casts entrants uniquement (`CastsInboundAttributes`)

Si votre cast ne doit transformer la valeur que lors de l'écriture (et laisser la valeur brute telle quelle à la lecture), implémentez `BlitzPHP\Wolke\Contracts\CastsInboundAttributes` qui ne requiert que la méthode `set()` :

```php
<?php

namespace App\Casts;

use BlitzPHP\Wolke\Contracts\CastsInboundAttributes;
use BlitzPHP\Wolke\Model;

class HashCast implements CastsInboundAttributes
{
    public function __construct(protected string $algorithm = 'sha256')
    {
    }

    public function set(Model $model, string $key, mixed $value, array $attributes): mixed
    {
        return [$key => hash($this->algorithm, (string) $value)];
    }
}
```

<a name="parametres-de-cast"></a>
### Paramètres de cast

Lorsque vous passez des arguments après `:` dans la définition du cast (ou via la syntaxe tableau `[HashCast::class, 'sha512']`), Wolke les transmet au constructeur de votre classe de cast :

```php
protected function casts(): array
{
    return [
        'secret' => HashCast::class . ':sha512',
    ];
}
```

<a name="objets-valeur-castable"></a>
### Objets valeur (`Castable`)

Pour permettre d'utiliser directement le nom d'un **objet valeur** (Value Object) dans `$casts`, faites implémenter l'interface `BlitzPHP\Wolke\Contracts\Castable` par cet objet et définissez la méthode statique `castUsing(array $arguments)` :

```php
<?php

namespace App\ValueObjects;

use BlitzPHP\Wolke\Contracts\Castable;
use BlitzPHP\Wolke\Contracts\CastsAttributes;
use BlitzPHP\Wolke\Model;

class Address implements Castable
{
    public function __construct(
        public string $lineOne,
        public ?string $lineTwo = null,
    ) {
    }

    public static function castUsing(array $arguments): CastsAttributes
    {
        return new class implements CastsAttributes {
            public function get(Model $model, string $key, mixed $value, array $attributes): ?Address
            {
                return isset($attributes['address_line_one'])
                    ? new Address($attributes['address_line_one'], $attributes['address_line_two'] ?? null)
                    : null;
            }

            public function set(Model $model, string $key, mixed $value, array $attributes): array
            {
                return [
                    'address_line_one' => $value?->lineOne,
                    'address_line_two' => $value?->lineTwo,
                ];
            }
        };
    }
}
```

Vous pouvez ensuite écrire directement `'address' => Address::class` dans `casts()`.

<a name="interfaces-complementaires-pour-casts"></a>
### Interfaces complémentaires (`DeviatesCastableAttributes`, `SerializesCastableAttributes`)

Vos classes de cast personnalisées peuvent également implémenter :

- `BlitzPHP\Wolke\Contracts\DeviatesCastableAttributes` (`increment()` et `decrement()`) : permet à `$entity->increment('balance', 50)` de fonctionner avec votre objet valeur personnalisé ;
- `BlitzPHP\Wolke\Contracts\SerializesCastableAttributes` (`serialize()`) : contrôle exactement la valeur retournée par votre cast lorsque l'entité est convertie avec `toArray()` ou `toJson()` ;
- Une méthode `compare(Model $model, string $key, mixed $original, mixed $value): bool` : personnalise la détection des modifications dans `isDirty()`.

> **Attention**  
> Si vous référencez une classe de cast inexistante dans `$casts`, Wolke lève une exception `BlitzPHP\Wolke\Exceptions\InvalidCastException`.
