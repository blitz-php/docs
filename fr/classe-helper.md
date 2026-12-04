---
title: Helpers
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Utilities\Helpers` regroupe un vaste ensemble de méthodes utilitaires statiques couvrant la manipulation de structures imbriquées (notation par points), le contrôle de flux (`tap`, `with`, `when`, `retry`, `throwIf`), la sécurité et l'échappement (`esc`, `h`, `purify`), l'inspection de classes/traits et la détection d'environnement.

> **Note**  
> Plusieurs méthodes de `Helpers` possèdent également des équivalents sous forme de fonctions globales (comme `collect()`, `env()`, `esc()`, `h()`, `invade()`, `tap()`, `value()`, `with()`). Pour les fichiers d'assistants procéduraux chargés avec `helper()`, consultez la page [Helpers](/docs/{version}/helpers) et [Fonctions globales](/docs/{version}/fonctions).

```php
use BlitzPHP\Utilities\Helpers;

$email = Helpers::dataGet($payload, 'user.profile.email', 'inconnu@example.com');
```

<a name="methodes-disponibles"></a>
## Méthodes disponibles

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

[classBasename](#method-classbasename)
[classUsesRecursive](#method-classusesrecursive)
[cleanUrl](#method-cleanurl)
[collect](#method-collect)
[dataFill](#method-datafill)
[dataForget](#method-dataforget)
[dataGet](#method-dataget)
[dataHas](#method-datahas)
[dataSet](#method-dataset)
[deprecationWarning](#method-deprecationwarning)
[ensureExt](#method-ensureext)
[enumValue](#method-enumvalue)
[env](#method-env)
[esc](#method-esc)
[findBaseUrl](#method-findbaseurl)
[h](#method-h)
[head](#method-head)
[invade](#method-invade)
[ipAddress](#method-ipaddress)
[isAbsolutePath](#method-isabsolutepath)
[isAbsoluteUrl](#method-isabsoluteurl)
[isAjaxRequest](#method-isajaxrequest)
[isBase64Encoded](#method-isbase64encoded)
[isCli](#method-iscli)
[isConnected](#method-isconnected)
[isOnline](#method-isonline)
[isPhp](#method-isphp)
[isReallyWritable](#method-isreallywritable)
[last](#method-last)
[namespaceSplit](#method-namespacesplit)
[pj](#method-pj)
[purify](#method-purify)
[registerPurifierConfig](#method-registerpurifierconfig)
[removeInvisibleCharacters](#method-removeinvisiblecharacters)
[retry](#method-retry)
[stringifyAttributes](#method-stringifyattributes)
[stripslashesDeep](#method-stripslashesdeep)
[tap](#method-tap)
[throwIf](#method-throwif)
[traitUsesRecursive](#method-traitusesrecursive)
[triggerWarning](#method-triggerwarning)
[typeName](#method-typename)
[value](#method-value)
[when](#method-when)
[with](#method-with)

</div>

<a name="liste-des-methodes"></a>
## Liste des méthodes

<a name="method-classbasename"></a>
#### `classBasename(object|string $class): string`

Retourne le nom court d'une classe (sans son espace de noms) à partir d'un nom de classe complet ou d'une instance d'objet :

```php
Helpers::classBasename('App\Controllers\UserController'); // 'UserController'
Helpers::classBasename($request);                         // 'Request'
```

<a name="method-classusesrecursive"></a>
#### `classUsesRecursive(object|string $class): array`

Retourne tous les traits utilisés par une classe, ses classes parentes, ainsi que les traits utilisés récursivement par ces traits :

```php
$traits = Helpers::classUsesRecursive(App\Entities\User::class);
```

<a name="method-cleanurl"></a>
#### `cleanUrl(string $url): string`

Nettoie une URL en normalisant son format et en résolvant les segments de chemin relatifs (`/./` et `/segment/../`) :

```php
$url = Helpers::cleanUrl('https://example.com/docs/v1/../v2/./helpers');
// 'https://example.com/docs/v2/helpers'
```

<a name="method-collect"></a>
#### `collect(mixed $value = null): Collection`

Crée une nouvelle instance de `BlitzPHP\Utilities\Iterable\Collection` à partir de la valeur donnée (équivalent à la fonction globale `collect()`). Consultez la documentation [Collection](/docs/{version}/collection) pour plus de détails.

```php
$collection = Helpers::collect([1, 2, 3]);
```

<a name="method-datafill"></a>
#### `dataFill(mixed &$target, array|string $key, mixed $value): mixed`

Définit une valeur dans un tableau ou un objet en utilisant la notation par points **uniquement si la clé n'existe pas encore** (appelle `dataSet()` avec `$overwrite = false`). La cible est modifiée par référence et retournée.

```php
$data = ['user' => ['name' => 'Alice']];

Helpers::dataFill($data, 'user.name', 'Bob');          // Conservé: 'Alice'
Helpers::dataFill($data, 'user.role', 'membre');       // Ajouté: 'membre'
Helpers::dataFill($data, 'items.*.active', true);      // Prend en charge le joker '*'
```

<a name="method-dataforget"></a>
#### `dataForget(mixed &$target, array|int|string|null $key): mixed`

Supprime une ou plusieurs clés/propriétés d'un tableau ou d'un objet en utilisant la notation par points. Prend en charge le joker `*`.

```php
$data = [
    'users' => [
        ['name' => 'Alice', 'token' => 'abc'],
        ['name' => 'Bob', 'token' => 'xyz'],
    ],
];

Helpers::dataForget($data, 'users.*.token');
```

<a name="method-dataget"></a>
#### `dataGet(mixed $target, array|int|string|null $key, mixed $default = null): mixed`

Récupère une valeur depuis un tableau imbriqué, un objet ou une `Collection` en utilisant la notation par points. Si la clé est absente, retourne `$default` (résolu via `Helpers::value()` si c'est une closure).

Prend en charge le joker `*` ainsi que les segments spéciaux `{first}` et `{last}` (qui peuvent être échappés avec `\*`, `\{first}`, `\{last}`) :

```php
$data = [
    'products' => [
        ['name' => 'Clavier', 'price' => 50],
        ['name' => 'Souris', 'price' => 30],
    ],
];

$names = Helpers::dataGet($data, 'products.*.name');          // ['Clavier', 'Souris']
$first = Helpers::dataGet($data, 'products.{first}.name');    // 'Clavier'
$last  = Helpers::dataGet($data, 'products.{last}.price');    // 30
$city  = Helpers::dataGet($data, 'user.city', fn () => 'Paris'); // 'Paris'
```

<a name="method-datahas"></a>
#### `dataHas(mixed $target, $key): bool`

Détermine si une clé ou propriété imbriquée existe dans un tableau ou un objet en utilisant la notation par points :

```php
Helpers::dataHas(['user' => ['name' => 'Alice']], 'user.name'); // true
Helpers::dataHas(['user' => ['name' => 'Alice']], 'user.age');  // false
```

<a name="method-dataset"></a>
#### `dataSet(mixed &$target, array|string $key, mixed $value, bool $overwrite = true): mixed`

Définit une valeur dans un tableau ou un objet en utilisant la notation par points (en créant les niveaux intermédiaires si nécessaire). Prend en charge le joker `*`. Si `$overwrite` vaut `false`, les valeurs déjà présentes ne sont pas écrasées.

```php
$data = ['products' => ['desk' => ['price' => 100]]];

Helpers::dataSet($data, 'products.desk.price', 200);
// ['products' => ['desk' => ['price' => 200]]]

Helpers::dataSet($data, 'products.*.discount', 10);
```

<a name="method-deprecationwarning"></a>
#### `deprecationWarning(string $message, int $stackFrame = 1)`

Déclenche un avertissement `E_USER_DEPRECATED` incluant le fichier et la ligne issus de `debug_backtrace()` (selon `$stackFrame`), si `E_USER_DEPRECATED` est actif dans `error_reporting()`. Aussi disponible via `deprecation_warning()`.

<a name="method-ensureext"></a>
#### `ensureExt(string $path, string $ext = 'php'): string`

Garantit que le chemin de fichier donné se termine par l'extension spécifiée (en nettoyant les espaces superflus) :

```php
Helpers::ensureExt('config/app');        // 'config/app.php'
Helpers::ensureExt('config/app.php');    // 'config/app.php'
Helpers::ensureExt('style', '.css');     // 'style.css'
```

<a name="method-enumvalue"></a>
#### `enumValue($value, $default = null)`

Extrait la valeur scalaire d'une énumération PHP 8.1+ (`$value->value` pour une `BackedEnum`, `$value->name` pour une `UnitEnum`), ou retourne la valeur telle quelle (ou `$default` évalué via `Helpers::value()` si `$value` est `null`) :

```php
enum Status: string {
    case Active = 'active';
}

enum Role {
    case Admin;
}

Helpers::enumValue(Status::Active); // 'active'
Helpers::enumValue(Role::Admin);    // 'Admin'
Helpers::enumValue(null, 'guest');  // 'guest'
```

<a name="method-env"></a>
#### `env(string $key, $default = null)`

Récupère une variable d'environnement depuis `$_SERVER`, `$_ENV` ou `getenv()`, avec prise en charge et émulation de variables système courantes (`HTTPS`, `SCRIPT_NAME`, `DOCUMENT_ROOT`, `PHP_SELF`, `CGI_MODE`, `REMOTE_ADDR`). Également accessible via la fonction globale `env()`.

```php
$debug = Helpers::env('APP_DEBUG', false);
```

<a name="method-esc"></a>
#### `esc($data, ?string $context = 'html', ?string $encoding = null)`

Échappe une chaîne ou récursivement un tableau à l'aide de `Laminas\Escaper\Escaper` selon le contexte de sécurité souhaité : `'html'`, `'js'`, `'css'`, `'url'`, `'attr'`, `'raw'` (ou `null`/`''` pour ne pas échapper). Lève `InvalidArgumentException` si le contexte est invalide. Également accessible via la fonction globale `esc()`.

```php
$safeHtml = Helpers::esc('<script>alert(1)</script>', 'html');
$safeAttr = Helpers::esc('cliquez "ici"', 'attr');
```

<a name="method-findbaseurl"></a>
#### `findBaseUrl(): string`

Détecte dynamiquement l'URL de base de l'application à partir des variables `$_SERVER` (`HTTP_HOST`, `HTTPS`, `HTTP_X_FORWARDED_PROTO`, `SCRIPT_NAME`, etc.).

<a name="method-h"></a>
#### `h($text, bool $double = true, ?string $charset = null): mixed`

Wrapper pratique autour de `htmlspecialchars()` (`ENT_QUOTES | ENT_SUBSTITUTE`). Fonctionne avec les chaînes, récursivement avec les tableaux, et avec les objets (via `__toString()` ou `(object)ClassName`). Les scalaires non-chaînes et `null` sont retournés tels quels. Également accessible via la fonction globale `h()`.

```php
echo Helpers::h('<a href="#">Lien</a>');
```

<a name="method-head"></a>
#### `head(array $array): mixed`

Retourne le premier élément d'un tableau (`reset($array)`), ou `false` si le tableau est vide :

```php
Helpers::head(['a', 'b', 'c']); // 'a'
```

<a name="method-invade"></a>
#### `invade(object|string $object): Invader|StaticInvader`

Crée une instance d'`Invader` (si un objet est passé) ou de `StaticInvader` (si un nom de classe est passé) permettant de lire/modifier des propriétés privées ou protégées et d'appeler des méthodes privées ou protégées. Également accessible via la fonction globale `invade()`.

Voir la section [Accès aux membres privés avec Invader](#acces-aux-membres-prives-avec-invader).

<a name="method-ipaddress"></a>
#### `ipAddress(): string`

Détecte et retourne l'adresse IP du client en vérifiant notamment `HTTP_CF_CONNECTING_IP` (Cloudflare), `HTTP_CLIENT_IP`, `HTTP_X_FORWARDED_FOR` et `REMOTE_ADDR`.

<a name="method-isabsolutepath"></a>
#### `isAbsolutePath(string $path, bool $verbose = false): bool`

Vérifie si un chemin système donné est absolu (Unix `/...`, Windows `C:/...`, ou avec wrapper de flux `scheme://...`). Si `$verbose` vaut `true`, lève une `DomainException` si le chemin est vide ou contient des caractères non imprimables.

```php
Helpers::isAbsolutePath('/var/www/html'); // true
Helpers::isAbsolutePath('app/Config');   // false
```

<a name="method-isabsoluteurl"></a>
#### `isAbsoluteUrl(string $path): bool`

Vérifie si une chaîne correspond à une URL absolue (avec schéma `http://`, `https://`, etc. ou protocole relatif `//`).

<a name="method-isajaxrequest"></a>
#### `isAjaxRequest(): bool`

Indique si la requête courante a été envoyée via AJAX en vérifiant l'en-tête `HTTP_X_REQUESTED_WITH === 'xmlhttprequest'`.

<a name="method-isbase64encoded"></a>
#### `isBase64Encoded(string $input): bool`

Vérifie si une chaîne est validement encodée en Base64 :

```php
Helpers::isBase64Encoded(base64_encode('BlitzPHP')); // true
Helpers::isBase64Encoded('non-base64!');             // false
```

<a name="method-iscli"></a>
#### `isCli(): bool`

Détermine si le script s'exécute en ligne de commande (`PHP_SAPI === 'cli' || defined('STDIN')`). Également accessible via `is_cli()`.

<a name="method-isconnected"></a>
#### `isConnected(array $endpoints = ['www.google.com:80', '8.8.8.8:53', '1.1.1.1:53'], int $timeout = 2): bool`

Vérifie la disponibilité d'une connexion Internet active en tentant une connexion socket vers les points de terminaison fournis. Également accessible via `is_connected()`.

<a name="method-isonline"></a>
#### `isOnline(): bool`

Détermine si l'application s'exécute sur un domaine en ligne (retourne `false` en CLI, sur `localhost`, `127.0.0.1`, `192.168.*`, ou les domaines `.dev`, `.test`, `.lab`, `.loc`, `.local`, `.localhost`). Également accessible via `is_online()`.

<a name="method-isphp"></a>
#### `isPhp(string $version): bool`

Vérifie si la version courante de PHP est supérieure ou égale à `$version` (résultat mis en cache). Également accessible via `is_php()`.

```php
if (Helpers::isPhp('8.3')) {
    // ...
}
```

<a name="method-isreallywritable"></a>
#### `isReallyWritable(string $file): bool`

Teste de manière fiable si un fichier ou un répertoire est réellement accessible en écriture (contourne les limitations de `is_writable()` sous Windows ou lorsque `safe_mode` est actif). Également accessible via `is_really_writable()`.

<a name="method-last"></a>
#### `last(array $array): mixed`

Retourne le dernier élément d'un tableau (`end($array)`). Également accessible via `last()`.

<a name="method-namespacesplit"></a>
#### `namespaceSplit(string $class): array`

Sépare un nom complet de classe en un tableau à deux éléments : `[namespace, nomDeClasse]`. Également accessible via `namespace_split()`.

```php
[$namespace, $className] = Helpers::namespaceSplit('BlitzPHP\Core\App');
// $namespace = 'BlitzPHP\Core', $className = 'App'
```

<a name="method-pj"></a>
#### `pj($var)`

Affiche une variable encodée en JSON formaté (`JSON_PRETTY_PRINT`), entourée de `<pre class="pj">` hors CLI, puis retourne `$var`. Également accessible via `pj()`.

<a name="method-purify"></a>
#### `purify($dirty_html, $config = false, string $charset = 'UTF-8')`

Nettoie une chaîne HTML (ou un tableau de chaînes) à l'aide de `HTMLPurifier` pour prévenir les failles XSS. Vous pouvez passer le nom d'une configuration prédéfinie (`'default'`, `'comment'` ou une configuration enregistrée via `registerPurifierConfig()`). Également accessible via `purify()`.

```php
$clean = Helpers::purify($userHtml, 'comment');
```

<a name="method-registerpurifierconfig"></a>
#### `registerPurifierConfig(string $name, array $config): void`

Enregistre une configuration nommée réutilisable pour `Helpers::purify()` :

```php
Helpers::registerPurifierConfig('article', [
    'HTML.Allowed' => 'p,b,strong,i,em,ul,ol,li,a[href]',
]);

$clean = Helpers::purify($html, 'article');
```

<a name="method-removeinvisiblecharacters"></a>
#### `removeInvisibleCharacters(string $str, bool $url_encoded = true): string`

Supprime les caractères de contrôle invisibles (caractères nuls, etc.) d'une chaîne, y compris leurs formes encodées en URL si `$url_encoded` vaut `true`. Également accessible via `remove_invisible_characters()`.

<a name="method-retry"></a>
#### `retry(array|int $times, callable $callback, Closure|int $sleepMilliseconds = 0, ?callable $when = null): mixed`

Réessaie d'exécuter `$callback` jusqu'à `$times` fois en cas d'exception `Exception`, avec un délai optionnel entre les tentatives (entier fixe en millisecondes, closure `fn ($attempt, $e) => ...`, ou tableau de délais progressifs passé dans `$times`). Le paramètre optionnel `$when` permet de décider si l'on doit réessayer selon l'exception levée.

```php
// 3 tentatives avec 100 ms d'attente entre chaque essai
$response = Helpers::retry(3, function (int $attempt) use ($client) {
    return $client->get('https://api.example.com/status');
}, 100);

// Backoff exponentiel (100 ms, puis 200 ms, puis 500 ms -> 4 tentatives max)
$data = Helpers::retry([100, 200, 500], fn () => $service->fetch(), when: function ($e) {
    return $e instanceof TimeoutException;
});
```

<a name="method-stringifyattributes"></a>
#### `stringifyAttributes($attributes, bool $js = false): string`

Convertit un tableau, un objet ou une chaîne d'attributs en chaîne prête pour une balise HTML (échappement `'attr'`) ou pour `window.open()` en JavaScript (`$js = true`, échappement `'js'`). Également accessible via `stringify_attributes()`.

```php
echo Helpers::stringifyAttributes(['class' => 'btn btn-primary', 'id' => 'submit']);
// ' class="btn btn-primary" id="submit"'
```

<a name="method-stripslashesdeep"></a>
#### `stripslashesDeep($values)`

Supprime récursivement les antislashs (`stripslashes`) d'une chaîne ou de toutes les valeurs d'un tableau multidimensionnel.

<a name="method-tap"></a>
#### `tap(mixed $value, ?callable $callback = null): mixed`

Appelle le callback fourni avec `$value`, puis retourne `$value` sans modification. Si `$callback` est omis, retourne un `HigherOrderTapProxy` permettant d'enchaîner un appel de méthode sur `$value` tout en récupérant l'objet d'origine. Également accessible via `tap()`.

```php
$user = Helpers::tap(new User(), function (User $u) {
    $u->name = 'Alice';
});

// Syntaxe Higher Order Tap
$user = Helpers::tap($user)->save();
```

<a name="method-throwif"></a>
#### `throwIf(mixed $condition, string|Throwable $exception = 'RuntimeException', ...$parameters): mixed`

Lève l'exception donnée si `$condition` est évalué à `true`, sinon retourne `$condition`. Vous pouvez passer une instance de `Throwable`, un nom de classe d'exception (avec ses arguments de constructeur dans `...$parameters`) ou un simple message texte (qui sera enveloppé dans `RuntimeException`).

```php
Helpers::throwIf(! $user->isActive(), InvalidArgumentException::class, 'Compte inactif');
Helpers::throwIf($stock < 1, new OutOfStockException('Rupture de stock'));
```

<a name="method-traitusesrecursive"></a>
#### `traitUsesRecursive(string $trait): array`

Retourne tous les traits utilisés récursivement par un trait donné.

<a name="method-triggerwarning"></a>
#### `triggerWarning(string $message): void`

Déclenche une alerte PHP `E_USER_WARNING` en y joignant le fichier et la ligne de l'appelant. Également accessible via `trigger_warning()`.

<a name="method-typename"></a>
#### `typeName(mixed $var): string`

Retourne le nom complet de la classe si `$var` est un objet, ou son type PHP (`gettype()`) sinon. Également accessible via `get_type_name()`.

<a name="method-value"></a>
#### `value(mixed $value, ...$args): mixed`

Si `$value` est une `Closure`, l'exécute en lui passant `...$args` et retourne son résultat ; sinon, retourne `$value` directement. Également accessible via `value()`.

```php
$result = Helpers::value(fn ($x) => $x * 2, 21); // 42
$plain  = Helpers::value('BlitzPHP');            // 'BlitzPHP'
```

<a name="method-when"></a>
#### `when(mixed $condition, $value, $default = null): mixed`

Évalue `$condition` (exécutée si c'est une `Closure`) et retourne `$value` (ou son résultat si `Closure`) lorsqu'elle est vraie, ou `$default` sinon. La valeur résolue de `$condition` est passée en argument à la closure `$value` ou `$default`.

```php
$label = Helpers::when($user->isAdmin(), 'Administrateur', 'Utilisateur');
```

<a name="method-with"></a>
#### `with(mixed $value, ?callable $callback = null): mixed`

Passe `$value` au callback fourni et retourne le résultat du callback (ou `$value` tel quel si `$callback` vaut `null`). Également accessible via `with()`.

```php
$total = Helpers::with(100, fn ($n) => $n * 1.2); // 120.0
```

<a name="classes-de-support-associees"></a>
## Classes de support associées

Le package utilitaire fournit également plusieurs classes complémentaires fréquemment utilisées conjointement avec `Helpers`.

<a name="acces-aux-membres-prives-avec-invader"></a>
### Accès aux membres privés avec `Invader`

Utilisées en interne par `Helpers::invade()` (et la fonction globale `invade()`), les classes `BlitzPHP\Utilities\Invade\Invader` et `BlitzPHP\Utilities\Invade\StaticInvader` permettent — notamment dans les [tests unitaires](/docs/{version}/tests) — de lire ou modifier des propriétés privées/protégées et d'invoquer des méthodes privées/protégées sans passer par l'API `Reflection` verbeuse.

```php
// Instance d'objet -> BlitzPHP\Utilities\Invade\Invader
$invaded = Helpers::invade($monService);
$secret  = $invaded->proprietePrivee;
$invaded->proprietePrivee = 'nouvelle valeur';
$resultat = $invaded->methodePrivee('arg1', 'arg2');

// Classe statique -> BlitzPHP\Utilities\Invade\StaticInvader
$staticInvader = Helpers::invade(MonService::class);
$val = $staticInvader->get('proprieteStatiquePrivee');
$staticInvader->set('proprieteStatiquePrivee', 42);
$res = $staticInvader->method('methodeStatiquePrivee')->call('arg1');
```

> **Note**  
> L'ancien alias `BlitzPHP\Utilities\Support\Invader` est déprécié depuis la version 1.9 ; utilisez `BlitzPHP\Utilities\Invade\Invader` ou `Helpers::invade()`.

<a name="objets-fluides-avec-fluent"></a>
### Objets fluides avec `Fluent`

La classe `BlitzPHP\Utilities\Support\Fluent` encapsule un tableau associatif dans un objet accessible comme un tableau (`ArrayAccess`), itérable, sérialisable en JSON (`Arrayable`, `Jsonable`, `JsonSerializable`), extensible via `Macroable` et doté d'une API fluide :

```php
use BlitzPHP\Utilities\Support\Fluent;

$config = Fluent::make(['host' => 'localhost', 'port' => 8080])
    ->database('blitz_db')
    ->ssl() // Définit 'ssl' à true lorsqu'aucun argument n'est passé
    ->set('options.timeout', 30);

$timeout = $config->get('options.timeout', 10); // 30 (notation par points)
$options = $config->scope('options');           // Nouvelle instance Fluent pour 'options'
$json    = $config->toPrettyJson();
```

Méthodes principales de `Fluent` :
- `make($attributes = []): static`, `fill(iterable $attributes): self`
- `get($key, $default = null): mixed`, `set($key, $value): self`, `value(string $key, mixed $default = null): mixed`
- `scope(string $key, mixed $default = null): static`, `all(mixed $keys = null): array`, `getAttributes(): array`
- `isEmpty(): bool`, `isNotEmpty(): bool`
- `toArray(): array`, `toJson(int $options = 0): string`, `toPrettyJson(int $options = 0): string`

<a name="objets-de-transfert-de-donnees-avec-datatransfertobject"></a>
### Objets de transfert de données avec `DataTransfertObject`

La classe `BlitzPHP\Utilities\Data\DataTransfertObject` permet de structurer des données typées avec cast automatique (basé sur les types de propriétés PHP et les annotations `@var`), filtrage de sérialisation (`only()`, `except()`, `$fillable`, `$appends`) et transformation en collections :

```php
use BlitzPHP\Utilities\Data\DataTransfertObject;

class UserData extends DataTransfertObject
{
    public int $id;
    public string $name;
    public ?string $email = null;

    protected array $fillable = ['id', 'name', 'email'];
    protected array $appends  = ['display_name'];

    protected function getDisplayNameAttribute(): string
    {
        return strtoupper($this->name);
    }
}

$dto = UserData::make([
    'id'    => '42', // Automatiquement casté en int (42)
    'name'  => 'Alice',
    'email' => 'alice@example.com',
]);

$dto->toArray(); // ['id' => 42, 'name' => 'Alice', 'email' => 'alice@example.com', 'display_name' => 'ALICE']
$dto->only('id', 'name')->toJson();

// Création d'un tableau ou d'une Collection de DTO
$users = UserData::collection([
    ['id' => 1, 'name' => 'Alice'],
    ['id' => 2, 'name' => 'Bob'],
]);
```

Méthodes principales de `DataTransfertObject` :
- `make(array $attributes): static`, `arrayOf(array $arrayOfattributes): array`, `collection(mixed $arrayOfattributes)`
- `only(string ...$keys): static`, `except(string ...$keys): static`, `clone(...$args): static`
- `all(): array`, `toArray(): array`, `toJson(int $options = 0): string`, `toPrettyJson(int $options = 0): string`
