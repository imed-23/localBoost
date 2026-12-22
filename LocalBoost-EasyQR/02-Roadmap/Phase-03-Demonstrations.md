---
title: Phase 03 — Démonstrations
status: en-cours — démos intégrées au prototype
phase: 3
---

# Phase 03 — Construire les trois démonstrations

## Démo A — Mini-site artisan

Créer un exemple fictif d'artisan : accueil, services, zone d'intervention fictive, contact. Marquer clairement « démonstration fictive ».

## Démo B — Audit Google Business Profile

Créer un exemple de rapport avec une entreprise inventée. Ne pas modifier de fiche Google réelle. Montrer les critères contrôlés, problèmes simulés, recommandations et limites de l'audit.

## Démo C — Menu EasyQR

Créer un restaurant fictif avec catégories, plats, descriptions et prix fictifs. Ajouter un QR code de démonstration. Ne pas utiliser de vrais allergènes ou informations alimentaires sans vérification ; signaler que les informations doivent être validées par un restaurateur.

## Tâches

- [x] Définir les scénarios fictifs.
- [x] Créer des contenus et visuels originaux, sans ressources externes.
- [x] Créer une page mini-site artisan, un exemple de rapport et un menu EasyQR interactif.
- [ ] Tester le QR code sur plusieurs téléphones ou simulateurs disponibles; génération locale vérifiée, le scan mobile attend un hébergement.
- [x] Vérifier la navigation interactive dans Chromium et examiner la mise en page compacte; la capture headless minimale est de 500 px CSS et ne remplace pas un essai sur téléphone réel.
- [ ] Préparer captures et liens permanents pour le portfolio; routes et aperçus locaux vérifiés, scan mobile bloqué sans hébergement.

## Critères d'acceptation

- Les trois démonstrations sont consultables.
- Elles sont identifiées comme fictives.
- Aucun logo ou contenu tiers n'est utilisé sans autorisation.
- Les informations de menu sont signalées comme illustratives et non consommables.

## État du prototype — 2026-12-22

Les démos sont accessibles dans les routes `/demo-artisan/`, `/demo-audit/` et `/easyqr/demo/`, avec des liens directs depuis l'accueil. La présentation interactive comporte quatre panneaux : les trois démos complètes et un aperçu de compléments clairement qualifié d'illustratif. Les quatre panneaux restent présents dans le HTML statique; le script les transforme en onglets quand il s'initialise. Le menu filtre les éléments par catégorie. Le QR est généré par `qrcode` dans le navigateur à partir de l'URL courante du site vers le menu fictif; le code ne contient aucune donnée client. En local, le QR vise l'adresse locale et n'est donc pas utilisable depuis un autre appareil. Le scan sur téléphone et l'intégration de captures durables au portfolio attendent la suite.
