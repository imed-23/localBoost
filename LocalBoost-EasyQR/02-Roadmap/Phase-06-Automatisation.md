---
title: Phase 06 — Automatisation
status: not-started
phase: 6
---

# Phase 06 — Automatiser les processus validés

## Principe

Automatiser seulement une tâche répétitive déjà comprise et exécutée manuellement avec succès. Une automatisation n'est pas un produit en soi : elle doit réduire une charge, améliorer la fiabilité ou le suivi.

## Premiers workflows possibles

1. Formulaire de prospect → table de suivi → notification interne.
2. Nouvelle demande → accusé de réception non promotionnel, si le client l'a demandé.
3. Tâche interne en attente → rappel à l'équipe.
4. Mise à jour de menu depuis un contenu structuré validé.

## À exclure au départ

- Envoi publicitaire automatisé à une liste sans consentement.
- Envoi de WhatsApp non sollicité.
- Gestion autonome de réservations/paiements.
- Agents IA qui inventent prix, horaires, allergènes ou conditions.
- Publication automatique sur Google sans validation du client.

## Tâches

- [ ] Définir le déclencheur et résultat attendu.
- [ ] Identifier les données et bases légales.
- [ ] Dessiner le workflow.
- [ ] Définir les erreurs, reprises, alertes et limites.
- [ ] Créer en environnement de test.
- [ ] Protéger l'éditeur n8n et les webhooks.
- [ ] Stocker les credentials dans le gestionnaire prévu, jamais dans les notes.
- [ ] Tester données valides, invalides, doublons, indisponibilité et erreurs API.
- [ ] Documenter coût par exécution, dépendances et plan d'arrêt.
- [ ] Faire revue sécurité avant utilisation avec un client.

## Critères d'acceptation

- Workflow reproductible et documenté.
- Aucune donnée réelle utilisée dans les essais initiaux.
- Logs limités et sans secrets/données excessives.
- Erreurs visibles et procédure de reprise documentée.
- Activation réelle uniquement après autorisation explicite.
