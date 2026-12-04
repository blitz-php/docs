---
title: Démarrer
---

<a name="introduction"></a>
## Introduction

**Schild** (`blitz-php/schild`) est le package officiel d'authentification et d'autorisation pour le framework BlitzPHP. Inspiré des meilleures pratiques de sécurité modernes, il fournit une solution complète, extensible et prête à l'emploi pour sécuriser aussi bien vos applications Web traditionnelles que vos API REST.

Schild est conçu autour de plusieurs principes clés :

- **Séparation des identités** : les utilisateurs (`users`) sont stockés indépendamment de leurs méthodes d'authentification (`auth_identities` : mot de passe, jetons d'accès, clés HMAC, liens magiques, codes 2FA/activation). Un même utilisateur peut ainsi disposer de plusieurs moyens d'authentification.
- **Sécurité par défaut** : hachage moderne des mots de passe (`PASSWORD_DEFAULT`, Bcrypt, Argon2i/Argon2id), validation conforme aux recommandations du NIST, protection contre les attaques par force brute (`AuthRates`) et journalisation des tentatives de connexion.
- **Architecture modulaire** : prise en charge native de plusieurs authentificateurs (`Session`, `AccessTokens`, `HmacSha256`, `JWT`, `ChainAuth`), d'actions post-authentification (`EmailActivator`, `Email2FA`) et d'un système hybride de groupes et permissions.

<a name="prerequis"></a>
## Prérequis

Pour fonctionner, `blitz-php/schild` requiert **PHP 8.2** ou supérieur ainsi que les packages suivants (installés automatiquement par Composer) :

- `blitz-php/wolke` (`^1.2.0-rc`) : utilisé comme [ORM](/docs/{version}/wolke) pour les entités et modèles (`User`, `UserIdentity`, `Group`, `Login`, `AccessToken`).
- `blitz-php/parametres` (`^1.3.0-rc`) : utilisé pour la gestion dynamique des [paramètres](/docs/{version}/parametres) (groupes, permissions, actions, redirections).
- `phpmailer/phpmailer` (`^6.12`) : utilisé par le service d'[envoi d'email](/docs/{version}/email) pour l'activation de compte, la double authentification (2FA) et les liens magiques.

Selon les fonctionnalités que vous activez, certains packages optionnels sont recommandés :

- `firebase/php-jwt` (`^7.1.0`) et l'extension PHP `ext-openssl` : requis si vous utilisez l'authentificateur [JWT](/docs/{version}/schild-jwt).
- `blitz-php/http-client` : requis si vous activez le validateur de mots de passe compromis (`PwnedValidator`).

<a name="installation"></a>
## Installation

Installez le package via Composer dans votre projet BlitzPHP :

```bash
composer require blitz-php/schild
```

Si vous prévoyez d'utiliser l'authentification par JSON Web Tokens (JWT), installez également le package suggéré :

```bash
composer require firebase/php-jwt
```

<a name="configuration-initiale"></a>
## Configuration initiale

Schild fournit une commande [Klinge](/docs/{version}/klinge) dédiée pour initialiser rapidement votre projet :

```bash
php klinge schild:setup
```

Cette commande interactive vous accompagne étape par étape :

1. **Choix du type d'application** : sélectionnez le profil adapté à votre projet parmi `web`, `api-jwt`, `api-token`, `api-full`, `web + api-jwt`, `web + api-token` ou `web + api-full`.
2. **Publication des fichiers de configuration** : publie `auth.php` et `auth-groups.php` dans `app/Config/` (ainsi que `auth-token.php` et/ou `auth-jwt.php` selon le mode API sélectionné, avec génération automatique d'une clé secrète JWT si vous le souhaitez).
3. **Configuration des routes et de la sécurité** :
   - En mode **web**, ajoute `service('auth')->routes($routes);` dans votre fichier de routes et configure `'csrf_protection' => 'session'` dans `app/Config/security.php`.
   - En mode **API**, ajoute les routes d'authentification sous le préfixe `/api` et adapte `default_authenticator` (ou `authentication_chain`) dans `app/Config/auth.php`.
4. **Configuration de l'envoi d'emails** : vérifie et vous aide à renseigner `mail.from.address` et `mail.from.name` dans `app/Config/mail.php`.
5. **Exécution des migrations** : propose de créer immédiatement les tables nécessaires en base de données.

La commande `schild:setup` accepte également deux options utiles :

```bash
# Forcer le remplacement des fichiers de configuration existants
php klinge schild:setup --force

# Exécuter en mode non interactif (profil "web" par défaut)
php klinge schild:setup --no-interaction
```

<a name="migrations-et-tables"></a>
### Migrations et tables

Si vous n'avez pas exécuté les migrations lors du `schild:setup`, ou si vous souhaitez les lancer manuellement plus tard, exécutez la commande suivante :

```bash
php klinge migrate --namespace=BlitzPHP\Schild
```

Les [migrations](/docs/{version}/migrations) de Schild créent par défaut 7 tables dans votre base de données :

<div class="overflow-auto">

| Clé dans `auth.tables` | Nom par défaut           | Rôle                                                                                |
|------------------------|--------------------------|-------------------------------------------------------------------------------------|
| `users`                | `users`                  | Informations principales des utilisateurs (`username`, `status`, `active`, etc.).  |
| `identities`           | `auth_identities`        | Identités d'authentification (email/mot de passe, tokens d'accès, HMAC, 2FA, etc.). |
| `logins`               | `auth_logins`            | Journal des tentatives de connexion Web (email/mot de passe, username, magic link). |
| `token_logins`         | `auth_token_logins`      | Journal des tentatives d'authentification API (AccessTokens, HMAC, JWT).            |
| `remember_tokens`      | `auth_remember_tokens`   | Jetons persistants pour la fonctionnalité « Se souvenir de moi ».                   |
| `groups_users`         | `auth_groups_users`      | Association entre les utilisateurs et leurs groupes.                                |
| `permissions_users`    | `auth_permissions_users` | Permissions attribuées directement aux utilisateurs.                                |

</div>

> **Note**  
> Si vous devez renommer ces tables pour éviter des conflits ou suivre vos conventions internes, modifiez la clé `'tables'` dans `app/Config/auth.php` **avant** d'exécuter les migrations.

<a name="vue-d-ensemble-des-fonctionnalites"></a>
## Vue d'ensemble des fonctionnalités

Schild couvre l'ensemble des besoins d'authentification et de contrôle d'accès d'une application moderne :

- **[Authentification par session](/docs/{version}/schild-authentification)** : connexion par email ou nom d'utilisateur, option « Se souvenir de moi » (*Remember Me*) sécurisée contre les attaques temporelles, et déconnexion avec régénération de session.
- **[Liens magiques (Magic Link)](/docs/{version}/schild-authentification#connexion-par-lien-magique)** : connexion sans mot de passe via un lien temporaire envoyé par e-mail.
- **[Protection d'API par tokens](/docs/{version}/schild-tokens)** : génération et révocation de jetons d'accès personnels (`Bearer`) avec gestion des portées (*scopes*) et expiration, ainsi que l'authentification par signature **HMAC-SHA256**.
- **[Authentification mobile avec tokens](/docs/{version}/schild-mobile-tokens)** : échange d'identifiants contre des jetons d'accès pour vos applications mobiles ou SPA.
- **[Authentification JWT](/docs/{version}/schild-jwt)** : authentification sans état via JSON Web Tokens symétriques ou asymétriques avec rotation de clés (`JwtManager`).
- **[Groupes et permissions](/docs/{version}/schild-autorisation)** : gestion fine des droits via `app/Config/auth-groups.php`, prise en charge des jokers (`*`), attributions directes aux utilisateurs et middlewares de routes `group` et `permission`.
- **[Actions post-authentification](/docs/{version}/schild-actions)** : flux intermédiaires après inscription (`EmailActivator`) ou connexion (`Email2FA`), avec prise en charge d'actions conditionnelles et personnalisées.
- **[Sécurité des mots de passe](/docs/{version}/schild-authentification#validation-des-mots-de-passe)** : suite de validateurs extensibles (`CompositionValidator`, `NothingPersonalValidator`, `DictionaryValidator`, `PwnedValidator`) et règles de validation prêtes à l'emploi (`StrongPassword`, `CurrentPassword`).
- **[Bannissement et réinitialisation](/docs/{version}/schild-bannir-les-utilisateurs)** : suspension d'utilisateurs avec message personnalisé et [réinitialisation forcée de mot de passe](/docs/{version}/schild-reinitialisation).
- **[Événements](/docs/{version}/schild-evenements)** : hooks événementiels (`schild:register`, `schild:login`, `schild:failedLogin`, `schild:logout`, `schild:magicLogin`, `schild:magicLink.failedLogin`) pour réagir aux actions d'authentification.
- **Barre d'outils de débogage** : Schild enregistre automatiquement le collecteur `BlitzPHP\Schild\Collectors\Auth` afin d'afficher l'utilisateur connecté, son authentificateur, ses groupes et ses permissions dans la barre de débogage.

<a name="prochaines-etapes"></a>
## Prochaines étapes

Une fois Schild installé et configuré, poursuivez avec le guide de [prise en main](/docs/{version}/schild-prise-en-main) pour enregistrer vos routes, créer votre premier utilisateur et protéger vos contrôleurs.
