La classe PathTool fournit des utilitaires pour la manipulation et la résolution des chemins de fichiers au sein du système de fichiers. Sa fonction principale est de déterminer avec précision la racine du projet (basePath), peu importe l'endroit où le script est exécuté.

**Namespace** : `Magepattern\Component\Tool\PathTool`

## Liste des méthodes

Méthode | Paramètres | Retour | Description
-- | -- | -- | --
basePath() | array $extend | string\|false | Calcule le chemin racine du projet en nettoyant les segments de dossiers.
isAbsolutePath() | string $file | bool | Détermine si un chemin est absolu (compatible Unix, Windows et URL).

## Usage de base
1. Récupérer la racine du projet
La méthode basePath() remonte l'arborescence pour trouver la racine de Magepattern. Elle retourne un chemin se terminant toujours par un séparateur (/ ou \).

```php
use Magepattern\Component\Tool\PathTool;

$root = PathTool::basePath();
// Résultat typique : /var/www/html/mon-projet/
```

2. Étendre la recherche de nettoyage
Si vous déplacez cette classe ou si vous l'utilisez dans un sous-dossier spécifique (ex: Core/Plugin), vous pouvez lui demander de supprimer des segments supplémentaires :


```php
$root = PathTool::basePath(['Core', 'Plugin']);
```

3. Validation de chemin
Pratique avant de tenter une inclusion de fichier pour savoir si le chemin fourni est relatif ou déjà complet.

```php
$file = "/var/www/config.php";

if (PathTool::isAbsolutePath($file)) {
    // Le chemin est déjà complet, on peut l'utiliser tel quel.
} else {
    // Le chemin est relatif, on doit le préfixer avec le basePath.
    $fullPath = PathTool::basePath() . $file;
}
```

## Sécurité & Portabilité
DIRECTORY_SEPARATOR : La classe utilise la constante native de PHP pour s'adapter automatiquement au système d'exploitation (slash / sous Linux/macOS, backslash \ sous Windows).

Multi-Format : isAbsolutePath supporte les lettres de lecteurs Windows (C:\), les partages réseau (\\Server) et les protocoles PHP (phar://, http://).

Gestion d'erreurs : En cas de calcul impossible (chemin vide ou racine système atteinte par erreur), la méthode logue une exception via le Logger et retourne false, évitant ainsi des inclusions de fichiers imprévisibles.

### Exemple concret : Inclusion de configuration

```php
require_once PathTool::basePath() . 'config' . DIRECTORY_SEPARATOR . 'settings.php';
```

