---
layout: tuto
title: "Joindre catégories et auteurs et alimenter les listes select"
sous_titre: "Extraire les relations multi-tables pour articles/liste*.php et préparer $categories / $auteurs"
slug: "joindre-categories-auteurs-select"
permalink: /tutos/joindre-categories-auteurs-select/
tuto_id: "T.124.241"
ua: "UA.124.24"
type: "tuto-sequence"
etape: 9020
version: "normal"
nav_order: 1
---

## 1. Objectif
Afficher les noms lisibles de la catégorie et de l'auteur dans le tableau des articles grâce aux jointures SQL, puis charger `$categories` et `$auteurs` pour préparer les menus déroulants du formulaire.

## 2. Prérequis
- Disposer de `src/admin/articles/liste.php` et `liste-template.php` (`T.124.151`).
- Connaître `JOIN` et `AS` en SQL (`UA.124.12`).

## 3. Fichiers de départ
- `src/admin/articles/liste.php` et `liste-template.php` — Fichiers créés à l'étape `T.124.151`.
- [`src/db.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/db.php) — Connexion PDO prête à être incluse.
- [`src/database.sql`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/database.sql) — Relations `categorie_id` et `auteur_id` sur `articles`.
- [`src/admin/css/admin-style.css`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/css/admin-style.css) — Styles Admin (`.table-admin`, `.sous-titre-article`).

## 4. Notions Essentielles

### 4.1 Joindre plusieurs tables avec alias (`AS`)
Un article stocke seulement `categorie_id` et `auteur_id`. Deux jointures `JOIN` permettent de récupérer directement les libellés associés. On renomme avec `AS` pour éviter toute ambiguïté.

```sql
SELECT a.titre, c.libelle AS categorie_nom, aut.prenom
FROM articles a
JOIN categories c ON a.categorie_id = c.id
JOIN auteurs aut ON a.auteur_id = aut.id;
```

### 4.2 Charger des listes de référence pour un formulaire
Pour construire un `<select>` HTML, le contrôleur PHP exécute une requête simple triée par nom avant d'inclure le gabarit.

```php
$categories = $pdo->query("SELECT id, libelle FROM categories ORDER BY libelle ASC")->fetchAll();
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter les deux jointures dans `articles/liste.php` :** Remplacez la requête SQL dans `src/admin/articles/liste.php` :

```php
$sql = "
    SELECT a.id, a.titre, a.date_creation, c.libelle AS categorie_libelle, aut.nom, aut.prenom
    FROM articles a
    JOIN categories c ON a.categorie_id = c.id
    JOIN auteurs aut ON a.auteur_id = aut.id
    ORDER BY a.date_creation DESC
";
$stmt = $pdo->query($sql);
$articles = $stmt->fetchAll();
```

2. **Étape 2 — Afficher auteur, catégorie et date dans `articles/liste-template.php` :** Mettez à jour l'en-tête (`Titre de l'article`, `Catégorie`, `Date de création`, `Actions`) et chaque ligne du tableau :

```html
<table class="table-admin">
    <thead>
        <tr>
            <th>Titre de l'article</th>
            <th>Catégorie</th>
            <th>Date de création</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        <?php if (count($articles) > 0): ?>
            <?php foreach ($articles as $article): ?>
                <tr>
                    <td>
                        <strong><?= htmlspecialchars($article['titre'], ENT_QUOTES, 'UTF-8') ?></strong><br>
                        <span class="sous-titre-article">
                            Par <?= htmlspecialchars($article['prenom'] . ' ' . $article['nom'], ENT_QUOTES, 'UTF-8') ?>
                        </span>
                    </td>
                    <td><?= htmlspecialchars($article['categorie_libelle'], ENT_QUOTES, 'UTF-8') ?></td>
                    <td><?= htmlspecialchars(date('d M Y', strtotime($article['date_creation'])), ENT_QUOTES, 'UTF-8') ?></td>
                    <td>
                        <div class="actions-table">
                            <a href="form.php?id=<?= (int)$article['id'] ?>" class="bouton-action">Éditer</a>
                        </div>
                    </td>
                </tr>
            <?php endforeach; ?>
        <?php else: ?>
            <tr>
                <td colspan="4" class="cellule-vide">Aucun article trouvé.</td>
            </tr>
        <?php endif; ?>
    </tbody>
</table>
```

3. **Étape 3 — Préparer `$categories` et `$auteurs` dans `articles/form.php` :** Créez `src/admin/articles/form.php` en extrayant dès maintenant les deux listes pour le futur formulaire :

```php
<?php
require_once '../../db.php';

$stmtCat = $pdo->query("SELECT id, libelle FROM categories ORDER BY libelle ASC");
$categories = $stmtCat->fetchAll();

$stmtAut = $pdo->query("SELECT id, nom, prenom FROM auteurs ORDER BY nom ASC");
$auteurs = $stmtAut->fetchAll();
?>
```

**Résultat attendu :** `admin/articles/liste.php` affiche pour chaque article son titre, son auteur complet, sa catégorie et sa date, et `form.php` dispose de `$categories` et `$auteurs`.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Extraire des données multi-tables via `JOIN` + `AS` et alimenter des listes relationnelles pour des balises `<select>`.
- **Livrable réel :** `src/admin/articles/liste.php`, `src/admin/articles/liste-template.php` et `src/admin/articles/form.php`
- **Solution formateur :** [`src/admin/articles/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste.php) · [`src/admin/articles/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste-template.php) · [`src/admin/articles/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form.php)

## 7. Glossaire
- **`JOIN` multiples :** Enchaînement de plusieurs clauses `JOIN` pour relier une table à plusieurs tables parentes.
- **Alias SQL (`AS`) :** Nom court ou explicite donné à une colonne ou table dans une requête.
- **Liste déroulante dynamique :** Balise `<select>` dont les `<option>` viennent directement d'une table MySQL.
