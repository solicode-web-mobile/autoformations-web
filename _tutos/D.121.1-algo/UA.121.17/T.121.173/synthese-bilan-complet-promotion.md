---
layout: tuto
title: "Synthèse : exécuter le bilan complet d'une promotion"
sous_titre: "Finaliser sandbox-js/solution.js avec notesPromotion et vérifier l'affichage console"
slug: "synthese-bilan-complet-promotion"
permalink: /tutos/synthese-bilan-complet-promotion/
tuto_id: "T.121.173"
ua: "UA.121.17"
type: "tuto-isole"
etape: 9002
version: "normal"
nav_order: 3
---

## 1. Objectif
Exécuter `genererBilanPromotion()` sur un jeu de notes complet pour afficher les 5 indicateurs de réussite dans la console Node.js.

## 2. Prérequis
- Disposer de `genererBilanPromotion()` et des trois sous-fonctions dans `sandbox-js/solution.js` (`T.121.172`).

## 3. Notions Essentielles

### 3.1 Lire les propriétés d'un objet JavaScript
Après avoir récupéré `bilan`, on accède à chaque indicateur avec un point : `bilan.totalCandidats`, `bilan.nombreAdmis`, etc.

```javascript
let resume = { total: 10, moyenne: 13.5 };
console.log("Moyenne : " + resume.moyenne + " / 20");
```

### 3.2 Séparer calcul et affichage console
La fonction `genererBilanPromotion()` calcule et retourne des données pures, tandis que la fin du script se charge uniquement de les formater à l'écran.

```javascript
let valeur = 15;
console.log("Note finale : " + valeur + " / 20");
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Déclarer `notesPromotion` et appeler le bilan :** Ouvrez `sandbox-js/solution.js` et ajoutez en bas du fichier :

```javascript
let notesPromotion = [14, 8, 18, 6, 12, 16, 10];
let bilan = genererBilanPromotion(notesPromotion);
```

2. **Étape 2 — Afficher les 5 lignes de synthèse :** Ajoutez juste en dessous :

```javascript
console.log("Nombre total de candidats : " + bilan.totalCandidats);
console.log("Nombre d'admis : " + bilan.nombreAdmis);
console.log("Moyenne générale : " + bilan.moyenneGenerale + " / 20");
console.log("Moyenne des admis : " + bilan.moyenneAdmis + " / 20");
console.log("Meilleure note : " + bilan.meilleureNote + " / 20");
```

3. **Étape 3 — Exécuter le programme complet :** Lancez Node.js dans le terminal :

```bash
node sandbox-js/solution.js
```

**Résultat attendu :** Le terminal affiche exactement :
`Nombre total de candidats : 7`
`Nombre d'admis : 5`
`Moyenne générale : 12 / 20`
`Moyenne des admis : 14 / 20`
`Meilleure note : 18 / 20`

## 5. Bilan & Livrable
- **Vous savez maintenant :** Orchestrer plusieurs traitements en JavaScript et exploiter l'objet retourné pour produire un rapport console.
- **Livrable réel :** `sandbox-js/solution.js` (et `synthese-bilan-complet-promotion.command.md` pour l'exécution Node.js).
- **Solution formateur :** [Voir `sandbox-js/solution.js` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-09/sandbox-js/solution.js)

## 6. Glossaire
- **Synthèse algorithmique :** Programme complet combinant plusieurs sous-fonctions testées.
- **Propriété d'objet :** Donnée nommée accessible avec `objet.propriete`.
- **Test global :** Vérification de bout en bout d'un programme complet avec un jeu d'essai réel.
