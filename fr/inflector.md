---
title: Inflector
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\String\Inflector` fournit des méthodes statiques pour transformer les mots et identifiants entre singulier et pluriel ainsi qu'entre différentes conventions de nommage (`camelCase`, `PascalCase`, `snake_case`, `kebab-case`, noms de tables et de classes).

Elle intègre nativement des règles d'inflexion pour l'**anglais (`en`, par défaut)** et le **français (`fr`)** — incluant les cas réguliers, irréguliers (`person` → `people`, `bijou` → `bijoux`, `œil` → `yeux`) et les mots invariables (`series`, `species`, `nez`, `souris`, etc.) — tout en restant extensible par langue.

```php
use BlitzPHP\Utilities\String\Inflector;

echo Inflector::pluralize('person'); // 'people'
echo Inflector::tableize('BlogPost'); // 'blog_posts'

Inflector::setLanguage('fr');
echo Inflector::pluralize('cheval'); // 'chevaux'
echo Inflector::singularize('bijoux'); // 'bijou'
```

> **Note**  
> Vous pouvez également charger le helper procédural via `helper('inflector')` pour utiliser directement les fonctions globales correspondantes (`pluralize()`, `singularize()`, `camelize()`, `tableize()`, `classify()`, etc.), ainsi que `plural()`, `singular()`, `counted()`, `is_pluralizable()`, `ordinal()` et `ordinalize()`.

<a name="index-des-methodes"></a>
## Index des méthodes

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[addLanguageRules](#method-add-language-rules)
[camelize](#method-camelize)
[classify](#method-classify)
[dasherize](#method-dasherize)
[delimit](#method-delimit)
[getLanguage](#method-get-language)
[humanize](#method-humanize)
[pascalize](#method-pascalize)
[pluralize](#method-pluralize)
[reset](#method-reset)
[rules](#method-rules)
[setLanguage](#method-set-language)
[singularize](#method-singularize)
[tableize](#method-tableize)
[underscore](#method-underscore)
[variable](#method-variable)

</div>

<a name="reference-des-methodes"></a>
## Référence des méthodes

<a name="method-add-language-rules"></a>
#### `Inflector::addLanguageRules(string $language, string $type, array $rules, bool $reset = false): void`

Ajoute des règles d'inflexion personnalisées pour une langue spécifique (`'en'`, `'fr'`, etc.) et vide le cache interne. Le paramètre `$type` accepte `'plural'`, `'singular'`, `'irregular'` ou `'uninflected'`. Si `$reset` vaut `true`, les règles existantes de ce type pour la langue sont remplacées :

```php
Inflector::addLanguageRules('fr', 'irregular', [
    'festival' => 'festivals',
    'carnaval' => 'carnavals',
]);

Inflector::addLanguageRules('es', 'plural', [
    '/([aeiou])$/i' => '\1s',
    '/([^aeiou])$/i' => '\1es',
], true);
```

<a name="method-camelize"></a>
#### `Inflector::camelize(string $string, string $delimiter = '_'): string`

Convertit une chaîne délimitée en notation `camelCase` en remplaçant d'abord `$delimiter` par `_` :

```php
Inflector::camelize('apple_and_orange');   // 'appleAndOrange'
Inflector::camelize('user-first-name', '-'); // 'userFirstName'
```

<a name="method-classify"></a>
#### `Inflector::classify(string $tableName): string`

Retourne le nom de classe de modèle (`PascalCase` au singulier) correspondant à un nom de table de base de données :

```php
Inflector::classify('people');      // 'Person'
Inflector::classify('blog_posts');  // 'BlogPost'
Inflector::classify('categories');  // 'Category'
```

<a name="method-dasherize"></a>
#### `Inflector::dasherize(string $string): string`

Convertit une chaîne `CamelCase` ou avec underscores en notation avec tirets (`kebab-case`) :

```php
Inflector::dasherize('BlogPost');    // 'blog-post'
Inflector::dasherize('user_profile'); // 'user-profile'
```

<a name="method-delimit"></a>
#### `Inflector::delimit(string $string, string $delimiter = '_'): string`

Convertit une chaîne `CamelCase` en minuscules séparées par `$delimiter` :

```php
Inflector::delimit('BlogPost');      // 'blog_post'
Inflector::delimit('BlogPost', '-'); // 'blog-post'
```

<a name="method-get-language"></a>
#### `Inflector::getLanguage(): string`

Retourne le code de la langue active utilisée par l'`Inflector` (`'en'` par défaut) :

```php
$lang = Inflector::getLanguage(); // 'en'
```

<a name="method-humanize"></a>
#### `Inflector::humanize(string $string, string $delimiter = '_'): string`

Transforme un identifiant technique délimité en une chaîne lisible par un humain (espaces et majuscule initiale sur chaque mot) :

```php
Inflector::humanize('first_name');       // 'First Name'
Inflector::humanize('user-email', '-');  // 'User Email'
```

<a name="method-pascalize"></a>
#### `Inflector::pascalize(string $string): string`

Convertit une chaîne en notation `PascalCase` (chaque mot commence par une majuscule, sans séparateur) :

```php
Inflector::pascalize('apple_and_orange'); // 'AppleAndOrange'
Inflector::pascalize('user-profile');     // 'UserProfile'
```

<a name="method-pluralize"></a>
#### `Inflector::pluralize(string $word): string`

Retourne la forme plurielle de `$word` selon les règles de la langue active (en prenant en compte les mots irréguliers et invariables, avec mise en cache) :

```php
Inflector::setLanguage('en');
Inflector::pluralize('apple');  // 'apples'
Inflector::pluralize('child');  // 'children'
Inflector::pluralize('sheep');  // 'sheep'

Inflector::setLanguage('fr');
Inflector::pluralize('château'); // 'châteaux'
Inflector::pluralize('travail'); // 'travaux'
Inflector::pluralize('bijou');   // 'bijoux'
```

<a name="method-reset"></a>
#### `Inflector::reset(): void`

Vide les caches de valeurs infléchies et réinitialise toutes les règles et propriétés de `Inflector` à leur état initial :

```php
Inflector::reset();
```

<a name="method-rules"></a>
#### `Inflector::rules(string $type, array $rules, bool $reset = false): void`

Ajoute ou remplace (si `$reset = true`) des règles globales sur l'`Inflector`. Les types acceptés sont `'plural'`, `'singular'`, `'uninflected'`, `'irregular'` et `'transliteration'` :

```php
Inflector::rules('plural', ['/^(inflect)or$/i' => '\1ables']);
Inflector::rules('irregular', ['red' => 'redlings']);
Inflector::rules('uninflected', ['dontinflectme']);
Inflector::rules('transliteration', ['/å/' => 'aa']);
```

<a name="method-set-language"></a>
#### `Inflector::setLanguage(string $language): void`

Définit la langue active pour `pluralize()` et `singularize()` (par exemple `'en'` ou `'fr'`) et vide le cache :

```php
Inflector::setLanguage('fr');
```

<a name="method-singularize"></a>
#### `Inflector::singularize(string $word): string`

Retourne la forme singulière de `$word` selon les règles de la langue active :

```php
Inflector::setLanguage('en');
Inflector::singularize('apples');   // 'apple'
Inflector::singularize('children'); // 'child'

Inflector::setLanguage('fr');
Inflector::singularize('chevaux');  // 'cheval'
Inflector::singularize('yeux');     // 'œil'
```

<a name="method-tableize"></a>
#### `Inflector::tableize(string $className): string`

Convertit un nom de classe de modèle en nom de table de base de données (`snake_case` au pluriel) :

```php
Inflector::tableize('Person');   // 'people'
Inflector::tableize('BlogPost'); // 'blog_posts'
```

<a name="method-underscore"></a>
#### `Inflector::underscore(string $string): string`

Convertit une chaîne `CamelCase` (ou avec tirets) en `snake_case` avec underscores :

```php
Inflector::underscore('AppleAndOrange'); // 'apple_and_orange'
Inflector::underscore('blog-post');      // 'blog_post'
```

<a name="method-variable"></a>
#### `Inflector::variable(string $string): string`

Retourne une version `camelCase` (avec première lettre minuscule) adaptée à un nom de variable PHP :

```php
Inflector::variable('foo_bar'); // 'fooBar'
Inflector::variable('FooBar');  // 'fooBar'
```
