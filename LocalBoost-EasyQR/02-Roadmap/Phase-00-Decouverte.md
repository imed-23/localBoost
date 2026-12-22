---
title: Phase 00 — Découverte
status: terminé
phase: 0
---

# Phase 00 — Découverte et choix techniques

## Objectif

Vérifier l'environnement, clarifier le MVP, comparer les options et recommander une architecture. Aucun code applicatif pendant cette phase.

## À lire

`AGENTS.md`, `README.md`, stratégie, offres, roadmap, architecture, sécurité et prompts Codex.

## Tâches

- [x] Inventorier outils et versions disponibles (sans exposer de secrets). (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Vérifier Git et proposer une initialisation si nécessaire ; ne pas écraser un dépôt existant. (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Contrôler que Codex détecte les skills locaux. (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Contrôler la configuration Obsidian et relever la limite de vérification des rôles Codex. (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Comparer des solutions no-code/low-code et une solution code. (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Comparer coût total, limites, SEO, portabilité, maintenance, formulaires et déploiement. (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Définir les frontières entre site LocalBoost, démos client et EasyQR. (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Lister les décisions nécessitant une réponse de l'utilisateur. (2026-12-21, [[03-Execution/Journal-de-bord]])
- [x] Mettre à jour `04-Architecture/Decisions.md` avec les recommandations marquées en attente. (2026-12-21, [[03-Execution/Journal-de-bord]])

## Non-objectifs

- Ne pas créer de pages ou composants applicatifs.
- Ne pas installer de dépendances.
- Ne pas acheter de domaine ou abonnement.
- Ne pas publier de site.
- Ne pas appeler d'API payante.

## Critères d'acceptation

- Le rapport compare les options avec des sources officielles récentes pour les prix et les fonctions susceptibles de changer.
- Une option recommandée est expliquée, avec ses coûts et limites.
- Les inconnues sont clairement indiquées.
- Le site n'a pas encore été codé.
- L'utilisateur peut choisir ou demander une modification avant la Phase 01.

## Arrêt

Phase terminée le 2026-12-21. ADR-002 a ensuite été retenu pour le prototype local selon la consigne de budget minimal; aucun fournisseur ni déploiement n'est engagé.

## Rapport de découverte — 2026-12-21

### État observé

- Le dossier contient les notes de stratégie, roadmap, architecture, sécurité, backlog et journal, ainsi qu'un dossier `.obsidian/` avec configuration et plugins principaux. Il est donc déjà exploitable comme coffre Obsidian; aucun connecteur externe n'est requis.
- Outils locaux observés : Git 2.51.0, Node.js 20.20.2, npm 10.8.2 et Python 3.14.7. Aucun `package.json` ou projet applicatif n'a été trouvé.
- `git status` échoue car le répertoire n'est pas un dépôt Git. Rien n'a été initialisé ni écrasé. Recommandation : initialiser Git après revue des fichiers à ignorer, avant la Phase 01 ou au plus tard avant le premier code.
- Les skills projet sont présents sous `.agents/skills/`. L'instruction de cette session interdit la délégation proactive; la configuration effective des rôles spécialisés Codex n'a pas pu être confirmée par une commande locale.

### Comparaison

| Option | Coût plateforme vérifié | SEO et formulaires | Portabilité, maintenance et adéquation |
|---|---|---|---|
| Carrd Pro Standard | 19 USD/an, 10 sites, domaines personnalisés, formulaires et métadonnées inclus; domaine à acheter séparément | Convient à une landing page; formulaires natifs et réglages de métadonnées disponibles | Très facile et rapide; limité pour un site riche en pages, contenu structuré/menu évolutif. Le site et l'éditeur restent liés à la plateforme. Source : [Carrd Pro](https://carrd.com/pro). |
| Framer Basic | 10 USD/mois avec facturation annuelle affichée; domaine inclus pour la première année selon la page tarifaire | SEO intégré, 2 collections CMS, 50 GB de bande passante | Éditeur visuel et rendu soigné; coût récurrent supérieur et dépendance au service. Les collaborateurs, modules et renouvellement peuvent augmenter le coût. Source : [Framer pricing](https://www.framer.com/pricing/). |
| WordPress.com Personal | 4 USD/mois avec engagement annuel affiché, hors taxes; formule gratuite aussi disponible | Écosystème WordPress; plugins accessibles sur les offres payantes selon la page tarifaire | Administration familière et contenus modifiables; coûts/prix dépendent de la durée d'engagement et l'offre inclut une plateforme hébergée. Plus de maintenance éditoriale et extensions que nécessaire pour le MVP simple. Source : [WordPress.com pricing](https://wordpress.com/pricing/). |
| Astro statique + Cloudflare | Astro gratuit/open source; Cloudflare propose un niveau gratuit pour l'hébergement statique. Domaine et traitement de formulaire éventuel en sus. Les fonctions dynamiques Workers démarrent à 5 USD/mois sur le niveau payant. | Bon contrôle des titres, pages, liens et données structurées; le formulaire exige un fournisseur ou backend séparé à choisir et sécuriser | Contenu en fichiers, code versionnable et réutilisable pour pages distinctes LocalBoost/EasyQR; plus d'apprentissage et maintenance technique. Astro cible les sites de contenu et génère peu de JavaScript par défaut. Sources : [Astro](https://docs.astro.build/en/concepts/why-astro/), [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/). |

Les prix web sont les montants affichés par les fournisseurs au 2026-12-21, en USD lorsque c'est la devise affichée; conversion EUR, taxes françaises, domaines, renouvellement et éventuels prestataires de formulaire restent à chiffrer avant achat. Le tarif exact de WordPress.com dépend de la durée sélectionnée. Carrd/Framer/WordPress sont gérés par leur fournisseur; Astro n'héberge rien par lui-même.

### Recommandation provisoire

Recommander Astro en génération statique, hébergé sur un plan gratuit de pages statiques Cloudflare au départ, sans backend. Garder le formulaire comme lien de contact/mail au premier prototype; choisir un traitement de leads uniquement si nécessaire, après comparaison RGPD, coût et anti-spam. Conserver les contenus de chaque client dans un dossier de données séparé, sans données personnelles réelles dans les démos. Le site LocalBoost reste marketing; les pages EasyQR et démonstrations sont des livrables distincts partageant seulement les composants génériques.

Cette option répond mieux au besoin combiné de plusieurs pages, démonstrations reproductibles et menus structurés. Elle n'est pas adoptée tant que l'utilisateur n'a pas validé la stack et accepté l'effort d'apprentissage. Carrd reste l'alternative si priorité absolue à la facilité et à une seule page; WordPress.com si l'édition autonome de contenu devient prioritaire.

### Décisions et risques en attente

1. Valider ou refuser Astro + hébergement statique Cloudflare; décider si l'utilisateur préfère un outil visuel.
2. Préciser le budget mensuel/plafond, le temps disponible par semaine et le niveau de prise en main souhaité.
3. Décider du traitement des demandes de contact et du domaine seulement après choix de stack; aucun achat n'est inclus.
4. Vérifier les noms et domaines avant publication; la comparaison technique ne vaut pas vérification de marque.
5. Initialiser Git dans ce dossier après confirmation du périmètre des fichiers versionnés; `.obsidian/workspace.json` et notes confidentielles/configurations sont à examiner avant commit.

### Frontières MVP et critères de réussite

- Site LocalBoost : présentation des offres, tarifs étiquetés comme hypothèses, contact minimal.
- Démos clients : données fictives, fichiers et contenus séparés par projet, aucun témoignage ou établissement fabriqué présenté comme réel.
- EasyQR : pages/menu statiques initiales avec prix, ingrédients et allergènes uniquement fournis ou validés par restaurateur; pas de SaaS, compte client ni paiement.
- Phase 00 est prête à être validée lorsque l'architecture et les limites sont comprises, les coûts externes inconnus sont visibles et aucune page applicative n'a été créée. Les vérifications locales ci-dessus ont été observées; aucun test applicatif n'existe à ce stade.
