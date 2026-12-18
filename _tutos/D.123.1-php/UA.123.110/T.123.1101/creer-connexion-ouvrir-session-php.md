---
layout: tuto
title: "Ouvrir la session PHP et rediriger l'administrateur connecté"
sous_titre: "Appeler session_start(), stocker $_SESSION['utilisateur_id'] et rediriger vers ../categories/liste.php"
slug: "creer-connexion-ouvrir-session-php"
permalink: /tutos/creer-connexion-ouvrir-session-php/
tuto_id: "T.123.1101"
ua: "UA.123.110"
type: "tuto-sequence"
etape: 10020
version: "normal"
nav_order: 1
---

## 1. Objectif
Activer la session PHP dans le contrôleur de connexion pour mémoriser l'administrateur connecté dans `$_SESSION` et le rediriger automatiquement vers la gestion des catégories.

## 2. Prérequis
- Avoir vérifié le mot de passe avec `password_verify()` dans `src/admin/auth/login.php` (`T.124.251`).
- Connaître la redirection HTTP avec `header("Location: ...")` et `exit()`.

## 3. Fichiers de départ
- `src/admin/auth/login.php` — Contrôleur contenant déjà le contrôle `password_verify()`.
- [`src/admin/categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/categories/liste.php) — Page d'arrivée après connexion réussie.

## 4. Notions Essentielles

### 4.1 Démarrer la session avec `session_start()`
HTTP est sans état : le serveur oublie le visiteur d'une page à l'autre. En appelant `session_start()` tout en haut du script PHP (avant tout affichage HTML), PHP active le tableau persistant `$_SESSION`.

```php
<?php
session_start();

$_SESSION['utilisateur_id'] = 1;
$_SESSION['utilisateur_prenom'] = 'Super';
?>
```

### 4.2 Éviter de reconnecter un administrateur déjà identifié
Si `$_SESSION['utilisateur_id']` existe déjà au chargement de la page de connexion, il est inutile de montrer le formulaire. On redirige aussitôt vers l'administration.

```php
<?php
session_start();

if (isset($_SESSION['utilisateur_id'])) {
    header("Location: ../categories/liste.php");
    exit();
}
?>
```

L'appel à `exit()` juste après `header(...)` stoppe immédiatement l'exécution du reste du script.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ouvrir la session en haut de `src/admin/auth/login.php` :** Ajoutez `session_start();` dès la première ligne de `src/admin/auth/login.php`, puis la redirection immédiate si `$_SESSION['utilisateur_id']` est déjà défini :

```php
<?php
// login.php : Traitement de la connexion
session_start();

// Si l'utilisateur est déjà connecté, on le redirige
if (isset($_SESSION['utilisateur_id'])) {
    header("Location: ../categories/liste.php");
    exit();
}
```

2. **Étape 2 — Enregistrer l'administrateur et rediriger après `password_verify()` :** Dans le bloc `if ($utilisateur && password_verify(...))` de `src/admin/auth/login.php`, mémorisez l'identifiant et le prénom puis redirigez vers `../categories/liste.php` :

```php
        // Vérification du mot de passe (password_verify pour N1)
        if ($utilisateur && password_verify($password, $utilisateur['mot_de_passe'])) {
            // Connexion réussie, création de la session
            $_SESSION['utilisateur_id'] = $utilisateur['id'];
            $_SESSION['utilisateur_prenom'] = $utilisateur['prenom'];

            header("Location: ../categories/liste.php");
            exit();
        } else {
            $erreur = "Email ou mot de passe incorrect.";
        }
```

3. **Étape 3 — Tester la connexion et le retour sur la page :** Connectez-vous sur `http://localhost:8000/admin/auth/login.php` avec `admin@blog.local` et le mot de passe `admin`. Essayez ensuite de rouvrir `http://localhost:8000/admin/auth/login.php` dans la barre d'adresse.

**Résultat attendu :** La connexion redirige immédiatement vers `admin/categories/liste.php`. En revenant sur `admin/auth/login.php`, le navigateur est aussitôt renvoyé vers `admin/categories/liste.php` car la session est active.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Initialiser une session PHP avec `session_start()`, stocker des données utilisateur dans `$_SESSION` et rediriger un administrateur déjà connecté.
- **Livrable réel :** `src/admin/auth/login.php`
- **Solution formateur :** [`src/admin/auth/login.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/auth/login.php)

## 7. Glossaire
- **`session_start()` :** Fonction PHP qui démarre ou reprend la session de l'utilisateur courant.
- **Superglobale `$_SESSION` :** Tableau associatif conservé côté serveur entre plusieurs requêtes d'un même visiteur.
- **Authentification :** Mécanisme qui vérifie l'identité d'un utilisateur avant d'ouvrir une session.
