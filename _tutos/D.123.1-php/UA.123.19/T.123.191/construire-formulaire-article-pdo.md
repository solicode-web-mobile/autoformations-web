---
layout: tuto
title: "Construire le formulaire article et enregistrer en PDO"
sous_titre: "Créer form-template.php (enctype multipart) et traiter INSERT / UPDATE avec redirection PRG"
slug: "construire-formulaire-article-pdo"
permalink: /tutos/construire-formulaire-article-pdo/
tuto_id: "T.123.191"
ua: "UA.123.19"
type: "tuto-sequence"
etape: 9030
version: "normal"
nav_order: 1
---

## 1. Objectif
Créer la vue HTML du formulaire d'article (`enctype="multipart/form-data"`, champs titre, catégorie, auteur, contenu) et implémenter l'ajout (`INSERT`) et la modification (`UPDATE`) en PDO avec redirection PRG.

## 2. Prérequis
- Disposer de `$categories` et `$auteurs` dans `src/admin/articles/form.php` (`T.124.241`).
- Maîtriser la validation `$_POST`, le PRG et `INSERT`/`UPDATE` PDO (`T.123.181`, `T.124.261`).

## 3. Fichiers de départ
- `src/admin/articles/form.php` — Fichier contenant déjà `$categories` et `$auteurs` (`T.124.241`).
- [`src/admin/categories/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/form.php) et [`src/admin/categories/form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/form-template.php) — Modèles CRUD à adapter aux articles.

## 4. Notions Essentielles

### 4.1 Attribut `enctype="multipart/form-data"` et `<select>` dynamiques
Dès qu'un formulaire doit envoyer un fichier à l'étape suivante, la balise `<form>` exige `enctype="multipart/form-data"`. Chaque `<option>` compare son `id` entier à la valeur sélectionnée.

```html
<form action="form.php" method="POST" enctype="multipart/form-data">
    <select name="categorie_id" required>
        <?php foreach ($categories as $cat): ?>
            <option value="<?= (int)$cat['id'] ?>" <?= (int)$categorie_id === (int)$cat['id'] ? 'selected' : '' ?>>
                <?= htmlspecialchars($cat['libelle'], ENT_QUOTES, 'UTF-8') ?>
            </option>
        <?php endforeach; ?>
    </select>
</form>
```

### 4.2 Horodatage automatique avec `NOW()`
Lors de l'insertion d'un nouvel article, la fonction SQL `NOW()` remplit directement `date_creation` avec la date et l'heure courantes du serveur MySQL.

```sql
INSERT INTO articles (titre, contenu, date_creation)
VALUES (:titre, :contenu, NOW());
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `src/admin/articles/form-template.php` :** Reprenez la structure Admin de `categories/form-template.php`, ajoutez `enctype="multipart/form-data"` sur le `<form>` et déclarez les champs `titre_article`, `categorie_article`, `auteur_article` et `contenu_article` :

```html
<form action="form.php<?= $id ? '?id=' . (int)$id : '' ?>" method="POST" enctype="multipart/form-data" class="carte-formulaire">
    <div class="corps-formulaire">
        <div class="groupe-champ">
            <label for="titre_article">Titre de l'article <span class="etoile-obligatoire">*</span></label>
            <input type="text" id="titre_article" name="titre_article" class="champ-texte"
                   value="<?= htmlspecialchars($titre, ENT_QUOTES, 'UTF-8') ?>" required>
        </div>

        <div class="grille-champs">
            <div class="groupe-champ">
                <label for="categorie_article">Catégorie <span class="etoile-obligatoire">*</span></label>
                <select id="categorie_article" name="categorie_article" class="champ-select" required>
                    <option value="" disabled <?= empty($categorie_id) ? 'selected' : '' ?>>Sélectionnez une catégorie</option>
                    <?php foreach ($categories as $cat): ?>
                        <option value="<?= (int)$cat['id'] ?>" <?= (int)$categorie_id === (int)$cat['id'] ? 'selected' : '' ?>>
                            <?= htmlspecialchars($cat['libelle'], ENT_QUOTES, 'UTF-8') ?>
                        </option>
                    <?php endforeach; ?>
                </select>
            </div>

            <div class="groupe-champ">
                <label for="auteur_article">Auteur de l'article <span class="etoile-obligatoire">*</span></label>
                <select id="auteur_article" name="auteur_article" class="champ-select" required>
                    <option value="" disabled <?= empty($auteur_id) ? 'selected' : '' ?>>Sélectionnez un auteur</option>
                    <?php foreach ($auteurs as $aut): ?>
                        <option value="<?= (int)$aut['id'] ?>" <?= (int)$auteur_id === (int)$aut['id'] ? 'selected' : '' ?>>
                            <?= htmlspecialchars($aut['prenom'] . ' ' . $aut['nom'], ENT_QUOTES, 'UTF-8') ?>
                        </option>
                    <?php endforeach; ?>
                </select>
            </div>
        </div>

        <div class="groupe-champ">
            <label for="contenu_article">Contenu de l'article <span class="etoile-obligatoire">*</span></label>
            <textarea id="contenu_article" name="contenu_article" class="champ-texte" rows="10" required><?= htmlspecialchars($contenu, ENT_QUOTES, 'UTF-8') ?></textarea>
        </div>
    </div>

    <div class="pied-formulaire">
        <a href="liste.php" class="bouton-annuler">Annuler</a>
        <button type="submit" class="bouton-enregistrer"><?= $id ? 'Mettre à jour' : 'Enregistrer' ?></button>
    </div>
</form>
```

2. **Étape 2 — Précharger `?id=` et traiter le `POST` dans `articles/form.php` :** Complétez `src/admin/articles/form.php` avec les valeurs par défaut, la lecture `?id=`, la validation `$_POST`, puis `UPDATE` / `INSERT` (avec l'image par défaut `'article-example.png'` en attendant l'upload) et redirection PRG :

```php
$erreur = "";
$id = isset($_GET['id']) ? (int)$_GET['id'] : null;
$titre = "";
$contenu = "";
$categorie_id = "";
$auteur_id = "";

if ($id && $_SERVER['REQUEST_METHOD'] === 'GET') {
    $stmt = $pdo->prepare("SELECT * FROM articles WHERE id = :id");
    $stmt->execute(['id' => $id]);
    $article = $stmt->fetch();

    if ($article) {
        $titre = $article['titre'];
        $contenu = $article['contenu'];
        $categorie_id = $article['categorie_id'];
        $auteur_id = $article['auteur_id'];
    } else {
        die("Erreur : Article introuvable.");
    }
}

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $titre = trim($_POST['titre_article'] ?? '');
    $contenu = trim($_POST['contenu_article'] ?? '');
    $categorie_id = (int)($_POST['categorie_article'] ?? 0);
    $auteur_id = (int)($_POST['auteur_article'] ?? 0);
    $image_nom = 'article-example.png';

    if (empty($titre) || empty($contenu) || $categorie_id <= 0 || $auteur_id <= 0) {
        $erreur = "Veuillez remplir tous les champs obligatoires.";
    } else {
        if ($id) {
            $stmt = $pdo->prepare("UPDATE articles SET titre = :titre, contenu = :contenu, categorie_id = :categorie_id, auteur_id = :auteur_id, image = :image WHERE id = :id");
            $stmt->execute([
                'titre' => $titre,
                'contenu' => $contenu,
                'categorie_id' => $categorie_id,
                'auteur_id' => $auteur_id,
                'image' => $image_nom,
                'id' => $id
            ]);
        } else {
            $stmt = $pdo->prepare("INSERT INTO articles (titre, contenu, categorie_id, auteur_id, image, date_creation) VALUES (:titre, :contenu, :categorie_id, :auteur_id, :image, NOW())");
            $stmt->execute([
                'titre' => $titre,
                'contenu' => $contenu,
                'categorie_id' => $categorie_id,
                'auteur_id' => $auteur_id,
                'image' => $image_nom
            ]);
        }

        header("Location: liste.php");
        exit();
    }
}

require 'form-template.php';
```

3. **Étape 3 — Ajouter le bouton `Nouvel Article` et tester :** Dans `articles/liste-template.php`, vérifiez que le lien d'en-tête `<a href="form.php" class="bouton-enregistrer">Nouvel Article</a>` est présent, créez un article puis éditez-le.

**Résultat attendu :** L'article créé s'enregistre en base, remonte en tête de `admin/articles/liste.php` et sa modification fonctionne.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Construire un formulaire relationnel multi-tables et persister des enregistrements datés avec `NOW()` et PRG.
- **Livrable réel :** `src/admin/articles/form-template.php` et `src/admin/articles/form.php`
- **Solution formateur :** [`src/admin/articles/form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form-template.php) · [`src/admin/articles/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form.php)

## 7. Glossaire
- **`enctype="multipart/form-data"` :** Encodage de formulaire obligatoire pour transporter des fichiers binaires vers PHP.
- **Fonction SQL `NOW()` :** Fonction retournant l'horodatage courant du serveur MySQL.
- **Pattern PRG :** Redirection HTTP après soumission `POST` évitant les doublons.
