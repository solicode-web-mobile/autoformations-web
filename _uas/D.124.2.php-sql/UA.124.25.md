---
title: Vérifier le mot de passe haché et gérer les erreurs
layout: ua
code: UA.124.25
competence: C.124
domaine: D.124.2
ordre: 5
duree: 1
objectif: Vérifier le mot de passe chiffré avec password_verify() et retourner un message d'erreur générique sûr.
description: Vérifier le hash bcrypt avec password_verify().
notions:
  - Gestion des exceptions PDO (try / catch) et diagnostic d'erreurs
  - Requêtes préparées PDO (prepare, execute) et prévention des injections SQL
  - Vérification sécurisée des mots de passe (password_verify)
livrable: src/admin/auth/login.php
travail_a_faire: Vérifier le mot de passe chiffré avec password_verify() et retourner un message d'erreur générique sûr.
---
