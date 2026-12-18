---
layout: tuto
title: "Tester l'installation BDD (install.php) et le serveur local"
sous_titre: "Exécuter src/install.php avec database.sql et démarrer l'application via serve.ps1"
slug: "tester-installation-bdd-serveur-local"
permalink: /tutos/tester-installation-bdd-serveur-local/
tuto_id: "T.141.121"
ua: "UA.141.12"
type: "tuto-sequence"
etape: 12010
version: "normal"
nav_order: 1
---

## 1. Objectif
Vérifier le démarrage du serveur PHP local avec `serve.ps1`, exécuter le script `src/install.php` pour importer automatiquement `src/database.sql` dans MySQL et confirmer que l'application démarre sans erreur.

## 2. Prérequis
- Avoir finalisé l'adaptation responsive CSS de la session S12 (`T.122.253`).
- Disposer de PHP et du service MySQL local démarré sur votre poste.

## 3. Fichiers de départ
- [`src/install.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/install.php) — Script PDO qui exécute `database.sql` pour créer la base et les données de test.
- [`src/database.sql`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/database.sql) — Script SQL créant `blog_n1` et les `4` tables (`utilisateurs`, `auteurs`, `categories`, `articles`).
- [`src/db.php`]({{ site.depot_imitation_url }}/blob/main/sprint-11/src/db.php) — Paramètres de connexion PDO utilisés par tout le Blog.
- [`serve.ps1`]({{ site.depot_imitation_url }}/blob/main/sprint-11/serve.ps1) — Script PowerShell lançant le serveur PHP sur `localhost:8000` dans `src/`.

## 4. Notions Essentielles

### 4.1 Import automatisé d'un script SQL via `install.php`
Pour éviter d'importer un fichier `.sql` manuellement sur un poste neuf, `install.php` se connecte d'abord au serveur MySQL sans préciser de base, lit le contenu de `database.sql` avec `file_get_contents()`, puis l'exécute via `$pdo->exec()`. Les identifiants (`$host`, `$username`, `$password`) doivent correspondre à ceux de `src/db.php`.

### 4.2 Le script de lancement `serve.ps1`
À la racine du sprint, le script `serve.ps1` lance directement le serveur intégré de PHP en ciblant le dossier `src/` (`-t src`) et en activant toutes les erreurs pour faciliter le contrôle.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Contrôler les paramètres MySQL :** Ouvrez `src/db.php` et `src/install.php` et vérifiez que `$host = '127.0.0.1'`, `$username = 'root'`, `$password = 'admin'` et la base `blog_n1` correspondent bien à votre serveur MySQL local.

2. **Étape 2 — Démarrer le serveur local :** Ouvrez PowerShell à la racine du projet et lancez :

```bash
.\serve.ps1
```

3. **Étape 3 — Exécuter l'installation dans le navigateur :** Ouvrez `http://localhost:8000/install.php`, puis vérifiez les liens affichés vers `http://localhost:8000/index.php` et `http://localhost:8000/admin/index.php`.

**Résultat attendu :** La page `install.php` affiche les trois messages verts de validation (`Connexion au serveur MySQL réussie`, `Fichier SQL lu avec succès`, `Base de données, tables et données de test créées avec succès`) suivis de l'avertissement recommandant de supprimer `install.php` en production. L'accueil et l'administration s'ouvrent sans erreur PDO.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Vérifier les identifiants d'accès MySQL, démarrer un serveur local ciblant `src/` et exécuter un script d'installation SQL automatisé.
- **Livrable réel :** `src/install.php`
- **Solution formateur :** [`src/install.php`]({{ site.depot_imitation_url }}/blob/main/sprint-12/src/install.php) · [`serve.ps1`]({{ site.depot_imitation_url }}/blob/main/sprint-12/serve.ps1)

## 7. Glossaire
- **`install.php` :** Script PHP exécuté une fois lors de la mise en route pour créer la base de données et les comptes de test.
- **Serveur PHP local :** Serveur Web intégré de PHP (`localhost:8000`) permettant de tester l'application sans Apache ni WAMP.
- **Import SQL :** Exécution des instructions `CREATE DATABASE`, `CREATE TABLE` et `INSERT` d'un fichier `.sql` dans MySQL.
