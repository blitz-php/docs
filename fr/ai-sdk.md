---
title: AI SDK
---

<a name="introduction"></a>
## Introduction

> **Note**  
> Il n'existe pas encore de package PHP officiel dédié (tel que `blitz-php/ai`) dans l'écosystème actuel de BlitzPHP. Ce guide présente l'architecture recommandée et 100 % idiomatique pour intégrer dès aujourd'hui les APIs d'intelligence artificielle (**OpenAI**, **Anthropic**, **Google Gemini**) dans vos applications BlitzPHP en vous appuyant sur les briques natives du framework ([Client HTTP](/docs/{version}/client-http), [Services](/docs/{version}/services), [Conteneur DI](/docs/{version}/conteneur), [Files d'attente](/docs/{version}/file-d-attente) et [Limitation des requêtes](/docs/{version}/limitation-des-requetes)).

Que vous souhaitiez générer du texte, extraire des données JSON structurées, diffuser des réponses en temps réel (SSE) ou appeler des fonctions métier (*tool calling*), l'architecture modulaire de BlitzPHP permet d'encapsuler proprement ces fournisseurs derrière vos propres services et contrats, tout en facilitant la simulation dans vos tests [Kahlan](/docs/{version}/tests).

<a name="configuration"></a>
## Configuration et variables d'environnement

<a name="variables-d-environnement"></a>
### Variables d'environnement (`.env`)

Commencez par déclarer vos clés d'API et paramètres sensibles dans votre fichier `.env` (jamais dans votre dépôt Git) et documentez-les dans `.env.example` :

```dotenv
AI_PROVIDER=openai
AI_TIMEOUT=60

OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini

ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-4-20250514

GEMINI_API_KEY=AIza...
GEMINI_MODEL=gemini-2.5-flash
```

<a name="fichier-app-config-ai"></a>
### Fichier de configuration `app/Config/ai.php`

Créez ensuite un fichier de configuration standard dans `app/Config/ai.php` retournant un tableau PHP :

```php
<?php

declare(strict_types=1);

return [
    'default' => env('AI_PROVIDER', 'openai'),
    'timeout' => (int) env('AI_TIMEOUT', 60),

    'providers' => [
        'openai' => [
            'base_url' => 'https://api.openai.com/v1',
            'api_key'  => env('OPENAI_API_KEY', ''),
            'model'    => env('OPENAI_MODEL', 'gpt-4o-mini'),
        ],
        'anthropic' => [
            'base_url' => 'https://api.anthropic.com/v1',
            'api_key'  => env('ANTHROPIC_API_KEY', ''),
            'model'    => env('ANTHROPIC_MODEL', 'claude-sonnet-4-20250514'),
            'version'  => '2023-06-01',
        ],
        'gemini' => [
            'base_url' => 'https://generativelanguage.googleapis.com/v1beta',
            'api_key'  => env('GEMINI_API_KEY', ''),
            'model'    => env('GEMINI_MODEL', 'gemini-2.5-flash'),
        ],
    ],
];
```

> **Attention**  
> Fournissez toujours une valeur par défaut en second argument de `config()` (par exemple `config('ai.default', 'openai')`), car appeler `config('cle.absente')` avec un seul argument lève une `BlitzPHP\Exceptions\ConfigException` si la clé n'existe pas.

<a name="enregistrement-dans-les-services-et-le-conteneur"></a>
## Enregistrement en tant que service et injection de dépendances

Pour découpler votre logique applicative d'un fournisseur spécifique et simplifier les tests, définissez d'abord un contrat dans `app/Contracts/AiClientInterface.php` :

```php
<?php

declare(strict_types=1);

namespace App\Contracts;

interface AiClientInterface
{
    /**
     * Génère une réponse textuelle à partir d'un prompt.
     */
    public function generateText(string $prompt, ?string $system = null): string;

    /**
     * Génère une réponse structurée conforme à un schéma JSON.
     *
     * @param array<string, mixed> $schema
     *
     * @return array<string, mixed>
     */
    public function generateJson(string $prompt, array $schema, ?string $system = null): array;
}
```

<a name="declaration-dans-app-config-services"></a>
### Déclaration dans `app/Config/Services.php`

Vous pouvez exposer votre client IA comme un service BlitzPHP dans `app/Config/Services.php` afin d'y accéder via `service('ai')` ou `\App\Config\Services::ai()` (consultez [Prestation de services](/docs/{version}/services)) :

```php
<?php

declare(strict_types=1);

namespace App\Config;

use App\Contracts\AiClientInterface;
use App\Services\Ai\OpenAiClient;
use BlitzPHP\Container\Services as BaseServices;

class Services extends BaseServices
{
    public static function ai(?string $provider = null, bool $shared = true): AiClientInterface
    {
        if ($shared) {
            return static::singleton(__FUNCTION__, $provider);
        }

        $provider ??= (string) config('ai.default', 'openai');
        $settings   = (array) config("ai.providers.{$provider}", []);
        $timeout    = (int) config('ai.timeout', 60);

        return match ($provider) {
            'anthropic' => new \App\Services\Ai\AnthropicClient($settings, $timeout),
            'gemini'    => new \App\Services\Ai\GeminiClient($settings, $timeout),
            default     => new OpenAiClient($settings, $timeout),
        };
    }
}
```

<a name="liaison-dans-le-conteneur-php-di"></a>
### Liaison dans le conteneur d'injection de dépendances

Pour injecter automatiquement `AiClientInterface` dans les constructeurs de vos contrôleurs, services et jobs via PHP-DI, déclarez une définition statique dans `app/Providers/AppProvider.php` (consultez [Injection de dépendances](/docs/{version}/conteneur)) :

```php
<?php

declare(strict_types=1);

namespace App\Providers;

use App\Config\Services;
use App\Contracts\AiClientInterface;
use BlitzPHP\Container\AbstractProvider;

class AppProvider extends AbstractProvider
{
    public static function definitions(): array
    {
        return [
            AiClientInterface::class => static fn (): AiClientInterface => Services::ai(),
        ];
    }
}
```

> **Note**  
> Privilégiez toujours la méthode statique `definitions()` à `register()` afin de conserver la compatibilité avec la compilation du conteneur PHP-DI en production.

<a name="appels-http-ou-sdk-officiels"></a>
## Appels HTTP directs (`blitz-php/http-client`) ou SDK officiels

Deux approches s'offrent à vous pour communiquer avec les APIs des fournisseurs : utiliser le [Client HTTP officiel](/docs/{version}/client-http) (`blitz-php/http-client`) sans ajouter de dépendance tierce, ou encapsuler un SDK PHP dédié installé via Composer.

<a name="client-http-blitzphp"></a>
### Approche 1 : Appels directs avec `blitz-php/http-client`

Installez le client HTTP s'il n'est pas encore présent dans votre projet :

```bash
composer require blitz-php/http-client
```

Pour des appels ponctuels, la façade `BlitzPHP\Facades\Http` offre une API fluide (`withToken()`, `withHeaders()`, `asJson()`, `timeout()`, `retry()`, `post()`, `throw()`). Dans une classe de service destinée à appeler plusieurs APIs externes, préférez `single_service('httpclient')` afin d'obtenir une instance **isolée** (non partagée) :

```php
<?php

declare(strict_types=1);

namespace App\Services\Ai;

use App\Contracts\AiClientInterface;
use BlitzPHP\HttpClient\Request;
use BlitzPHP\HttpClient\RequestException;
use RuntimeException;

final class OpenAiClient implements AiClientInterface
{
    /**
     * @param array<string, mixed> $config
     */
    public function __construct(
        private readonly array $config,
        private readonly int $timeout = 60,
        private readonly ?Request $http = null,
    ) {
    }

    public function generateText(string $prompt, ?string $system = null): string
    {
        $messages = [];
        if ($system !== null && $system !== '') {
            $messages[] = ['role' => 'system', 'content' => $system];
        }
        $messages[] = ['role' => 'user', 'content' => $prompt];

        $response = $this->client()->post('/chat/completions', [
            'model'    => $this->config['model'] ?? 'gpt-4o-mini',
            'messages' => $messages,
        ])->throw();

        return (string) $response->json('choices.0.message.content', '');
    }

    public function generateJson(string $prompt, array $schema, ?string $system = null): array
    {
        $messages = [];
        if ($system !== null && $system !== '') {
            $messages[] = ['role' => 'system', 'content' => $system];
        }
        $messages[] = ['role' => 'user', 'content' => $prompt];

        $response = $this->client()->post('/chat/completions', [
            'model'           => $this->config['model'] ?? 'gpt-4o-mini',
            'messages'        => $messages,
            'response_format' => [
                'type'        => 'json_schema',
                'json_schema' => [
                    'name'   => 'structured_output',
                    'strict' => true,
                    'schema' => $schema,
                ],
            ],
        ])->throw();

        $raw = (string) $response->json('choices.0.message.content', '{}');

        /** @var array<string, mixed> $decoded */
        $decoded = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);

        return $decoded;
    }

    private function client(): Request
    {
        $apiKey = (string) ($this->config['api_key'] ?? '');
        if ($apiKey === '') {
            throw new RuntimeException('La clé OPENAI_API_KEY est manquante.');
        }

        $http = $this->http ?? single_service('httpclient');

        return $http
            ->baseUrl((string) ($this->config['base_url'] ?? 'https://api.openai.com/v1'))
            ->withToken($apiKey)
            ->asJson()
            ->acceptJson()
            ->timeout($this->timeout)
            ->retry(2, 500, static function (\Exception $e): bool {
                // Réessayer uniquement sur erreur réseau ou HTTP 429 / 5xx
                return ! ($e instanceof RequestException)
                    || $e->response->status() === 429
                    || $e->response->serverError();
            });
    }
}
```

> **Attention**  
> L'appel à `Http::...` ou `service('httpclient')` retourne une instance partagée. Utilisez `single_service('httpclient')` dans vos clients API afin que `baseUrl()`, `withToken()` ou `withHeaders()` ne fuitent jamais vers d'autres appels HTTP de la requête.

Voici les adaptations équivalentes pour **Anthropic** et **Google Gemini** via `BlitzPHP\Facades\Http` ou `single_service('httpclient')` :

```php
use BlitzPHP\Facades\Http;

// Anthropic Messages API
$anthropicResponse = single_service('httpclient')
    ->withHeaders([
        'x-api-key'         => (string) config('ai.providers.anthropic.api_key', ''),
        'anthropic-version' => (string) config('ai.providers.anthropic.version', '2023-06-01'),
    ])
    ->asJson()
    ->timeout((int) config('ai.timeout', 60))
    ->retry(2, 500)
    ->post(config('ai.providers.anthropic.base_url', 'https://api.anthropic.com/v1') . '/messages', [
        'model'      => config('ai.providers.anthropic.model', 'claude-sonnet-4-20250514'),
        'max_tokens' => 1024,
        'system'     => 'Tu es un assistant technique concis.',
        'messages'   => [
            ['role' => 'user', 'content' => 'Explique le routage BlitzPHP en trois points.'],
        ],
    ])
    ->throw();

$anthropicText = (string) $anthropicResponse->json('content.0.text', '');

// Google Gemini GenerateContent API
$geminiModel    = (string) config('ai.providers.gemini.model', 'gemini-2.5-flash');
$geminiEndpoint = rtrim((string) config('ai.providers.gemini.base_url', 'https://generativelanguage.googleapis.com/v1beta'), '/')
    . "/models/{$geminiModel}:generateContent";

$geminiResponse = single_service('httpclient')
    ->withHeaders([
        'x-goog-api-key' => (string) config('ai.providers.gemini.api_key', ''),
    ])
    ->asJson()
    ->timeout((int) config('ai.timeout', 60))
    ->post($geminiEndpoint, [
        'contents' => [
            [
                'role'  => 'user',
                'parts' => [['text' => 'Résume les avantages de Wolke ORM.']],
            ],
        ],
    ])
    ->throw();

$geminiText = (string) $geminiResponse->json('candidates.0.content.parts.0.text', '');
```

<a name="utilisation-des-sdk-php-officiels"></a>
### Approche 2 : Utiliser un SDK PHP via Composer

Si vous préférez bénéficier des types et helpers fournis par un SDK dédié (par exemple `openai-php/client`), installez-le avec Composer puis enregistrez son instance dans `app/Config/Services.php` ou `app/Providers/AppProvider.php` :

```bash
composer require openai-php/client
```

```php
// app/Providers/AppProvider.php
public static function definitions(): array
{
    return [
        \OpenAI\Client::class => static fn (): \OpenAI\Client => \OpenAI::client(
            (string) config('ai.providers.openai.api_key', '')
        ),
    ];
}
```

Encapsulez toujours ce SDK dans un service applicatif (`App\Services\Ai\*`) plutôt que de l'appeler directement depuis vos contrôleurs ou vos vues.

<a name="generation-de-texte-et-controleur"></a>
## Génération de texte dans un contrôleur

Un contrôleur REST BlitzPHP valide l'entrée utilisateur via `DataValidation` et délègue l'appel au service `AiClientInterface` injecté par le conteneur :

```php
<?php

declare(strict_types=1);

namespace App\Controllers\Api;

use App\Contracts\AiClientInterface;
use App\Controllers\AppController;
use BlitzPHP\HttpClient\RequestException;
use Psr\Http\Message\ResponseInterface;

class AssistantController extends AppController
{
    public function __construct(
        private readonly AiClientInterface $ai,
    ) {
    }

    public function ask(): ResponseInterface
    {
        $validated = $this->validate([
            'prompt' => ['required', 'string', 'min:3', 'max:2000'],
        ]);

        try {
            $answer = $this->ai->generateText(
                prompt: (string) $validated->prompt,
                system: 'Réponds en français de manière claire et structurée.',
            );

            return $this->response->json([
                'answer' => $answer,
            ]);
        } catch (RequestException $e) {
            logger()->error('Erreur fournisseur IA', [
                'status' => $e->response->status(),
                'body'   => $e->response->body(),
            ]);

            return $this->response->json([
                'message' => __('Le service d\'assistance IA est momentanément indisponible.'),
            ], 502);
        }
    }
}
```

<a name="reponses-structurees-json"></a>
## Réponses structurées JSON

Pour extraire des données typées exploitables par votre application (catégorisation de tickets, extraction d'entités, génération de métadonnées), utilisez les sorties structurées garanties par un schéma JSON :

```php
$schema = [
    'type'                 => 'object',
    'additionalProperties' => false,
    'required'             => ['category', 'priority', 'summary'],
    'properties'           => [
        'category' => [
            'type' => 'string',
            'enum' => ['billing', 'bug', 'feature', 'other'],
        ],
        'priority' => [
            'type' => 'integer',
            'minimum' => 1,
            'maximum' => 5,
        ],
        'summary' => [
            'type' => 'string',
        ],
    ],
];

$ticketAnalysis = $ai->generateJson(
    prompt: 'Analyse ce message client : "Impossible de télécharger ma facture de mars, erreur 500."',
    schema: $schema,
    system: 'Tu es un classificateur de tickets support.',
);
```

Avec **Google Gemini**, la même contrainte se déclare dans `generationConfig` :

```php
$response = single_service('httpclient')
    ->withHeaders(['x-goog-api-key' => (string) config('ai.providers.gemini.api_key', '')])
    ->asJson()
    ->post($geminiEndpoint, [
        'contents' => [
            ['role' => 'user', 'parts' => [['text' => $prompt]]],
        ],
        'generationConfig' => [
            'responseMimeType' => 'application/json',
            'responseSchema'   => $schema,
        ],
    ])
    ->throw();
```

<a name="streaming-sse"></a>
## Streaming des réponses (Server-Sent Events)

Pour afficher les jetons au fur et à mesure de leur génération dans une interface de chat, activez le mode `stream => true` côté Guzzle via `withOptions()` et renvoyez une `BlitzPHP\Http\Response` configurée en `text/event-stream` avec `GuzzleHttp\Psr7\PumpStream`.

> **Attention**  
> Appelez impérativement `session()->close()` avant de démarrer un flux SSE si votre application utilise les sessions PHP, afin de libérer le verrou de session et ne pas bloquer les autres requêtes AJAX de l'utilisateur pendant toute la durée du streaming.

```php
<?php

declare(strict_types=1);

namespace App\Controllers\Api;

use App\Controllers\AppController;
use GuzzleHttp\Psr7\PumpStream;
use Psr\Http\Message\ResponseInterface;

class ChatStreamController extends AppController
{
    public function stream(): ResponseInterface
    {
        $validated = $this->validate([
            'prompt' => ['required', 'string', 'max:2000'],
        ]);

        // Libérer le verrou de session avant un flux long
        if (function_exists('session')) {
            session()->close();
        }

        $upstream = single_service('httpclient')
            ->baseUrl((string) config('ai.providers.openai.base_url', 'https://api.openai.com/v1'))
            ->withToken((string) config('ai.providers.openai.api_key', ''))
            ->asJson()
            ->withOptions(['stream' => true])
            ->post('/chat/completions', [
                'model'    => (string) config('ai.providers.openai.model', 'gpt-4o-mini'),
                'stream'   => true,
                'messages' => [
                    ['role' => 'user', 'content' => (string) $validated->prompt],
                ],
            ])
            ->throw();

        $body = $upstream->toPsrResponse()->getBody();

        $sseStream = new PumpStream(static function () use ($body): ?string {
            if ($body->eof()) {
                return null;
            }

            $chunk = $body->read(1024);

            return $chunk === '' ? '' : $chunk;
        });

        return $this->response
            ->withStatus(200)
            ->withHeader('Content-Type', 'text/event-stream; charset=utf-8')
            ->withHeader('Cache-Control', 'no-cache, no-store')
            ->withHeader('X-Accel-Buffering', 'no')
            ->withBody($sseStream);
    }
}
```

Côté navigateur, consommez ce flux avec `fetch()` et `ReadableStream` (si l'endpoint est en `POST`) ou `EventSource` (si l'endpoint est en `GET`).

<a name="function-et-tool-calling"></a>
## Function calling et outils (Tool Calling)

Le *function calling* permet au modèle de demander l'exécution d'une fonction PHP contrôlée par votre application (par exemple consulter une commande en base de données) avant de formuler sa réponse finale.

```php
<?php

declare(strict_types=1);

$http = single_service('httpclient')
    ->baseUrl('https://api.openai.com/v1')
    ->withToken((string) config('ai.providers.openai.api_key', ''))
    ->asJson();

$tools = [
    [
        'type'     => 'function',
        'function' => [
            'name'        => 'get_order_status',
            'description' => 'Retourne le statut actuel d\'une commande par son numéro.',
            'parameters'  => [
                'type'       => 'object',
                'required'   => ['order_number'],
                'properties' => [
                    'order_number' => ['type' => 'string'],
                ],
            ],
        ],
    ],
];

$messages = [
    ['role' => 'user', 'content' => 'Où en est la commande CMD-2026-042 ?'],
];

// 1. Premier appel : le modèle décide s'il a besoin d'un outil
$first = $http->post('/chat/completions', [
    'model'       => 'gpt-4o-mini',
    'messages'    => $messages,
    'tools'       => $tools,
    'tool_choice' => 'auto',
])->throw();

$assistantMessage = $first->json('choices.0.message');
$messages[]       = $assistantMessage;

// 2. Exécution sécurisée côté BlitzPHP si des outils sont demandés
if (! empty($assistantMessage['tool_calls'])) {
    foreach ($assistantMessage['tool_calls'] as $call) {
        $name = $call['function']['name'] ?? '';
        $args = json_decode((string) ($call['function']['arguments'] ?? '{}'), true) ?: [];

        $result = match ($name) {
            'get_order_status' => container(\App\Services\OrderService::class)
                ->findPublicStatus((string) ($args['order_number'] ?? '')),
            default => ['error' => 'Outil non autorisé'],
        };

        $messages[] = [
            'role'         => 'tool',
            'tool_call_id' => $call['id'],
            'content'      => json_encode($result, JSON_THROW_ON_ERROR),
        ];
    }

    // 3. Second appel : le modèle rédige la réponse finale avec le résultat réel
    $final = $http->post('/chat/completions', [
        'model'    => 'gpt-4o-mini',
        'messages' => $messages,
    ])->throw();

    $answer = (string) $final->json('choices.0.message.content', '');
}
```

> **Attention**  
> Ne faites jamais confiance aveuglément aux arguments fournis par un LLM : validez-les, appliquez les vérifications d'autorisation de l'utilisateur courant et limitez strictement la liste blanche des fonctions exposées.

<a name="traitement-asynchrone-avec-queue"></a>
## Exécution asynchrone via `blitz-php/queue`

Les requêtes vers des modèles d'IA peuvent prendre plusieurs secondes (résumé de documents longs, traduction de masse, génération de rapports). Pour ne pas bloquer vos requêtes HTTP, déportez ces traitements dans un job asynchrone avec [File d'attente](/docs/{version}/file-d-attente) (`blitz-php/queue`) :

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Contracts\AiClientInterface;
use App\Entities\Article;
use BlitzPHP\Queue\Job;

class SummarizeArticleJob extends Job
{
    public function __construct(
        private readonly int $articleId,
    ) {
    }

    public function handle(): void
    {
        $article = Article::find($this->articleId);
        if ($article === null) {
            return;
        }

        /** @var AiClientInterface $ai */
        $ai = container(AiClientInterface::class);

        $article->summary = $ai->generateText(
            prompt: "Résume cet article en deux phrases :\n\n{$article->content}",
            system: 'Tu es un rédacteur éditorial concis.',
        );
        $article->save();
    }
}
```

Déclenchez ensuite le job depuis votre contrôleur ou service, puis exécutez le worker :

```php
SummarizeArticleJob::dispatchOn('ai', $article->id);
```

```bash
php klinge queue:work
```

<a name="securite-et-limitation-des-requetes"></a>
## Protection contre les abus et tests

<a name="limitation-des-requetes-throttle"></a>
### Limitation des requêtes avec `ThrottleRequests`

Chaque appel à une API d'IA entraîne un coût financier et une latence importante. Protégez vos routes exposant des fonctionnalités IA avec le middleware `BlitzPHP\Middlewares\ThrottleRequests` (voir [Limitation des requêtes](/docs/{version}/limitation-des-requetes)) :

```php
<?php

declare(strict_types=1);

use App\Controllers\Api\AssistantController;
use App\Controllers\Api\ChatStreamController;
use BlitzPHP\Facades\Route;
use BlitzPHP\Middlewares\ThrottleRequests;

Route::prefix('api/v1/ai')
    ->middleware([
        'auth:tokens',
        ThrottleRequests::with(
            maxAttempts: 20,
            decayMinutes: 1,
            strategy: 'sliding_window',
            identifier: 'user',
            blockDuration: 15,
        ),
    ])
    ->group(function (): void {
        Route::post('ask', [AssistantController::class, 'ask']);
        Route::post('stream', [ChatStreamController::class, 'stream']);
    });
```

Vous pouvez aussi définir des quotas plus simples avec la syntaxe courte `'throttle:10,1'` (10 requêtes par minute) si l'alias `throttle` est configuré dans `app/Config/middlewares.php`.

<a name="tester-sans-appels-reseau"></a>
### Tester vos services IA avec Kahlan et `Request::stub()`

Lors de l'exécution de vos tests unitaires avec [Kahlan](/docs/{version}/tests), ne déclenchez jamais de vrais appels payants vers OpenAI, Anthropic ou Gemini. Utilisez `preventStrayRequests()` et `stub()` sur `BlitzPHP\HttpClient\Request` (voir [Tests et simulation de requêtes](/docs/{version}/client-http#tests-et-simulation)) :

```php
<?php

declare(strict_types=1);

use App\Services\Ai\OpenAiClient;
use BlitzPHP\HttpClient\Request;
use BlitzPHP\HttpClient\RequestManager;

describe('OpenAiClient', function () {
    it('extrait le contenu texte de la réponse OpenAI', function () {
        $fakeHttp = (new Request())
            ->preventStrayRequests()
            ->stub(static function (RequestManager $request): array {
                expect($request->method())->toBe('POST');
                expect($request->url())->toContain('/chat/completions');

                return [
                    'choices' => [
                        [
                            'message' => [
                                'role'    => 'assistant',
                                'content' => 'Réponse simulée BlitzPHP',
                            ],
                        ],
                    ],
                ];
            });

        $client = new OpenAiClient(
            config: ['api_key' => 'test-key', 'model' => 'gpt-4o-mini'],
            timeout: 10,
            http: $fakeHttp,
        );

        expect($client->generateText('Bonjour'))->toBe('Réponse simulée BlitzPHP');
    });
});
```
