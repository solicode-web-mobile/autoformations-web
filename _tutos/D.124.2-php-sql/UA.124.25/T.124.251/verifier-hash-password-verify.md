---
layout: tuto
title: "Vérifier le hash bcrypt avec password_verify()"
sous_titre: "Contrôler les champs vides, tester password_verify() et afficher $erreur dans login.php"
slug: "verifier-hash-password-verify"
permalink: /tutos/verifier-hash-password-verify/
tuto_id: "T.124.251"
ua: "UA.124.25"
type: "tuto-sequence"
etape: 10010
version: "normal"
nav_order: 1
---

## 1. Objectif
Compléter le contrôleur de connexion pour rejeter les champs vides, vérifier le mot de passe saisi contre son hash bcrypt en base de données avec `password_verify()` et afficher un message d'erreur générique.

## 2. Prérequis
- Avoir créé `src/admin/auth/login.php` et `src/admin/auth/login-template.php` (`T.124.161`).
- Comprendre les conditions `if / else` en PHP (`UA.123.13`).

## 3. Fichiers de départ
- `src/admin/auth/login.php` — Fichier de l'étape précédente contenant déjà le `SELECT ... WHERE email = :email`.
- `src/admin/auth/login-template.php` — Gabarit HTML affichant la variable `$erreur`.
- [`src/db.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/db.php) — Connexion PDO vers `blog_n1`.

## 4. Notions Essentielles

### 4.1 Rejeter les champs vides avec `empty()`
Avant d'exécuter une requête SQL, on vérifie que `$email` et `$password` ne sont pas vides. Si l'un manque, on arrête le traitement et on remplit `$erreur`.

```php
<?php
if (empty($emailSaisi) || empty($motDePasseSaisi)) {
    $erreur = "Veuillez remplir tous les champs.";
}
?>
```

### 4.2 Vérifier un hash avec `password_verify()`
Un mot de passe en base n'est jamais stocké en clair : il est haché avec bcrypt (par exemple `$2y$10$...`). On ne peut pas comparer avec `===`. On utilise `password_verify($motDePasseSaisi, $hashEnBase)` qui renvoie `true` ou `false`.

```php
<?php
if ($compte && password_verify($motDePasseSaisi, $compte['mot_de_passe'])) {
    echo "Identifiants valides";
}
?>
```

Tester `$compte && ...` vérifie d'abord qu'un utilisateur a été trouvé, ce qui évite une erreur PHP quand `$compte` vaut `false`.

### 4.3 Message d'erreur générique
Si l'email n'existe pas ou si le mot de passe est faux, on affiche toujours le **même message générique** : `"Email ou mot de passe incorrect."`. On ne précise jamais quel champ est faux pour ne pas aider un attaquant.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Tester les champs vides avant la requête SQL :** Ouvrez `src/admin/auth/login.php` et encadrez la requête préparée dans le bloc `else` après `if (empty($email) || empty($password))`.

2. **Étape 2 — Ajouter `password_verify()` et le message générique :** Complétez le bloc `POST` de `src/admin/auth/login.php` ainsi :

```php
    $email = $_POST['email'] ?? '';
    $password = $_POST['password'] ?? '';

    if (empty($email) || empty($password)) {
        $erreur = "Veuillez remplir tous les champs.";
    } else {
        // Recherche de l'utilisateur par email
        $stmt = $pdo->prepare("SELECT * FROM utilisateurs WHERE email = :email");
        $stmt->execute(['email' => $email]);
        $utilisateur = $stmt->fetch();

        // Vérification du mot de passe (password_verify pour N1)
        if ($utilisateur && password_verify($password, $utilisateur['mot_de_passe'])) {
            $erreur = "";
        } else {
            $erreur = "Email ou mot de passe incorrect.";
        }
    }
```

3. **Étape 3 — Tester les deux cas d'erreur dans le navigateur :** Ouvrez `http://localhost:8000/admin/auth/login.php`, puis testez avec un email inconnu et ensuite avec un mauvais mot de passe sur `admin@blog.local`. Testez enfin `admin@blog.local` avec le mot de passe `admin`.

**Résultat attendu :** Un email inconnu et un mauvais mot de passe affichent tous les deux l'encadré rouge `"Email ou mot de passe incorrect."`. Avec `admin@blog.local` et `admin`, aucune erreur ne s'affiche.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Contrôler la présence des champs en PHP et vérifier un mot de passe haché avec `password_verify()` sans exposer d'information sensible.
- **Livrable réel :** `src/admin/auth/login.php`
- **Solution formateur :** [`src/admin/auth/login.php`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/admin/auth/login.php)

## 7. Glossaire
- **`password_verify()` :** Fonction PHP qui compare un mot de passe en clair avec son empreinte hachée en base de données.
- **Hachage bcrypt :** Algorithme de chiffrement à sens unique qui transforme un mot de passe en chaîne sécurisée (`$2y$...`).
- **Erreur générique :** Message volontairement identique en cas d'échec pour masquer si l'email ou le mot de passe est incorrect.
