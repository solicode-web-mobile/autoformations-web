---
layout: tuto
title: "Ajouter la liste de couleurs et le mode édition"
sous_titre: "Configurer select couleur_categorie et adapter le bouton entre création et mise à jour"
slug: "ajouter-select-couleurs-edition"
permalink: /tutos/ajouter-select-couleurs-edition/
tuto_id: "T.122.133"
ua: "UA.122.13"
type: "tuto-sequence"
etape: 8032
version: "normal"
nav_order: 3
---

## 1. Objectif
Compléter `form-template.php` avec une liste déroulante `<select>` pour la couleur et adapter l'interface selon le mode création ou modification (`?id=`).

## 2. Prérequis
- Avoir créé `src/admin/categories/form-template.php` avec le champ `nom_categorie` (`T.122.132`).

## 3. Fichiers de départ
- `src/admin/categories/form-template.php` — Formulaire créé à l'étape précédente (`T.122.132`).

## 4. Notions Essentielles

### 4.1 Liste déroulante `<select>` et option présélectionnée
La balise `<select>` propose un choix fermé d'options `<option>`. En édition, l'attribut `selected` coche la valeur actuelle issue de la base de données.

```html
<select name="statut" required>
    <option value="actif" <?= $statut === 'actif' ? 'selected' : '' ?>>Actif</option>
    <option value="brouillon" <?= $statut === 'brouillon' ? 'selected' : '' ?>>Brouillon</option>
</select>
```

### 4.2 Un seul gabarit pour créer et modifier
Tester l'identifiant `$id` permet d'utiliser le même fichier HTML pour l'ajout (`$id` vide) et la mise à jour (`$id` entier).

```html
<button type="submit"><?= $id ? 'Mettre à jour' : 'Enregistrer' ?></button>
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Adapter le titre et l'action du formulaire :** Ouvrez `src/admin/categories/form-template.php` et mettez à jour `<title>`, le `<h1>` et l'attribut `action` du `<form>` pour conserver `?id=` en édition :

```html
<title><?= $id ? 'Modifier' : 'Ajouter' ?> une Catégorie - Admin Mon Blog</title>
```

```html
<h1 class="titre-page"><?= $id ? 'Modifier la catégorie' : 'Ajouter une Catégorie' ?></h1>
```

```html
<form action="form.php<?= $id ? '?id=' . (int)$id : '' ?>" method="POST" class="carte-formulaire">
```

2. **Étape 2 — Ajouter le champ `<select>` de couleur :** Juste après le `.groupe-champ` de `nom_categorie`, ajoutez le groupe `couleur_categorie` avec les 6 couleurs autorisées :

```html
<div class="groupe-champ">
    <label for="couleur_categorie">Couleur <span class="etoile-obligatoire">*</span></label>
    <select id="couleur_categorie" name="couleur_categorie" class="champ-select" required>
        <option value="" disabled <?= empty($couleur) ? 'selected' : '' ?>>Sélectionnez une couleur</option>
        <option value="bleu" <?= $couleur === 'bleu' ? 'selected' : '' ?>>Bleu</option>
        <option value="rose" <?= $couleur === 'rose' ? 'selected' : '' ?>>Rose</option>
        <option value="emeraude" <?= $couleur === 'emeraude' ? 'selected' : '' ?>>Émeraude</option>
        <option value="violet" <?= $couleur === 'violet' ? 'selected' : '' ?>>Violet</option>
        <option value="orange" <?= $couleur === 'orange' ? 'selected' : '' ?>>Orange</option>
        <option value="vert" <?= $couleur === 'vert' ? 'selected' : '' ?>>Vert</option>
    </select>
</div>
```

3. **Étape 3 — Adapter le bouton de validation :** Remplacez le libellé fixe du bouton `submit` dans `.pied-formulaire` :

```html
<button type="submit" class="bouton-enregistrer">
    <?= $id ? 'Mettre à jour' : 'Enregistrer' ?>
</button>
```

**Résultat attendu :** Le gabarit affiche *Ajouter une Catégorie / Enregistrer* sans `$id`, et *Modifier la catégorie / Mettre à jour* avec la bonne couleur sélectionnée si `$id` est présent.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Réutiliser une seule vue `<form>` pour la création et la modification avec `<select>` dynamique.
- **Livrable réel :** `src/admin/categories/form-template.php`
- **Solution formateur :** [Voir `src/admin/categories/form-template.php` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/form-template.php)

## 7. Glossaire
- **Balise `<select>` :** Champ HTML affichant une liste fermée de choix `<option>`.
- **Attribut `selected` :** Attribut HTML qui marque l'option active par défaut.
- **Mode édition :** État du formulaire préchargé avec les valeurs existantes d'un enregistrement `?id=`.
