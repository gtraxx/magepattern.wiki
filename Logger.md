Le Logger est le système central de journalisation de Magepattern. Il permet de tracer les erreurs, les avertissements et les informations de débogage dans des fichiers organisés. Il supporte nativement la capture des exceptions (Throwable) et peut générer des rapports de performance détaillés incluant les backtraces.

**Namespace** : ``Magepattern\Component\Debug\Logger``

## Liste des méthodes

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Méthode | Paramètres | Retour | Description
-- | -- | -- | --
getInstance() | - | self | Accès au Singleton du Logger.
log() | string\|Throwable $entry, ... | void | Enregistre une entrée. Détecte auto le fichier source.
setLogLevel() | int $level | void | Définit le seuil de sévérité (DEBUG à ERROR).
setLogDetails() | string $level | void | Définit la précision (low, medium, high, full).
setLogPath() | string $path | void | Modifie le répertoire de stockage des logs.
removeLog() | string $folder, $file | bool | Supprime un fichier de log spécifique.

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Méthode | Paramètres | Retour | Description
-- | -- | -- | --
getInstance() | - | self | Accès au Singleton du Logger.
log() | string\|Throwable $entry, ... | void | Enregistre une entrée. Détecte auto le fichier source.
setLogLevel() | int $level | void | Définit le seuil de sévérité (DEBUG à ERROR).
setLogDetails() | string $level | void | Définit la précision (low, medium, high, full).
setLogPath() | string $path | void | Modifie le répertoire de stockage des logs.
removeLog() | string $folder, $file | bool | Supprime un fichier de log spécifique.

