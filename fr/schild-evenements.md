---
title: Evenements
---

<a name="introduction"></a>
## Introduction

Schild s'intègre au [système d'évènements](/docs/{version}/evenements) natif de BlitzPHP en déclenchant des événements tout au long du cycle d'authentification. Vous pouvez vous abonner à ces événements pour journaliser les connexions, envoyer des notifications de bienvenue, réagir aux tentatives suspectes ou enrichir la session utilisateur.

<a name="liste-des-evenements-schild"></a>
## Liste des événements déclenchés par Schild

Tous les événements émis par Schild sont préfixés par `schild:`. Le tableau ci-dessous recense chaque événement, l'endroit où il est déclenché ainsi que sa cible (`$event->getTarget()`) et ses paramètres (`$event->getParams()`) :

<div class="overflow-auto">

| Nom de l'événement              | Déclenché par                                                    | Cible (`getTarget()`)                  | Paramètres (`getParams()`)                        |
|---------------------------------|------------------------------------------------------------------|----------------------------------------|---------------------------------------------------|
| `schild:register`               | `RegisterController::registerAction()`                           | `BlitzPHP\Schild\Entities\User`        | `[]`                                              |
| `schild:login`                  | `Session::completeLogin()` et `LoginController::loginAction()`   | `BlitzPHP\Schild\Entities\User`        | `[]`                                              |
| `schild:failedLogin`            | `Session::attempt()`                                             | `null`                                 | Identifiants transmis sans `password` (ex. `['email' => '...']`) |
| `schild:logout`                 | `Session::logout()` et `LoginController::logoutAction()`         | `BlitzPHP\Schild\Entities\User\|null`  | `[]`                                              |
| `schild:magicLogin`             | `Session::completePendingLoginMethod()`                          | `null`                                 | `[]`                                              |
| `schild:magicLink.failedLogin`  | `MagicLinkController::verify()`                                  | `null`                                 | `['magicLinkToken' => string\|null]`              |

</div>

<a name="detail-des-evenements"></a>
### Détail de chaque événement

- **`schild:register`** : émis juste après l'enregistrement en base d'un nouvel utilisateur, la sauvegarde de son identité `email_password` et son ajout au groupe par défaut. La cible contient l'instance `User` créée.
- **`schild:login`** : émis lorsqu'un utilisateur finalise sa connexion (y compris après la validation d'une [action post-authentification](/docs/{version}/schild-actions) comme la 2FA ou l'activation). La cible contient l'instance `User` connectée.
- **`schild:failedLogin`** : émis dans `Session::attempt()` lorsque la vérification des identifiants (`check()`) échoue. Par sécurité, la clé `'password'` est retirée avant l'émission ; `$event->getParams()` contient uniquement les autres identifiants fournis (comme `'email'` ou `'username'`).
- **`schild:logout`** : émis lorsque l'utilisateur se déconnecte. La cible contient l'entité `User` qui vient de se déconnecter (ou `null` si aucun utilisateur n'était connecté lors d'un appel direct à `LoginController::logoutAction()`).
- **`schild:magicLogin`** : émis lorsqu'une connexion initiée via un [lien magique](/docs/{version}/schild-authentification#connexion-par-lien-magique) arrive à son terme (après éventuelle action de connexion). Schild enregistre également `true` en *tempdata* de session sous la clé `'magicLogin'`.
- **`schild:magicLink.failedLogin`** : émis dans `MagicLinkController::verify()` lorsque le jeton passé en paramètre d'URL est introuvable ou expiré. `$event->getParams()` contient `['magicLinkToken' => $token]`.

> **Note**  
> Lors d'une connexion classique via le formulaire Web (`LoginController::loginAction()`), `Session::attempt()` appelle `completeLogin()` (qui émet `schild:login`), puis `LoginController::loginAction()` émet à nouveau `schild:login` si aucune action n'est en attente. De même, `LoginController::logoutAction()` appelle `auth()->logout()` puis émet `schild:logout`. Tenez-en compte si vos écouteurs doivent être idempotents (par exemple en évitant d'envoyer deux emails pour une même requête).

<a name="ecouteur-integre-schildlistener"></a>
## L'écouteur intégré `SchildListener`

Schild embarque sa propre classe d'écoute `BlitzPHP\Schild\Listeners\SchildListener`, découverte automatiquement par BlitzPHP :

```php
<?php

namespace BlitzPHP\Schild\Listeners;

use BlitzPHP\Contracts\Event\EventInterface;
use BlitzPHP\Contracts\Event\EventListenerInterface;
use BlitzPHP\Contracts\Event\EventManagerInterface;
use BlitzPHP\Schild\Middlewares\AuthMiddleware;

class SchildListener implements EventListenerInterface
{
    public function listen(EventManagerInterface $event): void
    {
        $event->on('app:init', fn ($e) => $this->onInit($e));
        $event->on('schild:login', fn ($e) => $this->onLogin($e));
    }

    private function onInit(EventInterface $event): void
    {
        // Enregistre les gardes auprès du middleware d'authentification
        $guards = config('auth.guards', []);
        if ($guards !== []) {
            AuthMiddleware::guard($guards);
        }
    }

    private function onLogin(EventInterface $event): void
    {
        session()->remove(['errors']);
    }
}
```

Cet écouteur remplit deux rôles automatiques :

1. Sur `app:init`, il enregistre auprès de `AuthMiddleware::guard()` les gardes personnalisés éventuellement déclarés dans la clé `'guards'` de `app/Config/auth.php`.
2. Sur `schild:login`, il nettoie les erreurs résiduelles stockées en session (`session()->remove(['errors'])`) afin d'éviter qu'un message d'erreur d'une tentative précédente n'apparaisse après la connexion.

<a name="ecouter-les-evenements-schild"></a>
## Écouter les événements Schild dans votre application

Pour réagir aux événements de Schild dans votre application, créez une classe d'écoute dans `app/Listeners/` implémentant `BlitzPHP\Contracts\Event\EventListenerInterface`. BlitzPHP la découvrira et l'enregistrera automatiquement :

```php
<?php

namespace App\Listeners;

use BlitzPHP\Contracts\Event\EventInterface;
use BlitzPHP\Contracts\Event\EventListenerInterface;
use BlitzPHP\Contracts\Event\EventManagerInterface;
use BlitzPHP\Event\Event;
use BlitzPHP\Schild\Entities\User;

class AuthListener implements EventListenerInterface
{
    public function listen(EventManagerInterface $event): void
    {
        $event->on('schild:register', [$this, 'onRegister']);
        $event->on('schild:login', [$this, 'onLogin'], Event::PRIORITY_NORMAL);
        $event->on('schild:failedLogin', [$this, 'onFailedLogin']);
        $event->on('schild:logout', [$this, 'onLogout']);
        $event->on('schild:magicLogin', [$this, 'onMagicLogin']);
        $event->on('schild:magicLink.failedLogin', [$this, 'onMagicLinkFailed']);
    }

    public function onRegister(EventInterface $event): void
    {
        /** @var User $user */
        $user = $event->getTarget();

        logger()->info('Nouvel utilisateur inscrit : {email}', [
            'email' => $user->email,
        ]);
    }

    public function onLogin(EventInterface $event): void
    {
        /** @var User $user */
        $user = $event->getTarget();

        logger()->info('Connexion réussie pour l\'utilisateur #{id}', [
            'id' => $user->id,
        ]);
    }

    public function onFailedLogin(EventInterface $event): void
    {
        $credentials = $event->getParams();

        logger()->warning('Tentative de connexion échouée', [
            'credentials' => $credentials,
            'ip'          => service('request')->ip(),
        ]);
    }

    public function onLogout(EventInterface $event): void
    {
        /** @var User|null $user */
        $user = $event->getTarget();

        if ($user !== null) {
            logger()->info('Déconnexion de l\'utilisateur #{id}', [
                'id' => $user->id,
            ]);
        }
    }

    public function onMagicLogin(EventInterface $event): void
    {
        logger()->info('Connexion finalisée via lien magique.');
    }

    public function onMagicLinkFailed(EventInterface $event): void
    {
        $params = $event->getParams();

        logger()->warning('Échec de vérification d\'un lien magique', [
            'token' => $params['magicLinkToken'] ?? null,
        ]);
    }
}
```

Vous pouvez également enregistrer ponctuellement un écouteur via le service `event` ou la façade `BlitzPHP\Facades\Event` :

```php
<?php

use BlitzPHP\Contracts\Event\EventInterface;
use BlitzPHP\Facades\Event;

Event::on('schild:failedLogin', static function (EventInterface $event): void {
    $params = $event->getParams();
    // Alerte ou audit personnalisé...
});
```

Pour plus d'informations sur les priorités et l'arrêt de propagation des événements, consultez le chapitre [Système d'évènements](/docs/{version}/evenements).
