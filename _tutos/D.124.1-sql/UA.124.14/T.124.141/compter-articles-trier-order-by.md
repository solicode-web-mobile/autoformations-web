---
layout: tuto
title: "Compter les articles par catégorie et trier avec ORDER BY"
sous_titre: "Écrire la requête LEFT JOIN, GROUP BY et ORDER BY c.libelle ASC dans liste.php"
slug: "compter-articles-trier-order-by"
permalink: /tutos/compter-articles-trier-order-by/
tuto_id: "T.124.141"
ua: "UA.124.14"
type: "tuto-sequence"
etape: 8020
version: "normal"
nav_order: 1
---

## 1. Objectif
Extraire toutes les catégories de la base MySQL dans l'espace Admin, compter leurs articles associés avec `LEFT JOIN` et les trier par ordre alphabétique.

## 2. Prérequis
- Avoir créé l'espace `admin/` et le fichier initial des catégories (`T.125.161`).
- Connaître `JOIN` et `SELECT` avec PDO (`UA.124.12`).

## 3. Fichiers de départ
- `src/admin/categories/liste.php` — Contrôleur créé lors de la séparation Public/Admin (`T.125.161`).
- `src/db.php` ([voir sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-07/src/db.php)) — Connexion PDO prête à être incluse via `require_once '../../db.php'`.

## 4. Notions Essentielles

### 4.1 Inclure les lignes sans correspondance avec `LEFT JOIN` et `COUNT`
Un `INNER JOIN` cache les catégories qui ont `0` article. Un `LEFT JOIN` garde toutes les catégories de gauche, même si aucun article ne leur est lié. `COUNT(a.id)` compte alors `0` au lieu de les masquer.

```sql
SELECT c.libelle, COUNT(a.id) AS nb_articles
FROM categories c
LEFT JOIN articles a ON c.id = a.categorie_id
GROUP BY c.id;
```

### 4.2 Trier avec `ORDER BY ASC`
La clause `ORDER BY colonne ASC` range les résultats par ordre alphabétique croissant (de `A` à `Z`).

```sql
SELECT libelle FROM categories ORDER BY libelle ASC;
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ouvrir le contrôleur :** Ouvrez le fichier `src/admin/categories/liste.php` créé en `T.125.161` et vérifiez la présence de `require_once '../../db.php';`.

2. **Étape 2 — Écrire la requête d'agrégation et de tri :** Remplacez la requête SQL dans `src/admin/categories/liste.php` pour compter les articles et trier par nom :

```php
<?php
require_once '../../db.php';

$sql = "
    SELECT c.*, COUNT(a.id) AS nb_articles
    FROM categories c
    LEFT JOIN articles a ON c.id = a.categorie_id
    GROUP BY c.id
    ORDER BY c.libelle ASC
";
$stmt = $pdo->query($sql);
$categories = $stmt->fetchAll();

require 'liste-template.php';
?>
```

3. **Étape 3 — Vérifier dans le navigateur :** Ouvrez `http://localhost:8000/admin/` (ou exécutez temporairement `var_dump($categories);` avant `require 'liste-template.php';`) pour contrôler que chaque catégorie contient bien la clé `nb_articles`.

**Résultat attendu :** `$categories` contient toutes les catégories triées de `A` à `Z`, avec le compteur `nb_articles` exact (y compris `0`).

## 6. Bilan & Livrable
- **Vous savez maintenant :** Combiner `LEFT JOIN`, `COUNT()`, `GROUP BY` et `ORDER BY ASC` en PDO.
- **Livrable réel :** `src/admin/categories/liste.php`
- **Solution formateur :** [Voir `src/admin/categories/liste.php` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste.php)

## 7. Glossaire
- **`LEFT JOIN` :** Jointure SQL qui garde toutes les lignes de la table de gauche même sans correspondance à droite.
- **`GROUP BY` :** Clause SQL qui regroupe les lignes par identifiant pour exécuter un calcul comme `COUNT()`.
- **`ORDER BY ASC` :** Tri SQL croissant (alphabétique ou numérique).
