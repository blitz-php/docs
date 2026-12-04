---
title: Text
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\String\Text` fournit un ensemble complet de méthodes statiques pour manipuler, transformer, analyser et générer des chaînes de caractères avec prise en charge complète d'UTF-8.

En complément, la méthode `Text::of()` retourne une instance de `BlitzPHP\Utilities\String\Stringable`, qui offre une **API fluide orientée objet** permettant d'enchaîner élégamment les opérations sur une chaîne.

```php
use BlitzPHP\Utilities\String\Text;

// Utilisation statique
$slug = Text::slug('BlitzPHP : Le Framework PHP Moderne'); // 'blitzphp-le-framework-php-moderne'

// Utilisation fluide avec Stringable
$titre = Text::of('  bonjour_le_monde  ')
    ->trim()
    ->headline()
    ->append(' !')
    ->toString(); // 'Bonjour Le Monde !'
```

> **Note**  
> Les classes `Text` et `Stringable` utilisent le trait `Macroable`, vous permettant d'ajouter vos propres méthodes personnalisées via `Text::macro(...)` ou `Stringable::macro(...)`.

<a name="methodes-de-text"></a>
## Méthodes de `Text`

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

[after](#method-after)
[afterLast](#method-afterlast)
[apa](#method-apa)
[ascii](#method-ascii)
[before](#method-before)
[beforeLast](#method-beforelast)
[between](#method-between)
[betweenFirst](#method-betweenfirst)
[camel](#method-camel)
[charAt](#method-charat)
[chopEnd](#method-chopend)
[chopStart](#method-chopstart)
[clean](#method-clean)
[cleanInsert](#method-cleaninsert)
[contains](#method-contains)
[containsAll](#method-containsall)
[convertCase](#method-convertcase)
[convertTo](#method-convertto)
[createRandomStringsNormally](#method-createrandomstringsnormally)
[createRandomStringsUsing](#method-createrandomstringsusing)
[createRandomStringsUsingSequence](#method-createrandomstringsusingsequence)
[createUlidsNormally](#method-createulidsnormally)
[createUlidsUsing](#method-createulidsusing)
[createUuidsNormally](#method-createuuidsnormally)
[createUuidsUsing](#method-createuuidsusing)
[deduplicate](#method-deduplicate)
[doesntContain](#method-doesntcontain)
[doesntEndWith](#method-doesntendwith)
[doesntStartWith](#method-doesntstartwith)
[endsWith](#method-endswith)
[excerpt](#method-excerpt)
[finish](#method-finish)
[flushCache](#method-flushcache)
[freezeUlids](#method-freezeulids)
[freezeUuids](#method-freezeuuids)
[fromBase64](#method-frombase64)
[getTransliteratorId](#method-gettransliteratorid)
[headline](#method-headline)
[highlight](#method-highlight)
[inlineMarkdown](#method-inlinemarkdown)
[insert](#method-insert)
[is](#method-is)
[isAscii](#method-isascii)
[isJson](#method-isjson)
[isMatch](#method-ismatch)
[isRegex](#method-isregex)
[isUlid](#method-isulid)
[isUrl](#method-isurl)
[isUuid](#method-isuuid)
[kebab](#method-kebab)
[lcfirst](#method-lcfirst)
[length](#method-length)
[limit](#method-limit)
[lower](#method-lower)
[ltrim](#method-ltrim)
[markdown](#method-markdown)
[mask](#method-mask)
[match](#method-match)
[matchAll](#method-matchall)
[numbers](#method-numbers)
[of](#method-of)
[padBoth](#method-padboth)
[padLeft](#method-padleft)
[padRight](#method-padright)
[parseCallback](#method-parsecallback)
[pascal](#method-pascal)
[password](#method-password)
[plural](#method-plural)
[pluralPascal](#method-pluralpascal)
[pluralStudly](#method-pluralstudly)
[position](#method-position)
[quote](#method-quote)
[random](#method-random)
[remove](#method-remove)
[removeLastWord](#method-removelastword)
[repeat](#method-repeat)
[replace](#method-replace)
[replaceArray](#method-replacearray)
[replaceEnd](#method-replaceend)
[replaceFirst](#method-replacefirst)
[replaceLast](#method-replacelast)
[replaceMatches](#method-replacematches)
[replaceStart](#method-replacestart)
[reverse](#method-reverse)
[rtrim](#method-rtrim)
[setTransliteratorId](#method-settransliteratorid)
[singular](#method-singular)
[slug](#method-slug)
[snake](#method-snake)
[squish](#method-squish)
[start](#method-start)
[startsWith](#method-startswith)
[strlen](#method-strlen)
[studly](#method-studly)
[substr](#method-substr)
[substrCount](#method-substrcount)
[substrReplace](#method-substrreplace)
[swap](#method-swap)
[tail](#method-tail)
[take](#method-take)
[title](#method-title)
[toBase64](#method-tobase64)
[tokenize](#method-tokenize)
[toList](#method-tolist)
[toUtf8](#method-toutf8)
[transliterate](#method-transliterate)
[trim](#method-trim)
[ucfirst](#method-ucfirst)
[ucsplit](#method-ucsplit)
[ucwords](#method-ucwords)
[ulid](#method-ulid)
[unwrap](#method-unwrap)
[upper](#method-upper)
[uuid](#method-uuid)
[uuid7](#method-uuid7)
[wordCount](#method-wordcount)
[words](#method-words)
[wordWrap](#method-wordwrap)
[wrap](#method-wrap)

</div>

<a name="liste-des-methodes-de-text"></a>
## Liste des méthodes de `Text`

<a name="method-of"></a>
#### `of(string $string): Stringable`

Crée une nouvelle instance fluide `BlitzPHP\Utilities\String\Stringable` à partir de la chaîne donnée. Voir la section [API fluide Stringable](#api-fluide-stringable).

```php
$converted = Text::of('BlitzPHP')->lower()->append(' framework');
```

<a name="method-after"></a>
#### `after(string $subject, string $search): string`

Retourne le reste de la chaîne après la première occurrence de `$search` :

```php
Text::after('Ceci est mon nom', 'Ceci est'); // ' mon nom'
```

<a name="method-afterlast"></a>
#### `afterLast(string $subject, string $search): string`

Retourne le reste de la chaîne après la dernière occurrence de `$search` :

```php
Text::afterLast('App\Controllers\UserController', '\\'); // 'UserController'
```

<a name="method-apa"></a>
#### `apa(string $value): string`

Convertit une chaîne selon les règles de capitalisation de titre APA (*APA Title Case*) :

```php
Text::apa('creating a project with blitz and php');
// 'Creating a Project with Blitz and Php'
```

<a name="method-ascii"></a>
#### `ascii(string $value, string $language = 'en'): string`

Translittère une chaîne UTF-8 vers sa représentation ASCII (utilise `\voku\helper\ASCII` s'il est installé, ou les tables internes de correspondance linguistique) :

```php
Text::ascii('ûéàç'); // 'ueac'
```

<a name="method-before"></a>
#### `before(string $subject, string $search): string`

Retourne la portion de chaîne située avant la première occurrence de `$search` :

```php
Text::before('Ceci est mon nom', 'mon nom'); // 'Ceci est '
```

<a name="method-beforelast"></a>
#### `beforeLast(string $subject, string $search): string`

Retourne la portion de chaîne située avant la dernière occurrence de `$search` :

```php
Text::beforeLast('Ceci est mon nom', ' '); // 'Ceci est mon'
```

<a name="method-between"></a>
#### `between(string $subject, string $from, string $to): string`

Retourne la portion de chaîne comprise entre la première occurrence de `$from` et la dernière occurrence de `$to` :

```php
Text::between('Ceci est mon nom', 'Ceci', 'nom'); // ' est mon '
```

<a name="method-betweenfirst"></a>
#### `betweenFirst(string $subject, string $from, string $to): string`

Retourne la plus petite portion possible entre `$from` et `$to` :

```php
Text::betweenFirst('[a] bc [d]', '[', ']'); // 'a'
```

<a name="method-camel"></a>
#### `camel(string $value): string`

Convertit une chaîne en `camelCase` :

```php
Text::camel('foo_bar'); // 'fooBar'
```

<a name="method-charat"></a>
#### `charAt(string $subject, int $index): false|string`

Retourne le caractère à la position `$index` (prend en charge les index négatifs) ou `false` si hors limites :

```php
Text::charAt('BlitzPHP', 5);  // 'P'
Text::charAt('BlitzPHP', -1); // 'P'
```

<a name="method-chopstart"></a>
#### `chopStart(string $subject, array|string $needle): string`

Supprime la première occurrence trouvée de `$needle` si elle apparaît au tout début de `$subject` :

```php
Text::chopStart('https://blitzphp.com', ['https://', 'http://']); // 'blitzphp.com'
```

<a name="method-chopend"></a>
#### `chopEnd(string $subject, array|string $needle): string`

Supprime la première occurrence trouvée de `$needle` si elle apparaît à la toute fin de `$subject` :

```php
Text::chopEnd('app/Controllers/HomeController.php', '.php'); // 'app/Controllers/HomeController'
```

<a name="method-clean"></a>
#### `clean(string $str): string`

Nettoie une chaîne UTF-8 en supprimant ou remplaçant les séquences d'octets invalides (via `mb_convert_encoding` ou `iconv`).

<a name="method-cleaninsert"></a>
#### `cleanInsert(string $str, array $options): string`

Nettoie les placeholders non remplacés et les espaces/balises superflus laissés par `Text::insert()` selon les options `'clean'` (`'text'` ou `'html'`).

<a name="method-contains"></a>
#### `contains(string $haystack, iterable|string $needles, bool $ignoreCase = false): bool`

Détermine si `$haystack` contient au moins une des sous-chaînes fournies dans `$needles` :

```php
Text::contains('Mon nom est Alice', 'Alice');               // true
Text::contains('Mon nom est Alice', ['Bob', 'alice'], true); // true
```

<a name="method-containsall"></a>
#### `containsAll(string $haystack, iterable $needles, bool $ignoreCase = false): bool`

Détermine si `$haystack` contient **toutes** les sous-chaînes fournies dans `$needles` :

```php
Text::containsAll('Mon nom est Alice', ['nom', 'Alice']); // true
```

<a name="method-convertcase"></a>
#### `convertCase(string $string, int $mode = MB_CASE_FOLD, ?string $encoding = 'UTF-8'): string`

Convertit la casse d'une chaîne via `mb_convert_case()` (`MB_CASE_UPPER`, `MB_CASE_LOWER`, `MB_CASE_TITLE`, `MB_CASE_FOLD`, etc.).

<a name="method-convertto"></a>
#### `convertTo(string $str, string $converter): string`

Convertit une chaîne entre **13 conventions de nommage** à l'aide de `Jawira\CaseConverter\Convert` (`ada`, `camel`, `cobol`, `dot`, `kebab`, `lower`, `macro`, `pascal`, `snake`, `sentence`, `train`, `title`, `upper`).

Grâce à `__callStatic()`, vous pouvez également appeler directement `Text::to<Convention>()` ou `Text::to<Convention>Case()` :

```php
Text::convertTo('mon texte exemple', 'toMacroCase'); // 'MON_TEXTE_EXEMPLE'
Text::toTrainCase('mon texte exemple');              // 'Mon-Texte-Exemple'
Text::toCobolCase('monTexte');                       // 'MON-TEXTE'
Text::toDot('monTexte');                             // 'mon.texte'
```

> **Note**  
> Les conversions utilisant `Jawira\CaseConverter\Convert` nécessitent le package `jawira/case-converter`.

<a name="method-createrandomstringsusing"></a>
#### `createRandomStringsUsing(?callable $factory = null): void`

Définit une fabrique personnalisée utilisée par `Text::random()` (utile dans les tests).

<a name="method-createrandomstringsusingsequence"></a>
#### `createRandomStringsUsingSequence(array $sequence, ?callable $whenMissing = null): void`

Définit une séquence de chaînes fixes à retourner successivement lors des appels à `Text::random()`.

<a name="method-createrandomstringsnormally"></a>
#### `createRandomStringsNormally(): void`

Restaure le comportement par défaut de `Text::random()`.

<a name="method-createuuidsusing"></a>
#### `createUuidsUsing(?callable $factory = null): void`

Définit une fabrique personnalisée pour la génération d'UUID dans `Text`.

<a name="method-createuuidsnormally"></a>
#### `createUuidsNormally(): void`

Restaure la génération normale d'UUID dans `Text`.

<a name="method-freezeuuids"></a>
#### `freezeUuids(?Closure $callback = null): string`

Gèle l'UUID généré le temps d'un test (et le restaure automatiquement après l'exécution de `$callback` si celui-ci est fourni).

<a name="method-createulidsusing"></a>
#### `createUlidsUsing(?callable $factory = null): void`

Définit une fabrique personnalisée pour la génération d'ULID dans `Text`.

<a name="method-createulidsnormally"></a>
#### `createUlidsNormally(): void`

Restaure la génération normale d'ULID dans `Text`.

<a name="method-freezeulids"></a>
#### `freezeUlids(?Closure $callback = null): string`

Gèle l'ULID généré le temps d'un test (et le restaure automatiquement après `$callback`).

<a name="method-deduplicate"></a>
#### `deduplicate(string $string, array|string $characters = ' '): string`

Remplace les occurrences consécutives d'un ou plusieurs caractères par une seule occurrence :

```php
Text::deduplicate('Le   framework   BlitzPHP');            // 'Le framework BlitzPHP'
Text::deduplicate('/var//www///html', '/');                // '/var/www/html'
```

<a name="method-doesntcontain"></a>
#### `doesntContain(string $haystack, iterable|string $needles, bool $ignoreCase = false): bool`

Vérifie que `$haystack` ne contient aucune des sous-chaînes de `$needles`.

<a name="method-doesntendwith"></a>
#### `doesntEndWith(string $haystack, iterable|string $needles): bool`

Vérifie que `$haystack` ne se termine par aucune des sous-chaînes de `$needles`.

<a name="method-doesntstartwith"></a>
#### `doesntStartWith(string $haystack, iterable|string $needles): bool`

Vérifie que `$haystack` ne commence par aucune des sous-chaînes de `$needles`.

<a name="method-endswith"></a>
#### `endsWith(string $haystack, iterable|string $needles): bool`

Vérifie si `$haystack` se termine par l'une des sous-chaînes données :

```php
Text::endsWith('Ceci est mon nom', 'nom'); // true
```

<a name="method-excerpt"></a>
#### `excerpt(string $text, string $phrase = '', array $options = []): ?string`

Extrait un extrait de `$text` centré autour de la première occurrence de `$phrase`, ou `null` si elle est introuvable. Options disponibles : `'radius'` (défaut `100`) et `'omission'` (défaut `'...'`).

```php
Text::excerpt('Ceci est un texte très long avec un mot clé important au milieu.', 'mot clé', [
    'radius'   => 10,
    'omission' => '...',
]);
```

<a name="method-finish"></a>
#### `finish(string $value, string $cap): string`

Garantit que `$value` se termine par une unique occurrence de `$cap` :

```php
Text::finish('this/string', '/');  // 'this/string/'
Text::finish('this/string/', '/'); // 'this/string/'
```

<a name="method-flushcache"></a>
#### `flushCache(): void`

Vide les caches internes de conversion de casse (`$snakeCache`, `$camelCache`, `$studlyCache`, `$converterCache`).

<a name="method-frombase64"></a>
#### `fromBase64(string $string, bool $strict = false): false|string`

Décode une chaîne encodée en Base64 (`base64_decode`).

<a name="method-gettransliteratorid"></a>
#### `getTransliteratorId(): string`

Retourne l'identifiant du translitérateur ICU utilisé par défaut par `Text::transliterate()` (par défaut `'Any-Latin; Latin-ASCII;'`).

<a name="method-settransliteratorid"></a>
#### `setTransliteratorId(string $transliteratorId): void`

Modifie l'identifiant du translitérateur ICU par défaut.

<a name="method-headline"></a>
#### `headline(string $value): string`

Convertit une chaîne délimitée par des majuscules, des tirets ou des tirets bas en mots séparés par des espaces avec majuscule initiale :

```php
Text::headline('steve_jobs');       // 'Steve Jobs'
Text::headline('EmailNotification'); // 'Email Notification'
```

<a name="method-highlight"></a>
#### `highlight(string $text, array|string $phrase, array $options = []): string`

Met en surbrillance une ou plusieurs expressions dans `$text`. Options : `'format'` (défaut `'<span class="highlight">\1</span>'`), `'html'` (défaut `false`, évite de modifier les attributs de balises HTML), `'regex'` (défaut `'|%s|iu'`) et `'limit'` (défaut `-1`).

```php
Text::highlight('Bienvenue sur BlitzPHP', 'BlitzPHP', [
    'format' => '<mark>\1</mark>',
]);
```

<a name="method-inlinemarkdown"></a>
#### `inlineMarkdown(string $string, array $options = [], array $extensions = []): string`

Convertit du Markdown en ligne en HTML via `League\CommonMark\GithubFlavoredMarkdownConverter` (si installé).

<a name="method-insert"></a>
#### `insert(string $str, array $data, array $options = []): string`

Remplace des placeholders nommés (par défaut préfixés par `:`) ou positionnels (`?`) dans une chaîne par les valeurs de `$data`. Options : `'before'` (`':'`), `'after'` (`null`), `'escape'` (`'\\'`), `'format'`, `'clean'` (`false`).

```php
Text::insert('Bonjour :name, bienvenue sur :app !', [
    'name' => 'Alice',
    'app'  => 'BlitzPHP',
]); // 'Bonjour Alice, bienvenue sur BlitzPHP !'
```

<a name="method-is"></a>
#### `is(iterable|string $pattern, string $value, bool $ignoreCase = false): bool`

Détermine si `$value` correspond à un motif acceptant l'astérisque `*` comme joker :

```php
Text::is('foo/*', 'foo/bar/baz'); // true
Text::is('*.php', 'index.php');   // true
```

<a name="method-isascii"></a>
#### `isAscii(string $value): bool`

Détermine si `$value` est composée exclusivement de caractères ASCII 7 bits.

<a name="method-isjson"></a>
#### `isJson(string $value): bool`

Détermine si `$value` est une chaîne JSON valide (utilise `json_validate()` sous PHP 8.3+ ou `json_decode()` avec `JSON_THROW_ON_ERROR`).

```php
Text::isJson('{"a": 1}'); // true
Text::isJson('{invalide}'); // false
```

<a name="method-ismatch"></a>
#### `isMatch(iterable|string $pattern, string $value): bool`

Détermine si `$value` correspond à l'une des expressions régulières passées dans `$pattern` :

```php
Text::isMatch('/^[a-z]+$/', 'blitzphp'); // true
```

<a name="method-isregex"></a>
#### `isRegex(string $value): bool`

Vérifie si une chaîne est une expression régulière PCRE syntaxiquement valide (gère les délimiteurs simples `/ # ~ % | ! @ _` et appairés `() {} [] <>`).

<a name="method-isulid"></a>
#### `isUlid(string $value): bool`

Détermine si une chaîne est un ULID valide (26 caractères Base32 Crockford).

<a name="method-isurl"></a>
#### `isUrl(string $value, array $protocols = []): bool`

Détermine si une chaîne est une URL valide, avec filtrage optionnel des protocoles autorisés (`['http', 'https']`, etc.).

```php
Text::isUrl('https://blitzphp.com', ['http', 'https']); // true
```

<a name="method-isuuid"></a>
#### `isUuid(string $value, $version = null): bool`

Détermine si une chaîne est un UUID valide. Le paramètre optionnel `$version` accepte `null` (format général), un entier de version (délégué à `Uuid::isValidVersion()`), `'nil'` ou `'max'`.

<a name="method-kebab"></a>
#### `kebab(string $value): string`

Convertit une chaîne en `kebab-case` :

```php
Text::kebab('fooBar'); // 'foo-bar'
```

<a name="method-lcfirst"></a>
#### `lcfirst(string $string): string`

Met le premier caractère de la chaîne en minuscule (compatible UTF-8).

<a name="method-length"></a>
#### `length(string $value, ?string $encoding = null): int`

Retourne la longueur de la chaîne via `mb_strlen()` :

```php
Text::length('BlitzPHP'); // 8
```

<a name="method-limit"></a>
#### `limit(string $value, int $limit = 100, string $end = '...', bool $preserveWords = false): string`

Tronque une chaîne à `$limit` caractères en ajoutant `$end` si elle dépasse la limite. Si `$preserveWords` vaut `true`, évite de couper au milieu d'un mot :

```php
Text::limit('Le renard brun rapide saute par-dessus le chien.', 20);
// 'Le renard brun rapid...'
```

<a name="method-lower"></a>
#### `lower(string $value): string`

Convertit la chaîne en minuscules UTF-8.

<a name="method-ltrim"></a>
#### `ltrim(string $value, ?string $charlist = null): string`

Supprime les espaces et caractères invisibles (`Text::INVISIBLE_CHARACTERS`) au début de la chaîne, ou les caractères de `$charlist` s'il est fourni.

<a name="method-markdown"></a>
#### `markdown(string $string, array $options = [], array $extensions = []): string`

Convertit une chaîne Markdown GitHub (*GFM*) en HTML via `League\CommonMark\GithubFlavoredMarkdownConverter` (si le package est installé).

<a name="method-mask"></a>
#### `mask(string $string, string $character, int $index, ?int $length = null, string $encoding = 'UTF-8'): string`

Masque une portion d'une chaîne à partir de `$index` avec le caractère `$character` :

```php
Text::mask('contact@blitzphp.com', '*', 3, 4); // 'con****@blitzphp.com'
Text::mask('contact@blitzphp.com', '*', -12);  // 'contact@************'
```

<a name="method-match"></a>
#### `match(string $pattern, string $subject): string`

Retourne la première sous-chaîne correspondant à `$pattern` (ou le premier groupe capturant s'il existe), ou `''` si aucune correspondance n'est trouvée :

```php
Text::match('/bar (.*)/', 'foo bar baz'); // 'baz'
```

<a name="method-matchall"></a>
#### `matchAll(string $pattern, string $subject): Collection`

Retourne une `Collection` contenant toutes les correspondances trouvées par `preg_match_all()` :

```php
$matches = Text::matchAll('/[0-9]+/', 'v1, v2 et v3'); // Collection(['1', '2', '3'])
```

<a name="method-numbers"></a>
#### `numbers(string $value): string`

Supprime tous les caractères non numériques d'une chaîne :

```php
Text::numbers('(555) 123-4567'); // '5551234567'
```

<a name="method-padboth"></a>
#### `padBoth(string $value, int $length, string $pad = ' '): string`

Complète les deux côtés d'une chaîne jusqu'à atteindre la longueur `$length` (compatible UTF-8).

<a name="method-padleft"></a>
#### `padLeft(string $value, int $length, string $pad = ' '): string`

Complète le côté gauche d'une chaîne jusqu'à atteindre `$length` :

```php
Text::padLeft('42', 5, '0'); // '00042'
```

<a name="method-padright"></a>
#### `padRight(string $value, int $length, string $pad = ' '): string`

Complète le côté droit d'une chaîne jusqu'à atteindre `$length`.

<a name="method-parsecallback"></a>
#### `parseCallback(string $callback, ?string $default = null): array`

Analyse un callback de la forme `Classe@methode` en un tableau `[classe, methode]` :

```php
Text::parseCallback('UserController@index'); // ['UserController', 'index']
Text::parseCallback('SingleAction', '__invoke'); // ['SingleAction', '__invoke']
```

<a name="method-pascal"></a>
#### `pascal(string $value): string`

Convertit une chaîne en `PascalCase` (utilise `jawira/case-converter` si disponible, ou `studly()` sinon).

<a name="method-password"></a>
#### `password(int $length = 32, bool $letters = true, bool $numbers = true, bool $symbols = true, bool $spaces = false): string`

Génère un mot de passe aléatoire sécurisé à l'aide de `random_int()`, en garantissant la présence d'au moins un caractère de chaque catégorie activée :

```php
$pwd = Text::password(16);
$pin = Text::password(6, letters: false, symbols: false);
```

<a name="method-plural"></a>
#### `plural(string $value, array|Countable|int $count = 2, $prependCount = false): string`

Met un mot anglais au pluriel via `Inflector::pluralize()` lorsque `$count >= 2` (si `$prependCount` vaut `true`, préfixe le résultat avec `$count`).

<a name="method-pluralpascal"></a>
#### `pluralPascal(string $value, array|Countable|int $count = 2): string`

Alias de `pluralStudly()` : met au pluriel le dernier mot d'une chaîne en `PascalCase`.

<a name="method-pluralstudly"></a>
#### `pluralStudly(string $value, array|Countable|int $count = 2): string`

Met au pluriel le dernier mot d'une chaîne en `StudlyCaps` :

```php
Text::pluralStudly('VerifiedUser', 2); // 'VerifiedUsers'
```

<a name="method-position"></a>
#### `position(string $haystack, string $needle, int $offset = 0, ?string $encoding = null): false|int`

Retourne la position de la première occurrence de `$needle` dans `$haystack` via `mb_strpos()`, ou `false` si absente.

<a name="method-quote"></a>
#### `quote(string $value): string`

Encode une chaîne entre guillemets si elle contient des caractères non autorisés par la spécification HTTP `token`.

<a name="method-random"></a>
#### `random(int $length = 16): string`

Génère une chaîne alphanumérique aléatoire cryptographiquement sécurisée de longueur `$length` :

```php
$token = Text::random(32);
```

<a name="method-remove"></a>
#### `remove(iterable|string $search, string $subject, bool $caseSensitive = true): string`

Supprime toutes les occurrences de `$search` dans `$subject` :

```php
Text::remove('e', 'Peter Piper picked a peck'); // 'Ptr Pipr pickd a pck'
```

<a name="method-removelastword"></a>
#### `removeLastWord(string $text): string`

Supprime le dernier mot d'un texte.

<a name="method-repeat"></a>
#### `repeat(string $string, int $times): string`

Répète `$string` `$times` fois (`str_repeat`).

<a name="method-replace"></a>
#### `replace(iterable|string $search, iterable|string $replace, iterable|string $subject, bool $caseSensitive = true): string`

Remplace `$search` par `$replace` dans `$subject` (prend en charge les itérables et la sensibilité à la casse).

<a name="method-replacearray"></a>
#### `replaceArray(string $search, iterable $replace, string $subject): string`

Remplace séquentiellement chaque occurrence de `$search` par les éléments successifs de `$replace` :

```php
Text::replaceArray('?', ['8:30', '9:00'], 'L\'événement a lieu entre ? et ?.');
// "L'événement a lieu entre 8:30 et 9:00."
```

<a name="method-replacefirst"></a>
#### `replaceFirst(string $search, string $replace, string $subject): string`

Remplace uniquement la première occurrence de `$search` dans `$subject`.

<a name="method-replacelast"></a>
#### `replaceLast(string $search, string $replace, string $subject): string`

Remplace uniquement la dernière occurrence de `$search` dans `$subject`.

<a name="method-replacestart"></a>
#### `replaceStart(string $search, string $replace, string $subject): string`

Remplace `$search` par `$replace` uniquement s'il se trouve au début de `$subject`.

<a name="method-replaceend"></a>
#### `replaceEnd(string $search, string $replace, string $subject): string`

Remplace `$search` par `$replace` uniquement s'il se trouve à la fin de `$subject`.

<a name="method-replacematches"></a>
#### `replaceMatches(array|string $pattern, array|Closure|string $replace, array|string $subject, int $limit = -1): array|string|null`

Effectue un remplacement par expression régulière via `preg_replace()` ou `preg_replace_callback()` si `$replace` est une `Closure`.

<a name="method-reverse"></a>
#### `reverse(string $value): string`

Inverse les caractères d'une chaîne UTF-8 :

```php
Text::reverse('Bonjour'); // 'ruojnoB'
```

<a name="method-rtrim"></a>
#### `rtrim(string $value, ?string $charlist = null): string`

Supprime les espaces et caractères invisibles à la fin de la chaîne.

<a name="method-singular"></a>
#### `singular(string $value): string`

Retourne la forme singulière d'un mot anglais via `Inflector::singularize()`.

<a name="method-slug"></a>
#### `slug(string $title, string $separator = '-', ?string $language = 'en', array $dictionary = ['@' => 'at']): string`

Génère un slug compatible URL à partir d'une chaîne :

```php
Text::slug('BlitzPHP 1.0 & Vous', '-'); // 'blitzphp-10-vous'
```

<a name="method-snake"></a>
#### `snake(string $value, string $delimiter = '_'): string`

Convertit une chaîne en `snake_case` :

```php
Text::snake('fooBar'); // 'foo_bar'
```

<a name="method-squish"></a>
#### `squish(string $value): string`

Supprime les espaces de début/fin et réduit tous les espaces internes multiples (y compris retours à la ligne) en un seul espace :

```php
Text::squish("   BlitzPHP  \n\t  Framework   "); // 'BlitzPHP Framework'
```

<a name="method-start"></a>
#### `start(string $value, string $prefix): string`

Garantit que `$value` commence par une unique occurrence de `$prefix` :

```php
Text::start('this/string', '/');  // '/this/string'
Text::start('/this/string', '/'); // '/this/string'
```

<a name="method-startswith"></a>
#### `startsWith(string $haystack, iterable|string $needles): bool`

Détermine si `$haystack` commence par l'une des sous-chaînes de `$needles`.

<a name="method-strlen"></a>
#### `strlen(string $text, array $options): int`

Calcule la longueur d'une chaîne avec options : `'html'` (décode les entités HTML comme un seul caractère) et `'trimWidth'` (utilise `mb_strwidth`).

<a name="method-studly"></a>
#### `studly(string $value): string`

Convertit une chaîne en `StudlyCaps` :

```php
Text::studly('foo_bar'); // 'FooBar'
```

<a name="method-substr"></a>
#### `substr(string $string, int $start, ?int $length = null, ?string $encoding = null): string`

Extrait une sous-chaîne avec `mb_substr()`.

<a name="method-substrcount"></a>
#### `substrCount(string $haystack, string $needle, int $offset = 0, ?int $length = null): int`

Compte le nombre d'occurrences de `$needle` dans `$haystack`.

<a name="method-substrreplace"></a>
#### `substrReplace(array|string $string, array|string $replace, array|int $offset = 0, array|int|null $length = null): array|string`

Remplace une portion de chaîne à partir de `$offset` sur `$length` caractères.

<a name="method-swap"></a>
#### `swap(array $map, string $subject): string`

Remplace simultanément plusieurs paires clé => valeur via `strtr()` :

```php
Text::swap(['Tacos' => 'Burritos', 'bon' => 'excellent'], 'Les Tacos sont bon !');
// 'Les Burritos sont excellent !'
```

<a name="method-tail"></a>
#### `tail(string $text, int $length = 100, array $options = []): string`

Tronque un texte en partant de la **fin** (ajoute `'ellipsis'` au début, défaut `'...'` ; option `'exact'` à `true` par défaut).

<a name="method-take"></a>
#### `take(string $string, int $limit): string`

Prend les `$limit` premiers caractères (si `$limit >= 0`) ou les `abs($limit)` derniers caractères (si `$limit < 0`) :

```php
Text::take('BlitzPHP', 5);  // 'Blitz'
Text::take('BlitzPHP', -3); // 'PHP'
```

<a name="method-title"></a>
#### `title(string $value): string`

Convertit une chaîne en *Title Case* (`MB_CASE_TITLE`).

<a name="method-tobase64"></a>
#### `toBase64(string $string): string`

Encode la chaîne en Base64 (`base64_encode`).

<a name="method-tokenize"></a>
#### `tokenize(string $data, string $separator = ',', string $leftBound = '(', string $rightBound = ')'): array`

Découpe une chaîne selon `$separator` tout en ignorant les séparateurs situés entre `$leftBound` et `$rightBound` :

```php
Text::tokenize('a, fn(b, c), d'); // ['a', 'fn(b, c)', 'd']
```

<a name="method-tolist"></a>
#### `toList(array $list, string $separator = ', ', string $and = 'and'): string`

Formate un tableau de chaînes en une liste lisible :

```php
Text::toList(['pommes', 'poires', 'bananes'], ', ', 'et');
// 'pommes, poires et bananes'
```

<a name="method-toutf8"></a>
#### `toUtf8(string $str, string $encoding): false|string`

Convertit une chaîne encodée dans `$encoding` vers UTF-8.

<a name="method-transliterate"></a>
#### `transliterate(string $string, ?string $unknown = '?', ?bool $strict = false): string`

Translittère une chaîne vers sa représentation ASCII la plus proche.

<a name="method-trim"></a>
#### `trim(string $value, ?string $charlist = null): string`

Supprime les espaces et caractères invisibles aux deux extrémités de la chaîne.

<a name="method-ucfirst"></a>
#### `ucfirst(string $string): string`

Met le premier caractère en majuscule (compatible UTF-8).

<a name="method-ucsplit"></a>
#### `ucsplit(string $string): array`

Découpe une chaîne à chaque lettre majuscule :

```php
Text::ucsplit('FooBarBaz'); // ['Foo', 'Bar', 'Baz']
```

<a name="method-ucwords"></a>
#### `ucwords(string $string, string $separators = " \t\r\n\f\v"): string`

Met en majuscule la première lettre de chaque mot (compatible UTF-8).

<a name="method-ulid"></a>
#### `ulid(): string`

Génère un ULID (26 caractères Base32 triables chronologiquement).

<a name="method-unwrap"></a>
#### `unwrap(string $value, string $before, ?string $after = null): string`

Retire `$before` au début et `$after` (ou `$before` si `null`) à la fin de la chaîne :

```php
Text::unwrap('"BlitzPHP"', '"'); // 'BlitzPHP'
```

<a name="method-upper"></a>
#### `upper(string $value): string`

Convertit la chaîne en majuscules UTF-8.

<a name="method-uuid"></a>
#### `uuid(): string`

Génère un UUID v4 via `Uuid::v4()`. Voir [UUID](/docs/{version}/uuid).

<a name="method-uuid7"></a>
#### `uuid7(): string`

Génère un UUID v7 ordonné dans le temps via `Uuid::v7()`. Voir [UUID](/docs/{version}/uuid).

<a name="method-wordcount"></a>
#### `wordCount(string $string, ?string $characters = null): int`

Retourne le nombre de mots dans une chaîne (`str_word_count`).

<a name="method-words"></a>
#### `words(string $value, int $words = 100, string $end = '...'): string`

Limite une chaîne à `$words` mots :

```php
Text::words('Un deux trois quatre cinq', 3, ' >>>'); // 'Un deux trois >>>'
```

<a name="method-wordwrap"></a>
#### `wordWrap(string $string, int $characters = 75, string $break = "\n", bool $cutLongWords = false): string`

Enveloppe une chaîne à `$characters` caractères par ligne (`wordwrap`).

<a name="method-wrap"></a>
#### `wrap(string $value, string $before, ?string $after = null): string`

Entoure `$value` avec `$before` et `$after` (ou `$before` si `$after` est `null`) :

```php
Text::wrap('BlitzPHP', '"');         // '"BlitzPHP"'
Text::wrap('BlitzPHP', '[', ']');    // '[BlitzPHP]'
```

<a name="api-fluide-stringable"></a>
## API fluide `Stringable` (`Text::of()`)

`BlitzPHP\Utilities\String\Stringable` encapsule une chaîne et permet d'enchaîner toutes les transformations de manière immuable (chaque transformation retourne une nouvelle instance `Stringable`).

Elle implémente `JsonSerializable`, `ArrayAccess` (accès par index comme `$str[0]`), `\Stringable` (`__toString()`), et utilise les traits `Conditionable` (`when()`, `unless()`), `Macroable` et `Tappable` (`tap()`).

De plus, l'accès dynamique en propriété (`$str->upper`) exécute automatiquement la méthode correspondante et retourne directement la chaîne résultante si celle-ci est une instance `Stringable`.

<a name="methodes-de-stringable"></a>
### Méthodes de `Stringable`

En plus des méthodes équivalentes à `Text` (`after`, `afterLast`, `apa`, `ascii`, `before`, `beforeLast`, `between`, `betweenFirst`, `camel`, `charAt`, `chopEnd`, `chopStart`, `contains`, `containsAll`, `convertCase`, `deduplicate`, `doesntContain`, `doesntEndWith`, `doesntStartWith`, `endsWith`, `excerpt`, `finish`, `fromBase64`, `headline`, `inlineMarkdown`, `is`, `isAscii`, `isJson`, `isMatch`, `isUlid`, `isUrl`, `isUuid`, `kebab`, `lcfirst`, `length`, `limit`, `lower`, `ltrim`, `markdown`, `mask`, `match`, `matchAll`, `numbers`, `padBoth`, `padLeft`, `padRight`, `parseCallback`, `pascal`, `plural`, `pluralPascal`, `pluralStudly`, `position`, `remove`, `repeat`, `replace`, `replaceArray`, `replaceEnd`, `replaceFirst`, `replaceLast`, `replaceMatches`, `replaceStart`, `reverse`, `rtrim`, `singular`, `slug`, `snake`, `squish`, `start`, `startsWith`, `studly`, `substr`, `substrCount`, `substrReplace`, `swap`, `take`, `title`, `toBase64`, `transliterate`, `trim`, `ucfirst`, `ucsplit`, `ucwords`, `unwrap`, `upper`, `wordCount`, `words`, `wordWrap`, `wrap`), `Stringable` propose les méthodes spécifiques suivantes :

<div class="collection-method-list" markdown="1">

[append](#str-append)
[basename](#str-basename)
[classBasename](#str-classbasename)
[compare](#str-compare)
[convertEncoding](#str-convertencoding)
[decrypt](#str-decrypt)
[dirname](#str-dirname)
[encrypt](#str-encrypt)
[equals](#str-equals)
[exactly](#str-exactly)
[explode](#str-explode)
[hash](#str-hash)
[isAlnum](#str-isalnum)
[isAlpha](#str-isalpha)
[isEmpty](#str-isempty)
[isNotEmpty](#str-isnotempty)
[isNumeric](#str-isnumeric)
[isPrintable](#str-isprintable)
[lastPosition](#str-lastposition)
[newLine](#str-newline)
[normalize](#str-normalize)
[pipe](#str-pipe)
[prepend](#str-prepend)
[scan](#str-scan)
[split](#str-split)
[stripTags](#str-striptags)
[test](#str-test)
[toBoolean](#str-toboolean)
[toDate](#str-todate)
[toFloat](#str-tofloat)
[toInteger](#str-tointeger)
[toString](#str-tostring)
[transform](#str-transform)
[value](#str-value)
[whenContains](#str-whencontains)
[whenContainsAll](#str-whencontainsall)
[whenDoesntEndWith](#str-whendoesntendwith)
[whenDoesntStartWith](#str-whendoesntstartwith)
[whenEmpty](#str-whenempty)
[whenEndsWith](#str-whenendswith)
[whenExactly](#str-whenexactly)
[whenIs](#str-whenis)
[whenIsAscii](#str-whenisascii)
[whenIsUlid](#str-whenisulid)
[whenIsUuid](#str-whenisuuid)
[whenNotEmpty](#str-whennotempty)
[whenNotExactly](#str-whennotexactly)
[whenStartsWith](#str-whenstartswith)
[whenTest](#str-whentest)

</div>

<a name="str-append"></a>
#### `append(string ...$values): static`

Ajoute une ou plusieurs chaînes à la fin de la chaîne courante.

<a name="str-newline"></a>
#### `newLine(int $count = 1): static`

Ajoute `$count` retours à la ligne (`PHP_EOL`) à la fin de la chaîne.

<a name="str-prepend"></a>
#### `prepend(string ...$values): static`

Ajoute une ou plusieurs chaînes au début de la chaîne courante.

<a name="str-basename"></a>
#### `basename(string $suffix = ''): static`

Retourne le composant final du chemin via `basename()`.

<a name="str-dirname"></a>
#### `dirname(int $levels = 1): static`

Retourne le répertoire parent du chemin via `dirname()`.

<a name="str-classbasename"></a>
#### `classBasename(): static`

Retourne le nom court de la classe (délègue à `Helpers::classBasename()`).

<a name="str-compare"></a>
#### `compare(string|Stringable $value, bool $caseSensitive = false): int`

Compare la chaîne courante avec `$value` (`-1`, `0`, `1`). Insensible à la casse par défaut.

<a name="str-equals"></a>
#### `equals(string|Stringable $value, bool $caseSensitive = false): bool`

Vérifie l'égalité avec `$value` (insensible à la casse par défaut).

<a name="str-exactly"></a>
#### `exactly(string|Stringable $value): bool`

Vérifie une correspondance exacte (`===`).

<a name="str-explode"></a>
#### `explode(string $delimiter, int $limit = PHP_INT_MAX): Collection`

Découpe la chaîne selon `$delimiter` et retourne une `Collection`.

<a name="str-split"></a>
#### `split(int|string $pattern, int $limit = -1, int $flags = 0): Collection`

Divise la chaîne selon une expression régulière (ou une chaîne littérale) ou en morceaux de longueur fixe si `$pattern` est un entier, et retourne une `Collection`.

<a name="str-scan"></a>
#### `scan(string $format): Collection`

Analyse la chaîne selon un format `sscanf()` et retourne une `Collection` des valeurs extraites.

<a name="str-striptags"></a>
#### `stripTags(?string $allowedTags = null): static`

Supprime les balises HTML et PHP via `strip_tags()`.

<a name="str-test"></a>
#### `test(string $pattern): bool`

Alias fluide de `isMatch($pattern)` : teste une expression régulière sur la chaîne.

<a name="str-lastposition"></a>
#### `lastPosition(string $needle, int $offset = 0, bool $caseSensitive = true): false|int`

Retourne la position de la dernière occurrence de `$needle`.

<a name="str-isempty"></a>
#### `isEmpty(): bool`

Retourne `true` si la chaîne est vide (`''`).

<a name="str-isnotempty"></a>
#### `isNotEmpty(): bool`

Retourne `true` si la chaîne n'est pas vide.

<a name="str-isalpha"></a>
#### `isAlpha(): bool`

Vérifie si la chaîne ne contient que des lettres (`ctype_alpha`).

<a name="str-isnumeric"></a>
#### `isNumeric(): bool`

Vérifie si la chaîne ne contient que des chiffres (`ctype_digit`).

<a name="str-isalnum"></a>
#### `isAlnum(): bool`

Vérifie si la chaîne est purement alphanumérique (`ctype_alnum`).

<a name="str-isprintable"></a>
#### `isPrintable(): bool`

Vérifie si tous les caractères sont imprimables (`ctype_print`).

<a name="str-hash"></a>
#### `hash(string $algorithm): static`

Calcule le condensat de la chaîne via `hash($algorithm, $this->value)` (`sha256`, `md5`, etc.).

<a name="str-encrypt"></a>
#### `encrypt(bool $serialize = false): static`

Chiffre la chaîne en utilisant le service `encrypter` de BlitzPHP.

<a name="str-decrypt"></a>
#### `decrypt(bool $serialize = false): static`

Déchiffre la chaîne en utilisant le service `encrypter` de BlitzPHP.

<a name="str-convertencoding"></a>
#### `convertEncoding(string $toEncoding, string $fromEncoding = 'UTF-8'): static`

Convertit l'encodage de la chaîne via `mb_convert_encoding()`.

<a name="str-normalize"></a>
#### `normalize(int $form = Normalizer::FORM_C): static`

Normalise la chaîne Unicode à l'aide de la classe PHP `Normalizer`.

<a name="str-pipe"></a>
#### `pipe(callable $callback): static`

Passe l'instance `Stringable` courante à `$callback` et enveloppe le résultat dans une nouvelle instance `Stringable`.

<a name="str-transform"></a>
#### `transform(callable $callback): mixed`

Passe l'instance `Stringable` courante à `$callback` et retourne directement la valeur brute renvoyée par `$callback`.

<a name="str-tostring"></a>
#### `toString(): string`

Retourne la chaîne PHP brute sous-jacente.

<a name="str-value"></a>
#### `value(): string`

Alias de `toString()`.

<a name="str-tointeger"></a>
#### `toInteger(int $base = 10): int`

Convertit la chaîne en entier via `intval()`.

<a name="str-tofloat"></a>
#### `toFloat(): float`

Convertit la chaîne en flottant (`(float)`).

<a name="str-toboolean"></a>
#### `toBoolean(): bool`

Convertit la chaîne en booléen via `filter_var(..., FILTER_VALIDATE_BOOLEAN)` (`true` pour `'1'`, `'true'`, `'on'`, `'yes'`).

<a name="str-todate"></a>
#### `toDate(?string $format = null, ?string $tz = null): Date`

Convertit la chaîne en instance `BlitzPHP\Utilities\DateTime\Date` (voir [Date](/docs/{version}/date)).

<a name="methodes-conditionnelles"></a>
### Méthodes conditionnelles (`when*`)

`Stringable` fournit de nombreuses méthodes conditionnelles qui exécutent `$callback` (ou `$default` si la condition est fausse) et retournent une instance `Stringable` :

<a name="str-whencontains"></a>
<a name="str-whencontainsall"></a>
<a name="str-whenempty"></a>
<a name="str-whennotempty"></a>
<a name="str-whenendswith"></a>
<a name="str-whendoesntendwith"></a>
<a name="str-whenexactly"></a>
<a name="str-whennotexactly"></a>
<a name="str-whenis"></a>
<a name="str-whenisascii"></a>
<a name="str-whenisuuid"></a>
<a name="str-whenisulid"></a>
<a name="str-whenstartswith"></a>
<a name="str-whendoesntstartwith"></a>
<a name="str-whentest"></a>

- `whenContains(iterable|string $needles, callable $callback, ?callable $default = null): static`
- `whenContainsAll(array $needles, callable $callback, ?callable $default = null): static`
- `whenEmpty(callable $callback, ?callable $default = null): static`
- `whenNotEmpty(callable $callback, ?callable $default = null): static`
- `whenEndsWith(iterable|string $needles, callable $callback, ?callable $default = null): static`
- `whenDoesntEndWith(iterable|string $needles, callable $callback, ?callable $default = null): static`
- `whenExactly(string $value, callable $callback, ?callable $default = null): static`
- `whenNotExactly(string $value, callable $callback, ?callable $default = null): static`
- `whenIs(iterable|string $pattern, callable $callback, ?callable $default = null): static`
- `whenIsAscii(callable $callback, ?callable $default = null): static`
- `whenIsUuid(callable $callback, ?callable $default = null): static`
- `whenIsUlid(callable $callback, ?callable $default = null): static`
- `whenStartsWith(iterable|string $needles, callable $callback, ?callable $default = null): static`
- `whenDoesntStartWith(iterable|string $needles, callable $callback, ?callable $default = null): static`
- `whenTest(string $pattern, callable $callback, ?callable $default = null): static`

```php
$result = Text::of('admin_user')
    ->whenStartsWith('admin_', fn ($str) => $str->after('admin_')->upper())
    ->whenNotEmpty(fn ($str) => $str->prepend('Role: '))
    ->toString(); // 'Role: USER'
```
