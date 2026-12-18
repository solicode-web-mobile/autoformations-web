---
layout: tuto
title: "Vider la recherche avec Escape et le bouton réinitialiser"
sous_titre: "Gérer keydown Escape sur querySelectorAll('input[name=\"q\"]') et click sur .js-reset-filtres"
slug: "vider-recherche-escape-reset-js"
permalink: /tutos/vider-recherche-escape-reset-js/
tuto_id: "T.122.362"
ua: "UA.122.36"
type: "tuto-sequence"
etape: 11041
version: "normal"
nav_order: 2
---

## 1. Objectif
Améliorer le confort d'utilisation de la recherche dans `src/js/admin.js` : effacer le texte d'un champ de recherche dès que l'utilisateur appuie sur **Échap** (`Escape`) et nettoyer les champs lors du clic sur **Réinitialiser**.

## 2. Prérequis
- Avoir relié `.js-filtre-categorie` dans `src/js/admin.js` (`T.122.361`).
- Savoir parcourir une `NodeList` avec `querySelectorAll()` et `forEach()` (`UA.122.32`).

## 3. Fichiers de départ
- `src/js/admin.js` — Script complété à l'étape précédente (`T.122.361`), issu de [`sprint-10/src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/js/admin.js).
- `src/admin/articles/liste-template.php` et `src/admin/categories/liste-template.php` — Vues créées en `T.124.171` et `T.124.172` contenant `input[name="q"]` et `.js-reset-filtres`.

## 4. Notions Essentielles

### 4.1 Cibler tous les champs de recherche avec `querySelectorAll()`
Sur la page des articles, il existe deux champs `input[name="q"]` : celui de l'en-tête et celui de la barre de filtres. Avec `document.querySelectorAll('input[name="q"]')`, un seul code gère tous les champs présents sur toutes les pages Admin.

```javascript
const champs = document.querySelectorAll('input[name="q"]');
champs.forEach(function (champ) {
    // Actions appliquées à chaque champ
});
```

### 4.2 Détecter la touche `Escape` avec `keydown`
L'événement `keydown` s'exécute quand l'utilisateur appuie sur une touche du clavier. La propriété `event.key` indique le nom exact de la touche, ici `'Escape'`.

```javascript
champ.addEventListener('keydown', function (event) {
    if (event.key === 'Escape' && champ.value !== '') {
        champ.value = '';
    }
});
```

Tester `champ.value !== ''` évite un travail inutile si le champ est déjà vide.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Vider chaque `input[name="q"]` sur `Escape` :** Ouvrez `src/js/admin.js` et ajoutez après le bloc `selectCategorie` le parcours de `champsRecherche` avec l'écouteur `keydown` :

```javascript
    const champsRecherche = document.querySelectorAll('input[name="q"]');
    champsRecherche.forEach(function (champ) {
        champ.addEventListener('keydown', function (event) {
            if (event.key === 'Escape' && champ.value !== '') {
                champ.value = '';
            }
        });
    });
```

2. **Étape 2 — Vider les champs au clic sur `.js-reset-filtres` :** Ajoutez juste en dessous le parcours des liens `.js-reset-filtres` dans `src/js/admin.js` (le lien `<a href="liste.php">` recharge ensuite la liste sans paramètres `GET`) :

```javascript
    const liensReset = document.querySelectorAll('.js-reset-filtres');
    liensReset.forEach(function (lien) {
        lien.addEventListener('click', function () {
            champsRecherche.forEach(function (champ) {
                champ.value = '';
            });
        });
    });
```

3. **Étape 3 — Tester clavier et bouton sur Articles et Catégories :** Ouvrez `http://localhost:8000/admin/articles/liste.php`, tapez un mot-clé puis appuyez sur la touche **Échap** (`Escape`). Relancez ensuite une recherche filtrée et cliquez sur **Réinitialiser**.

**Résultat attendu :** Appuyer sur **Échap** efface instantanément le mot saisi dans le champ ciblé sans recharger la page. Cliquer sur **Réinitialiser** vide les champs et recharge `liste.php` avec la liste complète.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Interceptar la touche `Escape` avec `keydown` sur une collection `querySelectorAll()` et coordonner la réinitialisation d'un formulaire de recherche.
- **Livrable réel :** `src/js/admin.js`
- **Solution formateur :** [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/js/admin.js)

## 7. Glossaire
- **Événement `keydown` :** Événement clavier déclenché au moment où une touche est enfoncée.
- **Touche `Escape` :** Nom standard de la touche **Échap** renvoyé par `event.key`.
- **`querySelectorAll()` :** Méthode DOM qui retourne tous les éléments correspondant à un sélecteur CSS sous forme de liste parcourable.
