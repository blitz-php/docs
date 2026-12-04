---
title: UUID
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\String\Uuid` fournit un ensemble complet de méthodes statiques pour générer, valider, inspecter, comparer et convertir des **UUID** (*Universally Unique Identifier*) conformément à la norme RFC 4122 ainsi qu'aux variantes temporelles modernes (v6, v7, v8 et UUID séquentiels).

```php
use BlitzPHP\Utilities\String\Uuid;

$id = Uuid::v4(); // ex: "550e8400-e29b-41d4-a716-446655440000"
```

> **Note**  
> La classe `BlitzPHP\Utilities\String\Text` propose également des raccourcis (`Text::uuid()`, `Text::uuid7()`, `Text::isUuid()`) ainsi que la génération et la validation d'**ULID** (`Text::ulid()`, `Text::isUlid()`). Consultez la documentation [Text](/docs/{version}/text) pour plus de détails.

<a name="generation-d-uuid"></a>
## Génération d'UUID

<a name="uuid-v4-aleatoire"></a>
### UUID v4 (aléatoire)

La méthode `v4()` génère un UUID aléatoire cryptographiquement sécurisé à l'aide de `random_bytes(16)` :

```php
$uuid = Uuid::v4();
// "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
```

> **Attention**  
> La classe contient également une méthode `v4NonSecure()` basée sur `mt_rand()`. Elle est marquée `@deprecated` : utilisez toujours `Uuid::v4()` en production.

<a name="uuid-v7-ordonne-par-timestamp-unix"></a>
### UUID v7 (ordonné par timestamp Unix)

La méthode `v7()` génère un UUID dont les 48 premiers bits encodent le timestamp Unix en millisecondes, suivis de 74 bits aléatoires. Les UUID v7 sont triables chronologiquement, ce qui réduit la fragmentation des index lorsqu'ils sont utilisés comme clés primaires en base de données :

```php
$uuid = Uuid::v7();
// "018f3b7c-9a21-7d4e-8f12-3c4d5e6f7a8b"
```

<a name="uuid-sequentiel"></a>
### UUID séquentiel

La méthode `sequential()` génère un UUID v4 pseudo-ordonné combinant un préfixe temporel de 6 octets (en microsecondes) et 10 octets aléatoires :

```php
$uuid = Uuid::sequential();
```

<a name="uuid-v3-et-v5-deterministes-par-namespace"></a>
### UUID v3 et v5 (déterministes par namespace)

Les versions 3 (MD5) et 5 (SHA-1) génèrent un UUID déterministe à partir d'un UUID de namespace et d'une chaîne de nom : deux appels avec les mêmes arguments produiront toujours le même UUID.

La classe `Uuid` met à disposition les quatre constantes de namespace prédéfinies par la RFC 4122 :

<div class="overflow-auto">

Constante | Valeur | Usage recommandé
--------- | ------ | ----------------
`Uuid::NAMESPACE_DNS` | `6ba7b810-9dad-11d1-80b4-00c04fd430c8` | Noms de domaine (DNS)
`Uuid::NAMESPACE_URL` | `6ba7b811-9dad-11d1-80b4-00c04fd430c8` | URLs
`Uuid::NAMESPACE_OID` | `6ba7b812-9dad-11d1-80b4-00c04fd430c8` | Identifiants d'objet ISO (OID)
`Uuid::NAMESPACE_X500` | `6ba7b814-9dad-11d1-80b4-00c04fd430c8` | Noms distinctifs X.500

</div>

```php
// UUID v3 (MD5)
$v3 = Uuid::v3(Uuid::NAMESPACE_DNS, 'blitzphp.com');

// UUID v5 (SHA-1, recommandé par rapport à v3)
$v5 = Uuid::v5(Uuid::NAMESPACE_URL, 'https://blitzphp.com/docs');

// Raccourci fromString() : équivalent à Uuid::v5(Uuid::NAMESPACE_DNS, $name)
$id = Uuid::fromString('utilisateur-42');
```

Vous pouvez également fournir n'importe quel UUID valide comme `$namespace`. Si le namespace passé n'est pas un UUID valide, une exception `InvalidArgumentException` est levée.

<a name="uuid-v1-v2-v6-et-v8"></a>
### UUID v1, v2, v6 et v8

- **`v1()`** : génère un UUID v1 basé sur le temps. Requiert l'extension PECL `ext-uuid` (`uuid_create`) ou le package `ramsey/uuid` ; à défaut, une `RuntimeException` est levée.
- **`v2(int $domain = 0, ?int $identifier = null)`** : génère un UUID DCE Security (domaine `0`, `1` ou `2`, sinon `InvalidArgumentException`). Requiert l'extension PECL `ext-uuid`, sinon lève une `RuntimeException`.
- **`v6()`** : génère un UUID v6 basé sur le temps avec champs réordonnés pour le tri. Utilise `ramsey/uuid` s'il est installé, ou bascule automatiquement sur une implémentation intégrée utilisant `microtime(true)` et `random_bytes()`.
- **`v8(string $customData)`** : génère un UUID v8 personnalisé à partir de données binaires d'exactement **16 octets** (lève `InvalidArgumentException` sinon), en positionnant les bits de version (8) et de variante RFC 4122.

```php
$v6 = Uuid::v6();

$customBytes = random_bytes(16);
$v8 = Uuid::v8($customBytes);
```

<a name="uuid-speciaux-nil-et-max"></a>
### UUID spéciaux : Nil et Max

La classe fournit des helpers pour les UUID limites définis par la spécification :

```php
$nil = Uuid::nil(); // "00000000-0000-0000-0000-000000000000"
$max = Uuid::max(); // "ffffffff-ffff-ffff-ffff-ffffffffffff"
```

<a name="validation-et-inspection"></a>
## Validation et inspection

<a name="valider-un-uuid"></a>
### Valider un UUID

Utilisez `isValid()` pour vérifier si une chaîne respecte le format UUID standard (`8-4-4-4-12` caractères hexadécimaux), et `isNil()` pour vérifier s'il s'agit de l'UUID nul :

```php
Uuid::isValid('550e8400-e29b-41d4-a716-446655440000'); // true
Uuid::isValid('chaine-invalide');                      // false

Uuid::isNil('00000000-0000-0000-0000-000000000000');   // true
```

Pour vérifier qu'un UUID correspond à une version précise (versions `3`, `4` ou `5` supportées par `isValidVersion()`) ainsi qu'à la variante RFC 4122 :

```php
$uuid = Uuid::v4();

Uuid::isValidVersion($uuid, 4); // true
Uuid::isValidVersion($uuid, 5); // false
```

> **Note**  
> `Uuid::isValidVersion()` prend en charge les versions `3`, `4` et `5` et lève une `InvalidArgumentException` pour toute autre valeur. Pour valider d'autres versions (y compris `6`, `7`, `8`, `'nil'` ou `'max'`), consultez `Text::isUuid()`.

<a name="extraire-la-version-et-la-variante"></a>
### Extraire la version et la variante

```php
$uuid = Uuid::v5(Uuid::NAMESPACE_DNS, 'example.com');

$version = Uuid::getVersion($uuid); // 5 (retourne 0 si invalide ou version non répertoriée)
$variant = Uuid::getVariant($uuid); // 'rfc4122'
```

Les valeurs possibles retournées par `getVariant()` sont : `'unknown'`, `'ncs'`, `'rfc4122'`, `'microsoft'` et `'future'`.

<a name="comparaison-et-conversions"></a>
## Comparaison et conversions

<a name="comparer-deux-uuid"></a>
### Comparer deux UUID

La méthode `compare()` normalise les deux UUID (en minuscules et sans tirets) avant de les comparer lexicographiquement :

```php
$cmp = Uuid::compare($uuid1, $uuid2);
// Retourne < 0 si $uuid1 < $uuid2, 0 s'ils sont égaux, > 0 si $uuid1 > $uuid2
```

<a name="conversion-binaire-16-octets"></a>
### Conversion binaire (16 octets)

Stocker un UUID en base de données sous forme binaire (`BINARY(16)`) réduit de moitié l'espace utilisé par rapport à un `CHAR(36)`. Utilisez `toBinary()` et `fromBinary()` :

```php
$uuid = Uuid::v4();

$binary = Uuid::toBinary($uuid);     // Chaîne binaire de 16 octets
$restored = Uuid::fromBinary($binary); // Retourne l'UUID formaté avec tirets
```

- `toBinary()` lève `InvalidArgumentException` si l'UUID n'est pas valide.
- `fromBinary()` lève `InvalidArgumentException` si la chaîne binaire ne fait pas exactement 16 octets.

<a name="conversion-en-entier-128-bits"></a>
### Conversion en entier (128 bits)

Les méthodes `toInteger()` et `fromInteger()` convertissent un UUID vers et depuis sa représentation décimale sur 128 bits (sous forme de chaîne) :

```php
$uuid = '550e8400-e29b-41d4-a716-446655440000';

$int = Uuid::toInteger($uuid);     // "113059749145936325402354257176981405696"
$back = Uuid::fromInteger($int);   // "550e8400-e29b-41d4-a716-446655440000"
```

> **Attention**  
> Les méthodes `toInteger()` et `fromInteger()` nécessitent l'extension PHP `gmp`. Si celle-ci n'est pas chargée, une `RuntimeException` est levée.

<a name="ulid-et-tests-avec-text"></a>
## ULID et bouchonnage dans les tests

Si vous souhaitez générer ou valider des **ULID** (identifiants lexicographiquement triables de 26 caractères en Base32), ou encore figer/personnaliser la génération d'UUID et d'ULID pendant vos [tests unitaires](/docs/{version}/tests), utilisez la classe `BlitzPHP\Utilities\String\Text` :

```php
use BlitzPHP\Utilities\String\Text;

$ulid = Text::ulid();         // ex: "01J5Z8K2M9ABCDEFGHJKMNPQRS"
Text::isUlid($ulid);          // true

// Figer les UUID générés par Text::uuid() dans un test
Text::freezeUuids(function (string $uuid) {
    // Text::uuid() retournera toujours $uuid dans ce bloc
});
```

<a name="reference-des-methodes"></a>
## Référence des méthodes

<div class="overflow-auto">

Méthode | Signature | Description
------- | --------- | -----------
`v1` | `v1(): string` | Génère un UUID v1 (requiert `ext-uuid` ou `ramsey/uuid`).
`v2` | `v2(int $domain = 0, ?int $identifier = null): string` | Génère un UUID v2 DCE Security (requiert `ext-uuid`).
`v3` | `v3(string $namespace, string $name): string` | Génère un UUID v3 déterministe (MD5) à partir d'un namespace.
`v4` | `v4(): string` | Génère un UUID v4 aléatoire cryptographique.
`v4NonSecure` | `v4NonSecure(): string` | *(Déprécié)* Génère un UUID v4 avec `mt_rand()`.
`v5` | `v5(string $namespace, string $name): string` | Génère un UUID v5 déterministe (SHA-1) à partir d'un namespace.
`v6` | `v6(): string` | Génère un UUID v6 temporel réordonné.
`v7` | `v7(): string` | Génère un UUID v7 basé sur le timestamp Unix en millisecondes.
`v8` | `v8(string $customData): string` | Génère un UUID v8 à partir de 16 octets personnalisés.
`sequential` | `sequential(): string` | Génère un UUID v4 pseudo-ordonné avec préfixe temporel.
`fromString` | `fromString(string $name, string $namespace = self::NAMESPACE_DNS): string` | Alias de `v5()` utilisant `NAMESPACE_DNS` par défaut.
`nil` | `nil(): string` | Retourne l'UUID nul (`00000000-0000-0000-0000-000000000000`).
`max` | `max(): string` | Retourne l'UUID max (`ffffffff-ffff-ffff-ffff-ffffffffffff`).
`isValid` | `isValid(string $value): bool` | Vérifie le format d'un UUID.
`isValidVersion` | `isValidVersion(string $value, int $version): bool` | Vérifie qu'un UUID est valide pour la version donnée (3, 4 ou 5).
`isNil` | `isNil(string $uuid): bool` | Vérifie si l'UUID est l'UUID nul.
`getVersion` | `getVersion(string $uuid): int` | Extrait la version (3, 4, 5) ou `0` sinon.
`getVariant` | `getVariant(string $uuid): string` | Retourne la variante (`unknown`, `ncs`, `rfc4122`, `microsoft`, `future`).
`compare` | `compare(string $uuid1, string $uuid2): int` | Compare deux UUID de façon insensible à la casse et aux tirets.
`toBinary` | `toBinary(string $uuid): string` | Convertit un UUID en chaîne binaire de 16 octets.
`fromBinary` | `fromBinary(string $binary): string` | Formate une chaîne binaire de 16 octets en UUID.
`toInteger` | `toInteger(string $uuid): string` | Convertit un UUID en entier 128 bits (requiert `ext-gmp`).
`fromInteger` | `fromInteger(string $int): string` | Convertit un entier 128 bits en UUID (requiert `ext-gmp`).

</div>
