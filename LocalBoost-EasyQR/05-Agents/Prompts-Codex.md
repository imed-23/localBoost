---
title: Prompts Codex réutilisables
---

# Prompts réutilisables pour Codex

Remplacer le nom de phase et les chemins selon la tâche. Toujours travailler depuis la racine du projet.

## 1. Orientation du dépôt

```text
Lis AGENTS.md, README.md, le tableau de bord, le backlog et les décisions. Fais un inventaire en lecture seule. Résume l'état, les hypothèses, les risques, les tests disponibles et la prochaine tâche logique. Ne modifie rien.
```

## 2. Préparer une phase

```text
Lis AGENTS.md, la roadmap, le fichier de phase demandé et les notes associées. Fais un préflight en lecture seule. Présente le périmètre, les fichiers à créer/modifier, les tests, les critères d'acceptation, les risques, les dépendances et les décisions qui nécessitent mon accord. Ne commence pas à coder.
```

## 3. Exécuter une phase approuvée

```text
Exécute uniquement la phase [NUMÉRO / NOM] après validation du plan. Utilise les skills pertinents. Si les sous-agents sont disponibles, délègue seulement les tâches indépendantes et fais relire leurs résultats. Applique une boucle test d'abord si pertinente, implémente, teste, corrige, puis vérifie à nouveau. N'achète rien, ne publie rien et n'appelle aucun client. Mets à jour backlog et journal. Arrête à la fin de la phase.
```

## 4. Revue QA indépendante

```text
Agis comme QA en lecture seule autant que possible. Lis les critères d'acceptation et examine le diff. Exécute les tests non destructifs disponibles. Vérifie parcours critiques, erreurs, mobile, accessibilité, liens, formulaires et régressions. Rapporte chaque défaut avec gravité, preuve, fichier/ligne et étapes de reproduction. Ne modifie pas le code et ne déploie rien.
```

## 5. Revue sécurité indépendante

```text
Utilise le skill qa-security-release et le rôle security_reviewer si disponible. Effectue une revue en lecture seule : secrets, validation des entrées, autorisations, XSS, CSRF, injections, données personnelles, dépendances, formulaires, webhooks, logs, configuration et erreurs. Ne fais aucun test intrusif sur un système externe. Rapporte les constats par gravité avec preuves. Ne corrige rien avant mon accord sur le périmètre de correction.
```

## 6. Préparation de lancement

```text
Utilise le skill qa-security-release. Vérifie tous les critères de release, les tests, la revue sécurité, les sauvegardes, le rollback, les variables d'environnement, les coûts et les responsabilités. Prépare une checklist et un verdict. Ne déploie pas, ne change pas les DNS et ne crée aucun compte. Attends mon autorisation explicite.
```

## 7. Fin de phase et mémoire Obsidian

```text
Résume les changements réellement réalisés, fichiers modifiés, tests/commandes exécutés et résultats observés, décisions prises, éléments bloqués, coûts ou dépendances ajoutés. Mets à jour le backlog, le journal et le registre de décisions sans supprimer d'historique. Donne-moi la prochaine action unique. Arrête ensuite.
```
