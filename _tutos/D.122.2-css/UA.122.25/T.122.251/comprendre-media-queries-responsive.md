---
layout: tuto
title: "Comprendre les unités fluides et adapter le layout responsive"
sous_titre: "Poser @media 900px/640px et adapter .barre-navigation et .conteneur-pied-de-page dans layout.css"
slug: "comprendre-media-queries-responsive"
permalink: /tutos/comprendre-media-queries-responsive/
tuto_id: "T.122.251"
ua: "UA.122.25"
type: "tuto-sequence"
etape: 12000
version: "normal"
nav_order: 1
---

## 1. Objectif
Démarrer la finalisation S12 depuis le **Sprint 11**, comprendre les unités fluides et les points de rupture `@media`, puis rendre la barre de navigation et le pied de page du Blog adaptatifs sur tablette et mobile dans `src/css/layout.css`.

> **Dossier de départ (Sprint 11) :** Ce premier tutoriel de codage du Blog en S12 démarre à partir de l'état validé du **[Sprint 11 (`sprint-11/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-11/src)** ([dépôt Sprint 11 complet]({{ site.depot_imitation_url }}/tree/main/sprint-11)).

## 2. Prérequis
- Avoir terminé la session S11 (`Recherche & Filtres Admin`).
- Connaître Flexbox (`display: flex`, `flex-direction`, `flex-wrap`) (`UA.122.22`).

## 3. Fichiers de départ
- **[Sprint 11 (`sprint-11/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-11/src)** — Dossier de départ complet de la session S12 :
  - [`src/css/global.css`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/css/global.css) — Variables CSS et styles généraux du Blog.
  - [`src/css/layout.css`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/css/layout.css) — Styles communs de `.en-tete-site`, `.barre-navigation` et `.pied-de-page`.

## 4. Notions Essentielles

### 4.1 La balise `viewport` et les largeurs fluides
Dans chaque vue `*-template.php`, la balise `<meta name="viewport" content="width=device-width, initial-scale=1.0">` indique au téléphone d'utiliser sa largeur réelle au lieu de dézoomer la page. En CSS, on évite les largeurs fixes rigides et on privilégie `max-width` ou `%`.

### 4.2 Les points de rupture `@media (max-width: ...)`
Une media query applique des règles CSS uniquement si la largeur de l'écran est inférieure ou égale à un seuil choisi :
- **`900px`** pour les tablettes et petits ordinateurs portables ;
- **`640px`** pour les téléphones en mode portrait.

```css
@media (max-width: 640px) {
    .barre-nav {
        flex-direction: column;
        align-items: center;
    }
}
```

Placées en bas de la feuille CSS, ces règles adaptent la mise en page desktop existante sans tout réécrire.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Inspecter les écrans `900px` et `640px` :** Démarrez le serveur sur le **Sprint 11** (`.\serve.ps1`), ouvrez `http://localhost:8000/index.php` puis activez l'outil mobile des DevTools (`F12`). Testez les largeurs `768px` et `375px` et vérifiez que la barre de navigation et les `3` colonnes du pied de page se serrent ou débordent.

2. **Étape 2 — Ajouter les deux paliers `@media` dans `src/css/layout.css` :** Ouvrez `src/css/layout.css` et ajoutez en fin de fichier les règles tablette (`900px`) et mobile (`640px`) :

```css
/* RESPONSIVE */
@media (max-width: 900px) {
    .barre-navigation {
        flex-wrap: wrap;
        gap: 16px;
    }

    .conteneur-pied-de-page {
        gap: 24px;
    }
}

@media (max-width: 640px) {
    .en-tete-site {
        padding: 16px;
    }

    .barre-navigation {
        flex-direction: column;
        align-items: center;
        text-align: center;
    }

    .liens-navigation {
        flex-wrap: wrap;
        justify-content: center;
        gap: 16px;
    }

    .pied-de-page {
        margin-top: 48px;
        padding: 32px 16px 20px;
    }

    .conteneur-pied-de-page {
        flex-direction: column;
        gap: 24px;
    }
}
```

3. **Étape 3 — Vérifier sur mobile dans les DevTools :** Actualisez `http://localhost:8000/index.php` à `768px` puis `375px`.

**Résultat attendu :** À `375px`, le logo et les liens `.liens-navigation` s'empilent proprement au centre, et les colonnes de `.conteneur-pied-de-page` passent les unes sous les autres sans débordement.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Choisir des points de rupture `@media` et adapter une barre de navigation et un pied de page Flexbox sur tablette et mobile.
- **Livrable réel :** `src/css/layout.css`
- **Solution formateur :** [`src/css/layout.css`]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/css/layout.css)

## 7. Glossaire
- **Media Query :** Règle CSS (`@media (...)`) qui applique des styles uniquement quand une condition de taille d'écran est remplie.
- **Point de rupture :** Largeur d'écran (ici `900px` et `640px`) à partir de laquelle la mise en page change.
- **`flex-direction: column` :** Propriété Flexbox qui empile les éléments verticalement au lieu de les aligner côte à côte.
