---
layout: tuto
title: "Supprimer une catégorie via $_GET['supprimer']"
sous_titre: "Exécuter DELETE FROM categories WHERE id = :id et rediriger vers liste.php"
slug: "supprimer-categorie-pdo"
permalink: /tutos/supprimer-categorie-pdo/
tuto_id: "T.124.262"
ua: "UA.124.26"
type: "tuto-sequence"
etape: 8051
version: "normal"
nav_order: 2
---

## 1. Objectif
Implémenter la suppression sécurisée d'une catégorie en PHP/PDO à partir du paramètre `?supprimer=` et ajouter le lien **Supprimer** dans le tableau d'administration.

## 2. Prérequis
- Avoir terminé la création et la modification de catégories (`T.124.261`).

## 3. Fichiers de départ
- `src/admin/categories/liste.php` — Liste des catégories (`T.124.141`).
- `src/admin/categories/liste-template.php` — Tableau HTML contenant le bouton `Éditer` (`T.122.131`).

## 4. Notions Essentielles

### 4.1 Supprimer en sécurité avec `(int)` et `DELETE` préparé
Comme l'identifiant arrive par l'URL (`$_GET['supprimer']`), il faut d'abord le forcer en entier avec `(int)` puis utiliser une requête préparée `DELETE`.

```php
if (isset($_GET['supprimer'])) {
    $idASupprimer = (int)$_GET['supprimer'];
    $stmtDel = $pdo->prepare("DELETE FROM tags WHERE id = :id");
    $stmtDel->execute(['id' => $idASupprimer]);

    header("Location: liste.php");
    exit();
}
```

### 4.2 Redirection PRG après suppression
Rediriger vers `liste.php` retire le paramètre `?supprimer=` de la barre d'adresse et rafraîchit aussitôt la liste à jour.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Traiter `?supprimer=` dans `liste.php` :** Ouvrez `src/admin/categories/liste.php` et ajoutez ce bloc juste après `require_once '../../db.php';` (avant la requête `SELECT`) :

```php
if (isset($_GET['supprimer'])) {
    $idASupprimer = (int)$_GET['supprimer'];
    $stmtDel = $pdo->prepare("DELETE FROM categories WHERE id = :id");
    $stmtDel->execute(['id' => $idASupprimer]);

    header("Location: liste.php");
    exit();
}
```

2. **Étape 2 — Ajouter le lien `Supprimer` dans `liste-template.php` :** Dans la cellule `.actions-table` de `src/admin/categories/liste-template.php`, ajoutez le lien juste après `Éditer` :

```html
<a href="liste.php?supprimer=<?= (int)$cat['id'] ?>" class="bouton-action bouton-supprimer">Supprimer</a>
```

3. **Étape 3 — Tester le cycle CRUD complet :** Créez une catégorie de test, modifiez-la puis cliquez sur **Supprimer**.

**Résultat attendu :** La catégorie disparaît immédiatement du tableau et de la base MySQL, et l'URL revient proprement sur `liste.php`.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Exécuter un `DELETE` préparé PDO depuis un paramètre `GET` et finaliser un module CRUD complet (*Create, Read, Update, Delete*).
- **Livrable réel :** `src/admin/categories/liste.php` et `src/admin/categories/liste-template.php`
- **Solution formateur :** [`src/admin/categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste.php) · [`src/admin/categories/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste-template.php)

## 7. Glossaire
- **`DELETE FROM` :** Requête SQL qui supprime un enregistrement ciblé par `WHERE`.
- **Transtypage `(int)` :** Conversion forcée d'une valeur vers un nombre entier sûr.
- **CRUD complet :** Ensemble des quatre opérations de gestion : Créer, Lire, Mettre à jour, Supprimer.
