---
title: Feuille de route 90 jours
status: planifié
---

# Feuille de route sur 90 jours

Les périodes sont des séquences de travail, pas une promesse de lancement à date fixe. La durée réelle dépendra du temps disponible et des choix techniques.

| Phase | Période indicative | Résultat attendu | Dépendance |
|---|---|---|---|
| 00 Découverte | Jours 1–3 | Architecture et décisions recommandées | Aucune |
| 01 Identité et maquettes | Jours 4–10 | Identité, arborescence et maquettes validées | Phase 00 |
| 02 Site principal | Jours 11–25 | Site LocalBoost responsive en préproduction | Phase 01 |
| 03 Démonstrations | Jours 20–35 | Mini-site artisan, audit Google, menu EasyQR | Phase 01 |
| 04 Processus | Jours 30–40 | Formulaires, devis, onboarding et livraison | Phases 02–03 |
| 05 Pilotes | Jours 41–60 | Prospection et premiers tests commerciaux | Phases 02–04 |
| 06 Automatisation | Jours 61–75 | Automatiser tâches répétées validées | Phase 05 |
| 07 Sécurité et lancement | Jours 76–90 | Revue, sauvegarde, validation et mise en ligne | Phases précédentes |

## Gating

- Phase 00 : ne pas coder avant validation de la stack.
- Phase 01 : ne pas finaliser le design avant validation de la structure.
- Phase 02 : ne pas déployer sans revue sécurité/QA et approbation humaine.
- Phase 03 : aucune information réelle client sans validation.
- Phase 04 : ne pas stocker de secrets ou données inutiles.
- Phase 05 : contacter des prospects légalement et mesurer sans automatisation agressive.
- Phase 06 : automatiser uniquement un processus déjà compris et testé manuellement.
- Phase 07 : déploiement uniquement sur approbation explicite.

## Comment faire avancer une phase

1. Ouvrir la phase concernée.
2. Utiliser le prompt correspondant dans [[05-Agents/Prompts-Codex]].
3. Demander à Codex un préflight et le plan des changements.
4. Valider le périmètre.
5. Exécuter et vérifier.
6. Faire relire par QA puis sécurité selon le risque.
7. Mettre à jour le backlog et le journal.
8. Archiver les décisions.
