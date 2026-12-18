---
layout: tuto
title: "Sélectionner les boutons de suppression et lire data-confirm"
sous_titre: "Parcourir .js-confirm-delete avec querySelectorAll et lire getAttribute('data-confirm')"
slug: "selectionner-boutons-lire-data-confirm"
permalink: /tutos/selectionner-boutons-lire-data-confirm/
tuto_id: "T.122.321"
ua: "UA.122.32"
type: "tuto-sequence"
etape: 8070
version: "normal"
nav_order: 1
---

## 1. Objectif
Créer le script `src/js/admin.js`, le relier à la vue des catégories, sélectionner tous les boutons `.js-confirm-delete` et lire le message stocké dans `data-confirm`.

## 2. Prérequis
- Avoir ajouté `js-confirm-delete` et `data-confirm` dans `liste-template.php` (`T.122.151`).
- Connaître la sélection simple dans le DOM (`UA.122.31`).

## 3. Fichiers de départ
- `src/admin/categories/liste-template.php` — Vue contenant les boutons `.js-confirm-delete`.
- `src/js/script.js` ([voir sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-07/src/js/script.js)) — Exemple de script client déjà créé en S7.

## 4. Notions Essentielles

### 4.1 Sélection multiple avec `document.querySelectorAll()`
Contrairement à `getElementById()`, `querySelectorAll('.classe')` renvoie tous les éléments correspondants sous forme d'une liste (`NodeList`) que l'on peut parcourir avec `forEach()`.

```javascript
document.addEventListener('DOMContentLoaded', function () {
    const boutons = document.querySelectorAll('.js-action');
    boutons.forEach(function (bouton) {
        console.log(bouton.getAttribute('data-message'));
    });
});
```

### 4.2 Lire un attribut avec `getAttribute()` et valeur par défaut
L'opérateur `||` fournit un message de secours au cas où l'attribut `data-confirm` serait oublié sur un bouton.

```javascript
const texte = bouton.getAttribute('data-info') || 'Action par défaut';
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Créer et inclure `src/js/admin.js` :** Créez le fichier `src/js/admin.js` puis ajoutez son chargement juste avant `</body>` dans `src/admin/categories/liste-template.php` :

```html
<script defer src="../../js/admin.js"></script>
```

2. **Étape 2 — Sélectionner les boutons et lire `data-confirm` :** Écrivez dans `src/js/admin.js` l'écouteur `DOMContentLoaded`, la sélection et la lecture de l'attribut :

```javascript
document.addEventListener('DOMContentLoaded', function () {
    const boutonsSuppression = document.querySelectorAll('.js-confirm-delete');
    boutonsSuppression.forEach(function (bouton) {
        const message = bouton.getAttribute('data-confirm') || 'Voulez-vous vraiment supprimer cet élément ?';
        console.log('Bouton détecté :', message);
    });
});
```

3. **Étape 3 — Vérifier dans la console navigateur :** Ouvrez `http://localhost:8000/admin/`, ouvrez l'onglet **Console** des DevTools et vérifiez que chaque ligne de catégorie affiche son message, puis retirez le `console.log()`.

**Résultat attendu :** Le fichier `src/js/admin.js` est chargé sans erreur 404 et la console liste autant de messages que de boutons **Supprimer** présents dans le tableau.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Sélectionner plusieurs éléments DOM avec `querySelectorAll()`, les parcourir avec `forEach()` et lire `data-confirm` via `getAttribute()`.
- **Livrable réel :** `src/js/admin.js` et `src/admin/categories/liste-template.php`
- **Solution formateur :** [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/js/admin.js) · [`src/admin/categories/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste-template.php)

## 7. Glossaire
- **`querySelectorAll` :** Méthode DOM qui retourne tous les éléments correspondant à un sélecteur CSS.
- **`NodeList` :** Collection ordonnée de nœuds renvoyée par `querySelectorAll()`.
- **`getAttribute` :** Méthode qui lit la valeur exacte d'un attribut HTML.
