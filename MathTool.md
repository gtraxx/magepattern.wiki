La classe MathTool permet de valider et de convertir des données textuelles en types numériques réels (int ou float). Elle utilise les filtres natifs de PHP pour garantir que les chaînes de caractères respectent les standards mathématiques avant tout calcul.

****Namespace**** : ``Magepattern\Component\Tool\MathTool``

Méthode | Paramètres | Retour | Description
-- | -- | -- | --
isInt() | string $str | int\|false | Valide un entier et le retourne typé.
isFloat() | string $str | float\|false | Valide un flottant et le retourne typé.
isNumeric() | string $str | mixed\|false | Valide n'importe quel nombre.
getPercentage() | $num, $total | float | Calcule un pourcentage avec précision.

## ## Usage courant
1. Validation de données de formulaire
Les données reçues via $_POST ou $_GET sont toujours des chaînes. MathTool permet de les transformer en données calculables immédiatement.

```php
use Magepattern\Component\Tool\MathTool;

$ageInput = "25";

if ($age = MathTool::isInt($ageInput)) {
    // $age est maintenant un véritable integer (25)
    $nextYear = $age + 1;
}
```

2. Validation de prix (Float)
La méthode isFloat est capable d'interpréter les formats numériques standards.

```php
$price = "19.99";

if (MathTool::isFloat($price)) {
    echo "Le prix est valide.";
}
```

