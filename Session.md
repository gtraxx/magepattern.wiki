Le composant Session de Magepattern v2 fournit une interface sécurisée et flexible pour la gestion des sessions PHP 8.2+. Il intègre nativement des protections contre le Session Hijacking, la Session Fixation et les attaques CSRF.

## Fonctionnalités Clés
* Sécurité par défaut : Cookies HttpOnly, SameSite=Lax, et Secure.
* Anti-Fixation : Régénération automatique de l'ID lors des phases critiques.
* Fingerprinting : Validation croisée de l'IP et de l'User-Agent pour empêcher le vol de session.
* Zéro "Hardcoding" : Toutes les clés de session sont configurables par injection.
* Protection CSRF : Générateur et validateur de tokens sécurisés intégrés.
## Initialisation
Contrairement aux versions précédentes, la classe s'instancie avec une configuration dynamique.
```php
use Magepattern\Component\HTTP\Session;

$config = [
    'ip_key'   => 'mp_user_ip',    // Nom de la clé stockée en session
    'csrf_key' => 'mp_form_token'  // Nom de la clé pour le CSRF
];

// Instanciation : (SSL_Enabled, Cookie_Name, Config_Array)
$session = new Session(true, 'MP_SID', $config);

// Démarrage avec une durée de vie de 1 heure (3600s)
$session->start(3600);
```
## Sécurité & Fingerprinting
La classe génère une empreinte numérique (Fingerprint) dès l'ouverture. Si un pirate tente d'utiliser le cookie de session depuis une autre IP ou un autre navigateur, la session est immédiatement détruite.
## Protection CSRF
Le système de jetons (tokens) permet de valider que les formulaires proviennent bien de votre site.
1. Générer un jeton (Vue)

```php
<input type="hidden" name="token" value="<?= $session->getToken(); ?>">
```
2. Valider un jeton (Contrôleur)

```php
if ($session->validateToken($_POST['token'])) {
    // Requête légitime
}
```

## Référence des Méthodes
`get(string $key, mixed $default = null): mixed`
Récupère une donnée en session. Retourne $default si la clé n'existe pas.

`set(string $key, mixed $value): void`
Définit une donnée en session (démarre la session automatiquement si nécessaire).

`regenerate(bool $deleteOldSession = true): string`
Régénère l'identifiant de session. Note : Il est crucial d'appeler cette méthode dès qu'un utilisateur change de statut (ex: passage de visiteur à membre connecté).

## Exemple Complet : Flux de Connexion

```php
public function loginAction($email, $password) {
    if ($this->auth->verify($email, $password)) {
        // 1. Sécurisation immédiate
        $this->session->regenerate(true);
        
        // 2. Stockage des infos
        $this->session->set('user_id', $user->id);
        $this->session->set('logged_at', time());
        
        return true;
    }
    return false;
}
```