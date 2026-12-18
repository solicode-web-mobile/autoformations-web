---
layout: tuto
title: "Valider #email, #password et afficher .js-login-erreur"
sous_titre: "Tester le format d'email par regex et piloter zoneErreur.textContent et zoneErreur.hidden"
slug: "valider-email-password-login-js"
permalink: /tutos/valider-email-password-login-js/
tuto_id: "T.122.342"
ua: "UA.122.34"
type: "tuto-sequence"
etape: 10031
version: "normal"
nav_order: 2
---

## 1. Objectif
Implémenter le contrôle complet des saisies côté navigateur dans `src/js/admin.js` : vérifier que l'email n'est pas vide, tester son format avec une expression régulière, vérifier le mot de passe, bloquer l'envoi invalide et piloter l'alerte `.js-login-erreur` avec `hidden`.

## 2. Prérequis
- Avoir branché `novalidate` et l'écouteur `submit` sur `.js-form-login` dans `src/js/admin.js` (`T.122.341`).
- Comprendre `event.preventDefault()` et les chaînes de caractères (`trim()`).

## 3. Fichiers de départ
- `src/js/admin.js` — Fichier de l'étape précédente contenant déjà le bloc `if (formLogin)` et l'écouteur `submit`.
- `src/admin/auth/login-template.php` — Contient `<div class="alerte-erreur js-login-erreur" hidden></div>`.

## 4. Notions Essentielles

### 4.1 Nettoyer la saisie avec `trim()` et tester un format par regex
La méthode `.trim()` supprime les espaces inutiles au début et à la fin d'une saisie. Ensuite, une expression régulière (`RegExp`) permet de vérifier qu'un texte contient un `@` et un `.` sans espace : `motif.test(email)`.

```javascript
const email = champ.value.trim();
const motifEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

if (!motifEmail.test(email)) {
    console.log('Format email invalide');
}
```

### 4.2 Bloquer l'envoi et révéler un bloc `hidden`
Si une erreur existe, `event.preventDefault()` empêche l'envoi vers le serveur PHP. On écrit le texte dans `zoneErreur.textContent` puis on passe `zoneErreur.hidden = false` pour afficher la boîte rouge. S'il n'y a plus d'erreur, on vide le texte et on repasse `zoneErreur.hidden = true`.

```javascript
if (messageErreur !== '') {
    event.preventDefault();
    zoneErreur.textContent = messageErreur;
    zoneErreur.hidden = false;
}
```

Utiliser `textContent` (et non `innerHTML`) garantit qu'aucun code HTML parasite ne peut être interprété.

## 5. Pratique & Réalisation Guidée

1. **Étape 1 — Lire et nettoyer les valeurs dans `submit` :** Dans `src/js/admin.js`, remplacez le contenu temporaire de `formLogin.addEventListener('submit', ...)` en récupérant `email` et `password` avec `.trim()`, puis définissez `motifEmail` et `messageErreur`.

2. **Étape 2 — Enchaîner les 3 tests et piloter `.js-login-erreur` :** Complétez la fonction `submit` de `src/js/admin.js` :

```javascript
        formLogin.addEventListener('submit', function (event) {
            const email = champEmail ? champEmail.value.trim() : '';
            const password = champPassword ? champPassword.value.trim() : '';
            const motifEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            let messageErreur = '';

            if (email === '') {
                messageErreur = 'Veuillez saisir votre adresse email.';
            } else if (!motifEmail.test(email)) {
                messageErreur = 'Veuillez saisir une adresse email valide.';
            } else if (password === '') {
                messageErreur = 'Veuillez saisir votre mot de passe.';
            }

            if (messageErreur !== '') {
                event.preventDefault();
                if (zoneErreur) {
                    zoneErreur.textContent = messageErreur;
                    zoneErreur.hidden = false;
                }
            } else if (zoneErreur) {
                zoneErreur.textContent = '';
                zoneErreur.hidden = true;
            }
        });
```

3. **Étape 3 — Tester tous les scénarios sur `login.php` :** Ouvrez `http://localhost:8000/admin/auth/login.php` et testez successivement :
- email vide (ou espaces seuls),
- email invalide comme `admin` (sans `@`),
- email valide avec mot de passe vide,
- identifiants `admin@blog.local` et `admin`.

**Résultat attendu :** Les 3 premiers cas bloquent l'envoi vers PHP (la page ne se recharge pas) et révèlent instantanément le message ciblé dans `.js-login-erreur`. Le dernier cas masque l'alerte, soumet le formulaire à `login.php` et ouvre l'administration.

## 6. Bilan & Livrable
- **Vous savez maintenant :** Valider des champs avec `trim()` et une regex email en JavaScript Vanilla, bloquer une soumission invalide et afficher dynamiquement une alerte via `textContent` et `hidden`.
- **Livrable réel :** `src/js/admin.js`
- **Solution formateur :** [`src/js/admin.js`]({{ site.depot_imitation_url }}/blob/main/sprint-10/src/js/admin.js)

## 7. Glossaire
- **Regex email :** Expression régulière (`/^[^\s@]+@[^\s@]+\.[^\s@]+$/`) contrôlant la structure basique d'une adresse email.
- **`textContent` :** Propriété DOM qui lit ou modifie le texte brut d'un élément HTML sans interpréter de balises.
- **Attribut booléen `hidden` :** Propriété DOM (`true` ou `false`) qui masque ou révèle un élément HTML sans CSS personnalisé.
