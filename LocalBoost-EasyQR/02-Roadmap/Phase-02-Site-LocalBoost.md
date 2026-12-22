---
title: Phase 02 — Site LocalBoost
status: en-cours — prévisualisation locale
phase: 2
---

# Phase 02 — Construire le site vitrine LocalBoost

## Objectif

Construire un site commercial de présentation, responsive, accessible, rapide et facile à maintenir.

## Pages MVP

1. Accueil
2. Création de sites et landing pages
3. Google Business Profile
4. EasyQR — menus et catalogues
5. Fidélisation et solutions complémentaires (présentation uniquement si le service est disponible)
6. Tarifs
7. Contact
8. Mentions légales et politique de confidentialité à faire valider

## Tâches

- [x] Lire l'architecture de travail et le design.
- [x] Créer l'application dans `site/`.
- [x] Mettre en place les composants communs et la navigation.
- [x] Rédiger les contenus à partir des offres de test.
- [x] Clarifier le positionnement géographique : services à Strasbourg et missions à distance en France/international selon le service, la langue, les outils et le fuseau horaire.
- [ ] Préparer une version anglaise des pages essentielles et vérifier l'offre/prix pour un public international; aucune disponibilité universelle n'est promise.
- [ ] Ajouter les coordonnées de contact réelles et protéger un futur formulaire; aucun formulaire ne collecte ou envoie de données dans le prototype actuel.
- [x] Ne demander aucune donnée utilisateur dans le prototype actuel.
- [x] Ajouter les métadonnées Open Graph/Twitter de base; sitemap/canonical attendent un domaine validé.
- [x] Vérifier les huit routes locales (HTTP 200).
- [x] Vérifier visuellement le bureau et la mise en page compacte dans Chromium; ajuster l'en-tête mobile, les retours à la ligne et l'espacement des démonstrations. (La vue compacte a un viewport CSS minimal de 500 px dans Chromium headless.)
- [x] Rendre les cartes de démo de l'accueil cliquables et garder les trois aperçus disponibles dans le HTML si JavaScript ne s'initialise pas.
- [x] Montrer un aperçu animé distinct pour chacune des 15 offres, sans vidéo externe ni nouveau paquet.
- [ ] Revue accessibilité/sécurité complète; contrôle du code et compilation faits le 2026-12-22, mais pas de test lecteur d'écran, audit automatisé ni vérification sur téléphone réel.
- [x] Produire une prévisualisation locale (voir `site/README.md`).
- [x] Vérifier la compatibilité Cloudflare Pages et préparer les paramètres build/preview dans [[07-Operations/Deploiement-Cloudflare-Pages]].
- [ ] Connecter GitHub et tester une preview Cloudflare; le site local est encore non suivi par Git et aucun compte Cloudflare n'est connecté dans cette session.

## Non-objectifs

Pas de compte client, espace admin, panier, paiement automatisé, CRM complet, envoi de newsletter, intégration WhatsApp API ou déploiement prod dans cette phase.

## Critères d'acceptation

- Le site démarre avec la commande documentée.
- Les pages et CTA fonctionnent.
- Aucun formulaire n'est requis pour le prototype; si un formulaire est ajouté plus tard, il doit être testé sans envoyer de message réel non approuvé.
- Le site est responsive et accessible au clavier.
- Aucune clé secrète n'est présente dans le code ou Git.
- Tests et revue QA passent, ou les blocages sont documentés.

## Arrêt

Arrêter en préproduction après présentation. Attendre l'accord pour domaine et déploiement.

## État du prototype — 2026-12-22

Onze pages statiques compilent en local : accueil, services, visibilité locale, EasyQR et sa démo interactive, démo artisan, démo audit, tarifs, contact, mentions légales et confidentialité. Toutes les pages portent `noindex, nofollow` par défaut afin de réduire le risque d'indexation accidentelle du prototype. Le contact et les informations juridiques restent à compléter. Une règle npm temporaire force `css-what` en 8.1.0; l'audit du lockfile indique zéro vulnérabilité. Une copie propre s'installe et compile, mais l'installation dans le dossier OneDrive a échoué sur un binding natif Rolldown; le `node_modules` actuel contient encore `css-what@7` et doit être réaligné avant qu'on puisse considérer ce contrôle terminé. Voir [[03-Execution/Journal-de-bord]] et [[04-Architecture/Decisions]].

Le positionnement précise maintenant les projets à Strasbourg et le travail à distance en France et à l'international, sous réserve de langue, outils, service et fuseau horaire. Une version anglaise reste à préparer avant de viser réellement un public mondial.

La page d'accueil présente désormais les offres en termes concrets et quatre démonstrations : mini-site, audit local, menu QR et compléments. Chaque carte d'offre affiche un aperçu CSS fictif avec un mouvement discret, désactivé avec `prefers-reduced-motion`. Aucun script ou fournisseur vidéo n'a été ajouté.
