---
layout: tuto
title: "Confirmer la suppression et bloquer le clic si annulé"
sous_titre: "Utiliser window.confirm() et event.preventDefault() dans src/js/admin.js"
slug: "confirmer-suppression-prevent-default"
permalink: /tutos/confirmer-suppression-prevent-default/
tuto_id: "T.122.322"
ua: "UA.122.32"
type: "tuto-sequence"
etape: 8071
version: "normal"
nav_order: 2
---

## 1. Objectif
Intercepter le clic sur chaque bouton `.js-confirm-delete`, afficher une boîte de confirmation avec `window.confirm()` et bloquer la suppression si l'administrateur annule.

## 2. Prérequis
- Avoir sélectionné `.js-confirm-delete` dans `src/js/admin.js` (`T.122.321`).

## 3. Fichiers de départ
- `src/js/admin.js` — Script Admin créé à l'étape précédente (`T.122.321`).

## 4. Notions Essentielles

### 4.1 Demander confirmation avec `window.confirm()`
`window.confirm(message)` ouvre une fenêtre native avec **OK** et **Annuler**. Elle retourne `true` si l'utilisateur clique sur **OK**, et `false` s'il clique sur **Annuler**.

```javascript
if (!window.confirm('Continuer ?')) {
    console.log('Action annulée');
}
```

### 4.2 Bloquer un lien avec `event.preventDefault()`
Lors d'un clic sur une balise `<a>`, le navigateur veut ouvrir `href`. Appeler `event.preventDefault()` stoppe immédiatement cette navigation vers le serveur PHP.

```javascript
lien.addEventListener('click', function (event) {
    event.preventDefault();
});
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter l'écouteur `click` dans `src/js/admin.js` :** Ouvrez `src/js/admin.js` et remplacez l'intérieur de `boutonsSuppression.forEach(...)` par la logique complète de confirmation :

```javascript
document.addEventListener('DOMContentLoaded', function () {
    const boutonsSuppression = document.querySelectorAll('.js-confirm-delete');
    boutonsSuppression.forEach(function (bouton) {
        bouton.addEventListener('click', function (event) {
            const message = bouton.getAttribute('data-confirm') || 'Voulez-vous vraiment supprimer cet élément ?';
            if (!window.confirm(message)) {
                event.preventDefault();
            }
        });
    });
});
```

2. **Étape 2 — Tester le refus (`Annuler`) :** Dans `http://localhost:8000/admin/`, cliquez sur **Supprimer** puis cliquez sur **Annuler**. Vérifiez que la page ne recharge pas et que la catégorie reste dans le tableau.

3. **Étape 3 — Tester la validation (`OK`) :** Créez une catégorie de test puis cliquez sur **Supprimer** et confirmez avec **OK**. Vérifiez que `liste.php?supprimer=...` s'exécute et supprime la catégorie en base.

**Résultat attendu :** Cliquer sur **Annuler** bloque la suppression ; cliquer sur **OK** supprime la catégorie en base. Le module CRUD Catégories complet est fonctionnel et protégé.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Intercepter un clic sur des liens HTML avec `addEventListener('click')`, confirmer avec `window.confirm()` et bloquer avec `event.preventDefault()`.
- **Livrable réel :** `src/js/admin.js`
- **Solution formateur :** [Voir `src/js/admin.js` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/js/admin.js)

## 7. Glossaire
- **`window.confirm()` :** Boîte de dialogue du navigateur renvoyant `true` (OK) ou `false` (Annuler).
- **`event.preventDefault()` :** Méthode qui empêche l'action HTML par défaut d'un événement (suivi de lien ou envoi de formulaire).
- **Écouteur `click` :** Fonction déclenchée automatiquement lors d'un clic utilisateur.
