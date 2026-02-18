FinderTool est une classe utilitaire située dans le namespace Magepattern\Component\File. Elle facilite les opérations courantes sur le système de fichiers (parcours de dossiers, calcul de taille, filtrage par extension) ainsi que la recherche récursive dans les tableaux.

**Namespace** : `Magepattern\Component\File\FinderTool`

## Méthodes Système de Fichiers
1. Scan Simple (scan)
Liste le contenu d'un dossier (fichiers et sous-dossiers) à plat.

```php
use Magepattern\Component\File\FinderTool;

$items = FinderTool::scan('/var/www/html/public');
// Retourne ['index.php', 'assets', 'images']
```

2. Scan Récursif (scanRecursive)
Liste absolument tous les fichiers et dossiers de l'arborescence.

```php
$allPaths = FinderTool::scanRecursive(__DIR__ . '/src');
```

3. Filtrage par Extension (filterByExtension)
Puissante méthode pour inclure ou exclure des types de fichiers.

Cas A : Récupérer uniquement les fichiers PHP (Include)

```php
// false = mode inclusion (ne garder que...)
$phpFiles = FinderTool::filterByExtension('/app', ['php'], false);
```

Cas B : Exclure les fichiers temporaires (Exclude)

```php
// true = mode exclusion (tout sauf...)
$cleanList = FinderTool::filterByExtension('/app', ['tmp', 'log', 'cache'], true);
```

4. Taille du dossier (getSize)
Retourne la taille totale en octets (integer).

```php
$bytes = FinderTool::getSize('/var/www/html/uploads');

if ($bytes !== false) {
    echo "Taille : " . round($bytes / 1024 / 1024, 2) . " MB";
}
```

## Utilitaires Tableaux
Recherche Profonde (searchInArray)
Vérifie si une valeur existe dans un tableau multidimensionnel (imbriqué).

```php
$data = [
    'config' => [
        'db' => ['user' => 'root', 'pass' => '1234']
    ]
];

// Trouve '1234' même s'il est caché profondément
if (FinderTool::searchInArray('1234', $data)) {
    echo "Mot de passe trouvé !";
}
```

