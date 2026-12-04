---
title: Helpers BlitzPHP
---

<a name="introduction"></a>
## Introduction

En complément des [fonctions globales](/docs/{version}/fonctions) chargées en permanence, BlitzPHP fournit 9 modules de **helpers** spécialisés dans `vendor/blitz-php/framework/src/Helpers/` : `assets`, `date`, `filesystem`, `inflector`, `kint`, `number`, `path`, `scl` et `url`.

Pour comprendre le fonctionnement général des helpers (création de vos propres helpers, surcharge et chargement depuis des namespaces personnalisés), consultez le chapitre [Helpers](/docs/{version}/helpers).

<a name="charger-les-helpers"></a>
## Charger les helpers

Contrairement aux fonctions globales de `common.php`, les modules de helpers doivent être chargés avant d'appeler leurs fonctions (à l'exception de `kint`, chargé automatiquement au démarrage, et de `path`, préconfiguré dans `app/Config/autoload.php`).

<a name="avec-la-fonction-helper"></a>
### Avec la fonction `helper()`

Vous pouvez charger un ou plusieurs helpers à la volée n'importe où dans votre application (contrôleur, vue, service, route) :

```php
// Charger un seul helper
helper('url');

// Charger plusieurs helpers simultanément
helper(['assets', 'date', 'number']);
```

<a name="via-la-propriete-helpers-des-controleurs"></a>
### Via la propriété `$helpers` des contrôleurs

Dans tout contrôleur héritant de `BlitzPHP\Controllers\BaseController` (ou `AppController`), déclarez la propriété protégée `$helpers`. `BaseController::initialize()` se charge automatiquement de charger ces modules avant l'exécution des méthodes du contrôleur :

```php
<?php

namespace App\Controllers;

class ArticleController extends AppController
{
    /**
     * Helpers chargés automatiquement pour ce contrôleur.
     */
    protected array $helpers = ['url', 'assets', 'date'];

    public function index()
    {
        return view('articles/index');
    }
}
```

<a name="chargement-automatique-global"></a>
### Chargement automatique global

Pour rendre un ou plusieurs helpers disponibles dans toute l'application sans avoir à les charger manuellement, ajoutez leurs noms dans le tableau `'helpers'` de `app/Config/autoload.php` :

```php
// app/Config/autoload.php
return [
    // ...
    'helpers' => [
        'path',
        'url',
        'assets',
    ],
];
```

<a name="index-des-modules-et-fonctions"></a>
## Index des modules et fonctions

<div class="collection-method-list" markdown="1">

[Module Assets (`assets`)](#module-assets)
[css_url](#fn-css-url)
[docs_url](#fn-docs-url)
[img](#fn-img)
[img_url](#fn-img-url)
[js_url](#fn-js-url)
[less_styles](#fn-less-styles)
[less_url](#fn-less-url)
[lib_css_url](#fn-lib-css-url)
[lib_js_url](#fn-lib-js-url)
[lib_scripts](#fn-lib-scripts)
[lib_styles](#fn-lib-styles)
[mix](#fn-mix)
[scripts](#fn-scripts)
[styles](#fn-styles)
[videos_url](#fn-videos-url)
[Module Date (`date`)](#module-date)
[now](#fn-now)
[timezone_select](#fn-timezone-select)
[Module Filesystem (`filesystem`)](#module-filesystem)
[delete_files](#fn-delete-files)
[directory_map](#fn-directory-map)
[directory_mirror](#fn-directory-mirror)
[get_dir_file_info](#fn-get-dir-file-info)
[get_file_info](#fn-get-file-info)
[get_filenames](#fn-get-filenames)
[octal_permissions](#fn-octal-permissions)
[same_file](#fn-same-file)
[set_realpath](#fn-set-realpath)
[symbolic_permissions](#fn-symbolic-permissions)
[write_file](#fn-write-file)
[Module Inflector (`inflector`)](#module-inflector)
[camelize](#fn-camelize)
[classify](#fn-classify)
[counted](#fn-counted)
[dasherize](#fn-dasherize)
[delimit](#fn-delimit)
[humanize](#fn-humanize)
[is_pluralizable](#fn-is-pluralizable)
[ordinal](#fn-ordinal)
[ordinalize](#fn-ordinalize)
[pascalize](#fn-pascalize)
[plural](#fn-plural)
[pluralize](#fn-pluralize)
[singular](#fn-singular)
[singularize](#fn-singularize)
[tableize](#fn-tableize)
[underscore](#fn-underscore)
[variable](#fn-variable)
[Module Kint (`kint`)](#module-kint)
[d](#fn-d)
[dd](#fn-dd)
[dump](#fn-dump)
[trace](#fn-trace)
[Module Number (`number`)](#module-number)
[format_number](#fn-format-number)
[number_to_amount](#fn-number-to-amount)
[number_to_currency](#fn-number-to-currency)
[number_to_roman](#fn-number-to-roman)
[number_to_size](#fn-number-to-size)
[Module Path (`path`)](#module-path)
[Module SCL (`scl`)](#module-scl)
[scl_byte2size](#fn-scl-byte2size)
[scl_cleaner](#fn-scl-cleaner)
[scl_crypt](#fn-scl-crypt)
[scl_cypher](#fn-scl-cypher)
[scl_date](#fn-scl-date)
[scl_debug](#fn-scl-debug)
[scl_generateKeys](#fn-scl-generatekeys)
[scl_getTags](#fn-scl-gettags)
[scl_hash](#fn-scl-hash)
[scl_include](#fn-scl-include)
[scl_int2letter](#fn-scl-int2letter)
[scl_minimizeImg](#fn-scl-minimizeimg)
[scl_moveDuplicateChar](#fn-scl-moveduplicatechar)
[scl_moveSpecialChar](#fn-scl-movespecialchar)
[scl_shortenStr](#fn-scl-shortenstr)
[scl_splitInt](#fn-scl-splitint)
[scl_translate_date](#fn-scl-translate-date)
[scl_truncate](#fn-scl-truncate)
[scl_upLoad](#fn-scl-upload)
[Module URL (`url`)](#module-url)
[action](#fn-action)
[anchor](#fn-anchor)
[anchor_popup](#fn-anchor-popup)
[auto_link](#fn-auto-link)
[base_url](#fn-base-url)
[clean_url](#fn-clean-url)
[current_url](#fn-current-url)
[index_page](#fn-index-page)
[is_absolute_link](#fn-is-absolute-link)
[link_active](#fn-link-active)
[mailto](#fn-mailto)
[mb_url_title](#fn-mb-url-title)
[parse_subdomain](#fn-parse-subdomain)
[prep_url](#fn-prep-url)
[previous_url](#fn-previous-url)
[route](#fn-route)
[safe_mailto](#fn-safe-mailto)
[site_url](#fn-site-url)
[uri_string](#fn-uri-string)
[url](#fn-url)
[url_is](#fn-url-is)
[url_title](#fn-url-title)
[url_to](#fn-url-to)

</div>

<a name="module-assets"></a>
## Module Assets (`assets`)

Chargement : `helper('assets');` (nécessite que le helper `url` soit également disponible pour les fonctions utilisant `site_url()`).

Ce module simplifie la génération d'URLs et de balises HTML pour vos ressources statiques situées dans `public/` (`css/`, `js/`, `less/`, `lib/`, `vendor/`, `plugins/`, `img/`, `docs/`, `videos/`) avec gestion automatique du cache-busting (`?v=<filemtime>`).

<a name="fn-css-url"></a>
#### `css_url(string $name): string`

Retourne l'URL d'une feuille de style CSS (depuis `public/css/` si le fichier est local, avec `?v=<timestamp>` s'il existe). L'extension `.css` est ajoutée automatiquement si omise.

```php
echo css_url('app'); // https://monsite.test/css/app.css?v=1700000000
```

<a name="fn-js-url"></a>
#### `js_url(string $name): string`

Retourne l'URL d'un script JavaScript (depuis `public/js/` si local, avec `?v=<timestamp>`). L'extension `.js` est ajoutée automatiquement si omise.

```php
echo js_url('main'); // https://monsite.test/js/main.js?v=1700000000
```

<a name="fn-lib-css-url"></a>
#### `lib_css_url(string $name): string`

Retourne l'URL d'une feuille de style CSS de bibliothèque tierce en cherchant successivement dans `public/lib/`, `public/vendor/` et `public/plugins/`.

```php
echo lib_css_url('bootstrap/css/bootstrap.min');
```

<a name="fn-lib-js-url"></a>
#### `lib_js_url(string $name): string`

Retourne l'URL d'un script JS de bibliothèque tierce en cherchant successivement dans `public/lib/`, `public/vendor/` et `public/plugins/`.

```php
echo lib_js_url('bootstrap/js/bootstrap.bundle.min');
```

<a name="fn-styles"></a>
#### `styles(array|string $name, bool $print = true): ?string`

Génère (et affiche directement si `$print` vaut `true`) les balises `<link rel="preload">` et `<link rel="stylesheet">` pour une ou plusieurs feuilles de style CSS dans `public/css/` ou externes. Si un fichier local n'existe pas, un commentaire HTML est produit.

```php
styles(['reset', 'app']);
$html = styles('print', false);
```

<a name="fn-scripts"></a>
#### `scripts(array|string $name, bool $print = true): ?string`

Génère (et affiche si `$print` vaut `true`) les balises `<script type="text/javascript">` pour un ou plusieurs fichiers JS dans `public/js/` ou externes.

```php
scripts(['vendors', 'app']);
```

<a name="fn-lib-styles"></a>
#### `lib_styles(array|string $name, bool $print = true): ?string`

Identique à `styles()`, mais cible les bibliothèques situées dans `public/lib/` (via `lib_css_url()`).

```php
lib_styles('fontawesome/css/all.min');
```

<a name="fn-lib-scripts"></a>
#### `lib_scripts(array|string $name, bool $print = true): ?string`

Identique à `scripts()`, mais cible les bibliothèques situées dans `public/lib/` (via `lib_js_url()`).

```php
lib_scripts(['jquery/jquery.min', 'chartjs/chart.umd']);
```

<a name="fn-less-url"></a>
#### `less_url(string $name): string`

Retourne l'URL d'un fichier LESS situé dans `public/less/` (avec extension `.less` ajoutée automatiquement et paramètre `?v=<timestamp>`).

```php
echo less_url('theme');
```

<a name="fn-less-styles"></a>
#### `less_styles(array|string $name, bool $print = true): ?string`

Génère les balises `<link rel="stylesheet" type="text/less">` pour une ou plusieurs feuilles LESS.

```php
less_styles('theme');
```

<a name="fn-img-url"></a>
#### `img_url(?string $name, bool $add_version = true): string`

Retourne l'URL d'une image dans `public/img/` (avec `?v=<timestamp>` si `$add_version` vaut `true` et le fichier existe). Retourne `''` si `$name` est vide ou `null`.

```php
echo img_url('logo.png');
```

<a name="fn-img"></a>
#### `img(string $name, string $alt = '', array $options = []): ?string`

Génère une balise `<img src="..." alt="..." />` à partir de `img_url($name)`. Affiche directement le HTML sauf si `$options['print'] === false`. Les autres clés de `$options` sont ajoutées en attributs HTML.

```php
img('avatar.jpg', 'Photo de profil', ['class' => 'rounded', 'width' => 64]);
$tag = img('banner.png', 'Bannière', ['print' => false]);
```

<a name="fn-docs-url"></a>
#### `docs_url(?string $name, bool $add_version = true): string`

Retourne l'URL d'un document situé dans `public/docs/`.

```php
echo docs_url('brochure.pdf');
```

<a name="fn-videos-url"></a>
#### `videos_url(?string $name, bool $add_version = true): string`

Retourne l'URL d'une vidéo située dans `public/videos/`.

```php
echo videos_url('presentation.mp4');
```

<a name="fn-mix"></a>
#### `mix(string $path, string $manifestDirectory = ''): string`

Résout le chemin versionné d'un asset compilé via Laravel Mix (`mix-manifest.json` dans `public/`, ou serveur HMR si un fichier `hot` est présent, en utilisant la configuration `app/Config/mix.php`).

```php
<link rel="stylesheet" href="<?= mix('css/app.css') ?>">
<script src="<?= mix('js/app.js') ?>"></script>
```

<a name="module-date"></a>
## Module Date (`date`)

Chargement : `helper('date');`

Ce module complète la classe utilitaire [`BlitzPHP\Utilities\Date`](/docs/{version}/date).

<a name="fn-now"></a>
#### `now(?string $timezone = null, bool $returnObject = true): Date|int`

Retourne l'instant présent dans le fuseau horaire indiqué (ou `config('app.timezone')` par défaut). Retourne une instance de `BlitzPHP\Utilities\Date` si `$returnObject` vaut `true`, ou un timestamp UNIX (`int`) si `$returnObject` vaut `false`.

```php
$maintenant = now(); // Instance de Date
$timestamp  = now('Africa/Douala', false);
```

<a name="fn-timezone-select"></a>
#### `timezone_select(string $class = '', string $default = '', int $what = DateTimeZone::ALL, ?string $country = null): string`

Génère un élément HTML `<select name='timezone'>` listant les fuseaux horaires PHP correspondant aux critères (`$what` et code pays ISO `$country`), avec la valeur `$default` présélectionnée.

```php
echo timezone_select('form-select', 'Europe/Paris');
```

<a name="module-filesystem"></a>
## Module Filesystem (`filesystem`)

Chargement : `helper('filesystem');`

<a name="fn-directory-map"></a>
#### `directory_map(string $sourceDir, int $directoryDepth = 0, bool $hidden = false): array`

Lit récursivement un répertoire et retourne une arborescence sous forme de tableau associatif (`$directoryDepth = 0` pour une récursivité complète, `1` pour le premier niveau uniquement). Inclut les fichiers cachés si `$hidden` vaut `true`.

```php
$arbo = directory_map(APP_PATH . 'Views', 2);
```

<a name="fn-directory-mirror"></a>
#### `directory_mirror(string $originDir, string $targetDir, bool $overwrite = true): bool`

Copie récursivement tout le contenu d'un répertoire source vers un répertoire cible via `service('fs')->copyDirectory()`.

```php
directory_mirror(STORAGE_PATH . 'exports', PUBLIC_PATH . 'exports');
```

<a name="fn-write-file"></a>
#### `write_file(string $path, string $data, string $mode = 'wb'): bool`

Écrit des données dans le fichier `$path` avec verrouillage exclusif (`LOCK_EX`), en créant le fichier s'il n'existe pas.

```php
write_file(STORAGE_PATH . 'app/rapport.txt', "Rapport généré\n");
```

<a name="fn-delete-files"></a>
#### `delete_files(string $path, bool $delDir = false, bool $htdocs = false, bool $hidden = false): bool`

Supprime tous les fichiers contenus dans `$path`. Si `$delDir` vaut `true`, supprime aussi les sous-dossiers. Si `$htdocs` vaut `true`, préserve `.htaccess`, `index.html`, `index.htm`, `index.php` et `web.config`.

```php
delete_files(VIEW_CACHE_PATH, true);
```

<a name="fn-get-filenames"></a>
#### `get_filenames(string $sourceDir, ?bool $includePath = false, bool $hidden = false, bool $includeDir = true): array`

Retourne un tableau trié des fichiers (et dossiers si `$includeDir` vaut `true`) présents dans `$sourceDir`. `$includePath` contrôle le format : `false` (nom seul), `null` (chemin relatif) ou `true` (chemin absolu).

```php
$fichiers = get_filenames(APP_PATH . 'Controllers', false, false, false);
```

<a name="fn-get-dir-file-info"></a>
#### `get_dir_file_info(string $sourceDir, bool $topLevelOnly = true, bool $recursion = false): array`

Retourne un tableau contenant les métadonnées (`name`, `server_path`, `size`, `date`, `relative_path`) des fichiers d'un répertoire (récursif si `$topLevelOnly` vaut `false`).

```php
$infos = get_dir_file_info(LOG_PATH);
```

<a name="fn-get-file-info"></a>
#### `get_file_info(string $file, array|string $returnedValues = ['name', 'server_path', 'size', 'date']): ?array`

Retourne les informations demandées pour un fichier existant (ou `null` s'il n'existe pas). Valeurs possibles dans `$returnedValues` : `'name'`, `'server_path'`, `'size'`, `'date'`, `'readable'`, `'writable'`, `'executable'`, `'fileperms'`.

```php
$info = get_file_info(STORAGE_PATH . 'logs/app.log', ['name', 'size', 'writable']);
```

<a name="fn-symbolic-permissions"></a>
#### `symbolic_permissions(int $perms): string`

Convertit une valeur numérique issue de `fileperms()` en notation symbolique POSIX (ex. `'-rw-r--r--'`, `'drwxr-xr-x'`).

```php
echo symbolic_permissions(fileperms(APP_PATH));
```

<a name="fn-octal-permissions"></a>
#### `octal_permissions(int $perms): string`

Convertit une valeur numérique issue de `fileperms()` en notation octale à trois chiffres (ex. `'644'`, `'755'`).

```php
echo octal_permissions(fileperms(APP_PATH . 'Config/app.php'));
```

<a name="fn-same-file"></a>
#### `same_file(string $file1, string $file2): bool`

Vérifie si deux fichiers existent tous les deux et possèdent exactement le même hash MD5.

```php
if (same_file($fichierA, $fichierB)) {
    // Contenu identique
}
```

<a name="fn-set-realpath"></a>
#### `set_realpath(string $path, bool $checkExistence = false): string`

Résout le chemin réel sur le serveur local (en refusant les URL et adresses IP pour éviter les inclusions distantes) et ajoute un séparateur final s'il s'agit d'un répertoire. Lève `InvalidArgumentException` si le chemin est une URL/IP ou inexistant lorsque `$checkExistence` vaut `true`.

```php
$chemin = set_realpath(APP_PATH . '../storage', true);
```

<a name="module-inflector"></a>
## Module Inflector (`inflector`)

Chargement : `helper('inflector');`

Ce module expose des fonctions procédurales s'appuyant principalement sur [`BlitzPHP\Utilities\String\Inflector`](/docs/{version}/inflector) pour la transformation de mots (anglais) et de conventions de nommage.

<a name="fn-camelize"></a>
#### `camelize(string $str): string`

Convertit des mots séparés par des espaces ou underscores en `camelCase` / `StudlyCaps`.

```php
echo camelize('user_profile_page'); // 'userProfilePage' ou selon Inflector::camelize
```

<a name="fn-classify"></a>
#### `classify(string $tableName): string`

Retourne le nom de classe modèle singulier en PascalCase correspondant à un nom de table (ex. `'blog_posts'` → `'BlogPost'`).

```php
echo classify('people'); // 'Person'
```

<a name="fn-dasherize"></a>
#### `dasherize(string $string): string`

Convertit une chaîne `CamelCase` ou avec underscores en format séparé par des tirets (`-`).

```php
echo dasherize('UserProfile');
```

<a name="fn-delimit"></a>
#### `delimit(string $string, string $delimiter = '_'): string`

Convertit une chaîne en minuscules séparées par `$delimiter` (`'_'` par défaut).

```php
echo delimit('UserProfile', '-'); // 'user-profile'
```

<a name="fn-humanize"></a>
#### `humanize(string $str, string $separator = '_'): string`

Remplace les séparateurs par des espaces et met en majuscule la première lettre des mots pour un affichage lisible.

```php
echo humanize('first_name'); // 'First Name'
```

<a name="fn-plural"></a>
#### `plural(string $string): string`

Met un mot anglais singulier au pluriel (si `is_pluralizable()` retourne `true`).

```php
echo plural('child'); // 'children'
echo plural('dog');   // 'dogs'
```

<a name="fn-pluralize"></a>
#### `pluralize(string $word): string`

Met un mot au pluriel via `Inflector::pluralize()`.

```php
echo pluralize('category'); // 'categories'
```

<a name="fn-singular"></a>
#### `singular(string $string): string`

Met un mot anglais pluriel au singulier.

```php
echo singular('children'); // 'child'
echo singular('dogs');     // 'dog'
```

<a name="fn-singularize"></a>
#### `singularize(string $word): string`

Met un mot au singulier via `Inflector::singularize()`.

```php
echo singularize('categories'); // 'category'
```

<a name="fn-tableize"></a>
#### `tableize(string $className): string`

Retourne le nom de table de base de données correspondant à un nom de classe modèle (ex. `'Person'` → `'people'`).

```php
echo tableize('BlogPost'); // 'blog_posts'
```

<a name="fn-underscore"></a>
#### `underscore(string $str): string`

Convertit des mots séparés par des espaces ou en casse mixte vers le format `snake_case`.

```php
echo underscore('UserProfile'); // 'user_profile'
```

<a name="fn-variable"></a>
#### `variable(string $string): string`

Convertit une chaîne séparée par des underscores en nom de variable `camelCase`.

```php
echo variable('user_first_name'); // 'userFirstName'
```

<a name="fn-counted"></a>
#### `counted(int $count, string $string): string`

Préfixe un mot avec le compteur `$count` et l'accorde automatiquement au singulier (`1`) ou au pluriel.

```php
echo counted(0, 'cat'); // '0 cats'
echo counted(1, 'cat'); // '1 cat'
echo counted(3, 'cat'); // '3 cats'
```

<a name="fn-pascalize"></a>
#### `pascalize(string $string): string`

Convertit une chaîne en `PascalCase` via `Text::convertTo($string, 'pascalcase')`.

```php
echo pascalize('user_first_name'); // 'UserFirstName'
```

<a name="fn-is-pluralizable"></a>
#### `is_pluralizable(string $word): bool`

Indique si un mot anglais possède une forme plurielle distincte (retourne `false` pour les mots invariables tels que `'data'`, `'information'`, `'fish'`, `'sheep'`, `'news'`, etc.).

```php
is_pluralizable('information'); // false
is_pluralizable('article');     // true
```

<a name="fn-ordinal"></a>
#### `ordinal(int $integer): string`

Retourne le suffixe ordinal anglais correspondant à un entier (`'st'`, `'nd'`, `'rd'`, `'th'`).

```php
echo ordinal(1);  // 'st'
echo ordinal(2);  // 'nd'
echo ordinal(11); // 'th'
```

<a name="fn-ordinalize"></a>
#### `ordinalize(int $integer): string`

Retourne l'entier suivi de son suffixe ordinal anglais.

```php
echo ordinalize(1);  // '1st'
echo ordinalize(23); // '23rd'
```

<a name="module-kint"></a>
## Module Kint (`kint`)

Ce helper est **automatiquement chargé par BlitzPHP** lors de l'initialisation de Kint (`Boot::initializeKint()`), et configuré via `app/Config/kint.php`.

<a name="fn-dd"></a>
#### `dd(mixed ...$vars): void`

Affiche un rapport de débogage interactif Kint pour une ou plusieurs variables (`dump and die`) puis interrompt immédiatement l'exécution du script.

```php
dd($request->all(), $user);
```

<a name="fn-dump"></a>
#### `dump(mixed ...$vars): void`

Affiche un rapport de débogage Kint sans interrompre l'exécution du script.

```php
dump($config, $routes);
```

<a name="fn-d"></a>
#### `d(mixed ...$vars): int`

Fonction principale de Kint pour inspecter des variables. Si la classe `Kint\Kint` n'est pas chargée (par exemple en production selon votre configuration), le helper fournit un repli silencieux retournant `0` pour éviter toute erreur fatale.

```php
d($article);
```

<a name="fn-trace"></a>
#### `trace(): int|string`

Affiche la pile d'appels (backtrace) complète au point d'exécution courant via `Kint::trace()` (ou `0` si Kint n'est pas chargé).

```php
trace();
```

<a name="module-number"></a>
## Module Number (`number`)

Chargement : `helper('number');`

Ce module s'appuie sur l'extension PHP `intl` (`NumberFormatter`) et le système de traduction (`Number.*`) pour formater les nombres selon la locale.

<a name="fn-number-to-size"></a>
#### `number_to_size(mixed $num, int $precision = 1, ?string $locale = null): bool|string`

Formate un nombre d'octets en taille lisible (octets, Ko, Mo, Go, To) selon la précision et la locale.

```php
echo number_to_size(4567890, 2, 'fr'); // "4,36 Mo"
```

<a name="fn-number-to-amount"></a>
#### `number_to_amount(mixed $num, int $precision = 0, ?string $locale = null): bool|string`

Convertit un grand nombre (milliers, millions, milliards, billions, quadrillions) en forme abrégée lisible.

```php
echo number_to_amount(1234500, 1, 'fr');
```

<a name="fn-number-to-currency"></a>
#### `number_to_currency(float $num, string $currency, ?string $locale = null, int $fraction = 0): string`

Formate un montant monétaire selon le code devise ISO 4217 (`EUR`, `USD`, `XAF`, etc.), la locale et le nombre de décimales `$fraction`.

```php
echo number_to_currency(1499.95, 'EUR', 'fr_FR', 2); // "1 499,95 €"
```

<a name="fn-format-number"></a>
#### `format_number(float $num, int $precision = 1, ?string $locale = null, array $options = []): string`

Méthode générique de formatage numérique sensible à la locale (`NumberFormatter`). Accepte des options comme `'type'`, `'before'`, `'after'`, `'currency'`, `'fraction'`.

```php
echo format_number(12345.678, 2, 'fr_FR', ['after' => ' %']);
```

<a name="fn-number-to-roman"></a>
#### `number_to_roman(string $num): ?string`

Convertit un entier compris entre `1` et `3999` en chiffres romains (retourne `null` hors de cet intervalle).

```php
echo number_to_roman('2025'); // "MMXXV"
```

<a name="module-path"></a>
## Module Path (`path`)

Chargement : `helper('path');` (préchargé par défaut dans `app/Config/autoload.php`).

Le module `path` fournit trois familles de fonctions : résolution de chemins absolus (`*_path`), vérification d'existence (`*_exist`) et inclusion sécurisée (`include_*`).

<a name="fonctions-de-resolution-de-chemins"></a>
### Fonctions de résolution de chemins (`*_path`)

Toutes ces fonctions prennent un argument optionnel `string $name = ''` et retournent le chemin absolu normalisé avec le séparateur système (`DS`).

<div class="overflow-auto">

| Signature | Répertoire ciblé | Remarques |
| :--- | :--- | :--- |
| `css_path(string $name = ''): string` | `WEBROOT . 'css'` | Ajoute `.css` automatiquement si sans extension. |
| `js_path(string $name = ''): string` | `WEBROOT . 'js'` | Ajoute `.js` automatiquement si sans extension. |
| `lib_path(string $name = ''): string` | `WEBROOT . 'lib'` | Fichier dans `public/lib/`. |
| `less_path(string $name = ''): string` | `WEBROOT . 'less'` | Ajoute `.less` automatiquement si sans extension. |
| `img_path(string $name = ''): string` | `WEBROOT . 'img'` | Fichier dans `public/img/`. |
| `docs_path(string $name = ''): string` | `WEBROOT . 'docs'` | Fichier dans `public/docs/`. |
| `video_path(string $name = ''): string` | `WEBROOT . 'videos'` | Fichier dans `public/videos/`. |
| `public_path(string $name = ''): string` | `WEBROOT` | Dossier `public/`. |
| `root_path(string $name = ''): string` | `ROOTPATH` | Racine du projet. |
| `base_path(string $name = ''): string` | `BASEPATH` | Répertoire de base du projet. |
| `resource_path(string $name = ''): string` | `RESOURCE_PATH` | Dossier `resources/`. |
| `config_path(string $name = ''): string` | `CONFIG_PATH` | Ajoute `.php` automatiquement si sans extension. |
| `controller_path(string $name = '', bool $only = true): string` | `CONTROLLER_PATH` | Si `$only = true`, formate en `UcfirstController.php`. |
| `helper_path(string $name = '', bool $system = false): string` | `APP_PATH . 'helpers'` ou `SYST_PATH . 'helpers'` | Ajoute `.php` automatiquement si sans extension. |
| `middleware_path(string $name = '', bool $system = false, bool $only = true): string` | `APP_PATH . 'middlewares'` ou `SYST_PATH . 'middlewares'` | Si `$only = true`, formate en `UcfirstMiddleware.php`. |
| `lang_path(string $name = '', bool $system = false): string` | `RESOURCE_PATH . 'lang'` ou `SYST_PATH . 'constants/lang'` | Fichiers de langue. |
| `view_path(string $name = ''): string` | `VIEW_PATH` | Dossier `app/Views/`. |
| `layout_path(string $name = ''): string` | `LAYOUT_PATH` | Dossier `app/Views/layouts/`. |
| `partial_path(string $name = ''): string` | `VIEW_PATH . 'partials'` | Dossier `app/Views/partials/`. |
| `app_path(string $name = ''): string` | `APP_PATH` | Dossier `app/`. |
| `cache_path(string $name = ''): string` | `VIEW_CACHE_PATH` | Dossier de cache des vues. |
| `storage_path(string $name = ''): string` | `STORAGE_PATH` | Dossier `storage/`. |

</div>

```php
$cheminImage = img_path('avatars/user1.png');
$cheminCache = storage_path('framework/cache');
```

<a name="fonctions-de-verification-d-existence"></a>
### Fonctions de vérification d'existence (`*_exist`)

Chaque fonction de chemin dispose d'un équivalent retournant un booléen (`file_exists(...)`) :

<div class="overflow-auto">

| Signature | Chemin vérifié |
| :--- | :--- |
| `css_exist(string $name = ''): bool` | `css_path($name)` |
| `js_exist(string $name = ''): bool` | `js_path($name)` |
| `lib_exist(string $name = ''): bool` | `lib_path($name)` |
| `less_exist(string $name = ''): bool` | `less_path($name)` |
| `img_exist(string $name = ''): bool` | `img_path($name)` |
| `doc_exist(string $name = ''): bool` | `docs_path($name)` |
| `videos_exist(string $name = ''): bool` | `video_path($name)` |
| `public_exist(string $name = ''): bool` | `public_path($name)` |
| `config_exist(string $name = ''): bool` | `config_path($name)` |
| `controller_exist(string $name = '', bool $only = true): bool` | `controller_path($name, $only)` |
| `helper_exist(string $name = '', bool $system = false): bool` | `helper_path($name, $system)` |
| `middleware_exist(string $name = '', bool $system = false, bool $only = true): bool` | `middleware_path($name, $system, $only)` |
| `resource_exist(string $name = ''): bool` | `resource_path($name)` |
| `lang_exist(string $name = '', bool $system = false): bool` | `lang_path($name, $system)` |
| `view_exist(string $name = ''): bool` | `view_path($name)` (la fonction globale `view_exist()` de `common.php` prévaut lorsqu'elle est déjà chargée) |
| `layout_exist(string $name = ''): bool` | `layout_path($name)` |
| `partial_exist(string $name = ''): bool` | `partial_path($name)` |
| `app_exist(string $name = ''): bool` | `app_path($name)` |
| `cache_exist(string $name = ''): bool` | `cache_path($name)` |
| `storage_exist(string $name = ''): bool` | `storage_path($name)` |

</div>

```php
if (img_exist('banners/promo.jpg')) {
    echo img_url('banners/promo.jpg');
}
```

<a name="fonctions-d-inclusion"></a>
### Fonctions d'inclusion (`include_*`)

Ces fonctions incluent un fichier via `require_once` en extrayant éventuellement des variables `$data`, et lèvent une `Exception` si le fichier n'existe pas lorsque `$required` vaut `true`.

<div class="overflow-auto">

| Signature | Cible |
| :--- | :--- |
| `include_config(string $name, array $data = [], bool $required = true): void` | `config_path($name)` |
| `include_controller(string $name, array $data = [], bool $required = true, bool $only = true): void` | `controller_path($name, $only)` |
| `include_helper(string $name, array $data = [], bool $required = true): void` | `helper_path($name)` |
| `include_middleware(string $name, array $data = [], bool $required = true, bool $system = false, bool $only = true): void` | `middleware_path($name, $system, $only)` |
| `include_resource(string $name, array $data = [], bool $required = true): void` | `resource_path($name)` |
| `include_view(string $name, array $data = [], bool $required = true): void` | `view_path($name)` |
| `include_layout(string $name, array $data = [], bool $required = true): void` | `layout_path($name)` |
| `include_partial(string $name, array $data = [], bool $required = true): void` | `partial_path($name)` |

</div>

```php
include_partial('navbar.php', ['active' => 'home']);
```

<a name="module-scl"></a>
## Module SCL (`scl`)

Chargement : `helper('scl');`

Le module `scl` regroupe un ensemble de fonctions historiques utilitaires (téléversement, traitement d'images GD, chaînes, dates, chiffrement simple, débogage).

<a name="fn-scl-upload"></a>
#### `scl_upLoad(array $input, string $path = '', int $size = 2500000, string $type = '', string $output = ''): bool|array`

Gère le téléversement d'un fichier issu de `$_FILES['champ']` vers `$path`, en validant la taille maximale (`$size`) et les types autorisés (`image`, `audio`, `video`, `doc`, `web`, `db`, `zip`, ou `type/ext1,ext2`). Retourne `true` en cas de succès ou `[code, message]` en cas d'erreur.

```php
$res = scl_upLoad($_FILES['document'], STORAGE_PATH . 'uploads/', 2_000_000, 'doc/pdf,docx');
```

<a name="fn-scl-minimizeimg"></a>
#### `scl_minimizeImg(string $src, array|int $size = [], bool $relative = false): bool|array`

Redimensionne une image JPEG, PNG ou GIF sur place via GD aux dimensions fixes `$size` (`int` ou `[largeur, hauteur]`) ou en pourcentage si `$relative` vaut `true`. Retourne `true` ou `[code, message]`.

```php
scl_minimizeImg(img_path('photo.jpg'), [800, 600]);
```

<a name="fn-scl-generatekeys"></a>
#### `scl_generateKeys(int $nbr = 8, int $type = 0): string`

Génère une chaîne aléatoire de longueur `$nbr` (entre 3 et 64). `$type` contrôle l'alphabet : `1` (minuscules), `2` (majuscules), `3` (chiffres), `4` (lettres), `5` (chiffres + minuscules), `6` (chiffres + majuscules), autre valeur (alphanumérique complet).

```php
$code = scl_generateKeys(12, 6);
```

<a name="fn-scl-date"></a>
#### `scl_date(string $date, string $format = 'D, d M Y', bool $interval = true, string $fuseau = 'Europe/Paris'): string`

Formate une date ou retourne un intervalle relatif en anglais (`Now`, `Yesterday at ...`, `There is ...`, `In ...`) lorsque `$interval` vaut `true`.

```php
echo scl_date('2025-05-01 14:30:00', 'd/m/Y H:i', false);
```

<a name="fn-scl-translate-date"></a>
#### `scl_translate_date(string $date, string $lang = 'en'): string`

Traduit en français (`$lang = 'fr'`) les libellés de dates, mois, jours et intervalles générés par `scl_date()`.

```php
echo scl_translate_date(scl_date($createdAt), 'fr');
```

<a name="fn-scl-hash"></a>
#### `scl_hash(string $str, int $lenght = 128, mixed $key = ''): string`

Produit un hash combinant `sha256` et `sha512`, tronqué à `$lenght` caractères (borné entre `50` et `200`).

```php
$empreinte = scl_hash('donnee-a-empreinter', 64);
```

<a name="fn-scl-cypher"></a>
#### `scl_cypher(string $str, string $action = 'encrypt', int $repeat = 0): string`

Effectue un chiffrement/déchiffrement par substitution alphanumérique réversible (`'encrypt'` ou `'decrypt'`), répété `$repeat` fois.

> **Attention**  
> `scl_cypher()` et `scl_crypt()` sont des fonctions d'obfuscation légère : pour vos données sensibles, utilisez le service de [chiffrement](/docs/{version}/chiffrement) ou le [hashage](/docs/{version}/hashage) officiel du framework.

<a name="fn-scl-crypt"></a>
#### `scl_crypt(string $str, string $key, string $action = 'encrypt'): string`

Chiffre (encodé en Base64) ou déchiffre une chaîne à l'aide d'une clé `$key` (`'encrypt'` ou `'decrypt'`).

```php
$chiffre = scl_crypt('message secret', 'ma-cle', 'encrypt');
$clair   = scl_crypt($chiffre, 'ma-cle', 'decrypt');
```

<a name="fn-scl-truncate"></a>
#### `scl_truncate(string $str, int $size, bool $suspension = false): string`

Échappe la chaîne avec `htmlspecialchars()` et la tronque à `$size` caractères, en ajoutant `'...'` si `$suspension` vaut `true`.

```php
echo scl_truncate('Un texte très long à raccourcir', 15, true);
```

<a name="fn-scl-shortenstr"></a>
#### `scl_shortenStr(string $str, int $max, string $sep = '.', int $width = 3): string`

Raccourcit une chaîne trop longue par le milieu en conservant le début et la fin séparés par `$sep` répété `$width` fois.

```php
echo scl_shortenStr("J'aime le PHP et j'ose croire que cette fonction vous sera utile", 34);
// "J'aime le PHP et...vous sera utile"
```

<a name="fn-scl-cleaner"></a>
#### `scl_cleaner(mixed &$str): mixed`

Applique `trim(htmlspecialchars(...))` sur une chaîne ou récursivement sur un tableau (modifié par référence et retourné).

```php
$propre = scl_cleaner($entrees);
```

<a name="fn-scl-include"></a>
#### `scl_include(string $file, array|null $data = [], bool $exception = false): void`

Inclut un fichier via `include_once` en extrayant `$data`. Si `$exception` vaut `true` et que le fichier n'existe pas, interrompt le script.

```php
scl_include(VIEW_PATH . 'emails/bienvenue.php', ['nom' => 'Alice']);
```

<a name="fn-scl-debug"></a>
#### `scl_debug(mixed $var, bool $style = false): void`

Affiche le contenu d'une variable dans un bloc `<pre>` (via `var_dump()` par défaut, ou avec un rendu HTML structuré si `$style` vaut `true`).

```php
scl_debug($utilisateur, true);
```

<a name="fn-scl-byte2size"></a>
#### `scl_byte2size(int|float $bytes, int $format = 1024, int $precision = 2): string`

Convertit une taille en octets vers `B`, `KB`, `MB`, `GB` ou `TB`.

```php
echo scl_byte2size(1048576); // "1 MB"
```

<a name="fn-scl-movespecialchar"></a>
#### `scl_moveSpecialChar(string $str, bool $leaveSpecialChar = false, bool $UpperToLower = true, array $specialChars = []): string`

Supprime les accents et ligatures d'une chaîne et remplace (si `$leaveSpecialChar` vaut `false`) les caractères spéciaux par des tirets `-` (également utilisée en interne par `mb_url_title()`).

```php
echo scl_moveSpecialChar("L'été à Yaoundé !"); // "l-ete-a-yaounde"
```

<a name="fn-scl-moveduplicatechar"></a>
#### `scl_moveDuplicateChar(string $str): string`

Réduit les caractères ASCII (codes 95 à 123) répétés 3 fois ou plus d'affilée en une seule occurrence.

```php
echo scl_moveDuplicateChar('superrr'); // "super"
```

<a name="fn-scl-splitint"></a>
#### `scl_splitInt(float|int $nbr, int $pas = 3, string $separateur = ' '): ?string`

Segmente un nombre en groupes de `$pas` chiffres séparés par `$separateur` (`'.'`, `' '`, `','`, `'-'`, `'/'`), en préservant la partie décimale.

```php
echo scl_splitInt(1250000); // "1 250 000"
```

<a name="fn-scl-gettags"></a>
#### `scl_getTags(string $content, int $nb_tags = 10, bool $relief = false, array|string|null $mots_a_bannir = null): string`

Extrait les `$nb_tags` mots clés les plus fréquents d'un texte en filtrant les mots outils courants et une liste optionnelle `$mots_a_bannir`. Si `$relief` vaut `true`, retourne des balises `<span class='tag'>` de taille proportionnelle.

```php
$motsCles = scl_getTags($article->content, 5);
```

<a name="fn-scl-int2letter"></a>
#### `scl_int2letter(int|float $int): string`

Convertit un nombre entier en toutes lettres en français.

```php
echo scl_int2letter(42); // "quarante deux"
```

<a name="module-url"></a>
## Module URL (`url`)

Chargement : `helper('url');`

Ce module rassemble les fonctions de génération d'URL, de liens HTML et d'inspection de l'URI courante. Consultez également [Génération d'URL](/docs/{version}/urls).

<a name="fn-url"></a>
#### `url(?string $path = null, mixed $parameters = [], ?bool $secure = null): string|UrlGenerator`

Sans argument, retourne le service `BlitzPHP\Http\UrlGenerator`. Sinon, génère une URL complète vers `$path` avec les paramètres `$parameters` et le schéma HTTPS forcé ou non via `$secure`.

```php
echo url('articles/42', ['tab' => 'comments']);
```

<a name="fn-site-url"></a>
#### `site_url(array|string $relativePath = '', ?string $scheme = null): string`

Retourne l'URL complète du site construite à partir de `app.base_url` et `app.index_page`, avec les segments `$relativePath` et un schéma optionnel (`'http'`, `'https'`).

```php
echo site_url(['blog', 'post', 12]);
```

<a name="fn-base-url"></a>
#### `base_url(array|string $relativePath = '', ?string $scheme = null): string`

Identique à `site_url()`, mais sans inclure `app.index_page` (utile pour les assets ou les chemins racine).

```php
echo base_url('images/logo.png');
```

<a name="fn-current-url"></a>
#### `current_url(bool $returnObject = false, ?ServerRequest $request = null): string|Uri`

Retourne l'URL complète de la page courante (ou un objet `BlitzPHP\Http\Uri` incluant query string et fragment si `$returnObject` vaut `true`).

```php
$urlCourante = current_url();
```

<a name="fn-previous-url"></a>
#### `previous_url(bool $returnObject = false): mixed`

Retourne l'URL de la page précédente visitée (via `url()->previous()`, ou un objet `Uri` si `$returnObject` vaut `true`).

```php
$retour = previous_url();
```

<a name="fn-uri-string"></a>
#### `uri_string(bool $relative = false): string`

Retourne la partie chemin de l'URI courante (`$relative = true` pour un chemin relatif sans `/` initial).

```php
echo uri_string(true); // ex. "articles/42"
```

<a name="fn-index-page"></a>
#### `index_page(): string`

Retourne la valeur de `config('app.index_page')`.

```php
$index = index_page();
```

<a name="fn-anchor"></a>
#### `anchor(array|string $uri = '', string $title = '', array|false|string $attributes = ''): string`

Génère une balise HTML `<a>` pointant vers `$uri` (relative au site ou absolue), avec le libellé `$title` et les attributs `$attributes`.

```php
echo anchor('articles/12', 'Lire la suite', ['class' => 'btn btn-primary']);
```

<a name="fn-anchor-popup"></a>
#### `anchor_popup(string $uri = '', string $title = '', array|false|string $attributes = false): string`

Génère une balise `<a>` ouvrant l'URL dans une fenêtre pop-up JavaScript (`window.open`), personnalisable via `$attributes` (`width`, `height`, `scrollbars`, `window_name`, etc.).

```php
echo anchor_popup('aide', 'Aide', ['width' => 600, 'height' => 400]);
```

<a name="fn-mailto"></a>
#### `mailto(string $email, string $title = '', array|string $attributes = ''): string`

Génère un lien HTML `<a href="mailto:...">`.

```php
echo mailto('contact@exemple.com', 'Nous contacter');
```

<a name="fn-safe-mailto"></a>
#### `safe_mailto(string $email, string $title = '', mixed $attributes = ''): string`

Génère un lien `mailto:` obfusqué en JavaScript afin de protéger l'adresse e-mail contre les robots collecteurs de spam.

```php
echo safe_mailto('contact@exemple.com', 'Écrire un message');
```

<a name="fn-auto-link"></a>
#### `auto_link(string $str, string $type = 'both', bool $popup = false): string`

Convertit automatiquement les URL et adresses e-mail présentes dans une chaîne de texte en liens HTML cliquables (`$type` peut valoir `'url'`, `'email'` ou `'both'`, et `$popup = true` ajoute `target="_blank"` aux URL).

```php
echo auto_link('Visitez https://blitzphp.com ou écrivez à info@exemple.com');
```

<a name="fn-prep-url"></a>
#### `prep_url(string $str = '', bool $secure = false): string`

Ajoute le schéma `http://` (ou `https://` si `$secure` vaut `true`) à une URL qui n'en possède pas.

```php
echo prep_url('exemple.com', true); // "https://exemple.com"
```

<a name="fn-url-title"></a>
#### `url_title(string $str, string $separator = '-', bool $lowercase = false): string`

Transforme une chaîne (par exemple un titre d'article) en segment d'URL propre (slug) en remplaçant les espaces par `$separator` et en supprimant la ponctuation.

```php
echo url_title("Découvrir BlitzPHP 1.0", '-', true);
```

<a name="fn-mb-url-title"></a>
#### `mb_url_title(string $str, string $separator = '-', bool $lowercase = false): string`

Variante de `url_title()` gérant les caractères accentués et spéciaux (charge automatiquement `scl` et applique `scl_moveSpecialChar()`).

```php
echo mb_url_title("L'été arrive bientôt !", '-', true); // "l-ete-arrive-bientot"
```

<a name="fn-url-to"></a>
#### `url_to(string $controller, mixed ...$args): string`

Retourne l'URL complète et absolue correspondant à une méthode de contrôleur routée (lève `RouterException` si la route est introuvable).

```php
echo url_to('ArticleController::show', 42);
```

<a name="fn-route"></a>
#### `route(string $method, mixed ...$params): false|string`

Effectue un routage inversé via `service('routes')->reverseRoute()` pour obtenir le chemin relatif d'une route nommée ou d'un contrôleur.

```php
$chemin = route('articles.show', 42);
```

<a name="fn-action"></a>
#### `action(array|string $action, array $parameters = []): false|string`

Génère l'URL vers une action de contrôleur via `url()->action($action, $parameters)`.

```php
echo action([ArticleController::class, 'show'], ['id' => 42]);
```

<a name="fn-url-is"></a>
#### `url_is(string $path): bool`

Vérifie si le chemin de l'URL courante correspond au motif `$path` (accepte le joker `*`).

```php
if (url_is('admin*')) {
    // Section d'administration active
}
```

<a name="fn-parse-subdomain"></a>
#### `parse_subdomain(?string $host = null): string`

Extrait le sous-domaine d'un nom d'hôte (ou de l'hôte de la requête courante si `$host` est `null`), en tenant compte des TLD composés configurés dans `config('hostnames.two_part_tlds')`. Retourne `''` pour `localhost`, une IP ou en l'absence de sous-domaine.

```php
echo parse_subdomain('api.v2.exemple.com'); // "api.v2"
```

<a name="fn-link-active"></a>
#### `link_active(array|string $path, string $active_class = 'active', bool $exact = false): string`

Retourne `$active_class` (par défaut `'active'`) si l'URL courante correspond au chemin ou nom de route `$path` (ou à l'un des éléments si `$path` est un tableau), pratique pour styliser le lien actif d'un menu de navigation.

```php
<a href="<?= site_url('articles') ?>" class="nav-link <?= link_active('articles') ?>">
    Articles
</a>
```

<a name="fn-clean-url"></a>
#### `clean_url(string $url): string`

Normalise une URL en supprimant les segments `./` et `../` via `Helpers::cleanUrl()`.

```php
echo clean_url('https://exemple.com/a/b/../c'); // "https://exemple.com/a/c"
```

<a name="fn-is-absolute-link"></a>
#### `is_absolute_link(string $url): bool`

Vérifie si la chaîne fournie est une URL absolue (avec schéma ou protocole relatif `//`).

```php
is_absolute_link('https://exemple.com'); // true
is_absolute_link('/connexion');          // false
```
