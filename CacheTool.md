Le CacheTool permet de stocker des résultats de requêtes (ou tout autre jeu de données) sur le disque afin de réduire la charge serveur. Il utilise le hachage SHA-256 pour l'unicité et assure une sécurité stricte via FileTool.

**Namespace** : `Magepattern\Component\File\CacheTool`

## Initialisation sécurisée
Pour fonctionner, le CacheTool nécessite un dossier préparé par le FileTool. Cela garantit que le dossier existe et qu'il est protégé par un .htaccess (accès HTTP interdit).

```php
use Magepattern\Component\File\FileTool;
use Magepattern\Component\File\CacheTool;

// Préparation du dossier via FileTool
$path = FileTool::createSecureCacheDir('/chemin/vers/cache/sql');

// Instanciation du Cache (TTL par défaut : 1 heure)
$cache = new CacheTool($path, 3600);
```

## Utilisation avec le QueryBuilder
C'est le cas d'usage le plus fréquent pour soulager la base de données.

Sécurité & Performance
SHA-256 : Empreinte de clé ultra-robuste évitant toute collision.

Sérialisation Sécurisée : L'option allowed_classes => false empêche l'exécution de code malveillant via l'injection d'objets PHP.

Concurrency (LOCK_EX) : Utilise le verrouillage de fichier pour éviter les corruptions lors d'écritures simultanées (Race Conditions).
