---
layout: tuto
title: "Chaîner les traitements dans une fonction principale"
sous_titre: "Orchestrer les appels dans genererBilanPromotion(toutesLesNotes) et retourner l'objet bilan"
slug: "chainer-traitements-fonction-principale"
permalink: /tutos/chainer-traitements-fonction-principale/
tuto_id: "T.121.172"
ua: "UA.121.17"
type: "tuto-isole"
etape: 9001
version: "normal"
nav_order: 2
---

## 1. Objectif
Assembler les trois sous-fonctions dans une fonction chef d'orchestre `genererBilanPromotion(toutesLesNotes)` et retourner un objet récapitulatif structuré.

## 2. Prérequis
- Avoir écrit `filtrerAdmis()`, `calculerMoyenne()` et `trouverMaximum()` dans `sandbox-js/solution.js` (`T.121.171`).

## 3. Notions Essentielles

### 3.1 Ordre d'exécution et réutilisation des sous-fonctions
Dans une fonction principale, le résultat d'un premier appel (ex. la liste filtrée `admises`) sert d'entrée aux appels suivants sans réécrire de boucles.

```javascript
function calculerResume(liste) {
    let min = Math.min(...liste);
    let max = Math.max(...liste);
    return { total: liste.length, min: min, max: max };
}
console.log(calculerResume([10, 15, 20]));
```

### 3.2 Retourner plusieurs valeurs avec un objet
Une fonction JavaScript ne retourne qu'une seule valeur. Regrouper plusieurs indicateurs dans un objet `{ cle: valeur }` permet de renvoyer un bilan complet.

```javascript
let stats = { total: 5, admis: 4 };
console.log(stats.admis); // Affiche : 4
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Déclarer `genererBilanPromotion` :** Ouvrez `sandbox-js/solution.js` et ajoutez la fonction principale après `trouverMaximum()` :

```javascript
function genererBilanPromotion(toutesLesNotes) {
    let admises = filtrerAdmis(toutesLesNotes);
    let moyenneGenerale = calculerMoyenne(toutesLesNotes);
    let moyenneAdmis = calculerMoyenne(admises);
    let meilleureNote = trouverMaximum(admises);

    return {
        totalCandidats: toutesLesNotes.length,
        nombreAdmis: admises.length,
        moyenneGenerale: moyenneGenerale,
        moyenneAdmis: moyenneAdmis,
        meilleureNote: meilleureNote
    };
}
```

2. **Étape 2 — Tester l'objet retourné :** Ajoutez provisoirement ce test, exécutez `node sandbox-js/solution.js` puis supprimez la ligne de test :

```javascript
console.log(genererBilanPromotion([14, 8, 18, 6]));
```

**Résultat attendu :** Le terminal affiche `{ totalCandidats: 4, nombreAdmis: 2, moyenneGenerale: 11.5, moyenneAdmis: 16, meilleureNote: 18 }`.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Chaîner plusieurs sous-fonctions dans un ordre logique et renvoyer un objet récapitulatif.
- **Livrable réel :** `sandbox-js/solution.js` (et `chainer-traitements-fonction-principale.command.md` pour l'exécution Node.js).
- **Solution formateur :** [Voir `sandbox-js/solution.js` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-09/sandbox-js/solution.js)

## 6. Glossaire
- **Chaînage :** Transmission du résultat d'une fonction comme argument à la fonction suivante.
- **Résultat intermédiaire :** Donnée temporaire stockée entre deux étapes de calcul (`admises`).
- **Objet bilan :** Structure clé-valeur retournant plusieurs mesures en une seule variable.
