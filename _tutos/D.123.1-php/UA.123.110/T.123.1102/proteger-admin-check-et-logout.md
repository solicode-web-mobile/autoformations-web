---
layout: tuto
title: "Protéger les contrôleurs Admin avec check.php et déconnecter"
sous_titre: "Inclure ../auth/check.php dans les 4 contrôleurs CRUD et implémenter logout.php"
slug: "proteger-admin-check-et-logout"
permalink: /tutos/proteger-admin-check-et-logout/
tuto_id: "T.123.1102"
ua: "UA.123.110"
type: "tuto-sequence"
etape: 10021
version: "normal"
nav_order: 2
---

## 1. Objectif
Créer un garde d'accès centralisé dans `check.php`, protéger les 4 contrôleurs CRUD de l'administration (catégories et articles), puis permettre à l'administrateur de fermer sa session avec `logout.php`.

## 2. Prérequis
- Avoir ouvert la session dans `src/admin/auth/login.php` (`T.123.1101`).
- Savoir inclure un fichier PHP avec `require_once`.

## 3. Fichiers de départ
- [`src/admin/categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/categories/liste.php) — Contrôleur de la liste des catégories.
- [`src/admin/categories/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/categories/form.php) — Contrôleur du formulaire catégorie.
- [`src/admin/articles/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste.php) — Contrôleur de la liste des articles.
- [`src/admin/articles/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form.php) — Contrôleur du formulaire article.

## 4. Notions Essentielles

### 4.1 Centraliser la vérification d'accès dans un fichier dédié
Au lieu de recopier `session_start()` et la redirection dans chaque page Admin, on écrit la vérification une seule fois dans un fichier garde. Ensuite, chaque contrôleur protégé commence par `require_once` sur ce garde.

```php
<?php
session_start();

if (!isset($_SESSION['utilisateur_id'])) {
    header("Location: ../auth/login.php");
    exit();
}
?>
```

Comme ce fichier appelle déjà `session_start()`, les vues incluses peuvent aussi lire `$_SESSION['utilisateur_prenom']` sans erreur.

### 4.2 Fermer proprement une session
Pour déconnecter un utilisateur, on efface les variables en mémoire avec `session_unset()`, puis on détruit la session côté serveur avec `session_destroy()`. On redirige ensuite vers la page de connexion.

```php
<?php
session_start();
session_unset();
session_destroy();

header("Location: login.php");
exit();
?>
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le garde `src/admin/auth/check.php` :** Créez le fichier `src/admin/auth/check.php` avec la vérification de `$_SESSION['utilisateur_id']` :

```php
<?php
// auth.php : Vérifie que l'utilisateur est connecté pour accéder à l'administration
session_start();

if (!isset($_SESSION['utilisateur_id'])) {
    header("Location: ../auth/login.php");
    exit();
}
?>
```

2. **Étape 2 — Protéger les 4 contrôleurs Admin :** Ouvrez `src/admin/categories/liste.php`, `src/admin/categories/form.php`, `src/admin/articles/liste.php` et `src/admin/articles/form.php`. Ajoutez cette ligne juste avant `require_once '../../db.php';` :

```php
require_once '../auth/check.php';
require_once '../../db.php';
```

3. **Étape 3 — Créer la déconnexion `src/admin/auth/logout.php` :** Créez `src/admin/auth/logout.php` pour vider et détruire la session (le lien **Déconnexion** des vues Admin pointe déjà vers `../auth/logout.php`) :

```php
<?php
// logout.php : Déconnexion de l'administrateur
session_start();
session_unset();
session_destroy();

header("Location: login.php");
exit();
?>
```

4. **Étape 4 — Vérifier la protection et la déconnexion :** Sur `admin/categories/liste.php` connecté, vérifiez le message `Bonjour, Super` en haut à droite. Cliquez sur **Déconnexion** dans la barre latérale, puis tentez d'ouvrir `http://localhost:8000/admin/articles/liste.php` directement.

**Résultat attendu :** Connecté, l'en-tête affiche `Bonjour, Super`. Après un clic sur **Déconnexion**, le navigateur revient sur `admin/auth/login.php` et toute tentative d'accès direct à `admin/articles/liste.php` ou `admin/categories/liste.php` redirige immédiatement vers `admin/auth/login.php`.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Protéger plusieurs pages PHP avec un garde d'accès centralisé et fermer proprement une session avec `session_unset()` et `session_destroy()`.
- **Livrable réel :** `src/admin/auth/check.php`, `src/admin/auth/logout.php`, `src/admin/categories/liste.php`, `src/admin/categories/form.php`, `src/admin/articles/liste.php` et `src/admin/articles/form.php`
- **Solution formateur :** [`check.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/auth/check.php) · [`logout.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/auth/logout.php) · [`categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/categories/liste.php) · [`categories/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/categories/form.php) · [`articles/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/articles/liste.php) · [`articles/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/articles/form.php)

## 7. Glossaire
- **Garde d'accès (`check.php`) :** Script inclus en haut des contrôleurs pour bloquer les visiteurs non authentifiés.
- **`session_destroy()` :** Fonction PHP qui supprime la session active côté serveur.
- **Contrôle d'accès :** Règle qui limite l'ouverture d'une page aux utilisateurs autorisés.
