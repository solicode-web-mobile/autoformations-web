---
layout: tuto
title: "Trier les articles Admin par date de création décroissante"
sous_titre: "Créer admin/articles/liste*.php depuis Sprint 08 avec ORDER BY a.date_creation DESC"
slug: "trier-articles-admin-date-desc"
permalink: /tutos/trier-articles-admin-date-desc/
tuto_id: "T.124.151"
ua: "UA.124.15"
type: "tuto-sequence"
etape: 9010
version: "normal"
nav_order: 1
---

## 1. Objectif
Démarrer le module d'administration des articles à partir du **Sprint 08**, créer la page `admin/articles/liste.php` et afficher les articles du plus récent au plus ancien avec `ORDER BY a.date_creation DESC`.

> **Dossier de départ (Sprint 08) :** Ce premier tutoriel de codage du Blog en S9 démarre à partir de l'état validé du **[Sprint 08 (`sprint-08/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-08/src)** ([dépôt Sprint 08 complet]({{ site.depot_imitation_url }}/tree/main/sprint-08)).

## 2. Prérequis
- Avoir terminé la session S8 (`CRUD Catégories Admin`).
- Connaître la clause `ORDER BY` et `LIMIT` en SQL (`UA.124.14`).

## 3. Fichiers de départ
- **[Sprint 08 (`sprint-08/src/`)]({{ site.depot_imitation_url }}/tree/main/sprint-08/src)** — Dossier de départ complet de la session S9 :
  - [`src/db.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/db.php) — Connexion PDO vers MySQL.
  - [`src/admin/categories/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste.php) et [`src/admin/categories/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/admin/categories/liste-template.php) — Modèles Admin à adapter pour les articles.
  - [`src/index.php`]({{ site.depot_imitation_url }}/blob/main/sprint-08/src/index.php) — Accueil public limitant l'affichage aux `6` derniers articles (`LIMIT 6`).

## 4. Notions Essentielles

### 4.1 Trier du plus récent au plus ancien (`ORDER BY ... DESC`)
Pour afficher les publications les plus récentes en haut d'un tableau, on trie la colonne de date en ordre décroissant (`DESC`).

```sql
SELECT id, titre, date_creation
FROM articles
ORDER BY date_creation DESC;
```

### 4.2 Lien logique avec `LIMIT 6` sur l'accueil public
L'accueil du Blog limite ses cartes avec `ORDER BY date_creation DESC LIMIT 6`. Dans l'administration, on affiche tous les articles sans `LIMIT`, mais triés dans le même sens pour retrouver aussitôt les derniers ajouts en haut.

```sql
SELECT titre FROM articles ORDER BY date_creation DESC LIMIT 6;
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le dossier et la liste initiale :** Dans le dossier `src/admin/` hérité du Sprint 08, créez `src/admin/articles/` avec deux fichiers : `liste.php` et `liste-template.php` (en reprenant le gabarit HTML de `categories/liste-template.php` avec le lien actif sur `Articles`).

2. **Étape 2 — Écrire la requête triée dans `liste.php` :** Ouvrez `src/admin/articles/liste.php` et extrayez les articles triés du plus récent au plus ancien :

```php
<?php
require_once '../../db.php';

$sql = "
    SELECT a.id, a.titre, a.date_creation
    FROM articles a
    ORDER BY a.date_creation DESC
";
$stmt = $pdo->query($sql);
$articles = $stmt->fetchAll();

require 'liste-template.php';
?>
```

3. **Étape 3 — Afficher un premier tableau et tester :** Dans `src/admin/articles/liste-template.php`, parcourez `$articles` avec `foreach` pour afficher `titre` et `date_creation`, puis cliquez sur **Articles** dans le menu latéral Admin (`http://localhost:8000/admin/articles/liste.php`).

**Résultat attendu :** Le lien **Articles** du menu fonctionne et affiche tous les articles existants du plus récent au plus ancien.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Trier une liste de publications avec `ORDER BY ... DESC` et aligner l'ordre d'administration sur l'accueil public.
- **Livrable réel :** `src/admin/articles/liste.php` et `src/admin/articles/liste-template.php`
- **Solution formateur :** [`src/admin/articles/liste.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste.php) · [`src/admin/articles/liste-template.php`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/admin/articles/liste-template.php)

## 7. Glossaire
- **`ORDER BY DESC` :** Clause SQL qui trie les résultats du plus grand ou plus récent au plus petit ou plus ancien.
- **`LIMIT` :** Clause SQL limitant le nombre maximal de lignes renvoyées.
- **Ordre chronologique :** Classement basé sur la date de création (`date_creation`).
