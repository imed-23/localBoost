---
title: Registre des décisions
---

# Registre des décisions (ADR)

Toute décision durable doit être datée. Ne pas transformer une suggestion en décision adoptée.

## ADR-000 — Deux marques, un projet commun

- **Statut :** hypothèse de travail
- **Date :** 2026-12-21
- **Décision envisagée :** LocalBoost est la marque principale ; EasyQR est une gamme spécialisée.
- **Raison :** partager le site, l'acquisition client et l'administration au départ.
- **À vérifier :** disponibilité des marques et domaines, perception commerciale.

## ADR-001 — Pas de SaaS au lancement

- **Statut :** principe provisoire
- **Date :** 2026-12-21
- **Décision :** commencer par des prestations standardisées et des pages/démonstrations réutilisables.
- **Raison :** limiter les coûts et valider la demande avant de développer une plateforme.

## ADR-002 — Stack du MVP

- **Date :** 2026-12-21
- **Statut :** accepté pour le prototype local; hébergement et publication restent à décider
- **Contexte :** le MVP comprend un site LocalBoost de plusieurs pages, des démonstrations séparées et des menus EasyQR statiques. Aucun code applicatif ni dépôt Git n'est présent.
- **Options étudiées :** Carrd Pro, Framer Basic, WordPress.com Personal, Astro statique avec hébergement Cloudflare.
- **Décision :** Astro en génération statique; prototype local sans backend ni abonnement. Après validation du nom et préparation des mentions, hébergement statique gratuit envisagé; contact par `mailto:` tant qu'aucun email réel n'est confirmé.
- **Conséquences :** contenu et code versionnables, séparation facile des démos et portabilité accrue; nécessite d'apprendre un peu de code et de gérer les mises à jour du dépôt. Les clients n'éditent pas directement le contenu.
- **Coûts et risques :** domaine et traitement de formulaire en sus; fonctions Workers payantes à partir de 5 USD/mois si un backend dynamique devient nécessaire; dépendance d'hébergement malgré la portabilité du code.
- **Validé par :** utilisateur (instruction du 2026-12-21 de poursuivre avec budget minimal).
- **Preuve / détails :** [[02-Roadmap/Phase-00-Decouverte]]. Tarifs consultés le 2026-12-21.

## ADR-003 — Direction visuelle du prototype

- **Date :** 2026-12-21
- **Statut :** retenu comme base de travail; identité publique à confirmer après recherche de noms
- **Contexte :** besoin d'avancer sur un prototype à coût minimal sans acheter de police, image ou outil.
- **Options étudiées :** Atelier de proximité (bleu nuit, vert pétrole, composants simples) et Studio éditorial (graphite, bleu franc, mise en page plus éditoriale).
- **Décision :** utiliser « Atelier de proximité » et les noms actuels uniquement comme libellés de travail dans la prévisualisation.
- **Conséquences :** système de couleurs contrasté, polices système, illustrations/captures originales; pas de dépendance à un actif payant.
- **Coûts et risques :** zéro achat nécessaire au prototype; LocalBoost et EasyQR présentent des usages actifs préexistants, donc ne pas publier avant recherche INPI/EUIPO, contrôle de domaine et décision de nom.
- **Validé par :** utilisateur a demandé de poursuivre sans question préalable; choix de direction exercé par Codex pour le prototype.
- **Preuve :** [[01-Strategie/Identite-et-maquettes]].

## ADR-004 — Contournement temporaire css-what

- **Date :** 2026-12-22
- **Statut :** accepté temporairement pour le prototype; à retirer quand la chaîne amont publie une plage corrigée compatible
- **Contexte :** `npm audit` signalait trois avis modérés pour `css-what@7.0.0`, transitif via `Astro 7.5.2 → svgo 4.1.0 → css-select 6.0.0`. L'avis GitHub décrit un impact lorsque des sélecteurs non fiables sont parsés puis réémis dans une feuille CSS; le prototype ne traite aucun sélecteur utilisateur ni SVG client.
- **Options étudiées :** rétrograder Astro avec `npm audit fix --force`; laisser le lockfile vulnérable; imposer `css-what@8.1.0` avec `overrides`.
- **Décision :** conserver Astro 7.5.2 et utiliser l'override exact `css-what@8.1.0` dans `site/package.json`.
- **Preuves :** installation propre dans `/tmp/localboost-audit-trial` par `npm ci`; build de 11 pages réussi; `npm audit` annonce zéro vulnérabilité; quatre fixtures SVGO avec sélecteurs `.shape:not(.hidden)`, `[data-kind=box]`, `g>rect:nth-child(1)` et `rect.shape:first-child` passent. La documentation npm autorise les overrides pour remplacer une dépendance transitive vulnérable.
- **Risques / limites :** `css-select@6.0.0` déclare `css-what@^7`, donc l'override sort de sa plage déclarée. Les tests couvrent les usages du prototype, pas l'intégralité des consommateurs. `npm install` dans le dossier OneDrive existant a échoué en créant un binding natif Rolldown Linux, car son `node_modules` contient un binding Windows; aucun remplacement de ce dossier n'a été effectué. `npm ls` confirme que cet arbre contient encore `css-what@7.0.0` et le signale invalide face à l'override. Le test `npm ci` propre réussi s'est fait dans la copie temporaire.
- **Réévaluation :** vérifier `npm ls` et l'audit au prochain upgrade Astro/SVGO; supprimer l'override dès qu'une version amont corrigée est acceptée et testée. Voir [l'avis GitHub](https://github.com/advisories/GHSA-4x64-245j-54h4) et la [documentation npm sur `overrides`](https://docs.npmjs.com/cli/configuring-npm/package-json#overrides).

## Modèle pour les prochaines décisions

### ADR-XXX — Titre
- **Date :**
- **Statut :** proposé / accepté / rejeté / remplacé
- **Contexte :**
- **Options étudiées :**
- **Décision :**
- **Conséquences :**
- **Coûts et risques :**
- **Validé par :**
