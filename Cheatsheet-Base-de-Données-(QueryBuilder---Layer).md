## 1. Constructeur : QueryBuilder
Sert uniquement à préparer la requête (getSql()) et à sécuriser les variables (getParams()). Ne contacte jamais la base de données.

### Lecture (SELECT)

Méthode | Syntaxe | Description
-- | -- | --
select() | ->select(['id', 'nom']) | Définit les colonnes (accepte array ou string).
from() | ->from('table', 'alias') | Table principale et son alias optionnel.
join() | ->join('table', 'alias', 'cond') | Jointure INNER.
leftJoin() | ->leftJoin('table', 'alias', 'cond') | Jointure LEFT.
where() | ->where('id = :id', ['id' => 5]) | Condition simple avec variable PDO sécurisée.
whereIn() | ->whereIn('id', [1, 2, 3]) | Clause IN automatique depuis un array PHP.
orderBy() | ->orderBy('date', 'DESC') | Tri classique.
orderByField() | ->orderByField('id', [3, 1, 2]) | Tri forcé selon l'ordre exact de l'array fourni.
limit() | ->limit(10, 0) | Limite et Offset (optionnel).

### Écriture (CRUD)

Méthode | Syntaxe | Description
-- | -- | --
insert() | ->insert('table', ['col' => 'val']) | Prépare une insertion depuis un array associatif.
update() | ->update('table', ['col' => 'val']) | Prépare une mise à jour (à coupler avec where).
delete() | ->delete('table') | Prépare une suppression (à coupler avec where).


###  Sortie (Finalisation)

Méthode | Description
-- | --
getSql() | Retourne la chaîne SQL complète sous forme de string.
getParams() | Retourne le tableau des paramètres propres pour PDO.

## 2. Exécuteur : Layer
Sert à exécuter le SQL sur le serveur et à gérer les erreurs internes.

Méthode | Retour | Description
-- | -- | --
getInstance() | Layer | Appelle le Singleton du Layer.
fetch() | array\|false | Récupère une seule ligne (tableau 1D).
fetchAll() | array\|false | Récupère plusieurs lignes (tableau 2D).
insert() | bool | Exécute une insertion sécurisée.
update() | bool | Exécute une mise à jour sécurisée.
delete() | bool | Exécute une suppression sécurisée.
exec() | int\|false | Exécute du SQL brut statique (sans array de paramètres).

### Transactions

Méthode | Description
-- | --
beginTransaction() | Démarre la transaction (retourne false si échec).
commit() | Valide et sauvegarde définitivement toutes les requêtes.
rollBack() | Annule toutes les requêtes depuis le beginTransaction().
lastInsertId() | Retourne l'ID généré par le dernier insert() ou exec() réussi.

## 3. Snippets Express (Copier/Coller)
1. Récupérer une liste filtrée

```php
$qb = (new QueryBuilder())->select('*')->from('mc_users')->where('active = 1');
$utilisateurs = Layer::getInstance()->fetchAll($qb->getSql(), $qb->getParams());
```

2. Ajouter une ligne

```php
$qb = (new QueryBuilder())->insert('mc_users', ['nom' => 'Doe', 'role' => 'admin']);
$succes = Layer::getInstance()->insert($qb->getSql(), $qb->getParams());
```

3. Modifier avec une condition

```php
$qb = (new QueryBuilder())->update('mc_users', ['role' => 'user'])->where('id = :id', ['id' => 12]);
$succes = Layer::getInstance()->update($qb->getSql(), $qb->getParams());
```




