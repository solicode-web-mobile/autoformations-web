---
layout: tuto
title: "Décomposer un problème en sous-fonctions simples"
sous_titre: "Écrire filtrerAdmis(), calculerMoyenne() et trouverMaximum() dans sandbox-js/solution.js"
slug: "decomposer-probleme-sous-fonctions"
permalink: /tutos/decomposer-probleme-sous-fonctions/
tuto_id: "T.121.171"
ua: "UA.121.17"
type: "tuto-isole"
etape: 9000
version: "normal"
nav_order: 1
---

## 1. Objectif
Découper un calcul de statistiques de promotion en trois petites fonctions JavaScript indépendantes et gérer les cas limites d'un tableau vide.

## 2. Prérequis
- Savoir écrire une fonction JavaScript avec paramètre et valeur de retour (`UA.121.14`).
- Savoir parcourir un tableau avec une boucle `for` ou `for ... of`.

## 3. Notions Essentielles

### 3.1 Responsabilité unique d'une sous-fonction
Une fonction claire réalise une seule tâche précise, reçoit des données en entrée et retourne un résultat avec `return`.

```javascript
function compterNotesValides(liste) {
    let total = 0;
    for (let note of liste) {
        if (note >= 10) total++;
    }
    return total;
}
console.log(compterNotesValides([12, 8, 15])); // Affiche : 2
```

### 3.2 Protéger une fonction contre un tableau vide
Avant de diviser par `notes.length` ou de lire `notes[0]`, il faut vérifier `if (notes.length === 0) return 0;` pour éviter une erreur ou `NaN`.

```javascript
function lirePremier(liste) {
    if (liste.length === 0) return 0;
    return liste[0];
}
console.log(lirePremier([])); // Affiche : 0
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Filtrer les notes admises :** Créez le fichier `sandbox-js/solution.js` et écrivez `filtrerAdmis(notes)` :

```javascript
function filtrerAdmis(notes) {
    let admis = [];
    for (let n of notes) {
        if (n >= 10) {
            admis.push(n);
        }
    }
    return admis;
}
```

2. **Étape 2 — Calculer la moyenne et trouver le maximum :** Ajoutez juste en dessous `calculerMoyenne(notes)` et `trouverMaximum(notes)` :

```javascript
function calculerMoyenne(notes) {
    if (notes.length === 0) return 0;
    let somme = 0;
    for (let n of notes) {
        somme += n;
    }
    return somme / notes.length;
}

function trouverMaximum(notes) {
    if (notes.length === 0) return 0;
    let max = notes[0];
    for (let i = 1; i < notes.length; i++) {
        if (notes[i] > max) {
            max = notes[i];
        }
    }
    return max;
}
```

3. **Étape 3 — Tester chaque fonction séparément :** Ajoutez un test rapide, exécutez `node sandbox-js/solution.js` puis supprimez les `console.log()` temporaires :

```javascript
console.log(filtrerAdmis([14, 8, 18]));
console.log(calculerMoyenne([14, 18]));
console.log(trouverMaximum([14, 8, 18]));
```

**Résultat attendu :** Le terminal affiche `[ 14, 18 ]`, `16` puis `18` sans erreur.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Découper un traitement en sous-fonctions testables et sécuriser un tableau vide.
- **Livrable réel :** `sandbox-js/solution.js` (et `decomposer-probleme-sous-fonctions.command.md` pour l'exécution Node.js).
- **Solution formateur :** [Voir `sandbox-js/solution.js` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-09/sandbox-js/solution.js)

## 6. Glossaire
- **Sous-problème :** Petite tâche simple issue du découpage d'un problème complexe.
- **Responsabilité unique :** Règle selon laquelle une fonction ne fait qu'une seule opération précise.
- **Cas limite :** Situation particulière (ex. liste vide `[]`) à gérer explicitement.
