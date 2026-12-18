---
layout: tuto
title: "Comparer et échanger deux éléments d'un tableau"
sous_titre: "Écrire les deux fonctions pivots trouverIndexCible() et echanger() en JavaScript"
slug: "comparer-echanger-elements-tableau"
permalink: /tutos/comparer-echanger-elements-tableau/
tuto_id: "T.121.161"
ua: "UA.121.16"
type: "tuto-isole"
etape: 8000
version: "normal"
nav_order: 1
---

## 1. Objectif
Apprendre à repérer la position du plus petit ou du plus grand élément dans un tableau et à échanger deux valeurs avec une variable temporaire.

## 2. Prérequis
- Savoir parcourir un tableau JavaScript avec une boucle `for`.
- Savoir écrire une fonction avec paramètres et valeur de retour (`return`).

## 3. Notions Essentielles

### 3.1 Repérer un index cible dans une portion de tableau
Pour trier un tableau, il faut d'abord chercher la position (`index`) de la valeur la plus petite ou la plus grande à partir d'un point de départ `debut`.

```javascript
let notes = [14, 9, 18, 12];
let indexMin = 0;

for (let i = 1; i < notes.length; i++) {
    if (notes[i] < notes[indexMin]) {
        indexMin = i;
    }
}
console.log("Index du minimum :", indexMin); // Affiche : 1
```

### 3.2 Échanger deux valeurs avec une variable temporaire
Pour permuter deux cases sans écraser une donnée, on sauvegarde d'abord la première valeur dans une variable `temp`.

```javascript
let valeurs = [14, 9];
let temp = valeurs[0];
valeurs[0] = valeurs[1];
valeurs[1] = temp;

console.log(valeurs); // Affiche : [9, 14]
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le script :** Créez le fichier `sandbox-js/tri.js` et déclarez la fonction `trouverIndexCible(tableau, debut, ordre)` pour choisir entre l'ordre `"croissant"` (`<`) et l'ordre `"decroissant"` (`>`) :

```javascript
function trouverIndexCible(tableau, debut, ordre) {
    let indexCible = debut;
    for (let i = debut + 1; i < tableau.length; i++) {
        let doitRemplacer = (ordre === "croissant")
            ? (tableau[i] < tableau[indexCible])
            : (tableau[i] > tableau[indexCible]);

        if (doitRemplacer) {
            indexCible = i;
        }
    }
    return indexCible;
}
```

2. **Étape 2 — Ajouter la fonction d'échange :** Ajoutez juste en dessous la fonction `echanger(tableau, i, j)` :

```javascript
function echanger(tableau, i, j) {
    let temp = tableau[i];
    tableau[i] = tableau[j];
    tableau[j] = temp;
}
```

3. **Étape 3 — Tester dans Node.js :** Ajoutez un test temporaire, exécutez `node sandbox-js/tri.js` dans le terminal puis retirez le test :

```javascript
let essai = [88, 95, 72];
console.log("Index min :", trouverIndexCible(essai, 0, "croissant"));
echanger(essai, 0, 2);
console.log("Après échange :", essai);
```

**Résultat attendu :** Le terminal affiche `Index min : 2` puis `Après échange : [ 72, 95, 88 ]`.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Trouver l'index cible dans une portion de tableau et échanger deux éléments avec `temp`.
- **Livrable réel :** `sandbox-js/tri.js` (et `comparer-echanger-elements-tableau.command.md` pour l'exécution Node.js).
- **Solution formateur :** [Voir `sandbox-js/tri.js` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/sandbox-js/tri.js)

## 6. Glossaire
- **Variable temporaire :** Variable provisoire (`temp`) qui évite de perdre une valeur lors d'un échange.
- **Permutation :** Action d'inverser les valeurs de deux positions dans un tableau.
- **Index cible :** Position de l'élément choisi (minimum ou maximum) dans la zone examinée.
