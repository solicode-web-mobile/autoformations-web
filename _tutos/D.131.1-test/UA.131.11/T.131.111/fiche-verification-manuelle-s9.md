---
layout: tuto
title: "Rédiger et exécuter la fiche de vérification S9"
sous_titre: "Tester manuellement chaque opération du CRUD Articles et consigner les résultats OK/KO"
slug: "fiche-verification-manuelle-s9"
permalink: /tutos/fiche-verification-manuelle-s9/
tuto_id: "T.131.111"
ua: "UA.131.11"
type: "tuto-isole"
etape: 9050
version: "normal"
nav_order: 1
---

## 1. Objectif
Concevoir et exécuter une fiche de recette manuelle pour contrôler dans le navigateur chaque scénario du CRUD Articles et consigner les statuts `OK` ou `KO`.

## 2. Prérequis
- Disposer du CRUD Articles complet et débogué (`T.123.193`, `T.125.241`).
- Avoir le serveur PHP local et MySQL en cours d'exécution (`http://localhost:8000/admin/articles/liste.php`).

## 3. Notions Essentielles

### 3.1 Anatomie d'un scénario de recette manuelle
Un test manuel utile décrit toujours les **prérequis**, l'**action précise** dans le navigateur, le **résultat attendu**, le **résultat obtenu** et le verdict **`OK` / `KO`**.

```markdown
- **Scénario :** Ajout avec titre vide
- **Action :** Cliquer sur Enregistrer sans remplir le titre
- **Attendu :** Affichage du message d'erreur sans insertion en base
- **Obtenu :** Message affiché correctement
- **Statut :** OK
```

### 3.2 Couvrir les cas passants et les cas d'erreur
Tester uniquement quand tout va bien ne suffit pas. Il faut aussi vérifier les rejets de sécurité (champs vides, image `.txt`, annulation JS de suppression).

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Préparer la fiche de recette :** Créez le fichier `docs/recette/fiche-verification-s9.md` avec les prérequis de test (serveur PHP démarré sur `src/`, base `blog_n1` installée).

2. **Étape 2 — Décrire les 5 scénarios CRUD Articles :** Listez 5 cas de test couvrant :
   - Tri décroissant de la liste et affichage des colonnes Catégorie / Auteur (`admin/articles/liste.php`).
   - Création d'un article valide avec upload d'image `.jpg` ou `.png`.
   - Rejet d'un fichier invalide (extension `.txt` ou taille > `2 Mo`).
   - Modification d'un article sans changer l'image (`image_existante` préservée).
   - Suppression avec test de `Annuler` puis `OK` sur `window.confirm()`.

3. **Étape 3 — Exécuter chaque scénario et consigner les statuts :** Ouvrez `admin/articles/liste.php` ([liste.php]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste.php), [form.php]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form.php)), jouez les 5 tests dans le navigateur et notez `OK` (ou `KO` avec détail de l'anomalie) pour chacun.

**Résultat attendu :** Le document `docs/recette/fiche-verification-s9.md` rassemble les 5 scénarios exécutés avec le statut `OK` validé sur l'application S9.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Structurer un cahier de test fonctionnel couvrant les cas nominaux et les cas d'erreur puis valider un module Web manuellement.
- **Livrable réel :** `docs/recette/fiche-verification-s9.md`
- **Solution formateur :** [Voir `docs/recette/fiche-verification-s9.md` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-09/docs/recette/fiche-verification-s9.md)

## 6. Glossaire
- **Fiche de recette :** Document listant les vérifications manuelles réalisées avant de livrer une fonctionnalité.
- **Statut `OK` / `KO` :** Verdict binaire indiquant si le comportement observé correspond au résultat attendu.
- **Jeu de données :** Ensemble de valeurs de test (valides et invalides) saisies pendant la vérification.
