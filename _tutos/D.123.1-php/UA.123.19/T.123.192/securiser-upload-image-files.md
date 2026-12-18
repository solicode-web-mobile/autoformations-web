---
layout: tuto
title: "Sécuriser l'upload d'image avec $_FILES"
sous_titre: "Vérifier extension, taille max 2 Mo, type MIME (finfo) et enregistrer via move_uploaded_file"
slug: "securiser-upload-image-files"
permalink: /tutos/securiser-upload-image-files/
tuto_id: "T.123.192"
ua: "UA.123.19"
type: "tuto-sequence"
etape: 9031
version: "normal"
nav_order: 2
---

## 1. Objectif
Ajouter le champ d'envoi de fichier dans `articles/form-template.php` et sécuriser complètement le téléversement d'image avec `$_FILES['image_article']` dans `articles/form.php`.

## 2. Prérequis
- Disposer du formulaire d'article avec `enctype="multipart/form-data"` et de `form.php` (`T.123.191`).

## 3. Fichiers de départ
- `src/admin/articles/form-template.php` et `src/admin/articles/form.php` — Fichiers créés à l'étape `T.123.191`.
- [`src/db.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/db.php) — Connexion PDO active.

## 4. Notions Essentielles

### 4.1 Lire un fichier envoyé dans `$_FILES`
PHP place les fichiers uploadés dans le tableau `$_FILES`, jamais dans `$_POST`. Avant tout traitement, on teste si un fichier a été choisi (`UPLOAD_ERR_NO_FILE`) et si l'envoi a réussi (`UPLOAD_ERR_OK`).

```php
if (isset($_FILES['mon_fichier']) && $_FILES['mon_fichier']['error'] === UPLOAD_ERR_OK) {
    $taille = $_FILES['mon_fichier']['size'];
    $tmp = $_FILES['mon_fichier']['tmp_name'];
}
```

### 4.2 Quatre vérifications de sécurité avant `move_uploaded_file()`
Ne jamais faire confiance au nom envoyé par le navigateur :
1. Limiter la taille (ex. `2 Mo`).
2. Contrôler l'extension (`jpg`, `jpeg`, `png`, `webp`).
3. Inspecter le contenu réel avec `finfo_open(FILEINFO_MIME_TYPE)`.
4. Nettoyer le nom avec `preg_replace()` et ajouter `uniqid()` avant `move_uploaded_file()`.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Ajouter le champ `<input type="file">` :** Dans `src/admin/articles/form-template.php`, juste avant le champ `contenu_article`, ajoutez la zone d'upload :

```html
<div class="groupe-champ">
    <label for="image_article">Image de couverture</label>
    <div class="zone-telechargement">
        <input type="file" id="image_article" name="image_article" accept=".jpg,.jpeg,.png,.webp,image/jpeg,image/png,image/webp">
        <p class="texte-aide">JPG, JPEG, PNG, WEBP — 2 Mo max (Laissez vide pour conserver l'image actuelle)</p>
    </div>
</div>
```

2. **Étape 2 — Sécuriser `$_FILES['image_article']` dans `articles/form.php` :** Juste après la validation des champs obligatoires (et avant le `INSERT`/`UPDATE`), vérifiez la taille, l'extension, le type MIME réel avec `finfo_file()` et déplacez le fichier vers `../../images/` :

```php
if ($erreur === '' && isset($_FILES['image_article']) && $_FILES['image_article']['error'] !== UPLOAD_ERR_NO_FILE) {
    if ($_FILES['image_article']['error'] !== UPLOAD_ERR_OK) {
        $erreur = "Erreur lors du téléchargement de l'image.";
    } else {
        $tailleMax = 2 * 1024 * 1024; // 2 Mo
        $extensionsAutorisees = ['jpg', 'jpeg', 'png', 'webp'];
        $mimesAutorises = [
            'jpg' => 'image/jpeg',
            'jpeg' => 'image/jpeg',
            'png' => 'image/png',
            'webp' => 'image/webp'
        ];

        $tmpName = $_FILES['image_article']['tmp_name'];
        $nomOriginal = $_FILES['image_article']['name'] ?? '';
        $extension = strtolower(pathinfo($nomOriginal, PATHINFO_EXTENSION));

        if ($_FILES['image_article']['size'] > $tailleMax) {
            $erreur = "L'image dépasse la taille maximale autorisée (2 Mo).";
        } elseif (!in_array($extension, $extensionsAutorisees, true)) {
            $erreur = "Extension de fichier non autorisée. Formats acceptés : JPG, JPEG, PNG, WEBP.";
        } else {
            $finfo = finfo_open(FILEINFO_MIME_TYPE);
            $mimeReel = $finfo ? finfo_file($finfo, $tmpName) : false;
            if ($finfo) {
                finfo_close($finfo);
            }

            if ($mimeReel === false || !in_array($mimeReel, array_values($mimesAutorises), true) || $mimesAutorises[$extension] !== $mimeReel) {
                $erreur = "Type MIME de l'image invalide. Formats acceptés : JPG, PNG, WEBP.";
            } else {
                $baseNom = pathinfo($nomOriginal, PATHINFO_FILENAME);
                $baseNomSain = trim((string)preg_replace('/[^a-zA-Z0-9_-]/', '-', $baseNom), '-');
                if ($baseNomSain === '') {
                    $baseNomSain = 'article';
                }

                $nomFichierUnique = $baseNomSain . '-' . uniqid() . '.' . $extension;
                $dossierImages = '../../images/';

                if (!is_dir($dossierImages) || !move_uploaded_file($tmpName, $dossierImages . $nomFichierUnique)) {
                    $erreur = "Impossible d'enregistrer l'image sur le serveur.";
                } else {
                    $image_nom = $nomFichierUnique;
                }
            }
        }
    }
}
```

3. **Étape 3 — Encadrer l'écriture BDD et tester :** Remplacez le `else { ... }` autour du `INSERT`/`UPDATE` par `if ($erreur === '') { ... }`, puis testez l'envoi d'une vraie image `.jpg`/`.png` et d'un fichier `.txt` ou trop lourd.

**Résultat attendu :** Une image valide est copiée avec un nom unique dans `src/images/` et liée en base ; un fichier interdit ou supérieur à `2 Mo` affiche `$erreur` sans rien enregistrer.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Valider la taille, l'extension, le type MIME réel avec `finfo_open()` et renommer un fichier avant `move_uploaded_file()`.
- **Livrable réel :** `src/admin/articles/form-template.php` et `src/admin/articles/form.php`
- **Solution formateur :** [`src/admin/articles/form-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form-template.php) · [`src/admin/articles/form.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/form.php)

## 7. Glossaire
- **Superglobale `$_FILES` :** Tableau PHP stockant les métadonnées et le chemin temporaire des fichiers envoyés.
- **Type MIME (`finfo`) :** Signature réelle d'un fichier lue par son contenu binaire plutôt que son extension.
- **`move_uploaded_file()` :** Fonction PHP sécurisée qui déplace un fichier temporaire vers son dossier final.
