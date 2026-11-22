Le CryptTool est un composant de chiffrement symétrique réversible. Contrairement au hachage unidirectionnel utilisé pour les mots de passe administrateurs, il permet de sécuriser des données sensibles (identifiants SMTP, clés d'API tierces, jetons d'accès) destinées à être stockées en base de données puis déchiffrées à la volée par l'application.

**Namespace** : `Magepattern\Component\Security\CryptTool`

## Configuration et gestion de la clé
`CryptTool` fonctionne de manière statique et résout automatiquement la clé de chiffrement selon un ordre de priorité précis :

1. **Clé dynamique** : définie via `CryptTool::configure()`.
2. **Constante globale** : si la constante PHP `SECRET_KEY` est déclarée dans l'application.
3. **Fichier persistant auto-généré** : création automatique d'un fichier protégé `crypt_secret.php` (permissions `0600`) dans le répertoire configuré (ou dans le dossier de la classe par défaut).

```php
use Magepattern\Component\Security\CryptTool;

// Optionnel : configuration explicite au démarrage de l'application (Bootstrap)
// Si $key est null, CryptTool utilisera SECRET_KEY ou générera crypt_secret.php dans $storagePath
CryptTool::configure(
    key: null,
    storagePath: '/var/www/project/var_private/security',
    contextName: 'MonApplication'
);
```

## Chiffrement et déchiffrement
Les méthodes `encrypt()` et `decrypt()` s'utilisent directement de façon statique sur toute chaîne de caractères.

1. Chiffrer une donnée sensible
```php
use Magepattern\Component\Security\CryptTool;

$apiKey = 'sk_live_98a76b54c32d10e';

// Chiffrement en AES-256-CBC avec vecteur d'initialisation (IV) aléatoire
$encryptedKey = CryptTool::encrypt($apiKey);
```

2. Déchiffrer une donnée enregistrée
```php
use Magepattern\Component\Security\CryptTool;

// Restitue la valeur d'origine en clair
$plainKey = CryptTool::decrypt($encryptedKey);
```

## Utilisation avec le QueryBuilder
C'est le cas d'usage standard pour protéger des paramètres de configuration (comme un mot de passe SMTP ou une clé reCAPTCHA) dans la table `mc_setting`.

```php
use Magepattern\Component\Security\CryptTool;
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;

// 1. Chiffrement avant sauvegarde en base de données
$encryptedPassword = CryptTool::encrypt($_POST['smtp_password']);

$qbUpdate = (new QueryBuilder())
    ->update('mc_setting', ['value' => $encryptedPassword])
    ->where('name = :name', ['name' => 'set_password']);

Layer::getInstance()->update($qbUpdate->getSql(), $qbUpdate->getParams());

// 2. Lecture et déchiffrement lors de l'envoi d'un e-mail
$qbSelect = (new QueryBuilder())
    ->select('value')
    ->from('mc_setting')
    ->where('name = :name', ['name' => 'set_password']);

$row = Layer::getInstance()->fetch($qbSelect->getSql(), $qbSelect->getParams());
$smtpPassword = !empty($row['value']) ? CryptTool::decrypt($row['value']) : '';
```

## Spécifications techniques & Sécurité
- **Algorithme AES-256-CBC** : Le chiffrement repose sur OpenSSL (`aes-256-cbc`), garantissant un niveau de confidentialité adapté aux secrets applicatifs.
- **Vecteur d'initialisation (IV) unique** : Chaque appel à `encrypt()` génère un IV aléatoire via `openssl_random_pseudo_bytes()`, encodé en Base64 et joint au texte chiffré (`base64_encode($encrypted . '::' . base64_encode($iv))`). Deux chiffrements successifs d'une même valeur produisent ainsi deux chaînes distinctes. - **Protection de la clé sur disque** : Lorsque la clé est auto-générée, elle est écrite dans un fichier PHP (`crypt_secret.php` retournant la clé via `return '...'`) avec les permissions système `0600`, empêchant toute lecture directe depuis un navigateur web. - **Rétro-compatibilité native** : Si `decrypt()` reçoit une chaîne vide, non encodée en Base64 ou dépourvue du séparateur `::`, la méthode retourne la valeur telle quelle sans erreur, facilitant la migration progressive de données existantes en clair.  ### CONSEIL DE SÉCURITÉ : Définissez de préférence la constante `SECRET_KEY` dans votre fichier de configuration hors racine web, ou renseignez un `$storagePath` situé en dehors du répertoire public (`/httpdocs/`) via `CryptTool::configure()`. Veillez également à sauvegarder cette clé : sa perte ou sa modification rendrait illisibles les données déjà chiffrées en base.