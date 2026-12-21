---
title: Équipe d'agents Codex
---

# Équipe d'agents IA

## Règle de base

L'agent principal Codex est le coordinateur et le seul responsable de la livraison. Les rôles spécialisés sont appelés uniquement lorsque la session Codex prend en charge les sous-agents et lorsque le travail peut être séparé sans conflit.

Les skills (`.agents/skills/`) et les agents ne sont pas la même chose :

- un **skill** fournit une procédure réutilisable ;
- un **sous-agent** est un rôle de travail avec un contexte et éventuellement des permissions distincts.

## Rôles prévus

| Rôle | Mission | Écriture | Moment |
|---|---|---|---|
| Planner | Clarifier, comparer, planifier | Lecture seule | Avant une phase |
| Designer | UX, parcours, contenu, maquettes | Lecture seule | Design |
| Implementer | Construire le périmètre approuvé | Workspace seulement | Implémentation |
| QA | Tests fonctionnels et régressions | Tests dans workspace | Après implémentation |
| Security Reviewer | Revue sécurité/confidentialité | Lecture seule | Avant intégration et release |
| Release Reviewer | Vérifier readiness, backup, rollback | Lecture seule | Avant lancement |

## Ordre recommandé

1. Planner : clarifie besoin et critères.
2. Designer : prépare maquette si interface.
3. L'utilisateur valide le périmètre.
4. Implementer : construit.
5. QA : vérifie.
6. Security Reviewer : examine les risques.
7. Implementer : corrige les constats acceptés.
8. QA + Security Reviewer : vérification finale.
9. Release Reviewer : contrôle la préparation.
10. L'utilisateur autorise ou refuse la mise en ligne.

## Utilisation prudente du multi-agent

- Maximum conseillé : 2 à 3 agents simultanés pour ce projet débutant.
- Paralléliser seulement les tâches indépendantes (ex. recherche fournisseurs et revue UX).
- Ne pas laisser plusieurs agents modifier les mêmes fichiers.
- Revoir chaque changement produit par un agent.
- Garder les rôles sécurité et release en lecture seule.
- Si Codex ne reconnaît pas un rôle, utiliser les mêmes prompts successivement ; ne pas prétendre avoir délégué.
- Le nombre d'agents peut augmenter le coût d'utilisation et la complexité. Ne pas en créer pour chaque petite tâche.

## Références de configuration

- `.codex/config.toml`
- `.codex/agents/*.toml`
- `.codex/agents/*.md`
- `.agents/skills/*/SKILL.md`

La configuration locale peut exiger que le dossier soit explicitement marqué comme projet approuvé dans Codex. Vérifier la documentation de la version installée avant toute activation.
