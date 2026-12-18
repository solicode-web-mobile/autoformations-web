---
layout: tuto
title: "Vérifier les prérequis d'accès et rédiger src/README.md"
sous_titre: "Documenter l'installation, l'accès Public/Admin et les comptes de test dans src/README.md"
slug: "rediger-guide-deploiement-readme"
permalink: /tutos/rediger-guide-deploiement-readme/
tuto_id: "T.141.122"
ua: "UA.141.12"
type: "tuto-sequence"
etape: 12011
version: "normal"
nav_order: 2
---

## 1. Objectif
Documenter la procédure complète de démarrage, d'installation de la base de données et de connexion dans `src/README.md` afin que n'importe quel développeur ou membre du jury puisse lancer l'application.

## 2. Prérequis
- Avoir testé `src/install.php` et `.\serve.ps1` sans erreur (`T.141.121`).
- Connaître les URLs d'accès Public et Admin ainsi que les identifiants du compte administrateur.

## 3. Fichiers de départ
- [`src/db.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/db.php) — Paramètres PDO et nom de la base `blog_n1`.
- [`serve.ps1`]({{ site.depot_imitation_url }}/blob/main/sprint-11/serve.ps1) — Commande de lancement local sur `http://localhost:8000`.

## 4. Notions Essentielles

### 4.1 Pourquoi rédiger un fichier `README.md` technique
Une application Web livrée sans documentation oblige l'utilisateur à lire tout le code source pour savoir comment la démarrer. Un bon `README` donne immédiatement l'ordre exact des étapes : **lancer le serveur → installer la base → ouvrir les URLs avec les identifiants de test**.

### 4.2 Vérifier l'exactitude des adresses et identifiants
Avant de livrer, on relit chaque chemin, numéro de port (`8000`) et mot de passe écrit dans le guide en rejouant la procédure soi-même depuis le début.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le fichier `src/README.md` :** Créez `src/README.md` et ajoutez le titre et les trois étapes de lancement (`.\serve.ps1`, `http://localhost:8000/install.php`, puis les URLs Public/Admin et la note WAMP/XAMPP) :

```markdown
# Application Blog N1

Bienvenue dans le code source de l'application "Mon Blog Personnel", développé pour les apprenants de la Spartel Dev Academy (Niveau N1).

## Comment lancer le projet ?

### 1. Démarrer le serveur local
Vous pouvez utiliser le script fourni pour lancer un serveur local PHP très rapidement sans avoir besoin de logiciels lourds comme WAMP ou XAMPP.

- Faites un clic-droit sur le fichier `serve.ps1` et choisissez **"Exécuter avec PowerShell"**.
- *Ou* dans votre terminal VS Code, tapez : `.\serve.ps1`

L'application sera alors accessible à l'adresse : **http://localhost:8000**

### 2. Installer la Base de Données
Une fois le serveur lancé, la base de données n'est pas encore créée.
Rendez-vous simplement à cette adresse dans votre navigateur :
**http://localhost:8000/install.php**

Ce script va automatiquement créer la base de données `blog_n1`, créer toutes les tables (`utilisateurs`, `categories`, `auteurs`, `articles`) et insérer des données de test.

### 3. Profiter de l'application
- **Site public** : http://localhost:8000/index.php
- **Espace Administration** : http://localhost:8000/admin/index.php
  - *Email* : admin@blog.local
  - *Mot de passe* : admin

---
*Note : Si vous utilisez WAMP ou XAMPP, placez ce dossier dans `htdocs` ou `www`, allumez MySQL, puis exécutez `install.php` depuis votre navigateur.*
```

2. **Étape 2 — Rejouer le guide de bout en bout :** Suivez uniquement les commandes et liens de votre `src/README.md` pour vérifier que chaque adresse et les identifiants `admin@blog.local` / `admin` fonctionnent.

**Résultat attendu :** `src/README.md` documente précisément le démarrage via `.\serve.ps1`, l'installation via `http://localhost:8000/install.php`, les deux URLs d'accès et les identifiants de connexion.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Rédiger une documentation de déploiement locale reproductible, vérifiée de bout en bout.
- **Livrable réel :** `src/README.md`
- **Solution formateur :** [`src/README.md`]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/README.md)

## 7. Glossaire
- **`README` technique :** Fichier texte Markdown expliquant comment installer, lancer et tester un projet logiciel.
- **Prérequis système :** Logiciels et services nécessaires avant d'exécuter l'application (ici PHP et MySQL).
- **Guide de déploiement :** Procédure ordonnée permettant de mettre en route l'application sur un poste neuf.
