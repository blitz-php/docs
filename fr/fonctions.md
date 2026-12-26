---
title: Fonctions globles
---

<a name="introduction"></a>
## Introduction

BlitzPHP met à votre disposition un ensemble de **fonctions globales** chargées automatiquement dès le démarrage de l'application (réparties entre `vendor/blitz-php/framework/src/Helpers/common.php` pour les utilitaires généraux et `vendor/blitz-php/framework/src/Helpers/services.php` pour les helpers liés aux services). Elles sont donc **toujours disponibles** dans vos contrôleurs, modèles, vues, routes et commandes CLI, sans qu'il soit nécessaire d'appeler [`helper()`](#fn-helper).

> **Note**  
> Ne confondez pas ces fonctions globales permanentes avec les [helpers à la demande](/docs/{version}/helpers) (tels que `url`, `assets`, `date`, `number`, `filesystem`, `inflector`, etc.), qui doivent être chargés explicitement sauf configuration contraire. Pour ces derniers, consultez la page [Helpers BlitzPHP](/docs/{version}/helpers-blitzphp).

<a name="surcharger-une-fonction-globale"></a>
### Surcharger une fonction globale

Lors du démarrage, `Boot::loadCommonFunctions()` charge d'abord les fichiers applicatifs `app/Helpers/common.php` et `app/Helpers/services.php` (s'ils existent), **avant** les fichiers système correspondants. Toutes les fonctions globales du framework étant protégées par `if (! function_exists('...'))`, vous pouvez définir votre propre implémentation dans l'un ou l'autre de ces fichiers pour remplacer le comportement par défaut.

<a name="index-des-fonctions"></a>
## Index des fonctions

<div class="collection-method-list" markdown="1">

[__](#fn-double-underscore)
[back](#fn-back)
[cache](#fn-cache)
[clean_path](#fn-clean-path)
[collect](#fn-collect)
[command](#fn-command)
[component](#fn-component)
[config](#fn-config)
[container](#fn-container)
[controller](#fn-controller)
[cookie](#fn-cookie)
[csrf_field](#fn-csrf-field)
[csrf_meta](#fn-csrf-meta)
[csrf_token](#fn-csrf-token)
[defer](#fn-defer)
[deprecation_warning](#fn-deprecation-warning)
[env](#fn-env)
[environment](#fn-environment)
[esc](#fn-esc)
[event](#fn-event)
[force_https](#fn-force-https)
[geo_ip](#fn-geo-ip)
[get_type_name](#fn-get-type-name)
[h](#fn-h)
[helper](#fn-helper)
[invade](#fn-invade)
[ip_address](#fn-ip-address)
[is_ajax_request](#fn-is-ajax-request)
[is_cli](#fn-is-cli)
[is_connected](#fn-is-connected)
[is_down_for_maintenance](#fn-is-down-for-maintenance)
[is_https](#fn-is-https)
[is_localfile](#fn-is-localfile)
[is_online](#fn-is-online)
[is_php](#fn-is-php)
[is_really_writable](#fn-is-really-writable)
[is_windows](#fn-is-windows)
[lang](#fn-lang)
[last](#fn-last)
[link_to](#fn-link-to)
[logger](#fn-logger)
[method_field](#fn-method-field)
[namespace_split](#fn-namespace-split)
[old](#fn-old)
[on_dev](#fn-on-dev)
[on_prod](#fn-on-prod)
[on_test](#fn-on-test)
[pipeline](#fn-pipeline)
[pj](#fn-pj)
[pr](#fn-pr)
[purify](#fn-purify)
[redirect](#fn-redirect)
[redirection](#fn-redirection)
[remove_invisible_characters](#fn-remove-invisible-characters)
[request](#fn-request)
[response](#fn-response)
[service](#fn-service)
[session](#fn-session)
[show404](#fn-show404)
[single_service](#fn-single-service)
[stringify_attributes](#fn-stringify-attributes)
[tap](#fn-tap)
[timer](#fn-timer)
[to_stream](#fn-to-stream)
[trigger_warning](#fn-trigger-warning)
[value](#fn-value)
[view](#fn-view)
[view_exist](#fn-view-exist)
[with](#fn-with)

</div>

<a name="fonctions-utilitaires-essentielles"></a>
## Fonctions utilitaires essentielles

<a name="fn-env"></a>
#### `env(string $key, mixed $default = null): mixed`

Récupère une variable d'environnement depuis `$_SERVER`, `$_ENV` ou `getenv()` (chargées depuis `.env` par `DotEnv`), en retournant `$default` si la variable est absente ou est une chaîne vide. Fournit également une émulation pour certaines variables (`HTTPS`, `DOCUMENT_ROOT`, `PHP_SELF`, `CGI_MODE`).

```php
$appName = env('APP_NAME', 'Mon Application');
$debug   = env('APP_DEBUG', false);
```

<a name="fn-helper"></a>
#### `helper(array|string $filenames): void`

Charge un ou plusieurs fichiers helpers en mémoire, dans l'ordre de priorité : `app/Helpers`, `{namespace}/Helpers`, puis `vendor/blitz-php/framework/src/Helpers`. Pour plus de détails, consultez [Helpers](/docs/{version}/helpers).

```php
helper('url');
helper(['assets', 'date', 'number']);
```

<a name="fn-service"></a>
#### `service(string $name, mixed ...$params): object`

Récupère une instance **partagée** (singleton) d'un service depuis `BlitzPHP\Container\Services`. Des appels successifs avec le même nom retournent la même instance. Consultez [Prestation de services](/docs/{version}/services).

```php
$cache  = service('cache');
$routes = service('routes');
```

<a name="fn-single-service"></a>
#### `single_service(string $name, mixed ...$params): object`

Identique à `service()`, mais retourne systématiquement une **nouvelle instance** non partagée du service demandé.

```php
$mailer = single_service('mailer');
```

<a name="fn-command"></a>
#### `command(string $command): false|string`

Exécute par programmation une commande [Klinge](/docs/{version}/klinge) en passant la chaîne complète telle qu'elle serait saisie dans le terminal, et retourne sa sortie capturée.

```php
$output = command('migrate:create CreatePostsTable');
```

<a name="fn-config"></a>
#### `config(array|string|null $key = null, mixed $default = null): mixed`

Lit ou modifie la configuration de l'application (`app/Config/*.php`). Sans argument, retourne l'instance du gestionnaire `BlitzPHP\Config\Config`. Avec une chaîne en notation pointée, retourne la valeur associée (ou `$default`). Avec un tableau associatif, met à jour les clés correspondantes.

```php
// Lecture
$timezone = config('app.timezone', 'UTC');

// Écriture dynamique
config(['app.locale' => 'fr']);

// Accès au service Config
$configService = config();
```

<a name="fn-container"></a>
#### `container(?string $key = null): mixed`

Sans argument, retourne l'instance du [conteneur de dépendances](/docs/{version}/conteneur) (`BlitzPHP\Container\Container`). Avec une clé ou un nom de classe, résout et retourne l'entrée correspondante depuis le conteneur.

```php
$container = container();
$monService = container(App\Services\PaymentService::class);
```

<a name="fn-controller"></a>
#### `controller(string $controller, ?ServerRequestInterface $request = null, ?ResponseInterface $response = null, ?LoggerInterface $logger = null): BaseController`

Instancie une classe de contrôleur (sous-classe de `BlitzPHP\Controllers\BaseController`) via le conteneur de services et l'initialise automatiquement avec la requête, la réponse et le logger (courants par défaut). Lève `InvalidArgumentException` si la classe est invalide.

```php
$homeController = controller(App\Controllers\HomeController::class);
```

<a name="fn-event"></a>
#### `event(EventInterface|string|null $event = null, mixed $target = null, array|object|null $args = null): mixed`

Accède au gestionnaire d'[événements](/docs/{version}/evenements) ou déclenche directement un événement.

- Sans argument (`null`), retourne l'instance partagée `BlitzPHP\Event\EventManager`.
- Avec un nom d'événement ou une instance `BlitzPHP\Contracts\Event\EventInterface`, déclenche l'événement via `emit()` et retourne son résultat.

```php
// Déclencher un événement par son nom
event('user.create', $user, ['via' => 'api']);

// Déclencher une instance Event
event(new \App\Events\UserCreate($user, 'register-form'));

// Accéder au gestionnaire EventManager
event()->on('user.create', fn ($event) => logger()->info($event->getName()));
```

<a name="fn-logger"></a>
#### `logger(int|string|null $level = null, ?string $message = null, array $context = []): mixed`

Sans argument (ou si `$level` est vide ou `$message` est `null`), retourne l'instance du service `Logger`. Sinon, enregistre un message dans le journal au niveau spécifié (`emergency`, `alert`, `critical`, `error`, `warning`, `notice`, `info`, `debug`). Consultez [Journalisation](/docs/{version}/journalisation).

```php
logger('error', 'Échec du paiement pour la commande #{id}', ['id' => 42]);

// Ou via l'instance
logger()->info('Utilisateur connecté.');
```

<a name="fn-cache"></a>
#### `cache(?string $key = null, mixed $value = null): mixed`

Accès rapide au service de [cache](/docs/{version}/cache). Sans argument, retourne l'objet `Cache`. Avec `$key` seul, lit la valeur en cache. Avec `$key` et `$value` (non vide), enregistre la valeur en cache.

```php
$users = cache('users_list');
cache('users_list', $users);
cache()->delete('users_list');
```

<a name="fn-cookie"></a>
#### `cookie(?string $name = null, array|string|null $value = null, int $minutes = 0, array $options = []): mixed`

Accès rapide au gestionnaire de cookies (`CookieManagerInterface`). Sans argument, retourne le gestionnaire. Avec `$name` seul, lit le cookie. Avec `$name` et `$value`, crée un cookie avec la durée de vie en minutes et les options fournies.

```php
$theme = cookie('theme');
$cookie = cookie('theme', 'dark', 60 * 24 * 30);
```

<a name="fn-request"></a>
#### `request(): Request`

Retourne l'instance de la [requête HTTP](/docs/{version}/requetes) courante (`BlitzPHP\Http\Request`).

```php
$email = request()->input('email');
```

<a name="fn-response"></a>
#### `response(): Response`

Retourne l'instance de la [réponse HTTP](/docs/{version}/reponses) courante (`BlitzPHP\Http\Response`).

```php
return response()->json(['status' => 'ok'], 200);
```

<a name="fn-session"></a>
#### `session(?string $val = null): mixed`

Sans argument, retourne l'instance du gestionnaire de [session](/docs/{version}/session) (`BlitzPHP\Session\Store`). Avec une chaîne `$val`, retourne la valeur stockée en session pour cette clé.

```php
$userId = session('user_id');
session()->set('user_id', 15);
```

<a name="fn-show404"></a>
#### `show404(string $message = 'The page you requested was not found.', string $heading = 'Page Not Found', array $params = []): never`

Lève immédiatement une exception `BlitzPHP\Exceptions\PageNotFoundException` afin d'afficher la page d'erreur 404. Les paramètres `$heading` et `$params` sont conservés pour compatibilité mais ne sont plus utilisés.

```php
if ($article === null) {
    show404("L'article demandé est introuvable.");
}
```

<a name="fonctions-de-prevention-d-attaque"></a>
## Fonctions de prévention d'attaque et d'échappement

<a name="fn-esc"></a>
#### `esc(array|string $data, ?string $context = 'html', ?string $encoding = null): array|string`

Échappe une chaîne ou récursivement un tableau pour prévenir les failles XSS selon le contexte (`html`, `js`, `css`, `url`, `attr`, `raw` ou `null`). Utilise `Laminas\Escaper\Escaper` si disponible, ou bascule vers `h()`. Lève `InvalidArgumentException` si le contexte est inconnu.

```php
echo esc($userInput);            // contexte html par défaut
echo '<input value="' . esc($value, 'attr') . '">';
```

<a name="fn-h"></a>
#### `h(mixed $text, bool $double = true, ?string $charset = null): mixed`

Raccourci pratique autour de `htmlspecialchars()`. Fonctionne avec les chaînes, récursivement sur les tableaux, et convertit les objets implémentant `__toString()`.

```php
echo h('<script>alert("xss")</script>');
```

<a name="fn-purify"></a>
#### `purify(array|string $dirty_html, false|string $config = false): array|string`

Nettoie du code HTML potentiellement dangereux à l'aide de `HTMLPurifier` (requiert le package `ezyang/htmlpurifier` si utilisé). Accepte une chaîne ou un tableau de chaînes, ainsi qu'un nom de configuration enregistrée (`'comment'`, `'default'`, etc.).

```php
$cleanHtml = purify($request->input('content'));
```

<a name="fn-remove-invisible-characters"></a>
#### `remove_invisible_characters(string $str, bool $url_encoded = true): string`

Supprime les caractères de contrôle invisibles (caractères nuls, etc.) d'une chaîne afin d'éviter le contournement de filtres (ex. `Java\0script`). Si `$url_encoded` vaut `true`, supprime aussi les séquences encodées URL correspondantes (`%00`, `%08`, etc.).

```php
$safe = remove_invisible_characters($input);
```

<a name="fn-stringify-attributes"></a>
#### `stringify_attributes(array|object|string $attributes, bool $js = false): string`

Convertit un tableau, un objet ou une chaîne d'attributs en chaîne d'attributs HTML (ou JavaScript si `$js` vaut `true` pour `window.open`), en échappant automatiquement les valeurs.

```php
echo '<a ' . stringify_attributes(['class' => 'btn', 'data-id' => 5]) . '>Voir</a>';
// <a  class="btn" data-id="5">Voir</a>
```

<a name="fonctions-de-formulaire-et-csrf"></a>
## Fonctions de formulaire et CSRF

Pour plus d'informations sur la protection contre les attaques CSRF, consultez [Protection CSRF](/docs/{version}/csrf).

<a name="fn-csrf-token"></a>
#### `csrf_token(): string`

Retourne le jeton CSRF actif stocké dans la session courante.

```php
$token = csrf_token();
```

<a name="fn-csrf-field"></a>
#### `csrf_field(?string $id = null): string`

Génère un champ HTML `<input type="hidden">` contenant le nom et la valeur du jeton CSRF configurés dans `app/Config/security.php` (`csrf_token_name`, par défaut `'_token'`).

```php
<form method="post" action="/articles">
    <?= csrf_field() ?>
    <!-- ... -->
</form>
```

<a name="fn-csrf-meta"></a>
#### `csrf_meta(?string $id = null): string`

Génère une balise HTML `<meta>` contenant le jeton CSRF (avec le nom configuré dans `security.csrf_header_name`, par défaut `'X-CSRF-TOKEN'`), idéale pour les appels JavaScript / AJAX.

```php
<head>
    <?= csrf_meta() ?>
</head>
```

<a name="fn-method-field"></a>
#### `method_field(string $method): string`

Génère un champ caché `<input type="hidden" name="_method" value="...">` permettant de simuler les verbes HTTP `PUT`, `POST`, `DELETE` ou `PATCH` dans un formulaire HTML. Lève `InvalidArgumentException` pour toute autre méthode.

```php
<form method="post" action="/articles/12">
    <?= csrf_field() ?>
    <?= method_field('DELETE') ?>
    <button type="submit">Supprimer</button>
</form>
```

<a name="fonctions-d-environnement-et-de-detection"></a>
## Fonctions d'environnement d'exécution et de détection

<a name="fn-environment"></a>
#### `environment(array|string|null $env = null): bool|string`

Sans argument, retourne l'environnement courant configuré dans `app/Config/app.php` (`app.environment`). Avec un nom ou un tableau d'environnements, vérifie si l'environnement actuel correspond (en résolvant les alias : `dev`/`local` → `development`, `prod` → `production`, `test`/`stage`/`staging` → `testing`).

```php
$env = environment();

if (environment(['dev', 'testing'])) {
    // ...
}
```

<a name="fn-on-dev"></a>
#### `on_dev(bool $checkOnline = false): bool`

Vérifie si l'application s'exécute en environnement de développement (`dev`, `development`, `local`). Si `$checkOnline` vaut `true` et que `is_online()` retourne `true`, retourne `false`.

```php
if (on_dev()) {
    // Afficher des outils de débogage
}
```

<a name="fn-on-prod"></a>
#### `on_prod(bool $checkOnline = false): bool`

Vérifie si l'application s'exécute en environnement de production (`prod`, `production`). Si `$checkOnline` vaut `true` et que `is_online()` retourne `true`, retourne `true`.

```php
if (on_prod()) {
    // Activer les optimisations de production
}
```

<a name="fn-on-test"></a>
#### `on_test(): bool`

Vérifie si l'application s'exécute dans un environnement de test ou de préproduction (`test`, `testing`, `stage`, `staging`).

```php
if (on_test()) {
    // Comportement adapté aux tests
}
```

<a name="fn-is-cli"></a>
#### `is_cli(): bool`

Détermine si le script PHP est exécuté depuis l'interface en ligne de commande (`PHP_SAPI === 'cli' || defined('STDIN')`).

```php
if (is_cli()) {
    echo "Exécution en ligne de commande.\n";
}
```

<a name="fn-is-php"></a>
#### `is_php(string $version): bool`

Vérifie si la version courante de PHP est supérieure ou égale à `$version` (avec mise en cache interne du résultat).

```php
if (is_php('8.3')) {
    // Utiliser une fonctionnalité de PHP 8.3+
}
```

<a name="fn-is-windows"></a>
#### `is_windows(): bool`

Retourne `true` si le serveur s'exécute sous Windows (`PHP_OS_FAMILY === 'Windows'`).

```php
$separator = is_windows() ? '\\' : '/';
```

<a name="fn-is-https"></a>
#### `is_https(): bool`

Vérifie si la requête entrante utilise une connexion sécurisée HTTPS (`service('request')->is('ssl')`).

```php
if (! is_https()) {
    // Connexion non chiffrée
}
```

<a name="fn-is-down-for-maintenance"></a>
#### `is_down_for_maintenance(): bool`

Retourne `true` si l'application est actuellement en [mode maintenance](/docs/{version}/deploiement#mode-maintenance) (`service('maintenance')->active()`).

```php
if (is_down_for_maintenance()) {
    // ...
}
```

<a name="fn-is-localfile"></a>
#### `is_localfile(string $name): bool`

Vérifie si `$name` désigne une ressource locale à l'application (commence par `base_url()` ou ne commence ni par `http://` ni par `https://`).

```php
is_localfile('css/app.css');                // true
is_localfile('https://cdn.example.com/a.js'); // false
```

<a name="fn-is-online"></a>
#### `is_online(): bool`

Détermine si l'application s'exécute en ligne sur un serveur distant (retourne `false` pour `localhost`, `127.0.0.1`, `192.168.*` ou les domaines locaux `.dev`, `.test`, `.lab`, `.loc`, `.local`, `.localhost`).

```php
if (is_online()) {
    // Exécuter la télémétrie en production
}
```

<a name="fn-is-connected"></a>
#### `is_connected(): bool`

Teste si le serveur dispose d'une connexion Internet active en ouvrant une socket vers des hôtes de référence (`www.google.com:80`, `8.8.8.8:53`, `1.1.1.1:53`).

```php
if (is_connected()) {
    // Appeler l'API distante
}
```

<a name="fn-is-ajax-request"></a>
#### `is_ajax_request(): bool`

Vérifie si la requête courante est une requête AJAX (`HTTP_X_REQUESTED_WITH` égal à `XMLHttpRequest`).

```php
if (is_ajax_request()) {
    return response()->json(['ok' => true]);
}
```

<a name="fonctions-de-redirection-et-requetes"></a>
## Fonctions de redirection, d'URL et de requêtes

<a name="fn-redirect"></a>
#### `redirect(?string $uri = null): Redirection`

Retourne le service `BlitzPHP\Http\Redirection`. Si `$uri` est fourni (nom de route), prépare une redirection vers cette route via `->route($uri)`.

```php
return redirect('posts.index');
return redirect()->to('/connexion')->with('error', 'Veuillez vous connecter.');
```

<a name="fn-redirection"></a>
#### `redirection(string $uri = '', string $method = 'location', ?int $code = 302): never`

Émet immédiatement les en-têtes HTTP de redirection vers `$uri` et interrompt l'exécution du script via `exit(EXIT_SUCCESS)`.

```php
redirection('/tableau-de-bord');
```

<a name="fn-back"></a>
#### `back(int $code = 302, array $headers = [], mixed $fallback = false): Redirection`

Redirige l'utilisateur vers la page précédente (via l'en-tête HTTP `Referer`, ou `$fallback` si absent). Raccourci pour `redirect()->back(...)`.

```php
return back()->withInput()->withErrors($errors);
```

<a name="fn-link-to"></a>
#### `link_to(string $method, mixed ...$params): string`

Génère l'URL complète d'une route à partir d'une référence `Contrôleur::méthode` et de ses paramètres éventuels (via le routage inversé). Retourne une chaîne vide si aucune route ne correspond.

```php
$url = link_to('PostController::show', 42);
```

<a name="fn-old"></a>
#### `old(string $key, mixed $default = null, false|string $escape = 'html'): array|string|null`

Récupère une ancienne valeur de formulaire enregistrée en session après une redirection avec `withInput()`. Par défaut, la valeur retournée est échappée avec `esc(..., 'html')` ; passez `false` en troisième argument pour désactiver l'échappement.

```php
<input type="text" name="title" value="<?= old('title', $post->title ?? '') ?>">
```

<a name="fn-ip-address"></a>
#### `ip_address(): string`

Retourne l'adresse IP du client pour la requête courante (en tenant compte des proxies configurés via `Request::clientIp()`).

```php
$ip = ip_address();
```

<a name="fn-force-https"></a>
#### `force_https(int $duration = 31536000, ?ServerRequest $request = null, ?Redirection $response = null): void`

Force l'accès à la page courante en HTTPS : si la requête n'est ni en CLI ni déjà en SSL, régénère l'identifiant de session, ajoute l'en-tête HSTS (`Strict-Transport-Security`) pour `$duration` secondes (1 an par défaut) et lève une `RedirectException` (statut 307).

```php
force_https();
```

<a name="fonctions-de-debogage"></a>
## Fonctions de débogage

<a name="fn-pr"></a>
#### `pr(mixed $var): mixed`

Affiche le contenu d'une variable via `print_r()` (enveloppé dans `<pre class="pr">` hors CLI) et retourne la variable inchangée.

```php
pr($donnees);
```

<a name="fn-pj"></a>
#### `pj(mixed $var): mixed`

Affiche une variable encodée en JSON formaté (`JSON_PRETTY_PRINT`), enveloppée dans `<pre class="pj">` hors CLI, et retourne la variable inchangée.

```php
pj($reponseApi);
```

<a name="fn-deprecation-warning"></a>
#### `deprecation_warning(string $message, int $stackFrame = 1): void`

Déclenche un avertissement `E_USER_DEPRECATED` incluant le fichier et la ligne de l'appelant selon `$stackFrame`.

```php
deprecation_warning('La méthode oldMethod() est obsolète, utilisez newMethod().');
```

<a name="fn-trigger-warning"></a>
#### `trigger_warning(string $message): void`

Déclenche un avertissement PHP `E_USER_WARNING` enrichi du fichier et de la ligne appelante.

```php
trigger_warning('Clé de configuration dépréciée détectée.');
```

<a name="fonctions-de-vues-localisation-et-divers"></a>
## Fonctions de vues, localisation et divers

<a name="fn-view"></a>
#### `view(string $view, array $data = [], array $options = []): View`

Prépare et retourne une instance `BlitzPHP\View\View` prête à être rendue pour le template `$view` avec les données `$data`. Consultez [Rendu des vues](/docs/{version}/vues).

```php
return view('articles/index', ['articles' => $articles]);
```

<a name="fn-view-exist"></a>
#### `view_exist(string $name, ?string $ext = null, array $options = []): bool`

Vérifie si un fichier de vue existe avant de tenter son rendu.

```php
if (view_exist('pages/' . $slug)) {
    return view('pages/' . $slug);
}
```

<a name="fn-component"></a>
#### `component(array|string $library, array|string|null $params = null, mixed $extra = null, int $ttl = 0, ?string $cacheName = null): string`

Effectue le rendu d'un composant de vue (avec prise en charge des paramètres, des slots nommés ou par closure, et de la mise en cache via `$ttl` et `$cacheName`).

```php
<?= component('Alert', ['type' => 'success'], 'Enregistrement réussi !') ?>
```

<a name="fn-lang"></a>
#### `lang(string $line, array $args = [], ?string $locale = null): string`

Traduit la clé `$line` (au format `'Fichier.cle'`) via le service `translator` en remplaçant les éventuels paramètres `$args`, pour la locale courante ou `$locale`. Consultez [Localisation](/docs/{version}/localisation).

```php
echo lang('Validation.required', ['field' => 'email']);
```

<a name="fn-double-underscore"></a>
#### `__(string $line, array $args = [], ?string $locale = null): string`

Raccourci pour `lang()` ciblant le fichier de traduction principal `App` (préfixe automatiquement `'App.'` et retire le préfixe s'il n'est pas trouvé).

```php
echo __('welcome_message', ['name' => 'Dimitri']);
```

<a name="fn-timer"></a>
#### `timer(?string $name = null, ?callable $callable = null): mixed`

Accès rapide au service de chronométrage [`Timer`](/docs/{version}/timer). Sans argument, retourne l'instance `Timer`. Avec un nom et un `$callable`, mesure la durée d'exécution du callable et retourne son résultat. Avec seulement `$name`, démarre le chronomètre s'il n'existe pas encore, ou l'arrête s'il est déjà actif.

```php
$resultat = timer('import', fn () => importerDonnees());

timer('requete_sql');
// ... traitement ...
timer('requete_sql'); // arrête le chrono
```

<a name="fn-clean-path"></a>
#### `clean_path(string $path): string`

Simplifie un chemin absolu en remplaçant les préfixes connus (`APP_PATH`, `SYST_PATH`, `VENDOR_PATH`, `ROOTPATH`) par le nom de la constante correspondante, pour un affichage plus propre dans les logs et les exceptions.

```php
echo clean_path(APP_PATH . 'Controllers/HomeController.php');
// "APP_PATH/Controllers/HomeController.php"
```

<a name="fn-get-type-name"></a>
#### `get_type_name(mixed $var): string`

Retourne le nom complet de la classe si `$var` est un objet, ou son type PHP (`gettype()`) dans le cas contraire.

```php
echo get_type_name($request); // "BlitzPHP\Http\Request"
echo get_type_name(123);      // "integer"
```

<a name="fn-is-really-writable"></a>
#### `is_really_writable(string $file): bool`

Teste de manière fiable si un fichier ou un dossier est accessible en écriture (contourne les limitations de `is_writable()` sous Windows et avec `safe_mode`).

```php
if (! is_really_writable(STORAGE_PATH)) {
    throw new RuntimeException('Le dossier storage doit être accessible en écriture.');
}
```

<a name="fn-namespace-split"></a>
#### `namespace_split(string $class): array`

Sépare le namespace du nom court d'une classe et retourne un tableau `[namespace, className]`.

```php
[$namespace, $className] = namespace_split(\BlitzPHP\Http\Request::class);
// ['BlitzPHP\Http', 'Request']
```

<a name="fn-geo-ip"></a>
#### `geo_ip(?string $ip = null): ?array`

Interroge le service externe `http://ip-api.com/json/` pour récupérer les informations de géolocalisation (pays, ville, FAI, etc.) d'une adresse IP (ou de l'IP du serveur appelant si `$ip` est `null`).

```php
$infos = geo_ip('8.8.8.8');
```

<a name="fn-to-stream"></a>
#### `to_stream(mixed $resource = '', array $options = []): StreamInterface`

Crée un flux PSR-7 (`Psr\Http\Message\StreamInterface`) via `GuzzleHttp\Psr7\Utils::streamFor()` à partir d'une chaîne, ressource, itérateur, callable ou autre type pris en charge.

```php
$stream = to_stream('Contenu du fichier');
```

<a name="fn-value"></a>
#### `value(mixed $value, mixed ...$args): mixed`

Si `$value` est une `Closure`, l'exécute avec `$args` et retourne son résultat ; sinon retourne `$value` tel quel.

```php
$prix = value($config['prix'], $quantite);
```

<a name="fn-collect"></a>
#### `collect(mixed $value = null): Collection`

Crée une instance de [`BlitzPHP\Utilities\Iterable\Collection`](/docs/{version}/collection) à partir d'un tableau, d'un itérable ou de `null`.

```php
$noms = collect($users)->pluck('name')->all();
```

<a name="fn-with"></a>
#### `with(mixed $value, ?callable $callback = null): mixed`

Passe `$value` au `$callback` et retourne le résultat du callback, ou retourne `$value` directement si aucun callback n'est fourni.

```php
$user = with(new User(), function (User $u) {
    $u->name = 'Alice';
    return $u;
});
```

<a name="fn-tap"></a>
#### `tap(mixed $value, ?callable $callback = null): mixed`

Exécute `$callback($value)` puis retourne `$value` inchangé. Sans callback, retourne un `HigherOrderTapProxy` permettant de chaîner des appels sur l'objet tout en conservant l'objet d'origine en valeur de retour.

```php
return tap($user, function ($u) {
    $u->last_login_at = date('Y-m-d H:i:s');
});
```

<a name="fn-last"></a>
#### `last(array $array): mixed`

Retourne le dernier élément d'un tableau (ou `false` si le tableau est vide).

```php
$dernier = last(['a', 'b', 'c']); // 'c'
```

<a name="fn-invade"></a>
#### `invade(object|string $objectOrClass): Invader|StaticInvader`

Crée un objet proxy permettant de lire/modifier des propriétés privées ou protégées et d'appeler des méthodes privées/protégées d'un objet ou d'une classe (très utile dans les tests unitaires).

```php
$secret = invade($monObjet)->proprietePrivee;
invade($monObjet)->methodePrivee('arg');
```

<a name="fn-defer"></a>
#### `defer(?callable $callback = null, ?string $name = null, bool $always = false): DeferredCallback|DeferredCallbackCollection`

Diffère l'exécution d'une fonction de rappel jusqu'après l'envoi de la réponse HTTP au client (ou à la fin d'une commande Klinge), afin de garder votre application rapide et réactive pour des tâches simples (métriques, logs externes, notifications, purge) sans avoir à configurer de file d'attente dédiée.

```php
Route::post('/orders', function (Request $request) {
    // Création de la commande...

    defer(fn () => Metrics::reportOrder($order));

    return $order;
});
```

Par défaut, les fonctions différées ne sont exécutées que si la réponse HTTP (statut `< 400`) ou la commande Klinge réussit. Si vous souhaitez qu'un callback soit exécuté **même en cas d'erreur** (`4xx`, `5xx` ou échec CLI), chaînez `->always()` (ou passez `always: true`) :

```php
defer(fn () => Metrics::reportOrder($order))->always();
```

Pour **remplacer ou annuler** une fonction différée avant son exécution, donnez-lui un nom en second argument (ou via `->name('...')`), puis appelez `defer()->forget('nom')` :

```php
defer(fn () => Metrics::report(), 'reportMetrics');

// Remplace la précédente si le même nom est réutilisé, ou l'annule :
defer()->forget('reportMetrics');
```

Dans vos tests unitaires ou fonctionnels, vous pouvez désactiver le report et forcer l'exécution immédiate des callbacks avec `withoutDefer()` (puis réactiver avec `withDefer()`) :

```php
defer()->withoutDefer();

// Tout appel à defer(...) s'exécute immédiatement ici...

defer()->withDefer();
```

> **Note**  
> En [mode Worker FrankenPHP](/docs/{version}/mode-worker), `defer()` est exécuté automatiquement après l'envoi de la réponse au client, juste avant la réinitialisation des services de la requête.  
> Si l'extension PHP **Swoole** est chargée (qui déclare elle aussi une fonction globale `defer`), utilisez directement `service('defer')->add(...)`.

<a name="fn-pipeline"></a>
#### `pipeline(mixed $passable = null): Pipeline`

Crée une nouvelle instance de [`BlitzPHP\Pipeline\Pipeline`](/docs/{version}/pipeline) et y injecte optionnellement la donnée `$passable` à faire transiter à travers une séquence d'étapes.

```php
$resultat = pipeline($donnees)
    ->through([EtapeUn::class, EtapeDeux::class])
    ->thenReturn();
```
