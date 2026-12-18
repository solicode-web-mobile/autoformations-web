---
layout: tuto
title: "Valider le formulaire $_POST et rediriger en PRG"
sous_titre: "Nettoyer nom_categorie et couleur_categorie avec trim() puis rediriger vers liste.php"
slug: "valider-post-et-rediriger-prg"
permalink: /tutos/valider-post-et-rediriger-prg/
tuto_id: "T.123.181"
ua: "UA.123.18"
type: "tuto-sequence"
etape: 8040
version: "normal"
nav_order: 1
---

## 1. Objectif
Créer le contrôleur PHP qui reçoit la soumission `$_POST` du formulaire catégorie, nettoie et contrôle les champs, puis applique le pattern **PRG** (*Post-Redirect-Get*).

## 2. Prérequis
- Avoir terminé la vue `src/admin/categories/form-template.php` (`T.122.133`).
- Connaître la page cible `src/admin/categories/liste.php` (`T.124.141`).

## 3. Fichiers de départ
- `src/admin/categories/form-template.php` — Vue HTML contenant `nom_categorie`, `couleur_categorie` et `$erreur`.
- `src/db.php` ([voir sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-07/src/db.php)) — Fichier de connexion PDO prêt à inclure.

## 4. Notions Essentielles

### 4.1 Nettoyer et valider `$_POST` avec `trim()` et `empty()`
Un utilisateur peut envoyer uniquement des espaces dans un champ. La fonction `trim()` retire les espaces inutiles au début et à la fin avant de vérifier avec `empty()`.

```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $titre = trim($_POST['titre'] ?? '');
    if (empty($titre)) {
        $erreur = "Le champ titre est obligatoire.";
    }
}
```

### 4.2 Éviter le double envoi grâce au pattern PRG
Sans redirection après un `POST`, appuyer sur `F5` renvoie le formulaire une deuxième fois. La redirection HTTP `header("Location: ...")` suivie de `exit()` bascule aussitôt le navigateur en `GET`.

```php
header("Location: index.php");
exit();
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Initialiser le contrôleur :** Créez `src/admin/categories/form.php` avec l'inclusion de `db.php` et les variables attendues par `form-template.php` :

```php
<?php
require_once '../../db.php';

$erreur = "";
$id = isset($_GET['id']) ? (int)$_GET['id'] : null;
$libelle = "";
$couleur = "";
```

2. **Étape 2 — Traiter le `POST` et rediriger en PRG :** Ajoutez la lecture de `$_POST`, la validation avec `trim()` / `empty()`, puis la redirection vers `liste.php` avant d'inclure la vue :

```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $libelle = trim($_POST['nom_categorie'] ?? '');
    $couleur = trim($_POST['couleur_categorie'] ?? '');

    if (empty($libelle) || empty($couleur)) {
        $erreur = "Veuillez remplir tous les champs obligatoires.";
    } else {
        // L'enregistrement en base sera ajouté à l'étape suivante (T.124.261)
        header("Location: liste.php");
        exit();
    }
}

require 'form-template.php';
?>
```

3. **Étape 3 — Tester dans le navigateur :** Cliquez sur **Nouvelle Catégorie** (`http://localhost:8000/admin/categories/form.php`). Envoyez un champ rempli uniquement d'espaces (ou en retirant provisoirement `required` dans les DevTools) pour voir `$erreur`, puis envoyez des valeurs valides pour observer la redirection vers `liste.php`.

**Résultat attendu :** Une soumission invalide reste sur `form.php` avec le message `Veuillez remplir tous les champs obligatoires.`, et une soumission valide redirige aussitôt vers `liste.php`.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Nettoyer `$_POST`, afficher une erreur sans perdre les saisies et sécuriser l'envoi avec le pattern PRG.
- **Livrable réel :** `src/admin/categories/form.php`
- **Solution formateur :** [Voir `src/admin/categories/form.php` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/form.php)

## 7. Glossaire
- **Superglobale `$_POST` :** Tableau associatif PHP contenant les données envoyées par un formulaire en méthode `POST`.
- **Fonction `trim()` :** Fonction PHP qui supprime les espaces superflus autour d'une chaîne.
- **Pattern PRG :** Enchaînement *Post-Redirect-Get* qui évite le renvoi multiple au rechargement de page.
