---
layout: tuto
title: "Structurer le tableau des catégories dans l'Admin"
sous_titre: "Construire table.table-admin avec thead, tbody et les actions Ajouter / Modifier / Supprimer"
slug: "structurer-tableau-categories-admin"
permalink: /tutos/structurer-tableau-categories-admin/
tuto_id: "T.122.131"
ua: "UA.122.13"
type: "tuto-sequence"
etape: 8030
version: "normal"
nav_order: 1
---

## 1. Objectif
Afficher la liste des catégories dans un tableau HTML sémantique (`<table>`) propre et relié aux actions d'administration (`Nouvelle Catégorie` et `Éditer`).

## 2. Prérequis
- Disposer du tableau `$categories` trié avec `nb_articles` dans `liste.php` (`T.124.141`).
- Connaître la boucle `foreach` et `htmlspecialchars()` en PHP.

## 3. Fichiers de départ
- `src/admin/categories/liste-template.php` — Vue préparée lors de la création de l'espace Admin (`T.125.161`).
- `src/admin/css/admin-style.css` ([voir sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/css/admin-style.css)) — Feuille de style Admin incluant les classes `.table-admin`, `.bouton-enregistrer` et `.bouton-action`.

## 4. Notions Essentielles

### 4.1 Structure sémantique d'un tableau HTML
Un tableau de données sépare toujours la ligne de titres (`<thead>` avec `<th>`) des lignes de données (`<tbody>` avec `<td>`).

```html
<table class="table-admin">
    <thead>
        <tr>
            <th>Nom</th>
            <th>Articles</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>PHP</td>
            <td>3 article(s)</td>
        </tr>
    </tbody>
</table>
```

### 4.2 Gérer le tableau vide avec `colspan`
Si la liste est vide, l'attribut `colspan="4"` fusionne les 4 colonnes sur une seule cellule d'information.

```html
<tr>
    <td colspan="4" class="cellule-vide">Aucune catégorie trouvée.</td>
</tr>
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter le bouton d'ajout :** Ouvrez `src/admin/categories/liste-template.php` et vérifiez le lien CSS `../css/admin-style.css`, puis ajoutez l'en-tête avec le bouton vers `form.php` :

```html
<div class="entete-formulaire">
    <div>
        <h1 class="titre-page">Gestion des Catégories</h1>
        <p class="texte-aide">Organisez le contenu de votre blog.</p>
    </div>
    <a href="form.php" class="bouton-enregistrer">Nouvelle Catégorie</a>
</div>
```

2. **Étape 2 — Construire le tableau `<table class="table-admin">` :** Ajoutez le tableau juste en dessous en échappant chaque sortie PHP et en reliant le bouton `Éditer` vers `form.php?id=...` :

```html
<table class="table-admin">
    <thead>
        <tr>
            <th>Nom de la catégorie</th>
            <th>Couleur</th>
            <th>Nombre d'articles</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        <?php if (count($categories) > 0): ?>
            <?php foreach ($categories as $cat): ?>
                <tr>
                    <td><strong><?= htmlspecialchars($cat['libelle'], ENT_QUOTES, 'UTF-8') ?></strong></td>
                    <td><?= htmlspecialchars(ucfirst($cat['couleur']), ENT_QUOTES, 'UTF-8') ?></td>
                    <td><?= (int)$cat['nb_articles'] ?> article(s)</td>
                    <td>
                        <div class="actions-table">
                            <a href="form.php?id=<?= (int)$cat['id'] ?>" class="bouton-action">Éditer</a>
                        </div>
                    </td>
                </tr>
            <?php endforeach; ?>
        <?php else: ?>
            <tr>
                <td colspan="4" class="cellule-vide">Aucune catégorie trouvée.</td>
            </tr>
        <?php endif; ?>
    </tbody>
</table>
```

3. **Étape 3 — Tester dans le navigateur :** Ouvrez `http://localhost:8000/admin/` et vérifiez l'affichage des colonnes et des styles Admin.

**Résultat attendu :** Les catégories de la base s'affichent dans un tableau aligné, trié alphabétiquement, avec leur couleur et le nombre d'articles.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Structurer un tableau HTML dynamique avec `<thead>`, `<tbody>`, `foreach` et `colspan`.
- **Livrable réel :** `src/admin/categories/liste-template.php`
- **Solution formateur :** [Voir `src/admin/categories/liste-template.php` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste-template.php)

## 7. Glossaire
- **Balise `<table>` :** Élément HTML dédié aux données structurées en lignes et colonnes.
- **`<thead>` et `<tbody>` :** Zones qui séparent l'en-tête fixe du corps des données d'un tableau.
- **Attribut `colspan` :** Attribut qui étend une cellule sur plusieurs colonnes.
