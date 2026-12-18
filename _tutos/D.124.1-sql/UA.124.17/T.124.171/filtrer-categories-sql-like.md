---
layout: tuto
title: "Filtrer les catégories Admin avec LIKE"
sous_titre: "Lire $_GET['q'] et appliquer WHERE c.libelle LIKE :q dans categories/liste.php"
slug: "filtrer-categories-sql-like"
permalink: /tutos/filtrer-categories-sql-like/
tuto_id: "T.124.171"
ua: "UA.124.17"
type: "tuto-sequence"
etape: 11020
version: "normal"
nav_order: 1
---

## 1. Objectif
Démarrer l'évolution S11 du Blog depuis le **Sprint 10**, lire le mot-clé saisi dans `$_GET['q']`, filtrer les catégories en SQL avec l'opérateur `LIKE` et brancher la barre de recherche dans l'en-tête Admin.

> **Dossier de départ (Sprint 10) :** Ce premier tutoriel de codage du Blog en S11 démarre à partir de l'état validé du **[Sprint 10 (`sprint-10/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-10/src)** ([dépôt Sprint 10 complet]({{ site.depot_imitation_url }}/tree/main/sprint-10)).

## 2. Prérequis
- Avoir terminé la session S10 (`Authentification Admin` avec garde `check.php`).
- Connaître la lecture des paramètres `$_GET` et les requêtes préparées PDO (`UA.124.13`, `UA.124.14`).

## 3. Fichiers de départ
- **[Sprint 10 (`sprint-10/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-10/src)** — Dossier de départ complet de la session S11 :
  - [`src/admin/categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/categories/liste.php) — Contrôleur actuel listant toutes les catégories avec `COUNT(a.id)`.
  - [`src/admin/categories/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/categories/liste-template.php) — Vue contenant déjà une zone `<div class="barre-recherche">` dans l'en-tête.
  - [`src/admin/categories/form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/categories/form-template.php) — Gabarit du formulaire catégorie partageant le même en-tête.

## 4. Notions Essentielles

### 4.1 Lire une recherche envoyée en `GET`
Une barre de recherche utilise la méthode `GET` pour placer le mot-clé dans l'URL (par exemple `?q=Dev`). On lit `$_GET['q']` et on enlève les espaces inutiles avec `trim()`.

```php
<?php
$q = trim($_GET['q'] ?? '');
?>
```

### 4.2 Rechercher une partie d'un texte avec `LIKE` et les jokers `%`
En SQL, l'opérateur `=` cherche une égalité exacte. L'opérateur `LIKE` avec le joker `%` avant et après le mot cherche toutes les lignes qui **contiennent** ce fragment. Avec PDO, on garde le paramètre nommé `:q` et on place les `%` dans le tableau `execute()`.

```php
<?php
$sql = "SELECT id, libelle FROM categories WHERE libelle LIKE :q";
$stmt = $pdo->prepare($sql);
$stmt->execute(['q' => '%' . $q . '%']);
?>
```

Quand la requête contient déjà `GROUP BY`, la clause `WHERE` se place toujours **avant** `GROUP BY`.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Lire `$_GET['q']` et filtrer la requête SQL :** Ouvrez `src/admin/categories/liste.php` (issu du **Sprint 10**) et remplacez la requête fixe par la requête préparée conditionnelle (avec `WHERE c.libelle LIKE :q` avant `GROUP BY c.id` si `$q !== ''`) :

```php
// Paramètre de recherche S11
$q = trim($_GET['q'] ?? '');

// Récupération des catégories avec le nombre d'articles (filtrée si recherche active)
$sql = "
    SELECT c.*, COUNT(a.id) AS nb_articles
    FROM categories c
    LEFT JOIN articles a ON c.id = a.categorie_id
";
$params = [];

if ($q !== '') {
    $sql .= " WHERE c.libelle LIKE :q";
    $params['q'] = '%' . $q . '%';
}

$sql .= " GROUP BY c.id ORDER BY c.libelle ASC";

$stmt = $pdo->prepare($sql);
$stmt->execute($params);
$categories = $stmt->fetchAll();
```

2. **Étape 2 — Transformer l'en-tête en formulaire `GET` dans `categories/liste-template.php` :** Remplacez `<div class="barre-recherche">...</div>` dans `src/admin/categories/liste-template.php` par ce formulaire qui conserve la saisie `$q` et propose un lien **Réinitialiser** :

```html
            <form method="GET" action="liste.php" class="barre-recherche">
                <input type="search" name="q" value="<?= htmlspecialchars($q, ENT_QUOTES, 'UTF-8') ?>" placeholder="Rechercher une catégorie...">
                <button type="submit" class="bouton-action">Rechercher</button>
                <a href="liste.php" class="bouton-action js-reset-filtres">Réinitialiser</a>
            </form>
```

3. **Étape 3 — Relier aussi la barre du haut dans `categories/form-template.php` :** Dans `src/admin/categories/form-template.php`, remplacez `<div class="barre-recherche">...</div>` par le formulaire `<form method="GET" action="liste.php" class="barre-recherche">` :

```html
            <form method="GET" action="liste.php" class="barre-recherche">
                <input type="search" name="q" placeholder="Rechercher une catégorie...">
            </form>
```

4. **Étape 4 — Tester la recherche dans le navigateur :** Connectez-vous sur `http://localhost:8000/admin/categories/liste.php`, saisissez `UI` puis cliquez sur **Rechercher**. Cliquez ensuite sur **Réinitialiser**.

**Résultat attendu :** L'URL passe à `?q=UI`, seule la catégorie `UI / UX` s'affiche avec son nombre d'articles juste et le mot `UI` reste écrit dans le champ. Cliquer sur **Réinitialiser** recharge toutes les catégories.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Lire un critère de recherche `GET` en PHP et filtrer une requête SQL groupée avec `LIKE` et les jokers `%`.
- **Livrable réel :** `src/admin/categories/liste.php`, `src/admin/categories/liste-template.php` et `src/admin/categories/form-template.php`
- **Solution formateur :** [`categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/categories/liste.php) · [`categories/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/categories/liste-template.php) · [`categories/form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/categories/form-template.php)

## 7. Glossaire
- **Opérateur `LIKE` :** Mot-clé SQL permettant de rechercher un motif de texte au lieu d'une correspondance exacte.
- **Jokers `%` :** Caractères spéciaux SQL qui représentent zéro ou plusieurs caractères avant ou après le mot recherché.
- **Recherche `GET` :** Envoi d'un critère de filtrage dans l'URL (`?q=...`), pratique pour garder la page partageable et actualisable.
