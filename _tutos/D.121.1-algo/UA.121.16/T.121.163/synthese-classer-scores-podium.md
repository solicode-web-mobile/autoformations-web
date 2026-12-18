---
layout: tuto
title: "Synthèse : classer les scores et afficher le podium"
sous_titre: "Finaliser sandbox-js/tri.js avec le classement décroissant et le Top 3"
slug: "synthese-classer-scores-podium"
permalink: /tutos/synthese-classer-scores-podium/
tuto_id: "T.121.163"
ua: "UA.121.16"
type: "tuto-isole"
etape: 8002
version: "normal"
nav_order: 3
---

## 1. Objectif
Utiliser `trierCollection()` sur un tableau réel de scores pour afficher le classement complet et extraire le podium Top 3 dans la console.

## 2. Prérequis
- Disposer des fonctions `trouverIndexCible()`, `echanger()` et `trierCollection()` dans `sandbox-js/tri.js` (`T.121.162`).

## 3. Notions Essentielles

### 3.1 Lire les premières valeurs d'une collection triée
Une fois le tableau trié par ordre décroissant, les meilleurs résultats se trouvent directement aux index `0`, `1` et `2`.

```javascript
let notes = [19, 16, 15, 11];
console.log("1er =", notes[0], "| 2e =", notes[1], "| 3e =", notes[2]);
```

### 3.2 Conserver une trace avant et après tri
Afficher le tableau avant l'appel à `trierCollection()` permet de vérifier visuellement que l'algorithme a bien modifié l'ordre initial.

```javascript
let serie = [5, 12, 8];
console.log("Avant : " + serie);
console.log("Après : " + serie.join(","));
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Déclarer les scores :** Ouvrez `sandbox-js/tri.js` et ajoutez en bas du fichier le tableau `scores` et son affichage initial :

```javascript
let scores = [88, 95, 72, 60, 99, 81];
console.log("Scores initiaux : " + scores);
```

2. **Étape 2 — Trier et afficher le podium Top 3 :** Ajoutez l'appel à `trierCollection()` en mode `"decroissant"` puis l'affichage du classement et des trois premiers :

```javascript
trierCollection(scores, "decroissant");
console.log("Classement décroissant : " + scores);
console.log("Podium (Top 3) : 1er=" + scores[0] + ", 2e=" + scores[1] + ", 3e=" + scores[2]);
```

3. **Étape 3 — Exécuter le script final :** Lancez le programme dans le terminal :

```bash
node sandbox-js/tri.js
```

**Résultat attendu :** Le terminal affiche successivement :
`Scores initiaux : 88,95,72,60,99,81`
`Classement décroissant : 99,95,88,81,72,60`
`Podium (Top 3) : 1er=99, 2e=95, 3e=88`

## 5. Bilan & Livrable
- **Vous savez maintenant :** Trier une collection réelle en JavaScript avec le tri par sélection et en extraire un classement.
- **Livrable réel :** `sandbox-js/tri.js` (et `synthese-classer-scores-podium.command.md` pour l'exécution Node.js).
- **Solution formateur :** [Voir `sandbox-js/tri.js` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/sandbox-js/tri.js)

## 6. Glossaire
- **Collection triée :** Tableau dont les éléments sont rangés selon un ordre précis.
- **Podium :** Sélection des trois premiers éléments (`0`, `1`, `2`) après un tri décroissant.
- **Exécution Node.js :** Lancement d'un script JavaScript directement dans le terminal via `node`.
