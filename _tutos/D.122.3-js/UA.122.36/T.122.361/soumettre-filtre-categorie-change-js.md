---
layout: tuto
title: "Soumettre le filtre catégorie sur l'événement change"
sous_titre: "Écouter change sur .js-filtre-categorie et soumettre selectCategorie.form dans admin.js"
slug: "soumettre-filtre-categorie-change-js"
permalink: /tutos/soumettre-filtre-categorie-change-js/
tuto_id: "T.122.361"
ua: "UA.122.36"
type: "tuto-sequence"
etape: 11040
version: "normal"
nav_order: 1
---

## 1. Objectif
Automatiser l'envoi du formulaire de filtrage dans `src/js/admin.js` dès que l'administrateur choisit une catégorie dans le menu `.js-filtre-categorie`.

## 2. Prérequis
- Avoir créé la barre de filtres `.barre-filtres` et le menu `<select class="... js-filtre-categorie">` (`T.124.172`).
- Savoir protéger un sélecteur multi-pages avec une garde `if` (`T.122.341`).

## 3. Fichiers de départ
- [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/js/admin.js) — Script Admin contenant déjà `.js-confirm-delete` et `.js-form-login`.
- `src/admin/articles/liste-template.php` — Vue modifiée à l'étape précédente (`T.124.172`) contenant `.js-filtre-categorie` dans `<form class="barre-filtres">`.

## 4. Notions Essentielles

### 4.1 Accéder au formulaire parent avec `.form`
Tout champ ou liste `<select>` placé à l'intérieur d'une balise `<form>` possède en JavaScript une propriété native `.form`. Elle pointe directement vers son formulaire parent, sans sélecteur supplémentaire.

```javascript
const select = document.querySelector('.js-mon-filtre');
if (select && select.form) {
    // select.form représente la balise <form> qui le contient
}
```

### 4.2 Déclencher l'envoi sur l'événement `change`
Sur un `<select>`, l'événement `change` se déclenche dès que l'utilisateur clique sur une autre `<option>`. L'appel à `.submit()` envoie alors le formulaire en `GET` avec tous ses champs actuels (y compris le mot-clé déjà tapé).

```javascript
select.addEventListener('change', function () {
    select.form.submit();
});
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Cibler `.js-filtre-categorie` avec une garde :** Ouvrez `src/js/admin.js` et ajoutez après le bloc `.js-form-login` (toujours dans `DOMContentLoaded`) la sélection de `selectCategorie` et le test `if (selectCategorie && selectCategorie.form)`.

2. **Étape 2 — Brancher l'événement `change` et `submit()` :** Ajoutez le code suivant dans `src/js/admin.js` :

```javascript
    // 3. Interaction sur la recherche et les filtres (S11+)
    const selectCategorie = document.querySelector('.js-filtre-categorie');
    if (selectCategorie && selectCategorie.form) {
        selectCategorie.addEventListener('change', function () {
            selectCategorie.form.submit();
        });
    }
```

3. **Étape 3 — Tester dans le navigateur :** Ouvrez `http://localhost:8000/admin/articles/liste.php`, saisissez un mot-clé dans `.barre-filtres`, puis sélectionnez une catégorie dans la liste déroulante **sans** cliquer sur **Filtrer**. Vérifiez aussi l'onglet Console sur `categories/liste.php`.

**Résultat attendu :** Le tableau se recharge aussitôt avec l'URL `?q=...&categorie_id=...` en conservant le mot-clé saisi dans le formulaire. Aucune erreur JS n'apparaît dans la console sur les pages qui n'ont pas de filtre catégorie.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Exploiter l'événement `change` sur un `<select>` et soumettre automatiquement son formulaire parent via `.form.submit()`.
- **Livrable réel :** `src/js/admin.js`
- **Solution formateur :** [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/js/admin.js)

## 7. Glossaire
- **Événement `change` :** Événement déclenché sur un `<select>` quand la valeur sélectionnée change.
- **Propriété `select.form` :** Référence DOM native vers le `<form>` parent d'un champ de formulaire.
- **`form.submit()` :** Méthode JavaScript qui envoie le formulaire comme lors d'un clic sur le bouton d'envoi.
