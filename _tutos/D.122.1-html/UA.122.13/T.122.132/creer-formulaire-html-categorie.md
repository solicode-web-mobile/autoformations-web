---
layout: tuto
title: "Créer le formulaire HTML de saisie catégorie"
sous_titre: "Construire form-template.php avec method POST, champ nom_categorie et valeur pré-remplie"
slug: "creer-formulaire-html-categorie"
permalink: /tutos/creer-formulaire-html-categorie/
tuto_id: "T.122.132"
ua: "UA.122.13"
type: "tuto-sequence"
etape: 8031
version: "normal"
nav_order: 2
---

## 1. Objectif
Créer la vue du formulaire HTML de création et d'édition des catégories avec la méthode `POST`, un champ obligatoire et une zone d'erreur échappée.

## 2. Prérequis
- Disposer de la vue tableau `liste-template.php` avec les liens vers `form.php` (`T.122.131`).

## 3. Fichiers de départ
- `src/admin/categories/liste-template.php` — Modèle HTML Admin de référence pour reprendre la barre latérale et l'en-tête.
- `src/admin/css/admin-style.css` ([voir sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/css/admin-style.css)) — Feuille de style contenant `.carte-formulaire`, `.groupe-champ`, `.champ-texte` et `.alerte-erreur`.

## 4. Notions Essentielles

### 4.1 Différence entre `GET` et `POST` pour un formulaire
Un formulaire qui crée ou modifie des données en base utilise `method="POST"`. Les valeurs envoyées restent dans le corps de la requête HTTP au lieu d'apparaître dans l'URL.

```html
<form action="traitement.php" method="POST">
    <label for="titre">Titre</label>
    <input type="text" id="titre" name="titre" required>
</form>
```

### 4.2 Conserver une saisie sécurisée avec `htmlspecialchars`
En cas d'erreur de validation ou en mode édition, l'attribut `value` réaffiche la variable PHP passée par `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`.

```html
<input type="text" name="nom" value="<?= htmlspecialchars($nom, ENT_QUOTES, 'UTF-8') ?>">
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le fichier de vue :** Créez `src/admin/categories/form-template.php` en reprenant la structure HTML (`<head>`, `<aside class="barre-laterale">`, `<header class="en-tete-haut">`) de `liste-template.php`.

2. **Étape 2 — Ajouter l'en-tête et le bloc d'erreur :** Dans `<main class="contenu-page">`, ajoutez le lien de retour vers `liste.php` et l'affichage de `$erreur` :

```html
<div class="entete-formulaire">
    <h1 class="titre-page">Ajouter une Catégorie</h1>
    <a href="liste.php" class="bouton-retour">Retour à la liste</a>
</div>

<?php if (!empty($erreur)): ?>
    <div class="alerte-erreur">
        <?= htmlspecialchars($erreur, ENT_QUOTES, 'UTF-8') ?>
    </div>
<?php endif; ?>
```

3. **Étape 3 — Créer le formulaire et le champ `nom_categorie` :** Ajoutez juste en dessous la balise `<form>` avec le champ texte obligatoire `nom_categorie` et le bouton d'envoi :

```html
<form action="form.php" method="POST" class="carte-formulaire">
    <div class="corps-formulaire">
        <div class="groupe-champ">
            <label for="nom_categorie">Nom de la catégorie <span class="etoile-obligatoire">*</span></label>
            <input type="text" id="nom_categorie" name="nom_categorie" class="champ-texte"
                   placeholder="Ex: Développement Web"
                   value="<?= htmlspecialchars($libelle ?? '', ENT_QUOTES, 'UTF-8') ?>" required>
            <p class="texte-aide">Ce nom sera affiché publiquement sur le blog.</p>
        </div>
    </div>

    <div class="pied-formulaire">
        <a href="liste.php" class="bouton-annuler">Annuler</a>
        <button type="submit" class="bouton-enregistrer">Enregistrer</button>
    </div>
</form>
```

**Résultat attendu :** Le fichier `src/admin/categories/form-template.php` est prêt à être complété par la liste des couleurs et relié au contrôleur `form.php`.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Créer un formulaire HTML sémantique en `method="POST"` avec `required` et pré-remplissage protégé.
- **Livrable réel :** `src/admin/categories/form-template.php`
- **Solution formateur :** [Voir `src/admin/categories/form-template.php` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/form-template.php)

## 7. Glossaire
- **Formulaire `POST` :** Méthode HTTP dédiée à l'envoi de données modifiant l'état du serveur.
- **Attribut `required` :** Contrainte HTML5 empêchant l'envoi natif d'un champ vide.
- **Échappement XSS :** Protection via `htmlspecialchars()` qui empêche l'exécution de HTML/JS dans les champs.
