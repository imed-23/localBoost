---
name: localboost-website-build
description: Conçoit, construit ou améliore le site vitrine LocalBoost, les mini-sites clients et les landing pages dans une phase approuvée, avec contrôle responsive, accessibilité, SEO de base et tests.
---

# LocalBoost website build

## Quand utiliser

Quand la tâche porte sur le site LocalBoost, un mini-site professionnel, une landing page, une page de service ou un formulaire web.

## Préflight

1. Lire `AGENTS.md`, l'architecture approuvée, la phase concernée et le backlog.
2. Inspecter le projet et les conventions déjà présentes avant de créer ou remplacer des fichiers.
3. Confirmer le framework et les commandes disponibles. Ne pas supposer que le projet est vide.
4. Proposer le plan des fichiers et composants avant une modification importante.

## Règles de construction

- Mobile-first, responsive et accessible au clavier.
- HTML sémantique, labels de formulaires, focus visible, contrastes lisibles et textes alternatifs utiles.
- Pages légères, images optimisées, scripts tiers minimisés.
- Contenu honnête : aucun faux avis, témoignage, certification, résultat ou classement.
- Ne pas promettre d'augmentation de chiffre d'affaires ou de rang Google.
- Séparer données de démonstration et données client.
- Un formulaire collecte seulement les données nécessaires et affiche les informations de confidentialité appropriées.
- Protéger le formulaire contre spam et abus.
- Ne jamais exposer de secret dans le code front-end.
- Ne pas ajouter de compte administrateur ou base de données si le MVP n'en a pas besoin.

## Cycle

1. Planifier.
2. Ajouter un test ou une vérification pertinente.
3. Construire le composant minimal.
4. Lancer lint/typecheck/tests/build si disponibles.
5. Vérifier mobile, clavier, liens et formulaires.
6. Corriger les résultats négatifs.
7. Consigner les commandes et preuves.
8. S'arrêter à la phase approuvée ; pas de déploiement sans autorisation.
