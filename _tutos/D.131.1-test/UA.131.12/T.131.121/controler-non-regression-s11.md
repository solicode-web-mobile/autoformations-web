---
layout: tuto
title: "Exécuter le contrôle de non-régression S11"
sous_titre: "Vérifier les fonctionnalités existantes et rédiger rapport-non-regression-s11.md"
slug: "controler-non-regression-s11"
permalink: /tutos/controler-non-regression-s11/
tuto_id: "T.131.121"
ua: "UA.131.12"
type: "tuto-isole"
etape: 11060
version: "normal"
nav_order: 1
---

## 1. Objectif
Vérifier après l'ajout de la recherche et des filtres qu'aucune fonctionnalité déjà livrée (Public, Authentification, CRUD Catégories et Articles) n'a régressé, puis consigner le bilan dans `docs/recette/rapport-non-regression-s11.md`.

## 2. Prérequis
- Avoir terminé la recherche `LIKE` et les interactions JS de la session S11 (`T.124.172`, `T.122.362`).
- Disposer du serveur PHP local démarré sur `src/` et de la base `blog_n1` active.

## 3. Notions Essentielles

### 3.1 Comparer avant et après évolution (non-régression)
Une évolution sur une page existante peut parfois casser une ancienne fonctionnalité sans erreur visible immédiate. Un test de non-régression consiste à rejouer les parcours principaux livrés lors des sessions précédentes pour vérifier qu'ils restent valides.

```markdown
- **Parcours :** Authentification Admin (`check.php` + `logout.php`)
- **Action :** Accéder à `admin/articles/liste.php` après déconnexion
- **Statut :** OK
```

### 3.2 Signaler un problème reproductible hors périmètre
Si un bug dépasse le périmètre technique N1 (ou nécessite un changement hors code personnel), on ne contourne pas le problème en silence : on note l'URL exacte, les étapes pour le reproduire et l'erreur observée.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le rapport :** Créez le fichier `docs/recette/rapport-non-regression-s11.md` avec un titre clair et une liste structurée des vérifications effectuées.

2. **Étape 2 — Rejouer les parcours existants et les filtres S11 :** Testez dans le navigateur vos pages locales ([articles/liste.php]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/articles/liste.php), [categories/liste.php]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/admin/categories/liste.php)) sur ces `6` points minimum :
   - **Espace Public :** ouverture de `index.php`, `categories.php`, `article.php?id=1`, `apropos.php`.
   - **Authentification :** connexion, affichage du prénom dans l'en-tête, protection `check.php` et déconnexion `logout.php`.
   - **CRUD Catégories :** ajout, édition, suppression avec confirmation `.js-confirm-delete`.
   - **CRUD Articles :** ajout avec image, édition sans perte d'image, suppression.
   - **Filtres S11 :** recherche `LIKE` sur Catégories et Articles, combinaison avec `categorie_id`, soumission `change`, touche `Escape` et **Réinitialiser**.
   - **Syntaxe PHP :** exécution de `php -l` sur les fichiers modifiés sans erreur.

3. **Étape 3 — Consigner les statuts `OK` / `KO` :** Notez le résultat de chaque contrôle dans `docs/recette/rapport-non-regression-s11.md` (en documentant tout `KO` avec les étapes de reproduction).

**Résultat attendu :** Le fichier `docs/recette/rapport-non-regression-s11.md` confirme que tous les parcours existants et les filtres S11 sont validés `OK` sans erreur PHP ni erreur console JS.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Exécuter un contrôle de non-régression avant/après évolution et rédiger un rapport de vérification exploitable.
- **Livrable réel :** `docs/recette/rapport-non-regression-s11.md`
- **Solution formateur :** [`docs/recette/rapport-non-regression-s11.md`]({{ site.depot_imitation_url }}/blob/main/sprint-11/docs/recette/rapport-non-regression-s11.md)

## 6. Glossaire
- **Non-régression :** Vérification qu'une modification récente n'a pas cassé d'anciennes fonctionnalités.
- **Parcours critique :** Enchaînement d'actions indispensables au bon fonctionnement de l'application (connexion, création, affichage).
- **Rapport de test :** Document synthétique enregistrant les scénarios testés et leur verdict `OK` ou `KO`.
