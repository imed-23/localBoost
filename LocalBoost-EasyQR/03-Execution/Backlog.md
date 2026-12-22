---
title: Backlog projet
status: actif
---

# Backlog

Utiliser les statuts : `À faire`, `En cours`, `Bloqué`, `À valider`, `Terminé`.

## P0 — Avant tout développement

- [x] [Terminé 2026-12-21] Exécuter Phase 00 et comparer architectures; recommandation Astro + Cloudflare en attente de validation. ([[02-Roadmap/Phase-00-Decouverte]], [[03-Execution/Journal-de-bord]])
- [ ] [Bloqué avant publication] Vérifier les risques de marque et domaines LocalBoost / EasyQR; usages existants repérés. Voir [[01-Strategie/Identite-et-maquettes]].
- [x] [Terminé 2026-12-21] Appliquer l'orientation budget minimal : prototype local gratuit, aucun hébergement ou abonnement engagé. ([[04-Architecture/Decisions]])
- [x] [Terminé 2026-12-21] Choisir Astro statique pour le prototype local; le fournisseur d'hébergement reste à décider. ([[04-Architecture/Decisions]])

## P1 — MVP site et portfolio

- [x] [Terminé prototype 2026-12-21] Préparer identité de travail et arborescence; noms non validés pour publication. ([[01-Strategie/Identite-et-maquettes]])
- [ ] [En cours] Terminer la revue du prototype LocalBoost; 11 pages compilées, quatre démonstrations de familles d’offres, 15 aperçus animés, repli SSR sans JavaScript et pages en `noindex` par défaut. Restent contrôle lecteur d'écran/téléphone, coordonnées et mentions réelles, sitemap/canonical après choix du domaine, et alignement du `node_modules` OneDrive avec l'override du lockfile. ([[02-Roadmap/Phase-02-Site-LocalBoost]], `site/README.md`)
- [x] [Prototype 2026-12-22] Expliquer que les services sont proposés à Strasbourg et à distance en France/international selon la faisabilité; une version anglaise et la tarification internationale restent à préparer. ([[02-Roadmap/Phase-02-Site-LocalBoost]])
- [x] [Préparé 2026-12-22] Analyser et documenter les réglages Cloudflare Pages (Astro statique, Node, root, build, sortie, previews, noindex). ([[07-Operations/Deploiement-Cloudflare-Pages]])
- [ ] [Bloqué — site local non poussé sur GitHub / compte Cloudflare non connecté] Créer et tester la preview Pages sur une branche non-production; ne pas fusionner ni publier le site.
- [x] [Prototype 2026-12-21] Construire mini-site artisan fictif; rendu compact examiné, test sur téléphone réel restant. ([[02-Roadmap/Phase-03-Demonstrations]])
- [x] [Prototype 2026-12-21] Construire exemple d'audit Google fictif sans score ni établissement réel. ([[02-Roadmap/Phase-03-Demonstrations]])
- [x] [Prototype 2026-12-21] Construire menu EasyQR interactif et QR dynamique; scan mobile à vérifier après hébergement. ([[02-Roadmap/Phase-03-Demonstrations]])
- [ ] [Bloqué — coordonnées manquantes] Renseigner un contact réel et choisir le traitement du formulaire; aucun email/destinataire n'est inventé.

## P2 — Opérations

- [x] [Prototype 2026-12-22] Préparer un modèle de qualification, une trame de devis, les checklists de livraison et la procédure de gestion des fichiers. ([[02-Roadmap/Phase-04-Processus-vente]], [[03-Execution/Journal-de-bord]])
- [ ] [Bloqué — décision propriétaire / validation pro] Définir conditions de service, paiement, rétention et mentions avant usage client.
- [ ] [Bloqué — installation OneDrive] Remplacer l'arbre de dépendances existant; `npm install` a échoué sur le binding Rolldown Linux, tandis qu'une copie temporaire passe `npm ci`, build et audit.
- [ ] [Bloqué — contact et traitement à choisir] Construire et tester un formulaire réel par famille de service.
- [ ] [À faire] Définir une sauvegarde et une restauration adaptées au fournisseur retenu.

## P3 — Vente et validation

- [x] [Préparé 2026-12-22] Retenir cafés/restaurants indépendants comme hypothèse de segment pour le pilote EasyQR; demande et prix restent à valider. ([[02-Roadmap/Phase-05-Pilotes-clients]])
- [ ] [Bloqué — zone, canal et conservation à définir] Préparer une petite liste professionnelle; aucun prospect réel n'a été recherché ni enregistré.
- [x] [Préparé 2026-12-22] Créer un registre de suivi vierge et une trame de message B2B personnalisable avec opposition simple. ([[08-Templates/Registre-pilote]], [[07-Operations/Prospection]])
- [x] [Préparé 2026-12-22] Créer une trame de démonstration personnalisée, avec séparation entre faits sourcés, éléments à confirmer et proposition; aucune entreprise réelle n'a encore été ciblée. ([[08-Templates/Modele-demo-prospect]])
- [x] [Préparé 2026-12-22] Relire la trame de message sur des scénarios fictifs; cette vérification interne ne valide pas le marché. ([[08-Templates/Relecture-message-pilote]])
- [ ] [Bloqué — pilote réel non lancé] Tester le message et recueillir des retours de professionnels; aucune sollicitation n'a été envoyée.
- [ ] [À faire] Mesurer conversations et commandes réelles.
- [ ] [À faire] Réviser les prix avec temps et coûts réels.

## P4 — Après validation seulement

- [ ] [À faire] Tester un fournisseur de fidélité.
- [ ] [À faire] Prototype n8n local.
- [ ] [À faire] Prototype 3D de quelques plats.
- [ ] [À faire] Étudier espace client ou personnalisation self-service uniquement si la demande le justifie.

## Règle de mise à jour

Codex doit cocher une tâche uniquement après preuve du résultat. Ajouter une date et un lien vers l'entrée du journal pour les éléments terminés.
