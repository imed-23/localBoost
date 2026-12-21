---
title: Politique sécurité
---

# Politique de sécurité et de confidentialité

## Données et secrets

- Aucun secret dans Markdown, Obsidian, Git, captures d'écran, tickets ou prompts.
- `.env` et variantes ignorées par Git ; `.env.example` contient uniquement des noms de variables et placeholders.
- Utiliser un gestionnaire de secrets ou variables d'environnement protégées.
- Révoquer un secret dès qu'il a été exposé ; ne pas se contenter de supprimer la ligne du fichier.
- Ne pas collecter de coordonnées clients réelles pour une démo.
- Séparer chaque client et limiter les droits d'accès.

## Comptes et autorisations

- Le client garde la propriété de ses comptes Google, domaines, WhatsApp et outils externes.
- Demander les accès par invitation/role de collaborateur.
- Principe du moindre privilège.
- Ne jamais demander le mot de passe principal d'un compte client.
- Retirer les accès à la fin de la mission si le support ne les nécessite plus.

## Site web et formulaires

- Valider et normaliser les entrées côté serveur quand il existe un backend.
- Échapper les contenus affichés.
- Prévoir anti-spam, limitation de débit et journalisation minimale.
- Protéger les routes d'administration.
- HTTPS obligatoire en production.
- Mettre à jour dépendances et plateforme.
- Ne pas exposer fichiers de configuration, sauvegardes ou exports.
- Protéger les formulaires contre les soumissions automatisées et les abus.

## Paiements

- Ne pas stocker les données de carte bancaire.
- Utiliser un prestataire reconnu et vérifier son intégration officielle.
- Vérifier les webhooks, leur signature, l'idempotence et les erreurs si paiement intégré.
- Les remboursements et paiements réels nécessitent une confirmation humaine.

## n8n et IA

- L'éditeur n8n ne doit pas être public sans authentification forte et configuration correcte.
- Les webhooks ne doivent pas exposer d'informations ou d'actions sensibles sans authentification adaptée.
- Les credentials doivent être stockés dans le coffre n8n prévu, pas dans les notes ni le code.
- Séparer test et production.
- Limiter les données envoyées aux fournisseurs IA.
- Vérifier les réponses de l'IA avant toute publication ou communication externe.
- Prévoir erreurs, reprise, alertes et désactivation du workflow.

## Revue avant production

Se référer à [[06-Securite/QA-tests-livraison]] et [[02-Roadmap/Phase-07-Securisation-lancement]].
