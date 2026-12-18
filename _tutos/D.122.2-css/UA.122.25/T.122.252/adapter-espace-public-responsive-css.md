---
layout: tuto
title: "Rendre les pages Public responsive (pages.css)"
sous_titre: "Adapter .grille-articles (3 -> 2 -> 1 col.), .banniere-accueil et .corps-article sous 900px/640px"
slug: "adapter-espace-public-responsive-css"
permalink: /tutos/adapter-espace-public-responsive-css/
tuto_id: "T.122.252"
ua: "UA.122.25"
type: "tuto-sequence"
etape: 12001
version: "normal"
nav_order: 2
---

## 1. Objectif
Adapter les grilles et le contenu des pages publiques du Blog (`index.php`, `article.php`, `categories.php`, `apropos.php`) dans `src/css/pages.css` pour afficher `3` colonnes sur ordinateur, `2` sur tablette et `1` sur mobile.

## 2. Prérequis
- Avoir adapté `src/css/layout.css` avec les points de rupture `900px` et `640px` (`T.122.251`).
- Connaître CSS Grid (`display: grid`, `grid-template-columns`, `gap`) (`UA.122.22`).

## 3. Fichiers de départ
- [`src/css/pages.css`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/css/pages.css) — Feuille de style actuelle des pages publiques.

## 4. Notions Essentielles

### 4.1 Passer une grille de `3` colonnes à `2` puis `1` colonne
Avec CSS Grid, `grid-template-columns: repeat(3, 1fr);` répartit automatiquement les cartes en `3` colonnes égales. En changeant uniquement cette propriété dans chaque `@media`, toute la grille s'adapte sans modifier le HTML.

```css
.grille { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }

@media (max-width: 900px) {
    .grille { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 640px) {
    .grille { grid-template-columns: 1fr; }
}
```

### 4.2 Réduire les marges internes sur petit écran
Sur un téléphone, de grands espacements (`padding: 96px`) écrasent le texte au milieu. Sous `900px` et `640px`, on réduit donc les titres et les marges des bannières et de `.corps-article`.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Passer `.grille-articles` en CSS Grid :** Ouvrez `src/css/pages.css` et modifiez `.grille-articles` (`display: flex` → `display: grid` à `3` colonnes égales) :

```css
.grille-articles {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}
```

2. **Étape 2 — Ajouter les `@media` `900px` et `640px` en bas de `src/css/pages.css` :** Complétez `src/css/pages.css` avec les adaptations tablette et mobile pour la bannière, la grille d'articles, la page détail et les entêtes simples :

```css
/* RESPONSIVE */
@media (max-width: 900px) {
    .banniere-accueil {
        padding: 64px 24px;
    }

    .banniere-accueil h1 {
        font-size: 40px;
    }

    .grille-articles {
        grid-template-columns: repeat(2, 1fr);
    }

    .entete-article-detail {
        padding: 64px 24px 48px;
    }

    .entete-article-detail h1 {
        font-size: 36px;
    }

    .corps-article {
        padding: 56px 36px;
    }
}

@media (max-width: 640px) {
    .banniere-accueil {
        padding: 48px 16px;
    }

    .banniere-accueil h1 {
        font-size: 30px;
    }

    .actions-banniere {
        flex-direction: column;
        align-items: stretch;
    }

    .section-articles {
        padding: 48px 16px;
    }

    .entete-liste-articles {
        flex-direction: column;
        align-items: flex-start;
    }

    .grille-articles {
        grid-template-columns: 1fr;
    }

    .entete-article-detail {
        padding: 48px 16px 36px;
    }

    .entete-article-detail h1 {
        font-size: 28px;
    }

    .conteneur-principal-article {
        margin-top: -40px;
        margin-bottom: 48px;
        padding: 0 16px;
    }

    .corps-article {
        padding: 32px 20px;
        border-radius: 20px;
    }

    .entete-page-simple {
        padding: 56px 16px;
    }

    .entete-page-simple h1 {
        font-size: 32px;
    }
}
```

3. **Étape 3 — Tester toutes les pages publiques :** Ouvrez `index.php`, `article.php?id=1`, `categories.php` et `apropos.php` dans les DevTools en largeurs `1280px`, `768px` et `375px`.

**Résultat attendu :** `.grille-articles` passe de `3` colonnes à `2` puis `1` colonne. Sur `article.php` et `apropos.php`, le texte reste confortable sur mobile sans barre de défilement horizontale.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Transformer une grille desktop CSS Grid sur plusieurs points de rupture et adapter les espacements des pages publiques sur mobile.
- **Livrable réel :** `src/css/pages.css`
- **Solution formateur :** [`src/css/pages.css`]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/css/pages.css)

## 7. Glossaire
- **Grille responsive :** Mise en page en colonnes dont le nombre s'ajuste automatiquement selon la largeur d'écran.
- **`CSS Grid repeat()` :** Notation CSS (`repeat(3, 1fr)`) créant plusieurs colonnes de taille égale sans répéter les valeurs.
- **Viewport mobile :** Zone d'affichage réduite d'un smartphone (autour de `375px` de large).
