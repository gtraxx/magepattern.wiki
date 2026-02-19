Rôle de la classe : Le QueryBuilder ne se connecte jamais à la base de données. Son unique fonction est de construire dynamiquement une chaîne de requête ($query) et un tableau de paramètres sécurisés ($params) pour les transmettre au Layer.

**Namespace** : `Magepattern\Component\Database\QueryBuilder`

1. Lecture de données (SELECT)
A. Récupérer un enregistrement unique (fetch)
Idéal pour afficher une fiche produit détaillée ou vérifier l'existence d'un utilisateur. La méthode fetch() du Layer retourne un tableau simple à une dimension (ou false en cas d'erreur/absence).

```php
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;

$qb = (new QueryBuilder())
    ->select(['id_user', 'firstname', 'email', 'role'])
    ->from('mc_users')
    ->where('id_user = :id', ['id' => 42])
    ->limit(1);

$query = $qb->getSql();
$params = $qb->getParams();

$user = Layer::getInstance()->fetch($query, $params);

if ($user) {
    echo "Bonjour " . $user['firstname'];
}
```

B. Récupérer une liste d'enregistrements (fetchAll)
Indispensable pour les catalogues, les listes avec filtres dynamiques (whereIn) et les tris spécifiques (orderByField). Le Layer retourne un tableau multidimensionnel.

```php
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;

$categoriesRequises = [10, 15, 22]; // Tableau PHP classique

$qb = (new QueryBuilder())
    ->select(['p.id_product', 'p.reference_p', 'pc.name_p', 'c.id_cat'])
    ->from('mc_catalog_product', 'p')
    ->join('mc_catalog_product_content', 'pc', 'p.id_product = pc.id_product')
    ->join('mc_catalog', 'c', 'p.id_product = c.id_product')
    ->where('pc.published_p = 1')
    ->whereIn('c.id_cat', $categoriesRequises) // Génère IN (:in_0, :in_1, :in_2)
    ->orderBy('p.price_p', 'DESC');

$query = $qb->getSql();
$params = $qb->getParams();

$products = Layer::getInstance()->fetchAll($query, $params);

foreach ($products as $product) {
    echo $product['name_p'] . "<br>";
}
```

2. Modification de données (CRUD)
Pour l'écriture, vous passez directement vos tableaux PHP associatifs (['colonne' => 'valeur']) au constructeur. Le QueryBuilder crée automatiquement les marqueurs (ex: :ins_0, :upd_1) pour bloquer toute injection SQL.

C. Insérer des données (insert)
Utilisez cette méthode pour créer de nouvelles entrées. Le Layer retourne un booléen (true ou false).

```php
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;

$nouveauProduit = [
    'price_p'       => 29.99,
    'reference_p'   => 'TSHIRT-RED',
    'price_promo_p' => 24.99,
    'date_register' => date('Y-m-d H:i:s')
];

$qb = (new QueryBuilder())->insert('mc_catalog_product', $nouveauProduit);

$query = $qb->getSql();
$params = $qb->getParams();

if (Layer::getInstance()->insert($query, $params)) {
    // Optionnel : Récupérer l'ID généré par la base de données
    $newId = Layer::getInstance()->lastInsertId();
    echo "Produit créé avec l'ID $newId";
}
```

D. Mettre à jour des données (update)
Modifie une ou plusieurs lignes existantes. N'oubliez jamais d'ajouter une condition where() pour ne pas altérer toute la table.

```php
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;

$miseAJour = [
    'published_p' => 0,
    'seo_title_p' => 'T-shirt Rouge (Rupture)'
];

$qb = (new QueryBuilder())
    ->update('mc_catalog_product_content', $miseAJour)
    ->where('id_product = :id_product', ['id_product' => 105])
    ->where('id_lang = :id_lang', ['id_lang' => 1]);

$query = $qb->getSql();
$params = $qb->getParams();

if (Layer::getInstance()->update($query, $params)) {
    echo "Contenu mis à jour avec succès.";
}
```

E. Supprimer des données (delete)
Supprime des lignes de la base de données. Très pratique à combiner avec whereIn pour des nettoyages de masse en toute sécurité.

```php
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;

$imagesObsolètes = [401, 402, 403, 405];

$qb = (new QueryBuilder())
    ->delete('mc_catalog_product_img')
    ->whereIn('id_img', $imagesObsolètes);

$query = $qb->getSql();
$params = $qb->getParams();

if (Layer::getInstance()->delete($query, $params)) {
    echo "Images supprimées de la base.";
}
```

3. Exécuter une Transaction (Multi-requêtes)
Les transactions permettent d'exécuter plusieurs requêtes à la suite en garantissant que soit tout s'enregistre, soit rien ne s'enregistre. C'est indispensable lors de la création d'éléments liés (ex: créer un produit, récupérer son nouvel ID, puis créer ses contenus par langue).

Dans ce cas, on utilise le bloc try...catch couplé aux méthodes beginTransaction(), commit() et rollBack() du Layer. Le QueryBuilder est appelé à chaque étape pour préparer les données.

```php
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;
use Magepattern\Component\Debug\Logger;

$layer = Layer::getInstance();

// 1. Démarrage de la transaction
if (!$layer->beginTransaction()) {
    echo "Impossible de démarrer la transaction.";
    return false;
}

try {
    // ÉTAPE A : Création du produit (Table parent)
    $paramsProduit = [
        'reference_p' => 'MAGE-001',
        'price_p'     => 19.99
    ];

    $qbProduit = (new QueryBuilder())->insert('mc_catalog_product', $paramsProduit);
    $query = $qbProduit->getSql();
    $params = $qbProduit->getParams();

    // On vérifie le retour du Layer. Si c'est false, on déclenche manuellement une erreur.
    if (!$layer->insert($query, $params)) {
        throw new \Exception("Échec lors de la création du produit parent.");
    }

    // Récupération du nouvel ID généré par la base de données
    $nouveauProduitId = $layer->lastInsertId();

    // ÉTAPE B : Création du contenu lié (Table enfant)
    $paramsContenu = [
        'id_product' => $nouveauProduitId, // On utilise l'ID tout juste généré
        'id_lang'    => 1,
        'name_p'     => 'T-shirt Magepattern'
    ];

    $qbContenu = (new QueryBuilder())->insert('mc_catalog_product_content', $paramsContenu);
    $queryContenu = $qbContenu->getSql();
    $paramsContenuExec = $qbContenu->getParams();

    if (!$layer->insert($queryContenu, $paramsContenuExec)) {
        throw new \Exception("Échec lors de la création du contenu du produit.");
    }

    // 2. Validation finale : Tout s'est bien passé
    $layer->commit();
    echo "Produit complet créé avec succès !";

} catch (\Exception $e) {
    // 3. Annulation : En cas d'erreur à n'importe quelle étape, on efface tout
    $layer->rollBack();
    
    // Le Logger centralise l'erreur (si le Layer ne l'a pas déjà fait)
    Logger::getInstance()->log("Transaction annulée : " . $e->getMessage(), 'database', 'error');
    
    echo "Une erreur est survenue, aucune donnée n'a été insérée.";
}
```

4. Exécuter une Transaction Complexe (Hybride)
Il arrive que l'on doive exécuter des transactions très spécifiques (ex: création de tables temporaires, requêtes imbriquées). Dans ce cas, on utilise le Layer pour exécuter les requêtes SQL brutes de structure, et le QueryBuilder pour générer les requêtes de données dynamiques.

Exemple : Génération d'une table temporaire de pages aléatoires

```php
use Magepattern\Component\Database\QueryBuilder;
use Magepattern\Component\Database\Layer;
use Magepattern\Component\Debug\Logger;

$layer = Layer::getInstance();
$params = ['iso' => 'fr', 'ids' => [14, 25, 33]];

// 1. Démarrage
if (!$layer->beginTransaction()) {
    return false; 
}

try {
    // 2. Requêtes de structure : Exécution directe en SQL brut
    if ($layer->exec('CREATE TEMPORARY TABLE page_map (row_id int not NULL primary key, random_id int not null)') === false) throw new \Exception('TMP map failed');
    if ($layer->exec('CREATE TEMPORARY TABLE random_ids (rand_id int auto_increment not NULL primary key, gen_id int not null)') === false) throw new \Exception('TMP ids failed');
    if ($layer->exec('SET @id = 0') === false) throw new \Exception('SET failed');

    // 3. Requête dynamique : INSERT ... SELECT
    $qbSelect = (new QueryBuilder())
        ->select(['@id := @id + 1', 'p.id_pages'])
        ->from('mc_cms_page', 'p')
        ->join('mc_cms_page_content', 'pc', 'p.id_pages = pc.id_pages')
        ->where('pc.published_pages = 1');

    // On concatène l'instruction INSERT avec le SELECT du QueryBuilder
    $queryInsertSelect = 'INSERT INTO page_map ' . $qbSelect->getSql();
    if (!$layer->insert($queryInsertSelect, $qbSelect->getParams())) {
        throw new \Exception('Insert Select failed');
    }

    // 4. Insertion multiple sécurisée
    $placeholders = implode(',', array_fill(0, count($params['ids']), '(?)'));
    $queryInsertIds = "INSERT INTO random_ids (gen_id) VALUES " . $placeholders;
    
    if (!$layer->insert($queryInsertIds, $params['ids'])) {
        throw new \Exception('Insert Ids failed');
    }

    // 5. Récupération finale
    $queryFinal = "SELECT rows.random_id FROM page_map as rows JOIN random_ids as ids ON(rows.row_id = ids.gen_id)";
    $results = $layer->fetchAll($queryFinal);

    if ($results === false) {
        throw new \Exception('Fetch failed');
    }

    // 6. Validation
    $layer->commit();
    return $results;

} catch (\Exception $e) {
    // 7. Annulation globale en cas de moindre échec
    $layer->rollBack();
    Logger::getInstance()->log("Transaction annulée : " . $e->getMessage(), "database", "error");
    return [];
}
```
