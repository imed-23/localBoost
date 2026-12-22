---
title: Architecture cible
status: à-décider
---

# Architecture cible — à valider en phase 00

## Principes

1. Le site LocalBoost est d'abord un site vitrine et de génération de demandes.
2. Les mini-sites clients sont des livrables séparés, appartenant au client selon le contrat.
3. EasyQR commence comme des menus/pages statiques ou pilotés par un CMS léger, pas comme une plateforme SaaS multi-tenant.
4. Les formulaires collectent un minimum d'informations et transfèrent les données dans un espace contrôlé.
5. Les automatisations n8n sont séparées du site public et ne sont ajoutées qu'après validation manuelle du processus.
6. Les services tiers et les frais récurrents doivent être identifiés par client.

## Options à comparer

### Option A — No-code / low-code

Exemples à examiner : Framer, WordPress managé, Carrd, outils de menu QR.

À comparer : vitesse, facilité pour débutant, coût, exportabilité, SEO, gestion client, dépendance fournisseur, révisions et hébergement.

### Option B — Code léger

Exemples à examiner : Astro ou un framework équivalent, TypeScript, composants réutilisables, hébergement statique.

À comparer : contrôle, maintenabilité, facilité pour Codex, formulaires externes, mises à jour par le client, sécurité et coûts.

### Option C — WordPress auto-hébergé

À comparer si les clients doivent modifier du contenu eux-mêmes ou s'il faut des plugins. Évaluer maintenance, mises à jour, sauvegardes et sécurité.

## Architecture MVP possible

- Présentation LocalBoost : pages statiques.
- Formulaire : fournisseur dédié ou backend minimal avec anti-spam.
- Portfolio : données fictives et visuels autorisés.
- Menus EasyQR : une page par établissement, contenu structuré, URL stable.
- QR codes : liens vers pages HTTPS, pas de données personnelles intégrées dans le QR.
- CRM initial : tableau contrôlé et minimisé, aucun secret.

## Recommandation Phase 00 — à valider

Choix retenu pour le prototype local : Astro en génération statique, sans backend, compte fournisseur ni abonnement. Hébergement statique gratuit envisagé seulement après validation des noms et des mentions. Garder les contenus du site marketing, des démos fictives et des pages menu dans des ensembles séparés. Utiliser un lien de contact simple tant que les coordonnées réelles ne sont pas confirmées.

Motif : les pages et menus structurés se répètent mieux avec des modèles et données séparées, tandis que le code et les contenus restent versionnables. Limite : demande plus d'apprentissage qu'un éditeur visuel et les contenus ne sont pas modifiables par le client sans intervention. Comparaison et sources : [[02-Roadmap/Phase-00-Decouverte]].

## Décisions non prises

Le choix d'un hébergeur, le fournisseur de formulaire, le domaine, le paiement, l'email, la fidélité et l'IA restent non décidés. Le prototype local ne dépend d'aucun compte externe.
