---
layout: tuto
title: "Insérer et modifier une catégorie avec PDO préparé"
sous_titre: "Exécuter INSERT INTO et UPDATE SET sur la table categories dans form.php"
slug: "inserer-modifier-categorie-pdo"
permalink: /tutos/inserer-modifier-categorie-pdo/
tuto_id: "T.124.261"
ua: "UA.124.26"
type: "tuto-sequence"
etape: 8050
version: "normal"
nav_order: 1
---

## 1. Objectif
Connecter le contrôleur `form.php` à MySQL avec des requêtes préparées PDO pour enregistrer une nouvelle catégorie (`INSERT`) et modifier une catégorie existante (`UPDATE`).

## 2. Prérequis
- Avoir mis en place la validation `$_POST` et le PRG dans `src/admin/categories/form.php` (`T.123.181`).
- Connaître `prepare()` et `execute()` avec PDO (`UA.124.23`).

## 3. Fichiers de départ
- `src/admin/categories/form.php` — Contrôleur créé en `T.123.181`.
- `src/database.sql` ([voir sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-07/src/database.sql)) — Schéma de la table `categories` (`id`, `libelle`, `couleur`).

## 4. Notions Essentielles

### 4.1 Insérer avec `INSERT INTO` et modifier avec `UPDATE`
En PDO, les paramètres nommés (`:libelle`, `:couleur`, `:id`) empêchent toute injection SQL lors de l'écriture en base.

```php
// Exemple d'insertion sécurisée
$stmt = $pdo->prepare("INSERT INTO tags (nom) VALUES (:nom)");
$stmt->execute(['nom' => $nom]);

// Exemple de modification sécurisée
$stmt = $pdo->prepare("UPDATE tags SET nom = :nom WHERE id = :id");
$stmt->execute(['nom' => $nom, 'id' => $id]);
```

### 4.2 Précharger les données en mode édition (`?id=`)
Avant d'afficher le formulaire en `GET`, si `$id` est présent, une requête `SELECT` charge la catégorie existante dans `$libelle` et `$couleur`.

```php
if ($id && $_SERVER['REQUEST_METHOD'] === 'GET') {
    $stmt = $pdo->prepare("SELECT * FROM tags WHERE id = :id");
    $stmt->execute(['id' => $id]);
    $ligne = $stmt->fetch();
}
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Précharger la catégorie en mode édition :** Ouvrez `src/admin/categories/form.php` et ajoutez la lecture en `GET` juste après `$couleur = "";` :

```php
if ($id && $_SERVER['REQUEST_METHOD'] === 'GET') {
    $stmt = $pdo->prepare("SELECT * FROM categories WHERE id = :id");
    $stmt->execute(['id' => $id]);
    $categorie = $stmt->fetch();

    if ($categorie) {
        $libelle = $categorie['libelle'];
        $couleur = $categorie['couleur'];
    } else {
        die("Erreur : Catégorie introuvable.");
    }
}
```

2. **Étape 2 — Enregistrer `UPDATE` ou `INSERT` avant la redirection PRG :** Dans le bloc `else` du `POST` valide de `src/admin/categories/form.php`, remplacez le commentaire par :

```php
if ($id) {
    $stmt = $pdo->prepare("UPDATE categories SET libelle = :libelle, couleur = :couleur WHERE id = :id");
    $stmt->execute([
        'libelle' => $libelle,
        'couleur' => $couleur,
        'id' => $id
    ]);
} else {
    $stmt = $pdo->prepare("INSERT INTO categories (libelle, couleur) VALUES (:libelle, :couleur)");
    $stmt->execute([
        'libelle' => $libelle,
        'couleur' => $couleur
    ]);
}

header("Location: liste.php");
exit();
```

3. **Étape 3 — Tester création et modification :** Ajoutez une nouvelle catégorie via **Nouvelle Catégorie**, vérifiez son apparition dans `liste.php`, puis cliquez sur **Éditer** pour changer son nom et sa couleur.

**Résultat attendu :** La nouvelle catégorie est enregistrée en base et affichée dans la liste triée ; sa modification met à jour la ligne existante sans créer de doublon.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Précharger une ligne pour l'édition et écrire des requêtes `INSERT` et `UPDATE` sécurisées avec PDO.
- **Livrable réel :** `src/admin/categories/form.php`
- **Solution formateur :** [Voir `src/admin/categories/form.php` sur GitHub]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/form.php)

## 7. Glossaire
- **`INSERT INTO` :** Requête SQL qui ajoute un nouvel enregistrement dans une table.
- **`UPDATE ... WHERE` :** Requête SQL qui met à jour une ligne précise identifiée par `:id`.
- **Requête préparée PDO :** Requête paramétrée (`prepare` / `execute`) qui protège contre les injections SQL.
