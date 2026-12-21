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

## ADR-002 — Stack du MVP (proposition)

- **Date :** 2026-12-21
- **Statut :** proposé, validation utilisateur requise
- **Contexte :** le MVP comprend un site LocalBoost de plusieurs pages, des démonstrations séparées et des menus EasyQR statiques. Aucun code applicatif ni dépôt Git n'est présent.
- **Options étudiées :** Carrd Pro, Framer Basic, WordPress.com Personal, Astro statique avec hébergement Cloudflare.
- **Décision proposée :** Astro en génération statique avec hébergement statique Cloudflare gratuit au départ; pas de backend. Contact par lien simple dans le prototype, fournisseur de formulaire à évaluer ensuite si nécessaire.
- **Conséquences :** contenu et code versionnables, séparation facile des démos et portabilité accrue; nécessite d'apprendre un peu de code et de gérer les mises à jour du dépôt. Les clients n'éditent pas directement le contenu.
- **Coûts et risques :** domaine et traitement de formulaire en sus; fonctions Workers payantes à partir de 5 USD/mois si un backend dynamique devient nécessaire; dépendance d'hébergement malgré la portabilité du code.
- **Validé par :** en attente.
- **Preuve / détails :** [[02-Roadmap/Phase-00-Decouverte]]. Tarifs consultés le 2026-12-21.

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
