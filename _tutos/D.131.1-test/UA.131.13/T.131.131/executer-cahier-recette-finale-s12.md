---
layout: tuto
title: "Exécuter le cahier de recette finale Public et Admin"
sous_titre: "Valider l'ensemble des parcours et finaliser cahier-recette-finale-s12.md"
slug: "executer-cahier-recette-finale-s12"
permalink: /tutos/executer-cahier-recette-finale-s12/
tuto_id: "T.131.131"
ua: "UA.131.13"
type: "tuto-isole"
etape: 12040
version: "normal"
nav_order: 1
---

## 1. Objectif
Exécuter la recette finale complète de l'application Blog avant la soutenance, vérifier tous les modules (Installation BDD, Public, Responsive, Admin, Sécurité, Qualité) et consigner les verdicts `OK` dans `docs/recette/cahier-recette-finale-s12.md`.

## 2. Prérequis
- Avoir terminé le responsive CSS (`T.122.253`) et la documentation locale (`T.141.121`, `T.141.122`).
- Disposer du serveur PHP local (`.\serve.ps1`) et de la base `blog_n1` installée.

## 3. Notions Essentielles

### 3.1 Différence entre test partiel et recette finale bout-en-bout
La recette finale contrôle l'application **dans son ensemble**, du premier lancement jusqu'à la déconnexion, comme le fera le jury en soutenance. Elle réunit dans un seul cahier les scénarios Public, Admin, Responsive et qualité du code.

### 3.2 Critère de décision avant soutenance
Un cahier de recette prêt pour la soutenance doit afficher **`100 %` de statuts `OK`** sur les parcours attendus, sans erreur PHP ni faille d'échappement XSS visible.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Préparer `docs/recette/cahier-recette-finale-s12.md` :** Créez le fichier `docs/recette/cahier-recette-finale-s12.md` avec un bloc par module à tester.

2. **Étape 2 — Exécuter la recette complète sur `src/` :** Vérifiez dans votre navigateur ([index.php]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/index.php), [login.php]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/admin/auth/login.php), [articles/liste.php]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/admin/articles/liste.php)) les `4` axes suivants :
   - **Installation BDD :** exécution de `src/install.php` (ou import `src/database.sql`) pour recréer `blog_n1` et le compte `admin@blog.local` / `admin`.
   - **Espace Public & Responsive :** navigation entre `index.php`, `article.php?id=`, `categories.php?id=`, `apropos.php`, contrôle `src/js/script.js` et rendu `@media` (`900px` et `640px`) sans défilement horizontal.
   - **Espace Admin protégé :** connexion `login.php`, protection `check.php`, CRUD Catégories, CRUD Articles avec upload image, recherche `q`, filtre `categorie_id`, touche `Escape` et `logout.php`.
   - **Qualité technique :** contrôle `php -l`, encodage UTF-8 sans BOM et échappement `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`.

3. **Étape 3 — Consigner tous les statuts `OK` :** Enregistrez chaque résultat validé dans `docs/recette/cahier-recette-finale-s12.md` pour votre dossier de soutenance.

**Résultat attendu :** Les `4` modules du cahier `docs/recette/cahier-recette-finale-s12.md` affichent le statut `OK`, sans aucune erreur PHP, SQL ou console JavaScript.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Conduire une recette applicative complète avant livraison et formaliser les preuves de validation pour un jury technique.
- **Livrable réel :** `docs/recette/cahier-recette-finale-s12.md`
- **Solution formateur :** [`docs/recette/cahier-recette-finale-s12.md`]({{ site.depot_imitation_url }}/blob/main/sprint-12/docs/recette/cahier-recette-finale-s12.md)

## 6. Glossaire
- **Cahier de recette :** Document officiel listant tous les scénarios testés pour certifier qu'une application est prête à livrer.
- **Validation bout-en-bout :** Test complet en conditions réelles depuis l'installation jusqu'aux écrans finaux.
- **Soutenance :** Présentation orale et démonstration technique de l'application devant un jury.
