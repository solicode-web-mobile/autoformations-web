---
layout: tuto
title: "Rendre l'espace Admin responsive (admin-style.css)"
sous_titre: "Empiler .barre-laterale, .barre-filtres et .table-admin sur tablette et mobile"
slug: "adapter-espace-admin-responsive-css"
permalink: /tutos/adapter-espace-admin-responsive-css/
tuto_id: "T.122.253"
ua: "UA.122.25"
type: "tuto-sequence"
etape: 12002
version: "normal"
nav_order: 3
---

## 1. Objectif
Adapter l'interface d'administration dans `src/admin/css/admin-style.css` pour que la barre latérale, l'en-tête, les filtres de recherche, les formulaires et les tableaux restent utilisables sur tablette et mobile.

## 2. Prérequis
- Avoir rendu l'espace Public responsive (`T.122.251`, `T.122.252`).
- Savoir inspecter les pages Admin dans DevTools (`categories/liste.php`, `articles/liste.php`, `auth/login.php`).

## 3. Fichiers de départ
- [`src/admin/css/admin-style.css`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/css/admin-style.css) — Feuille de style actuelle de l'administration et de la page login.

## 4. Notions Essentielles

### 4.1 Passer la barre latérale en bandeau supérieur
Sur ordinateur, `body` aligne `.barre-laterale` et `.zone-principale` côte à côte en Flexbox. Sous `900px`, on passe `body` en `flex-direction: column` et `.barre-laterale` à `width: 100%`, avec un menu horizontal (`flex-direction: row; flex-wrap: wrap`).

### 4.2 Défilement local d'un tableau large sur mobile
Un tableau contenant plusieurs colonnes ne peut pas rétrécir indéfiniment sans devenir illisible. Avec `display: block; overflow-x: auto;` sur `.table-admin`, seul le tableau glisse horizontalement si besoin, sans casser le reste de la page.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter les règles `@media (max-width: 900px)` et `@media (max-width: 640px)` :** Ouvrez `src/admin/css/admin-style.css` et ajoutez en fin de fichier le bloc responsive complet :

```css
/* 8. Responsive Admin */
@media (max-width: 900px) {
    body {
        flex-direction: column;
        height: auto;
        min-height: 100vh;
    }

    .barre-laterale {
        width: 100%;
    }

    .menu-navigation {
        flex-direction: row;
        flex-wrap: wrap;
        padding: 12px;
    }

    .pied-barre-laterale {
        margin-top: 0;
        padding: 12px 20px;
    }

    .zone-principale {
        overflow: visible;
    }

    .en-tete-haut {
        height: auto;
        padding: 14px 20px;
        flex-wrap: wrap;
        gap: 12px;
    }

    .contenu-page {
        padding: 24px 16px;
    }

    .grille-champs,
    .grille-statistiques {
        flex-direction: column;
    }
}

@media (max-width: 640px) {
    .entete-formulaire {
        flex-direction: column;
        align-items: flex-start;
        gap: 12px;
    }

    .barre-recherche {
        width: 100%;
    }

    .barre-recherche input {
        width: 100%;
        flex: 1;
    }

    .barre-filtres {
        flex-direction: column;
        align-items: stretch;
    }

    .champ-filtre-recherche,
    .champ-filtre-select {
        flex: 1 1 auto;
    }

    .table-admin {
        display: block;
        overflow-x: auto;
    }

    .pied-formulaire {
        flex-direction: column;
    }

    .carte-login {
        padding: 24px;
        margin: 16px;
        width: auto;
    }
}
```

2. **Étape 2 — Tester chaque écran Admin dans DevTools :** Testez `auth/login.php`, `articles/liste.php`, `articles/form.php` et `categories/liste.php` à `768px` puis `375px`.

**Résultat attendu :** La barre latérale passe au-dessus du contenu en menu horizontal, `.barre-filtres` et `.barre-recherche` occupent toute la largeur sur mobile, et `.table-admin` défile proprement sans élargir la page.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Adapter un tableau de bord complet (sidebar, filtres, formulaires et tableaux) aux écrans tablette et mobile avec CSS3 pur.
- **Livrable réel :** `src/admin/css/admin-style.css`
- **Solution formateur :** [`src/admin/css/admin-style.css`]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/admin/css/admin-style.css)

## 7. Glossaire
- **Sidebar responsive :** Barre latérale qui bascule au-dessus du contenu principal sur tablette et smartphone.
- **`overflow-x: auto` :** Propriété CSS ajoutant un défilement horizontal uniquement sur le conteneur concerné si son contenu déborde.
- **Empilement flex :** Changement d'axe avec `flex-direction: column` pour afficher des blocs les uns sous les autres.
