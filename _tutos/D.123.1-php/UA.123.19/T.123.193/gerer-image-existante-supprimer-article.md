---
layout: tuto
title: "Conserver l'image existante et supprimer un article"
sous_titre: "Gérer image_existante en édition et DELETE FROM articles via $_GET['supprimer']"
slug: "gerer-image-existante-supprimer-article"
permalink: /tutos/gerer-image-existante-supprimer-article/
tuto_id: "T.123.193"
ua: "UA.123.19"
type: "tuto-sequence"
etape: 9032
version: "normal"
nav_order: 3
---

## 1. Objectif
Éviter d'écraser l'image actuelle d'un article lors de sa modification sans nouvel envoi de fichier, puis implémenter la suppression d'article avec la confirmation JavaScript déjà en place.

## 2. Prérequis
- Avoir terminé l'upload d'image dans `articles/form.php` (`T.123.192`).
- Disposer du script de confirmation `src/js/admin.js` (créé en S8).

## 3. Fichiers de départ
- `src/admin/articles/form-template.php`, `form.php`, `liste.php` et `liste-template.php` — Fichiers issus des étapes `T.124.241` à `T.123.192`.
- [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/js/admin.js) — Script global écoutant `.js-confirm-delete`.
- [`src/admin/categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste.php) — Modèle de suppression sécurisée PDO + PRG.

## 4. Notions Essentielles

### 4.1 Champ caché `hidden` pour mémoriser une valeur d'édition
Quand un champ `<input type="file">` reste vide pendant une modification, le formulaire n'envoie aucun nom de fichier. Un champ `<input type="hidden" name="image_existante">` transmet l'ancien nom pour le conserver.

```html
<input type="hidden" name="image_existante" value="<?= htmlspecialchars($image_existante, ENT_QUOTES, 'UTF-8') ?>">
```

### 4.2 Réutiliser `.js-confirm-delete` sur les articles
Comme `admin.js` écoute déjà toutes les balises portant `.js-confirm-delete` et `data-confirm`, aucune ligne JavaScript supplémentaire n'est nécessaire pour protéger la suppression des articles.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter `image_existante` dans `articles/form-template.php` :** Ajoutez le champ caché dans le `<form>` et affichez le nom de l'image actuelle si elle existe :

```html
<input type="hidden" name="image_existante" value="<?= htmlspecialchars($image_existante, ENT_QUOTES, 'UTF-8') ?>">
```

```html
<?php if ($image_existante): ?>
    <p class="info-image-actuelle">Image actuelle : <?= htmlspecialchars($image_existante, ENT_QUOTES, 'UTF-8') ?></p>
<?php endif; ?>
```

2. **Étape 2 — Conserver `image_existante` dans `articles/form.php` :** Initialisez `$image_existante = "";`, renseignez `$image_existante = $article['image'];` en `GET`, puis en `POST` initialisez `$image_nom` avant le bloc `$_FILES` :

```php
$image_existante = trim($_POST['image_existante'] ?? '');
$image_nom = $image_existante !== '' ? $image_existante : 'article-example.png';
```

3. **Étape 3 — Ajouter la suppression PDO et le bouton dans `articles/liste*.php` :** Dans `src/admin/articles/liste.php`, ajoutez en haut juste après `require_once '../../db.php';` :

```php
if (isset($_GET['supprimer'])) {
    $idASupprimer = (int)$_GET['supprimer'];
    $stmtDel = $pdo->prepare("DELETE FROM articles WHERE id = :id");
    $stmtDel->execute(['id' => $idASupprimer]);

    header("Location: liste.php");
    exit();
}
```

   Dans `src/admin/articles/liste-template.php`, ajoutez le lien dans `.actions-table` et `<script defer src="../../js/admin.js"></script>` avant `</body>` :

```html
<a href="liste.php?supprimer=<?= (int)$article['id'] ?>"
   class="bouton-action bouton-supprimer js-confirm-delete"
   data-confirm="Voulez-vous vraiment supprimer cet article ?">
   Supprimer
</a>
```

**Résultat attendu :** Éditer le titre d'un article conserve son image ; cliquer sur **Supprimer** demande confirmation puis supprime l'article en base. Le CRUD complet Articles est opérationnel.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Préserver une ressource existante avec un champ `hidden` et finaliser un module CRUD relationnel complet avec upload sécurisé.
- **Livrable réel :** `src/admin/articles/form-template.php`, `src/admin/articles/form.php`, `src/admin/articles/liste.php` et `src/admin/articles/liste-template.php`
- **Solution formateur :** [`form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form-template.php) · [`form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form.php) · [`liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste.php) · [`liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste-template.php)

## 7. Glossaire
- **Champ `hidden` :** Champ HTML invisible qui retransmet une donnée existante lors d'un `POST`.
- **Suppression PDO :** Requête préparée `DELETE FROM ... WHERE id = :id` utilisant un identifiant entier `(int)`.
- **Réutilisation `.js-confirm-delete` :** Application du comportement JS de confirmation existant à une nouvelle page Admin.
