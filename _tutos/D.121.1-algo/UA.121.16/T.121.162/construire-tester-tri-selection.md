---
layout: tuto
title: "Construire et tester le tri par sélection"
sous_titre: "Assembler trierCollection(tableau, ordre) pour trier en ordre croissant et décroissant"
slug: "construire-tester-tri-selection"
permalink: /tutos/construire-tester-tri-selection/
tuto_id: "T.121.162"
ua: "UA.121.16"
type: "tuto-isole"
etape: 8001
version: "normal"
nav_order: 2
---

## 1. Objectif
Assembler `trouverIndexCible()` et `echanger()` dans une boucle principale pour trier entièrement un tableau en ordre croissant ou décroissant.

## 2. Prérequis
- Avoir écrit `trouverIndexCible()` et `echanger()` dans `sandbox-js/tri.js` (`T.121.161`).

## 3. Notions Essentielles

### 3.1 Principe des passes du tri par sélection
À chaque tour `i`, on cherche la meilleure valeur entre l'index `i` et la fin du tableau, puis on la place à la position `i`. La zone de gauche devient triée case après case.

```javascript
// Passe i = 0 sur [40, 10, 30] -> [10, 40, 30]
// Passe i = 1 sur [10, 40, 30] -> [10, 30, 40]
```

### 3.2 Paramétrer le sens du tri
Un paramètre `ordre` permet d'utiliser la même fonction pour un tri `"croissant"` ou `"decroissant"` sans dupliquer le code.

```javascript
let ordre = "decroissant";
console.log(ordre === "croissant" ? "Du plus petit au plus grand" : "Du plus grand au plus petit");
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter `trierCollection` :** Ouvrez `sandbox-js/tri.js` et ajoutez la fonction `trierCollection(tableau, ordre)` après `echanger()` :

```javascript
function trierCollection(tableau, ordre) {
    for (let i = 0; i < tableau.length - 1; i++) {
        let indexCible = trouverIndexCible(tableau, i, ordre);
        echanger(tableau, i, indexCible);
    }
    return tableau;
}
```

2. **Étape 2 — Tester les deux sens et les doublons :** Ajoutez temporairement ces deux appels et lancez `node sandbox-js/tri.js` :

```javascript
console.log(trierCollection([15, 4, 22, 4, 9], "croissant"));
console.log(trierCollection([15, 4, 22, 4, 9], "decroissant"));
```

```bash
node sandbox-js/tri.js
```

3. **Étape 3 — Nettoyer les tests temporaires :** Supprimez les deux `console.log()` de test avant de passer à la synthèse.

**Résultat attendu :** Le terminal affiche `[ 4, 4, 9, 15, 22 ]` puis `[ 22, 15, 9, 4, 4 ]` sans erreur.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Orchestrer une boucle de tri par sélection complète et gérer deux ordres de classement.
- **Livrable réel :** `sandbox-js/tri.js` (et `construire-tester-tri-selection.command.md` pour l'exécution Node.js).
- **Solution formateur :** [Voir `sandbox-js/tri.js` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/sandbox-js/tri.js)

## 6. Glossaire
- **Tri par sélection :** Algorithme qui choisit à chaque étape l'élément cible et le place au début de la zone non triée.
- **Passe de tri :** Un tour complet de la boucle principale qui fixe un élément à sa place finale.
- **Paramètre `ordre` :** Chaîne (`"croissant"` ou `"decroissant"`) qui pilote la comparaison.
