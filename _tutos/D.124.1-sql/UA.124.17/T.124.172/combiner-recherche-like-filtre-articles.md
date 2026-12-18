---
layout: tuto
title: "Combiner recherche LIKE et filtre catégorie sur les articles"
sous_titre: "Construire $conditions[] avec AND et ajouter .barre-filtres dans articles/liste*.php"
slug: "combiner-recherche-like-filtre-articles"
permalink: /tutos/combiner-recherche-like-filtre-articles/
tuto_id: "T.124.172"
ua: "UA.124.17"
type: "tuto-sequence"
etape: 11021
version: "normal"
nav_order: 2
---

## 1. Objectif
Permettre de rechercher les articles par mot-clé dans le titre ou le contenu tout en les filtrant par catégorie grâce à un tableau `$conditions[]`, l'opérateur logique `AND` et la barre `.barre-filtres`.

## 2. Prérequis
- Avoir filtré les catégories avec `$_GET['q']` et `LIKE` (`T.124.171`).
- Maîtriser les jointures `JOIN` de `articles/liste.php` (`UA.124.24`).

## 3. Fichiers de départ
- [`src/admin/articles/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/articles/liste.php) — Contrôleur actuel des articles avec jointures sur `categories` et `auteurs`.
- [`src/admin/articles/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/articles/liste-template.php) — Vue actuelle du tableau des articles.
- [`src/admin/articles/form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/articles/form-template.php) — Vue du formulaire article partageant l'en-tête.

## 4. Notions Essentielles

### 4.1 Priorité logique et parenthèses autour de `OR`
En SQL, `AND` est prioritaire sur `OR`. Si l'on écrit `titre LIKE :q OR contenu LIKE :q AND categorie_id = 1`, SQL applique le filtre catégorie uniquement sur la seconde partie et renvoie des articles d'autres catégories dès que le titre correspond. Il faut toujours entourer le `OR` de parenthèses :

```sql
WHERE (a.titre LIKE :q_titre OR a.contenu LIKE :q_contenu)
  AND a.categorie_id = :categorie_id
```

### 4.2 Assembler dynamiquement des conditions avec `implode()`
Quand plusieurs filtres sont optionnels (mot-clé seul, catégorie seule, ou les deux ensemble), on ajoute chaque condition active dans un tableau `$conditions[]` et chaque valeur dans `$params[]`. Si `$conditions` n'est pas vide, `implode(" AND ", $conditions)` assemble proprement le `WHERE`.

```php
<?php
$conditions = [];
if ($q !== '') {
    $conditions[] = "(a.titre LIKE :q_titre OR a.contenu LIKE :q_contenu)";
}
if ($categorieId > 0) {
    $conditions[] = "a.categorie_id = :categorie_id";
}
if (!empty($conditions)) {
    $sql .= " WHERE " . implode(" AND ", $conditions);
}
?>
```

Avec PDO, on déclare deux paramètres distincts `:q_titre` et `:q_contenu` car un même marqueur nommé ne doit apparaître qu'une seule fois dans la requête.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Construire les filtres combinés dans `src/admin/articles/liste.php` :** Remplacez la requête fixe dans `src/admin/articles/liste.php` pour lire `$q` et `$categorieId`, charger `$categories` pour le menu déroulant et exécuter la requête dynamique filtrée :

```php
// Paramètres de recherche et de filtrage S11
$q = trim($_GET['q'] ?? '');
$categorieId = isset($_GET['categorie_id']) && $_GET['categorie_id'] !== '' ? (int)$_GET['categorie_id'] : 0;

// Récupération des catégories pour le filtre
$stmtCategories = $pdo->query("SELECT id, libelle FROM categories ORDER BY libelle ASC");
$categories = $stmtCategories->fetchAll();

// Construction sécurisée de la requête filtrée (100 % PDO préparé)
$conditions = [];
$params = [];

if ($q !== '') {
    $conditions[] = "(a.titre LIKE :q_titre OR a.contenu LIKE :q_contenu)";
    $params['q_titre'] = '%' . $q . '%';
    $params['q_contenu'] = '%' . $q . '%';
}

if ($categorieId > 0) {
    $conditions[] = "a.categorie_id = :categorie_id";
    $params['categorie_id'] = $categorieId;
}

$sql = "
    SELECT a.id, a.titre, a.date_creation, c.libelle AS categorie_libelle, aut.nom, aut.prenom
    FROM articles a
    JOIN categories c ON a.categorie_id = c.id
    JOIN auteurs aut ON a.auteur_id = aut.id
";

if (!empty($conditions)) {
    $sql .= " WHERE " . implode(" AND ", $conditions);
}

$sql .= " ORDER BY a.date_creation DESC";

$stmt = $pdo->prepare($sql);
$stmt->execute($params);
$articles = $stmt->fetchAll();
```

2. **Étape 2 — Ajouter la barre de recherche et `.barre-filtres` dans `articles/liste-template.php` :** Remplacez `<div class="barre-recherche">...</div>` en haut pour conserver `$categorieId` si un filtre est actif, puis insérez `<form class="barre-filtres">` juste au-dessus du `<table class="table-admin">` :

```html
            <form method="GET" action="liste.php" class="barre-recherche">
                <?php if ($categorieId > 0): ?>
                    <input type="hidden" name="categorie_id" value="<?= (int)$categorieId ?>">
                <?php endif; ?>
                <input type="search" name="q" value="<?= htmlspecialchars($q, ENT_QUOTES, 'UTF-8') ?>" placeholder="Rechercher un article...">
                <button type="submit" class="bouton-action">Rechercher</button>
            </form>
```

```html
            <!-- Barre de recherche et filtrage S11 -->
            <form method="GET" action="liste.php" class="barre-filtres">
                <input type="search" name="q" class="champ-texte champ-filtre-recherche"
                       value="<?= htmlspecialchars($q, ENT_QUOTES, 'UTF-8') ?>"
                       placeholder="Mot-clé dans le titre ou le contenu...">
                <select name="categorie_id" class="champ-select champ-filtre-select js-filtre-categorie">
                    <option value="">Toutes les catégories</option>
                    <?php foreach ($categories as $cat): ?>
                        <option value="<?= (int)$cat['id'] ?>" <?= $categorieId === (int)$cat['id'] ? 'selected' : '' ?>>
                            <?= htmlspecialchars($cat['libelle'], ENT_QUOTES, 'UTF-8') ?>
                        </option>
                    <?php endforeach; ?>
                </select>
                <div class="actions-filtres">
                    <button type="submit" class="bouton-enregistrer">Filtrer</button>
                    <a href="liste.php" class="bouton-annuler js-reset-filtres">Réinitialiser</a>
                </div>
            </form>
```

3. **Étape 3 — Relier la barre du haut dans `articles/form-template.php` :** Dans `src/admin/articles/form-template.php`, remplacez `<div class="barre-recherche">...</div>` par le formulaire `GET` :

```html
            <form method="GET" action="liste.php" class="barre-recherche">
                <input type="search" name="q" placeholder="Rechercher un article...">
            </form>
```

4. **Étape 4 — Tester les 3 cas dans le navigateur :** Sur `http://localhost:8000/admin/articles/liste.php`, testez un mot-clé seul, puis une catégorie seule, puis les deux ensemble (par exemple un mot du contenu combiné à `UI / UX` puis à `Développement`).

**Résultat attendu :** Chaque filtre fonctionne séparément et ensemble. Un article contenant le mot recherché mais appartenant à une autre catégorie n'apparaît pas lorsque `categorie_id` est sélectionné.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Construire une requête SQL préparée multi-critères avec `$conditions[]`, `implode(' AND ', ...)` et des parenthèses `OR` sécurisées, tout en synchronisant un formulaire HTML `GET`.
- **Livrable réel :** `src/admin/articles/liste.php`, `src/admin/articles/liste-template.php` et `src/admin/articles/form-template.php`
- **Solution formateur :** [`articles/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/articles/liste.php) · [`articles/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/articles/liste-template.php) · [`articles/form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/articles/form-template.php)

## 7. Glossaire
- **Combinaison `AND` / `OR` :** Association d'opérateurs SQL où des parenthèses isolent les conditions alternatives (`OR`) avant de les croiser avec `AND`.
- **`implode()` :** Fonction PHP qui relie les éléments d'un tableau en une seule chaîne avec un séparateur (ici `" AND "`).
- **Barre de filtres :** Formulaire `GET` regroupant champ texte, liste déroulante et bouton de réinitialisation au-dessus d'une liste Admin.
