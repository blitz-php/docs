---
title: Formatter
---

<a name="introduction"></a>
## Introduction

Le composant `BlitzPHP\Formatter` permet de **formater** des données PHP (tableaux, objets) vers différents formats d'échange et de **parser** des chaînes formatées pour les reconvertir en tableaux PHP.

Il repose sur une fabrique statique `BlitzPHP\Formatter\Formatter` et une interface commune `BlitzPHP\Formatter\FormatterInterface` implémentée par quatre formateurs natifs :
- `BlitzPHP\Formatter\JsonFormatter`
- `BlitzPHP\Formatter\XmlFormatter`
- `BlitzPHP\Formatter\CsvFormatter`
- `BlitzPHP\Formatter\ArrayFormatter`

<a name="obtenir-un-formateur"></a>
## Obtenir un formateur

Vous pouvez instancier directement la classe de formateur souhaitée ou passer par la méthode fabrique `Formatter::type(string $mime): FormatterInterface` :

```php
use BlitzPHP\Formatter\Formatter;
use BlitzPHP\Formatter\JsonFormatter;

// Via la fabrique (recommandé)
$jsonFormatter = Formatter::type('json');
$xmlFormatter  = Formatter::type('application/xml');
$csvFormatter  = Formatter::type('csv');

// Par instanciation directe
$jsonFormatter = new JsonFormatter();
```

Si le type MIME ou l'alias demandé n'est pas enregistré, `Formatter::type()` lève une exception `BlitzPHP\Exceptions\FormatException` (`FormatException::invalidMime()`). Si la classe configurée n'existe pas ou n'implémente pas `FormatterInterface`, `FormatException::invalidFormatter()` est levée.

<a name="formats-supportes"></a>
### Formats et types MIME supportés

Le tableau ci-dessous répertorie les types MIME et alias nativement reconnus par `Formatter::type()` :

<div class="overflow-auto">

| Alias / Type MIME | Classe de formateur | Description |
| :--- | :--- | :--- |
| `json`, `application/json` | `BlitzPHP\Formatter\JsonFormatter` | Encodage et décodage JSON (avec support JSONP) |
| `xml`, `application/xml`, `text/xml` | `BlitzPHP\Formatter\XmlFormatter` | Sérialisation et analyse XML via SimpleXML |
| `csv`, `application/csv` | `BlitzPHP\Formatter\CsvFormatter` | Génération et parsing CSV avec délimiteur configurable |
| `array`, `php/array` | `BlitzPHP\Formatter\ArrayFormatter` | Conversion récursive vers un tableau PHP pur |

</div>

> **Note**  
> Lors de la [négociation de contenu](/docs/{version}/negociation) sur une réponse HTTP, `Formatter` répertorie par défaut `'application/json'`, `'application/xml'` et `'text/xml'` comme formats de réponse pris en charge (`$supportedResponseFormats`).

<a name="interface-formatterinterface"></a>
## L'interface `FormatterInterface`

Tous les formateurs implémentent `BlitzPHP\Formatter\FormatterInterface`, qui définit deux méthodes :

```php
namespace BlitzPHP\Formatter;

interface FormatterInterface
{
    /**
     * Prend les données fournies et les formate.
     *
     * @param array|string $data
     *
     * @return mixed
     */
    public function format($data);

    /**
     * Prend les données fournies et les décode.
     *
     * @return array Résultat de la chaîne décodée ou tableau vide
     */
    public function parse(string $data): array;
}
```

- **`format($data)`** transforme les données d'entrée (généralement un tableau ou un objet) dans le format cible.
- **`parse(string $data): array`** analyse une chaîne exprimée dans le format du formateur et retourne un tableau PHP (ou `[]` en cas de chaîne vide ou invalide).

<a name="formateurs-disponibles"></a>
## Les formateurs disponibles

<a name="jsonformatter"></a>
### `JsonFormatter`

`BlitzPHP\Formatter\JsonFormatter` encode et décode les données au format JSON.

- **`format($data): false|string`** : encode `$data` via `json_encode()` avec les options `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`. Si la requête HTTP courante contient un paramètre de requête `callback` (`service('request')->getQuery('callback')`) correspondant à un identifiant JavaScript valide, la sortie est automatiquement enveloppée en **JSONP** (`callback(...);`). Si le nom de rappel est invalide, une clé `'warning'` est ajoutée au résultat.
- **`parse(string $data): array`** : décode une chaîne JSON en tableau associatif via `json_decode(trim($data), true)` (retourne `[]` si `$data` est une chaîne vide).

```php
use BlitzPHP\Formatter\Formatter;

$formatter = Formatter::type('json');

$json = $formatter->format([
    'id'   => 1,
    'name' => 'BlitzPHP',
    'url'  => 'https://blitzphp.com',
]);
// '{"id":1,"name":"BlitzPHP","url":"https://blitzphp.com"}'

$data = $formatter->parse($json);
// ['id' => 1, 'name' => 'BlitzPHP', 'url' => 'https://blitzphp.com']
```

<a name="xmlformatter"></a>
### `XmlFormatter`

`BlitzPHP\Formatter\XmlFormatter` convertit des tableaux/objets en XML et réciproquement à l'aide de l'extension PHP `simplexml`.

> **Attention**  
> `XmlFormatter::__construct()` vérifie que l'extension PHP `simplexml` est installée ; dans le cas contraire, une `BlitzPHP\Exceptions\FormatException` (`FormatException::missingExtension()`) est levée.

- **`format($data): false|string`** : produit un document XML UTF-8 avec une balise racine `<xml>`. Lors de la conversion récursive :
  - Les booléens `true` / `false` sont convertis en `1` / `0`.
  - Les clés numériques sont remplacées par le singulier du nœud parent (via le helper `inflector`) ou par `'item'`.
  - Les caractères non alphanumériques (hors `_` et `-`) sont supprimés des noms de balises.
  - Une clé spéciale `'_attributes'` (tableau ou objet) ajoute des attributs XML sur le nœud courant.
- **`parse(string $data): array`** : analyse le XML avec `simplexml_load_string(..., 'SimpleXMLElement', LIBXML_NOCDATA)` et le convertit en tableau associatif PHP (retourne `[]` si le XML est invalide).

```php
use BlitzPHP\Formatter\Formatter;

$formatter = Formatter::type('xml');

$xml = $formatter->format([
    'users' => [
        [
            '_attributes' => ['id' => '1'],
            'name'        => 'Alice',
            'active'      => true,
        ],
        [
            '_attributes' => ['id' => '2'],
            'name'        => 'Bob',
            'active'      => false,
        ],
    ],
]);

$parsed = $formatter->parse($xml);
```

<a name="csvformatter"></a>
### `CsvFormatter`

`BlitzPHP\Formatter\CsvFormatter` permet de générer et de parser des données tabulaires au format CSV.

- **`format($data): ?string`** : génère les en-têtes CSV à partir des clés du premier enregistrement (pour un tableau multidimensionnel indexé à partir de `0`) ou des clés du tableau (pour un tableau simple), puis écrit chaque ligne en mémoire (`php://temp/maxmemory:1048576`). La chaîne finale est convertie de `UTF-8` vers `UTF-16LE` pour une ouverture directe dans Microsoft Excel. Retourne `null` si le flux temporaire ne peut pas être ouvert.
- **`parse(string $data): array`** : découpe la chaîne CSV ligne par ligne avec `str_getcsv()` en utilisant la première ligne comme en-têtes pour retourner un tableau associatif multidimensionnel (ou directement le tableau de valeurs s'il n'y a qu'une ligne).
- **`getDelimiter(): string` / `setDelimiter(string $delimiter): self`** : lit ou définit le délimiteur de champ (un seul caractère, `','` par défaut).
- **`getEnclosure(): string` / `setEnclosure(string $enclosure): self`** : lit ou définit le caractère d'encadrement de champ (`'"'` par défaut).

```php
use BlitzPHP\Formatter\Formatter;

/** @var \BlitzPHP\Formatter\CsvFormatter $csv */
$csv = Formatter::type('csv')
    ->setDelimiter(';')
    ->setEnclosure('"');

$output = $csv->format([
    ['id' => 1, 'name' => 'Alice', 'role' => 'admin'],
    ['id' => 2, 'name' => 'Bob', 'role' => 'user'],
]);

$rows = $csv->parse("id;name;role\n1;Alice;admin\n2;Bob;user");
// [
//     ['id' => '1', 'name' => 'Alice', 'role' => 'admin'],
//     ['id' => '2', 'name' => 'Bob', 'role' => 'user'],
// ]
```

<a name="arrayformatter"></a>
### `ArrayFormatter`

`BlitzPHP\Formatter\ArrayFormatter` garantit la conversion récursive d'un objet ou d'une structure imbriquée en tableau PHP pur.

- **`format($data): array`** : convertit récursivement `$data` et chacun de ses sous-éléments (objets ou tableaux) en tableau associatif PHP.
- **`parse(string $data): array`** : enveloppe une chaîne dans un tableau `[$data]`.

```php
use BlitzPHP\Formatter\Formatter;

$user = (object) [
    'name'    => 'Alice',
    'profile' => (object) ['city' => 'Paris'],
];

$array = Formatter::type('array')->format($user);
// ['name' => 'Alice', 'profile' => ['city' => 'Paris']]
```

<a name="conversions-entre-formats"></a>
## Conversions entre formats

En combinant `parse()` sur le formateur d'origine et `format()` sur le formateur cible, vous pouvez convertir facilement n'importe quel format pris en charge vers un autre :

```php
use BlitzPHP\Formatter\Formatter;

$jsonInput = '[{"id":1,"name":"Alice"},{"id":2,"name":"Bob"}]';

// 1. JSON -> Tableau PHP -> XML
$data = Formatter::type('json')->parse($jsonInput);
$xml  = Formatter::type('xml')->format(['users' => $data]);

// 2. XML -> Tableau PHP -> JSON
$fromXml = Formatter::type('xml')->parse($xml);
$json    = Formatter::type('json')->format($fromXml);

// 3. Tableau PHP -> CSV
$csv = Formatter::type('csv')->setDelimiter(';')->format($data);
```

<a name="creer-un-formateur-personnalise"></a>
## Créer un formateur personnalisé

Vous pouvez créer votre propre formateur en implémentant `BlitzPHP\Formatter\FormatterInterface` :

```php
<?php

namespace App\Formatters;

use BlitzPHP\Formatter\FormatterInterface;

class SerializedFormatter implements FormatterInterface
{
    public function format($data): string
    {
        return serialize($data);
    }

    public function parse(string $data): array
    {
        $result = @unserialize($data);

        return is_array($result) ? $result : [];
    }
}
```
