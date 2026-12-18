---
layout: tuto
title: "Extraire l'utilisateur administrateur par email en SQL"
sous_titre: "Créer login-template.php depuis Sprint 09 et préparer SELECT * FROM utilisateurs WHERE email = :email"
slug: "extraire-utilisateur-par-email-sql"
permalink: /tutos/extraire-utilisateur-par-email-sql/
tuto_id: "T.124.161"
ua: "UA.124.16"
type: "tuto-sequence"
etape: 10000
version: "normal"
nav_order: 1
---

## 1. Objectif
Démarrer l'espace de connexion Admin depuis le **Sprint 09**, créer la vue du formulaire de connexion et rechercher l'administrateur dans la table `utilisateurs` par son `email` avec une requête préparée PDO.

> **Dossier de départ (Sprint 09) :** Ce premier tutoriel de codage du Blog en S10 démarre à partir de l'état validé du **[Sprint 09 (`sprint-09/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-09/src)** ([dépôt Sprint 09 complet]({{ site.depot_imitation_url }}/tree/main/sprint-09)).

## 2. Prérequis
- Avoir terminé la session S9 (`CRUD Articles Admin` avec base `blog_n1` et table `utilisateurs`).
- Savoir préparer une requête SQL avec un paramètre nommé (`:param`) en PDO (`UA.124.13`, `UA.124.22`).

## 3. Fichiers de départ
- **[Sprint 09 (`sprint-09/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-09/src)** — Dossier de départ complet de la session S10 :
  - [`src/db.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/db.php) — Connexion PDO vers la base `blog_n1`.
  - [`src/database.sql`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/database.sql) — Contient déjà la table `utilisateurs` et le compte `admin@blog.local`.
  - [`src/admin/css/admin-style.css`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/css/admin-style.css) — Feuille de style incluant la mise en page `.page-login` et `.carte-login`.

## 4. Notions Essentielles

### 4.1 La table `utilisateurs` déjà prête
Pour se connecter à l'administration, le Blog possède une table `utilisateurs`. Chaque compte stocke `nom`, `prenom`, `email` (unique) et `mot_de_passe` haché.

### 4.2 Rechercher un compte par `email` avec `WHERE` et `:email`
Pour retrouver un seul administrateur, on filtre avec `WHERE email = :email`. Le paramètre nommé `:email` protège la requête contre les injections SQL.

```php
<?php
$stmt = $pdo->prepare("SELECT * FROM utilisateurs WHERE email = :email");
$stmt->execute(['email' => $emailSaisi]);
$compte = $stmt->fetch();
?>
```

Avec `$stmt->fetch()`, PDO renvoie un tableau associatif si l'email existe, ou `false` sinon.

### 4.3 Attribut `hidden` pour une alerte JavaScript
En HTML, l'attribut booléen `hidden` cache un bloc dès le chargement de la page. JavaScript pourra ensuite afficher ou masquer ce bloc sans recharger la page.

```html
<div class="alerte-erreur js-login-erreur" hidden></div>
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le dossier et la vue du formulaire :** Dans le projet hérité du **Sprint 09**, créez le dossier `src/admin/auth/` puis créez le fichier `src/admin/auth/login-template.php` avec le formulaire `.js-form-login`, les champs `#email` et `#password`, ainsi que la zone `.js-login-erreur` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Connexion - Admin Mon Blog</title>
    <!-- On utilise le CSS de l'administration -->
    <link rel="stylesheet" href="../css/admin-style.css">
</head>
<body class="page-login">

    <main class="carte-login">

        <div class="logo-icone logo-login">B.</div>
        <h1>Bienvenue</h1>
        <p>Connectez-vous à votre espace administrateur</p>

        <?php if (!empty($erreur)): ?>
            <div class="alerte-erreur">
                <?= htmlspecialchars($erreur, ENT_QUOTES, 'UTF-8') ?>
            </div>
        <?php endif; ?>

        <div class="alerte-erreur js-login-erreur" hidden></div>

        <form action="login.php" method="POST" class="formulaire-login js-form-login">

            <div class="groupe-champ">
                <label for="email">Adresse email</label>
                <!-- On conserve la valeur saisie en cas d'erreur -->
                <input type="email" id="email" name="email" class="champ-texte" placeholder="admin@blog.local" value="<?= htmlspecialchars($_POST['email'] ?? 'admin@blog.local', ENT_QUOTES, 'UTF-8') ?>" required>
            </div>

            <div class="groupe-champ">
                <div class="entete-mot-de-passe">
                    <label for="password">Mot de passe</label>
                    <a href="#password" class="lien-oublie">Oublié ?</a>
                </div>
                <input type="password" id="password" name="password" class="champ-texte" placeholder="••••••••" value="admin" required>
            </div>

            <button type="submit" class="bouton-login">
                Se connecter
            </button>

        </form>

    </main>

    <footer class="pied-login">
        <a href="../../index.php" class="lien-retour-public">Retour au site public</a>
    </footer>

    <script defer src="../../js/admin.js"></script>
</body>
</html>
```

2. **Étape 2 — Créer `src/admin/auth/login.php` :** Récupérez `$email` et `$password` envoyés en `POST`, puis chargez `login-template.php` en bas du fichier :

```php
<?php
// login.php : Traitement de la connexion
$erreur = "";

// Traitement du formulaire
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    require_once '../../db.php';

    $email = $_POST['email'] ?? '';
    $password = $_POST['password'] ?? '';

    // Recherche de l'utilisateur par email
    $stmt = $pdo->prepare("SELECT * FROM utilisateurs WHERE email = :email");
    $stmt->execute(['email' => $email]);
    $utilisateur = $stmt->fetch();
}

// Affichage du formulaire
require 'login-template.php';
?>
```

3. **Étape 3 — Vérifier l'affichage et la requête :** Lancez votre serveur PHP dans `src/` puis ouvrez `http://localhost:8000/admin/auth/login.php`.

**Résultat attendu :** La page affiche la carte de connexion stylée par `admin-style.css` avec le champ `admin@blog.local`, sans erreur SQL lors du clic sur **Se connecter**.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Créer un gabarit de connexion HTML5 et interroger une table par `email` avec une requête préparée PDO et `fetch()`.
- **Livrable réel :** `src/admin/auth/login-template.php` et `src/admin/auth/login.php`
- **Solution formateur :** [`src/admin/auth/login-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/auth/login-template.php) · [`src/admin/auth/login.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/auth/login.php)

## 7. Glossaire
- **Clause `WHERE` :** Mot-clé SQL qui filtre les lignes d'une table selon une condition.
- **Paramètre `:email` :** Marqueur nommé dans une requête préparée pour transmettre l'email en sécurité.
- **Méthode `fetch()` :** Méthode PDO qui lit une seule ligne de résultat SQL sous forme de tableau associatif.
