---
layout: tuto
title: "Activer novalidate et intercepter le submit sur .js-form-login"
sous_titre: "Sélectionner le formulaire de connexion, activer novalidate et brancher submit dans admin.js"
slug: "intercepter-submit-form-login-js"
permalink: /tutos/intercepter-submit-form-login-js/
tuto_id: "T.122.341"
ua: "UA.122.34"
type: "tuto-sequence"
etape: 10030
version: "normal"
nav_order: 1
---

## 1. Objectif
Compléter le script `src/js/admin.js` pour cibler le formulaire de connexion uniquement lorsqu'il existe dans la page, désactiver les infobulles HTML5 natives avec `novalidate` et écouter l'événement `submit`.

## 2. Prérequis
- Avoir créé `src/admin/auth/login-template.php` contenant `.js-form-login`, `.js-login-erreur`, `#email` et `#password` (`T.124.161`).
- Savoir écouter un événement DOM dans `DOMContentLoaded` (`UA.122.33`).

## 3. Fichiers de départ
- [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-09/src/js/admin.js) — Script Admin existant contenant déjà la confirmation de suppression `.js-confirm-delete`.
- `src/admin/auth/login-template.php` — Vue HTML du formulaire qui charge `../../js/admin.js` avec `defer`.

## 4. Notions Essentielles

### 4.1 Protéger son code avec une garde `if (element)`
Un même fichier JavaScript est souvent chargé sur plusieurs pages du site. Si `document.querySelector()` ne trouve pas un formulaire sur une autre page, il renvoie `null`. Sans test `if`, lire ses attributs provoque une erreur bloquante dans la console.

```javascript
const formulaire = document.querySelector('.js-mon-formulaire');
if (formulaire) {
    // Ce code s'exécute uniquement sur la page qui contient le formulaire
}
```

### 4.2 Désactiver les bulles HTML5 avec `novalidate`
Les attributs HTML `required` et `type="email"` affichent des bulles natives différentes selon chaque navigateur. En ajoutant `novalidate` via JavaScript, le navigateur reste protégé si JS est coupé, mais laisse notre script afficher ses propres messages quand JS est actif.

```javascript
formulaire.setAttribute('novalidate', '');
```

### 4.3 Écouter la soumission avec `submit`
L'événement `submit` se déclenche quand l'utilisateur clique sur le bouton d'envoi ou appuie sur **Entrée** dans un champ.

```javascript
formulaire.addEventListener('submit', function (event) {
    // Vérifications avant l'envoi au serveur
});
```

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Sélectionner `.js-form-login` avec une garde `if` :** Ouvrez `src/js/admin.js` et ajoutez après le bloc `.js-confirm-delete` (à l'intérieur de `DOMContentLoaded`) la recherche de `formLogin` et le test `if (formLogin)`.

2. **Étape 2 — Activer `novalidate` et cibler les champs :** Complétez `src/js/admin.js` pour désactiver les bulles HTML5, cibler `.js-login-erreur`, `#email` et `#password`, puis écouter `submit` :

```javascript
    // 2. Validation côté client du formulaire de connexion (S10)
    const formLogin = document.querySelector('.js-form-login');
    if (formLogin) {
        formLogin.setAttribute('novalidate', '');
        const zoneErreur = document.querySelector('.js-login-erreur');
        const champEmail = formLogin.querySelector('#email');
        const champPassword = formLogin.querySelector('#password');

        formLogin.addEventListener('submit', function (event) {
            console.log('Soumission interceptée', champEmail, champPassword, zoneErreur);
        });
    }
```

3. **Étape 3 — Tester dans le navigateur et vérifier la console :** Ouvrez `http://localhost:8000/admin/auth/login.php`, videz le champ email puis cliquez sur **Se connecter**. Connectez-vous ensuite pour ouvrir `admin/categories/liste.php` et vérifiez l'onglet Console des outils développeur (`F12`).

**Résultat attendu :** Lors de l'envoi d'un champ vide sur `login.php`, aucune bulle HTML5 native ne s'affiche (c'est l'erreur PHP `"Veuillez remplir tous les champs."` qui prend le relais pour l'instant). Sur `admin/categories/liste.php`, aucune erreur n'apparaît dans la console JS.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Éviter les erreurs JS multi-pages avec une garde `null-check`, désactiver la validation HTML5 native via `novalidate` et brancher l'événement `submit`.
- **Livrable réel :** `src/js/admin.js`
- **Solution formateur :** [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/js/admin.js)

## 7. Glossaire
- **Attribut `novalidate` :** Attribut HTML qui empêche le navigateur d'afficher ses bulles de validation automatiques lors du `submit`.
- **Événement `submit` :** Événement déclenché sur une balise `<form>` au moment de son envoi.
- **Garde null-check JS :** Condition `if (element)` vérifiant qu'un sélecteur DOM a bien trouvé un élément avant de le manipuler.
