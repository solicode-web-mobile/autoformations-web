---
layout: tuto
title: "Ajouter data-confirm sur les liens de suppression"
sous_titre: "Préparer les liens js-confirm-delete et le message de confirmation HTML"
slug: "ajouter-data-confirm-suppression"
permalink: /tutos/ajouter-data-confirm-suppression/
tuto_id: "T.122.151"
ua: "UA.122.15"
type: "tuto-sequence"
etape: 8060
version: "normal"
nav_order: 1
---

## 1. Objectif
Équiper chaque lien **Supprimer** de l'attribut HTML personnalisé `data-confirm` et d'une classe dédiée `js-confirm-delete` pour préparer la confirmation JavaScript sans mélanger HTML et script en ligne.

## 2. Prérequis
- Avoir ajouté le lien `liste.php?supprimer=...` dans `src/admin/categories/liste-template.php` (`T.124.262`).

## 3. Fichiers de départ
- `src/admin/categories/liste-template.php` — Vue contenant déjà le bouton `Supprimer`.

## 4. Notions Essentielles

### 4.1 Transmettre une information au JavaScript avec `data-*`
Tout attribut HTML commençant par `data-` permet de stocker un message ou une donnée invisible à l'écran sur un élément, sans utiliser l'attribut interdit `onclick="..."`.

```html
<a href="liste.php?supprimer=3"
   class="bouton-supprimer js-confirm-delete"
   data-confirm="Supprimer cet élément ?">
   Supprimer
</a>
```

### 4.2 Séparer classes CSS et classe de ciblage JS
La classe `bouton-supprimer` gère le style visuel rouge ; la classe `js-confirm-delete` sert uniquement à repérer les boutons à protéger en JavaScript.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Repérer le bouton dans le tableau :** Ouvrez `src/admin/categories/liste-template.php` sur la ligne `<a href="liste.php?supprimer=..."`.

2. **Étape 2 — Ajouter `js-confirm-delete` et `data-confirm` :** Remplacez ce lien par la version annotée :

```html
<a href="liste.php?supprimer=<?= (int)$cat['id'] ?>"
   class="bouton-action bouton-supprimer js-confirm-delete"
   data-confirm="Voulez-vous vraiment supprimer cette catégorie ? (Les articles liés seront également supprimés)">
   Supprimer
</a>
```

3. **Étape 3 — Inspecter dans les DevTools :** Rechargez `http://localhost:8000/admin/`, faites un clic droit **Inspecter** sur un bouton **Supprimer** et vérifiez la présence de la classe et de l'attribut `data-confirm`.

**Résultat attendu :** L'affichage du bouton reste inchangé, mais son code HTML porte la classe `js-confirm-delete` et le message dans `data-confirm`.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Stocker des données de comportement sur un élément HTML avec `data-*` et séparer le ciblage JS du style CSS.
- **Livrable réel :** `src/admin/categories/liste-template.php`
- **Solution formateur :** [Voir `src/admin/categories/liste-template.php` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste-template.php)

## 7. Glossaire
- **Attribut `data-*` :** Attribut HTML personnalisé qui associe une donnée cachée à une balise.
- **Classe de ciblage JS :** Classe préfixée (`js-*`) dédiée uniquement à la sélection JavaScript.
- **Séparation HTML/JS :** Bonne pratique consistant à éviter `onclick="..."` dans le code HTML.
