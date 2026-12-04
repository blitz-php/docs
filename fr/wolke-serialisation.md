---
title: Sérialisation
---

<a name="introduction"></a>
## Introduction

Lorsque vous concevez des API REST ou des applications hybrides (comme Inertia), vous devez fréquemment convertir vos entités Wolke et leurs relations en tableaux associatifs ou au format JSON. Wolke intègre des méthodes dédiées ainsi qu'un contrôle précis des attributs exposés ou masqués.

<a name="serialisation-en-tableaux"></a>
## Sérialisation en tableaux

<a name="convertir-une-entite-en-tableau"></a>
### Convertir une entité en tableau (`toArray`)

Pour convertir une entité ainsi que ses relations chargées en tableau PHP, utilisez la méthode `toArray()` (issue de l'interface `BlitzPHP\Contracts\Support\Arrayable`) :

```php
use App\Entities\User;

$user = User::with('roles')->first();

return $user->toArray();
```

`toArray()` est récursive : toutes les entités et collections liées déjà chargées sont également converties en tableaux. Si vous souhaitez convertir uniquement les attributs propres de l'entité sans ses relations, appelez `attributesToArray()` :

```php
$attributes = $user->attributesToArray();
```

<a name="casse-des-relations-dans-les-tableaux"></a>
### Casse des noms de relations (`$snakeAttributes`)

Par défaut, Wolke convertit les noms des relations chargées en *snake_case* lors de la sérialisation (`Model::$snakeAttributes = true`). Par exemple, une relation `phoneNumber()` apparaîtra sous la clé `'phone_number'` dans le tableau généré.

Pour conserver le nom *camelCase* d'origine des relations lors de la sérialisation, définissez :

```php
use BlitzPHP\Wolke\Model;

Model::$snakeAttributes = false;
```

<a name="convertir-une-collection-en-tableau"></a>
### Convertir une collection en tableau

Vous pouvez également appeler `toArray()` directement sur une `BlitzPHP\Wolke\Collection` pour sérialiser l'ensemble des entités qu'elle contient :

```php
$users = User::all();

return $users->toArray();
```

<a name="serialisation-en-json"></a>
## Sérialisation en JSON

<a name="methodes-to-json-et-to-pretty-json"></a>
### Méthodes `toJson()` et `toPrettyJson()`

Pour convertir une entité ou une collection en chaîne JSON, utilisez `toJson()` (ou `toPrettyJson()` qui active le drapeau `JSON_PRETTY_PRINT`). Ces méthodes acceptent les mêmes options bitmask que la fonction PHP `json_encode()` :

```php
$user = User::find(1);

return $user->toJson();
return $user->toJson(JSON_UNESCAPED_UNICODE);
return $user->toPrettyJson();
```

<a name="json-serializable-et-stringable"></a>
### Interfaces `JsonSerializable` et `Stringable`

Toute entité Wolke implémente `JsonSerializable` et `Stringable` :

- Vous pouvez passer directement une entité ou une collection à `json_encode()`, ou la retourner dans une réponse JSON d'un contrôleur BlitzPHP (`return $this->response->json($user);`) ;
- Convertir une entité en chaîne de caractères (`(string) $user`) appelle automatiquement `toJson()`. Si vous souhaitez que cette conversion soit échappée avec `esc()` (par exemple dans une vue HTML), activez `$user->escapeWhenCastingToString()`.

<a name="gestion-des-erreurs-d-encodage"></a>
### Gestion des erreurs d'encodage (`JsonEncodingException`)

En interne, `toJson()` utilise le drapeau `JSON_THROW_ON_ERROR`. Si une valeur ne peut pas être encodée en JSON (caractères UTF-8 invalides, profondeur excessive, etc.), Wolke lève une exception `BlitzPHP\Wolke\Exceptions\JsonEncodingException` (via `JsonEncodingException::forModel()` ou `JsonEncodingException::forAttribute()`).

<a name="prevention-de-la-recursion-circulaire"></a>
### Prévention de la récursion circulaire (`PreventsCircularRecursion`)

Lorsque vous chargez des relations mutuelles ou utilisez [`chaperone()`](/docs/{version}/wolke-relations#relations-inverses-chaperone) (par exemple `$user->posts` où chaque `$post->user` pointe vers `$user`), une sérialisation naïve provoquerait une boucle infinie.

Wolke utilise le trait `BlitzPHP\Wolke\Concerns\PreventsCircularRecursion` (basé sur `WeakMap`) : dès qu'une même instance d'entité est rencontrée à nouveau dans la pile d'appels de `toArray()`, Wolke n'inclut que ses attributs propres (`attributesToArray()`) sans récurser dans ses relations.

<a name="masquer-des-attributs-dans-la-serialisation"></a>
## Masquer ou exposer des attributs (`HidesAttributes`)

Pour protéger des données sensibles (comme un mot de passe haché ou un jeton d'API) lors de la conversion en tableau ou en JSON, Wolke fournit le trait `BlitzPHP\Wolke\Concerns\HidesAttributes`.

<a name="proprietes-hidden-et-visible"></a>
### Propriétés `$hidden` et `$visible`

Définissez `$hidden` (liste noire) sur votre entité pour exclure certains attributs ou relations de la sérialisation :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Entity;

class User extends Entity
{
    /**
     * Les attributs masqués lors de la sérialisation.
     *
     * @var list<string>
     */
    protected array $hidden = ['password', 'remember_token'];
}
```

À l'inverse, vous pouvez utiliser `$visible` (liste blanche) pour n'autoriser explicitement que les attributs et relations listés :

```php
class User extends Entity
{
    /**
     * Les attributs autorisés lors de la sérialisation.
     *
     * @var list<string>
     */
    protected array $visible = ['id', 'first_name', 'last_name'];
}
```

> **Note**  
> Si vous masquez une relation, utilisez le nom exact de la méthode de relation (en *camelCase* si tel est le nom de la méthode), car le filtrage intervient avant la conversion de casse éventuelle dans `relationsToArray()`.

<a name="modification-dynamique-de-la-visibilite"></a>
### Modifier la visibilité dynamiquement

Sur une instance d'entité ou sur une [Collection Wolke](/docs/{version}/wolke-collections), vous pouvez ajuster la visibilité à la volée :

```php
// Rendre temporairement visible un attribut caché
return $user->makeVisible('api_token')->toArray();

// Rendre visible conditionnellement
return $user->makeVisibleIf(fn ($u) => $u->isAdmin(), 'secret_note')->toArray();

// Masquer temporairement un attribut habituellement visible
return $user->makeHidden('email')->toArray();

// Masquer conditionnellement
return $user->makeHiddenIf(! $showEmail, 'email')->toArray();
```

Pour remplacer ou fusionner complètement les listes de visibilité :

- `setHidden(array $hidden)` / `mergeHidden(array $hidden)` ;
- `setVisible(array $visible)` / `mergeVisible(array $visible)`.

<a name="ajouter-des-valeurs-au-json"></a>
## Ajouter des valeurs calculées (`$appends`)

Par défaut, les accesseurs virtuels définis avec `BlitzPHP\Wolke\Casts\Attribute` (qui ne correspondent pas à une colonne réelle de `$attributes`) ne sont pas inclus lors de la sérialisation.

Pour inclure automatiquement un accesseur dans `toArray()` et `toJson()`, ajoutez son nom (en *snake_case*) à la propriété `$appends` de l'entité :

```php
<?php

namespace App\Entities;

use BlitzPHP\Wolke\Casts\Attribute;
use BlitzPHP\Wolke\Entity;

class User extends Entity
{
    /**
     * Les accesseurs à ajouter à la forme sérialisée de l'entité.
     *
     * @var list<string>
     */
    protected array $appends = ['is_admin'];

    /**
     * Détermine si l'utilisateur est administrateur.
     */
    protected function isAdmin(): Attribute
    {
        return Attribute::get(fn () => $this->role === 'admin');
    }
}
```

<a name="ajouter-ou-retirer-dynamiquement"></a>
### Ajouter ou retirer dynamiquement (`append`, `setAppends`, `withoutAppends`)

Vous pouvez modifier la liste des attributs ajoutés sur une entité ou une collection à l'exécution :

```php
// Ajouter un ou plusieurs accesseurs
$user->append('is_admin');
$user->append(['is_admin', 'full_name']);

// Remplacer la liste des ajouts
$user->setAppends(['team']);

// Fusionner de nouveaux ajouts
$user->mergeAppends(['full_name']);

// Vérifier si un attribut est ajouté
$user->hasAppended('is_admin');

// Supprimer tous les ajouts pour cette instance ou collection
$user->withoutAppends();
```

<a name="serialisation-des-dates-et-casts"></a>
## Sérialisation des dates et des casts

<a name="serialisation-des-dates"></a>
### Sérialisation des dates

Lors de l'appel à `toArray()` ou `toJson()`, Wolke convertit toutes les dates (`created_at`, `updated_at`, `deleted_at`, et les attributs castés en `'date'` ou `'datetime'`) en chaînes formatées selon `$dateFormat` (par défaut `'Y-m-d H:i:s'`).

Vous pouvez personnaliser ce format de deux façons :

1. **Par colonne dans `casts()`** (avec `date:<format>` ou `datetime:<format>`) :

```php
protected function casts(): array
{
    return [
        'birthday' => 'date:d/m/Y',
        'joined_at' => 'datetime:Y-m-d\TH:i:sP',
    ];
}
```

2. **Globalement sur l'entité** en surchargeant la méthode `serializeDate(\DateTimeInterface $date): string` :

```php
use BlitzPHP\Utilities\DateTime\Date;
use DateTimeInterface;

protected function serializeDate(DateTimeInterface $date): string
{
    return Date::createFromInstance($date)->format('Y-m-d H:i:s');
}
```

<a name="serialisation-des-casts-personnalises-et-enums"></a>
### Sérialisation des casts personnalisés et énumérations

Lors de la conversion en tableau :

- Les objets implémentant `BlitzPHP\Contracts\Support\Arrayable` (comme `ArrayObject` ou `Collection`) sont convertis automatiquement via `toArray()` ;
- Les énumérations PHP (`BackedEnum` et `UnitEnum`) sont sérialisées vers leur valeur scalaire (via `Helpers::enumValue()`) ;
- Les casts implémentant `BlitzPHP\Wolke\Contracts\SerializesCastableAttributes` (comme `AsArrayObject`, `AsEncryptedArrayObject`, `AsEnumArrayObject` et `AsEnumCollection`) utilisent leur méthode `serialize()` pour produire une représentation propre adaptée aux tableaux et au JSON.
