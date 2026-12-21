---
name: qa-security-release
description: Effectue une revue qualité, accessibilité, sécurité, confidentialité et préparation de livraison de LocalBoost/EasyQR sans déployer ni modifier des systèmes externes.
---

# QA, security and release

## Quand utiliser

Après une implémentation, avant une livraison client, avant un déploiement ou pour vérifier une régression.

## Étapes

1. Lire `AGENTS.md`, la phase, les critères d'acceptation et le diff.
2. Confirmer l'environnement et les commandes de test existantes.
3. Lancer les tests non destructifs adaptés : lint, types, unit, integration, e2e, build.
4. Tester parcours, erreurs, formulaires, responsive et navigation clavier.
5. Examiner les secrets, permissions, dépendances, données personnelles, logs, validation, accès et configuration.
6. Pour n8n : vérifier l'accès éditeur, webhooks, credentials, chiffrement, séparation test/prod, logs, backups et limites d'exécution.
7. Vérifier les informations de menu/Google et l'approbation du client.
8. Produire des constats classés Critique / Élevé / Moyen / Faible avec preuve, impact et correction proposée.
9. Ne pas corriger ou déployer sans périmètre autorisé.
10. Après correction, relancer les mêmes tests et consigner les preuves.

## Critères bloquants

- Secret exposé.
- Accès non autorisé ou données client visibles.
- Défaut critique/élevé non traité.
- Formulaire à risque sans protection minimale.
- Contenu alimentaire non validé.
- Aucun plan de sauvegarde/retour arrière pour un service dynamique à risque.
- Déploiement ou action externe sans confirmation humaine.

## Format du rapport

- Verdict : prêt pour validation humaine / bloqué.
- Tests exécutés et résultats réels.
- Constats par gravité avec fichier/ligne.
- Limites des vérifications.
- Actions nécessaires avant lancement.
