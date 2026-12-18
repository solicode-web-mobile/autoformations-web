---
layout: tuto
title: "Créer, insérer et supprimer des éléments DOM"
sous_titre: "Pratiquer createElement(), appendChild(), remove() et classList.add('badge-tag') sur dom-elements.html"
slug: "creer-inserer-supprimer-elements-dom"
permalink: /tutos/creer-inserer-supprimer-elements-dom/
tuto_id: "T.122.351"
ua: "UA.122.35"
type: "tuto-isole"
etape: 11000
version: "normal"
nav_order: 1
---

## 1. Objectif
Créer dynamiquement de nouveaux éléments HTML avec `document.createElement()`, les styler avec `classList`, les insérer dans la page avec `appendChild()` et les retirer au clic avec `.remove()` sur une page d'exercice isolée.

## 2. Prérequis
- Savoir sélectionner un élément et écouter l'événement `click` en JavaScript (`UA.122.32`, `UA.122.33`).
- Connaître la propriété `textContent` pour modifier du texte sans risque XSS.

## 3. Notions Essentielles

### 3.1 Créer un nœud avec `document.createElement()` et `classList`
La méthode `document.createElement('balise')` fabrique un élément HTML en mémoire. On peut ensuite lui ajouter une classe CSS avec `.classList.add('nom-classe')` et définir son texte avec `textContent`.

```javascript
const etiquette = document.createElement('span');
etiquette.classList.add('badge');
etiquette.textContent = 'PHP';
```

### 3.2 Insérer dans la page avec `appendChild()`
Un nœud créé en mémoire n'est visible qu'après son ajout dans un élément parent existant grâce à `parent.appendChild(enfant)`.

```javascript
const conteneur = document.querySelector('#zone');
conteneur.appendChild(etiquette);
```

### 3.3 Retirer un nœud ciblé avec `.remove()`
Pour supprimer un élément précis quand l'utilisateur clique sur un bouton **Supprimer**, on appelle `element.remove()` directement sur ce nœud.

```javascript
bouton.addEventListener('click', function () {
    etiquette.remove();
});
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Préparer la page d'exercice :** Créez le fichier `exercices/dom-elements.html` avec le champ `#champ-note`, le bouton `#btn-ajouter`, la liste `<ul id="liste-tags"></ul>` et le CSS de base :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exercice DOM — Créer, insérer et supprimer des éléments (T.122.351)</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 600px; margin: 40px auto; padding: 0 16px; color: #1f2937; }
        .badge-tag { display: inline-flex; align-items: center; gap: 8px; padding: 6px 12px; margin: 4px; background: #e0ecff; color: #1c5bba; border-radius: 999px; }
        .badge-tag.important { background: #fee2e2; color: #b91c1c; }
    </style>
</head>
<body>
    <h1>Manipulation de base du DOM (T.122.351)</h1>
    <div>
        <input type="text" id="champ-note" placeholder="Saisir un mot-clé...">
        <button type="button" id="btn-ajouter">Ajouter</button>
    </div>
    <ul id="liste-tags"></ul>
</body>
</html>
```

2. **Étape 2 — Ajouter le script de création et de suppression :** Juste avant `</body>` dans `exercices/dom-elements.html`, ajoutez la balise `<script>` pour créer chaque `<li>` `.badge-tag` avec un bouton **Supprimer** relié à `li.remove()`, puis insérer le tout dans `#liste-tags` :

```html
    <script>
        const champ = document.getElementById('champ-note');
        const bouton = document.getElementById('btn-ajouter');
        const liste = document.getElementById('liste-tags');

        bouton.addEventListener('click', function () {
            const texte = champ.value.trim();
            if (texte === '') return;

            const li = document.createElement('li');
            li.classList.add('badge-tag');
            li.textContent = texte + ' ';

            const btnSuppr = document.createElement('button');
            btnSuppr.type = 'button';
            btnSuppr.textContent = 'Supprimer';
            btnSuppr.addEventListener('click', function () {
                li.remove();
            });

            li.appendChild(btnSuppr);
            liste.appendChild(li);
            champ.value = '';
        });
    </script>
```

3. **Étape 3 — Tester dans le navigateur :** Ouvrez `exercices/dom-elements.html` dans votre navigateur, ajoutez deux ou trois mots-clés puis supprimez celui du milieu.

**Résultat attendu :** Chaque clic sur **Ajouter** crée une nouvelle pastille bleue dans `#liste-tags` et vide le champ. Cliquer sur **Supprimer** retire uniquement la pastille choisie sans recharger la page.

## 5. Bilan & Livrable
- **Vous savez maintenant :** Créer, styler, insérer et supprimer dynamiquement des éléments DOM en JavaScript Vanilla.
- **Livrable réel :** `exercices/dom-elements.html`
- **Solution formateur :** [`exercices/dom-elements.html`]({{ site.depot_imitation_url }}/blob/main/sprint-11/exercices/dom-elements.html)

## 6. Glossaire
- **`document.createElement()` :** Méthode DOM qui crée un nouvel élément HTML en mémoire avant son insertion.
- **`appendChild()` :** Méthode qui ajoute un nœud enfant à la fin d'un élément parent.
- **Méthode `remove()` :** Méthode DOM qui supprime immédiatement un élément de la page.
