---
title: Journal de bord
---

# Journal de bord

Ajouter une entrée après chaque session Codex significative.

### 2026-12-22 — Phase 02 / préparation Cloudflare Pages

- **Objectif :** préparer une prévisualisation Pages via GitHub sans publication définitive ni retrait de `noindex`.
- **Fichiers modifiés :** nouveau [[07-Operations/Deploiement-Cloudflare-Pages]], [[02-Roadmap/Phase-02-Site-LocalBoost]], [[03-Execution/Backlog]], [[00-Dashboard/Tableau-de-bord]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** analyses indépendantes compatibilité Cloudflare, workflow GitHub/Pages et sécurité; revue finale des paramètres.
- **Décisions :** utiliser Astro statique sans adaptateur; root `LocalBoost-EasyQR/site`, build `npm run build`, sortie `dist`, Node 24.14.1 via `.nvmrc`. Garder `main` comme production et publier le code de test sur une branche de preview sans fusion. Garder `noindex` et aucun domaine personnalisé. Après revue finale, ajouter un prévol bloquant car la création Pages peut lancer un build de production automatiquement.
- **Vérifications :** build Astro réussi (11 pages); routes locales testées HTTP 200; les 11 sorties HTML incluent `noindex, nofollow`; scan du code sans secret visible; aucun formulaire/endpoint d'envoi; rendu Chromium bureau et compact; démo EasyQR affiche `QR prêt.`; `git diff --check`.
- **Résultats :** configuration documentée et compatible. Les fichiers `site/` ne sont pas suivis dans la copie locale GitHub `origin/main`, donc aucune preview Cloudflare ne peut être lancée avant qu'une branche contenant le site soit poussée et que le compte GitHub/Cloudflare soit connecté.
- **Limites :** la preview Cloudflare n'a pas été déployée dans cette session faute de connexion aux comptes et de code sur GitHub. Les URLs preview sont publiques par défaut; ne pas y mettre de données confidentielles. Le QR local ne peut pas être scanné depuis un téléphone; le scan sur une URL HTTPS preview et le test sur téléphone réel restent à faire.
- **Prochaine action :** suivre [[07-Operations/Deploiement-Cloudflare-Pages]] pour pousser une branche et relier le dépôt; ouvrir une PR de preview sans fusion, puis tester les pages et le QR sur son URL HTTPS.

### 2026-12-22 — Phase 02 / positionnement Strasbourg et services à distance

- **Objectif :** refléter la priorité exprimée par le propriétaire : terminer et présenter le site avant toute prospection, avec Strasbourg comme marché initial et une portée à distance internationale à étudier.
- **Fichiers modifiés :** `site/src/pages/index.astro`, `site/src/pages/services/index.astro`, [[02-Roadmap/Phase-02-Site-LocalBoost]], [[02-Roadmap/Phase-05-Pilotes-clients]], [[03-Execution/Backlog]], [[00-Dashboard/Tableau-de-bord]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** revue positionnement et contenu, revue de readiness Phase02 et revue sécurité/confidentialité; intégration par le coordinateur.
- **Décisions :** préciser Strasbourg et l'accompagnement à distance en France/international, sous réserve de service, langue, outils et fuseau horaire; ne pas prétendre que chaque service est disponible partout. Mettre la Phase05 en pause jusqu'à ce que le site soit prêt et que le propriétaire demande de reprendre le pilote.
- **Vérifications :** build Astro (`npm run build`, 11 pages réussies); inspection du HTML compilé confirmant le nouveau positionnement et le maintien de `noindex`; `git diff --check`.
- **Résultats :** les pages Accueil et Services expliquent le contexte local et à distance. Aucune coordonnée ni donnée juridique n'a été inventée.
- **Limites :** la version anglaise, les conditions de service transfrontalières et l'offre/prix international restent à préparer; le site demeure non publiable sans contact, identité légale, mentions, domaine et hébergement réels.
- **Prochaine action :** poursuivre la présentation des offres et préparer les pages essentielles en anglais, puis compléter les coordonnées et informations juridiques fournies par le propriétaire.

### 2026-12-22 — Phase 05 / préparation du pilote commercial

- **Objectif :** préparer un pilote EasyQR mesurable sans prospecter ni inscrire de données réelles.
- **Fichiers modifiés :** [[02-Roadmap/Phase-05-Pilotes-clients]], [[07-Operations/Prospection]], nouveau [[08-Templates/Registre-pilote]], [[03-Execution/Backlog]], [[00-Dashboard/Tableau-de-bord]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** revues stratégique/fonctionnelle, opérations/mesure et sécurité/vie privée avec vérification CNIL; intégration par le coordinateur.
- **Décisions :** cafés/restaurants indépendants retenus comme hypothèse cohérente avec EasyQR et la démo, sans conclure à une demande validée. Préparer un lot manuel indicatif de 20–30 établissements. Ajouter une trame email B2B qui distingue la source du besoin observé et des coordonnées, et précise une opposition valable pour les relances sur tous les canaux. Le registre distingue réponses positives/négatives/sans réponse, compte les oppositions, précise unités de temps et permet de calculer les taux avec leur dénominateur.
- **Vérifications :** lecture des consignes, de la phase, du backlog, des offres et des modèles existants; consultation CNIL sur les communications électroniques et du baromètre France Num sectoriel; revues indépendantes avant modification; contrôle Python des fichiers, champs et limites; `git diff --check`.
- **Résultats :** les modèles restent vides et ne contiennent aucun prospect réel; le message n'a pas été envoyé; aucune liste n'a été créée. Les documents distinguent les règles électroniques B2B des règles téléphone/courrier et prévoient le respect durable des oppositions. La commande `git diff --check` ne signale pas d'erreur.
- **Limites :** la zone géographique, le canal de contact autorisé, la durée de conservation et le démarrage du pilote restent à décider. Les statistiques sectorielles nationales ne valident pas l'intérêt d'un établissement donné ni les tarifs.
- **Prochaine action :** poursuivre la préparation interne et ne lancer aucune collecte ou sollicitation réelle avant ces paramètres et une décision explicite de démarrage.

### 2026-12-22 — Phase 05 / trame de démonstration personnalisée

- **Objectif :** préparer la personnalisation future d'une démo sans établir de profil d'un établissement réel.
- **Fichiers modifiés :** nouveau [[08-Templates/Modele-demo-prospect]], [[02-Roadmap/Phase-05-Pilotes-clients]], [[07-Operations/Prospection]], [[03-Execution/Backlog]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** revue fonctionnelle des démos et du parcours; revue opérations; revue sécurité/vie privée; intégration par le coordinateur.
- **Décisions :** réutiliser les démos fictives existantes; séparer faits publics sourcés, éléments à confirmer par le restaurateur et proposition; ne pas accéder à un compte privé, utiliser de contenus sans droits établis ou faire passer une démo générique pour un audit réel.
- **Vérifications :** lecture des pages de démonstration, phase 03, offres, modèle de qualification et consignes; relectures indépendantes; contrôle des liens et des marqueurs de données fictives; `git diff --check`.
- **Résultats :** trame vierge ajoutée, aucune entreprise réelle ni donnée de prospect ajoutée. Aucune démo personnalisée, recherche ou prise de contact réelle n'a eu lieu.
- **Limites :** la personnalisation effective attend le choix de zone et un prospect pertinent; la trame rappelle de ne pas conserver les copies au-delà de la durée définie avant le pilote.
- **Prochaine action :** poursuivre la préparation documentaire; les étapes impliquant une personne/entreprise réelle attendent les paramètres du pilote et une décision de démarrage.

### 2026-12-22 — Phase 05 / relecture interne du message

- **Objectif :** préparer un contrôle du message avant tout test commercial réel.
- **Fichiers modifiés :** nouveau [[08-Templates/Relecture-message-pilote]], [[07-Operations/Prospection]], [[02-Roadmap/Phase-05-Pilotes-clients]], [[03-Execution/Backlog]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** revue fonctionnelle, opérations/mesure et sécurité/vie privée avant modification; intégration par le coordinateur.
- **Décisions :** créer une grille de relecture de pertinence, transparence, absence de promesses, opposition et absence de données réelles. Prévoir trois cas entièrement fictifs, dont deux doivent conduire à ne pas solliciter faute de besoin fiable.
- **Vérifications :** lecture de la trame, des règles, de la phase et du registre; revue indépendante par les trois rôles; contrôle structurel des cas et critères après rédaction; `git diff --check`.
- **Résultats :** grille et scénarios fictifs documentés; aucun message envoyé et aucun retour commercial simulé comme résultat réel. Le backlog distingue ce contrôle interne du test auprès de professionnels.
- **Limites :** la pertinence et le prix ne sont pas validés par cette relecture; un test réel attend une décision de démarrer et les choix de zone, canal et conservation.
- **Prochaine action :** continuer les préparatifs internes; ne pas lancer de prospection sans les conditions du pilote.

## Modèle d'entrée

### AAAA-MM-JJ — Phase / tâche

- **Objectif :**
- **Fichiers modifiés :**
- **Décisions prises :**
- **Commandes et tests exécutés :**
- **Résultats observés :**
- **Risques / limites :**
- **Approbations attendues :**
- **Prochaine action :**

---

## Historique

### 2026-12-22 — Correction transitive temporaire css-what

- **Objectif :** supprimer l'alerte npm sans rétrograder Astro, tout en vérifiant la compatibilité du build et de SVGO.
- **Fichiers modifiés :** `site/package.json`, `site/package-lock.json`, `site/README.md`, [[04-Architecture/Decisions]], [[02-Roadmap/Phase-02-Site-LocalBoost]], [[03-Execution/Backlog]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** revue sécurité/dépendances, revue technique et revue Phase02/03 indépendantes; le coordinateur a fait l'essai isolé puis intégré la décision.
- **Décisions prises :** ajouter un `overrides` exact vers `css-what@8.1.0`, version corrigée selon l'avis GitHub; garder Astro 7.5.2. L'override dépasse la plage déclarée par `css-select@6.0.0` et reste temporaire.
- **Commandes et vérifications exécutées :** dans une copie propre sous `/tmp/localboost-audit-trial`, `npm ci`, `npm run build`, `npm audit`, `npm ls css-select css-what --all` et quatre fixtures SVGO : `.shape:not(.hidden)`, `[data-kind=box]`, `g>rect:nth-child(1)`, `rect.shape:first-child`. Dans le projet principal : `npm audit` et `npm run build`.
- **Résultats observés :** installation propre de la copie réussie; build de 11 pages réussi; audit zéro vulnérabilité; les quatre fixtures sont optimisées; arbre installé en copie affiche `css-select@6.0.0` et `css-what@8.1.0 overridden`. Dans le projet principal, l'audit du lockfile indique zéro et le build actuel réussit.
- **Risques / limites :** installation dans le dossier OneDrive a échoué avec `ENOENT` lors de la création de `@rolldown/binding-linux-x64-gnu`; le `node_modules` existant n'a pas été remplacé. `npm ls` confirme qu'il contient encore la version 7 et signale l'incompatibilité à l'override. Les tests de copie ne prouvent pas la compatibilité de tous les usages transitifs et le package parent déclare encore `css-what@^7`. L'avis impacte les consommateurs qui parsèrent des sélecteurs non fiables puis les réémettent dans une feuille; aucun upload SVG ou sélecteur utilisateur n'existe dans le prototype.
- **Prochaine action :** lors d'une installation propre sur l'environnement utilisateur, vérifier `npm ci`, `npm audit`, `npm ls` et le build; retirer l'override dès qu'Astro/SVGO publie une plage amont corrigée.

### 2026-12-22 — Phase 04 / modèles et procédures préparatoires

- **Objectif :** préparer les étapes de qualification et de livraison sans créer de formulaire public, inventer de conditions commerciales ou inscrire de données de client.
- **Fichiers modifiés :** [[02-Roadmap/Phase-04-Processus-vente]], [[03-Execution/Backlog]], [[00-Dashboard/Tableau-de-bord]], [[07-Operations/Workflow-client]], nouveau [[08-Templates/Modele-qualification-prospect]], nouveau [[08-Templates/Modele-devis-proposition]], nouveau [[07-Operations/Checklists-livraison]], nouveau [[07-Operations/Gestion-fichiers-clients]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** revue des processus, planification de mise en œuvre et revues sécurité/vie privée avant et après modification; l'écart de propriété des comptes relevé en revue a été corrigé dans le workflow.
- **Décisions prises :** livrer les trames comme modèles préparatoires; garder prix, taxes, paiement, délais, conditions, durée de conservation et contact réels à compléter et faire vérifier; ne pas collecter de secrets ni publier un formulaire factice.
- **Commandes et vérifications exécutées :** vérification de l'existence des quatre nouveaux fichiers et des liens Obsidian; contrôle de l'absence de données de client réelles; contrôle de `git diff --check`.
- **Résultats observés :** quatre documents réutilisables présents; aucun prix ou délai rempli; le client conserve explicitement ses comptes, son domaine et ses contenus; les procédures demandent des invitations à droits minimaux et signalent les validations professionnelles nécessaires; aucun espace de formulaire ou envoi réel n'a été ajouté.
- **Risques / limites :** les documents ne constituent pas des conditions générales ou un conseil juridique; formulaire, modalités de paiement/révision/support, mentions, rétention légale et sauvegardes restent à décider ou vérifier avant un usage client.
- **Prochaine action :** attendre la revue finale des agents, puis choisir les éléments propriétaires nécessaires; poursuivre les checklists et la sécurisation du prototype sans publier ni collecter de données.

### 2026-12-22 — Parcours de vente visuel et aperçus animés des offres

- **Objectif :** aider un visiteur à comprendre dès l'accueil les services proposés et montrer le type de livrable associé à chacune des 15 offres.
- **Fichiers modifiés :** `site/src/pages/index.astro`, `site/src/components/InteractiveShowcase.astro`, `site/src/components/OfferCard.astro`, nouveau `site/src/components/OfferPreview.astro`, `site/README.md`, [[02-Roadmap/Phase-02-Site-LocalBoost]], [[02-Roadmap/Phase-03-Demonstrations]], [[03-Execution/Backlog]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** direction design, architecture/implémentation, sécurité/accessibilité et revue finale, en lecture seule; intégration réalisée par le coordinateur.
- **Décisions prises :** proposer quatre démonstrations au-dessus des offres; afficher des aperçus fictifs distincts sur les 15 cartes d'offre; créer les mouvements en CSS local, sans vidéo ni dépendance, avec arrêt sous `prefers-reduced-motion`; présenter explicitement les illustrations QR comme non scannables et les compléments comme non intégrés automatiquement.
- **Commandes et vérifications exécutées :** `npm run build`; comptage des cartes et aperçus dans le HTML compilé; vérification des liens vers les routes de démo; capture Chromium bureau et vues compactes; revue indépendante des styles et contenus; `git diff --check`.
- **Résultats observés :** build Astro réussi, 11 routes; 3 aperçus sur l'accueil et 15 chacun sur Services et Tarifs; les quatre onglets, les liens des démos et le CSS de mouvement réduit sont présents; aperçu desktop lisible. Le viewport headless Chromium demandé à 390 px est rogné par sa limite historique de viewport CSS; ce n'est pas une validation téléphone.
- **Risques / limites :** les animations sont des schémas indicatifs, pas des vidéos de vrais livrables; le scan QR sur téléphone, les captures portfolio durables et les essais sur appareils réels attendent un hébergement et/ou un téléphone. Coordonnées et informations juridiques manquent toujours.
- **Prochaine action :** poursuivre les étapes de démonstration/portfolio localement; les validations qui nécessitent un domaine, un hébergement, des coordonnées réelles ou un téléphone resteront documentées comme bloquées.

### 2026-12-22 — Liens de démonstration et repli sans JavaScript

- **Objectif :** poursuivre la Phase 02 en appliquant le protocole d'agents demandé et corriger les défauts confirmés par les revues indépendantes.
- **Fichiers modifiés :** `AGENTS.md`, `site/src/pages/index.astro`, `site/src/components/InteractiveShowcase.astro`, [[02-Roadmap/Phase-02-Site-LocalBoost]], [[02-Roadmap/Phase-03-Demonstrations]], [[03-Execution/Backlog]], [[03-Execution/Journal-de-bord]].
- **Rôles IA :** revue accessibilité/fonctionnelle, revue sécurité, QA fonctionnelle et proposition d'implémentation, tous en lecture seule; intégration et code réalisés par le coordinateur.
- **Décisions prises :** ajouter les liens directs aux trois démos; garder les trois panneaux visibles dans le HTML statique et cacher le tablist jusqu'à son activation par JavaScript; aligner la description de l'artisan dans la phase sur le contenu générique existant. Ajouter à `AGENTS.md` un protocole agents/cadrage/implémentation/vérification/revue pour chaque tâche.
- **Commandes et vérifications exécutées :** `npm run build`; requêtes HTTP locales pour `/`, `/demo-artisan/`, `/demo-audit/`, `/easyqr/demo/`; inspection du DOM Chromium avec scripts actifs; inspection du HTML statique produit; `git diff --check`.
- **Résultats observés :** build réussi, 11 pages compilées; les quatre routes vérifiées répondent HTTP 200; les trois liens de l'accueil existent; avec JavaScript, les panneaux secondaires sont masqués pour l'interface à onglets; dans le HTML statique, les trois panneaux sont visibles et le tablist est masqué. `git diff --check` ne signale pas d'erreur.
- **Risques / limites :** les options Chromium essayées pour désactiver JavaScript n'ont pas désactivé les scripts dans ce navigateur; le repli sans JavaScript a donc été vérifié sur le HTML statique de build, pas en session navigateur désactivée. Le comportement des touches fléchées n'a pas été rejoué dans cette session. Pas de lecteur d'écran ni de téléphone réel.
- **Prochaine action :** poursuivre la revue accessibilité/sécurité Phase 02; traiter la vulnérabilité npm seulement après identification d'une mise à jour compatible, et laisser les tâches nécessitant coordonnées, domaine ou hébergement bloquées jusque-là.

### 2026-12-22 — Revue de la Phase 02 et reprise du prototype

- **Objectif :** reprendre le travail en cours, lire les consignes, le backlog, les phases et chaque fichier du prototype statique, puis corriger les écarts concrets sans entrer en publication.
- **Fichiers modifiés :** `site/src/layouts/BaseLayout.astro`, `site/README.md`, [[02-Roadmap/Phase-02-Site-LocalBoost]], [[02-Roadmap/Phase-03-Demonstrations]], [[03-Execution/Backlog]], [[03-Execution/Journal-de-bord]].
- **Décisions prises :** ajouter `noindex, nofollow` à toutes les pages par défaut; conserver l’absence de formulaire, de données de contact inventées, de sitemap/canonical jusqu’au choix du domaine et de mentions légales réelles.
- **Commandes et tests exécutés :** `npm run build`; `npm audit`; `git diff --check`.
- **Résultats observés :** build Astro réussi avec 11 pages statiques; `git diff --check` sans erreur. Audit npm actualisé : 4 vulnérabilités modérées dans `css-what`, dépendance transitive via `css-select`/`svgo`; la correction automatique proposée impose `npm audit fix --force` et une rétrogradation majeure vers Astro 5.15.9. Aucune rétrogradation forcée appliquée.
- **Risques / limites :** pas de lecteur d’écran ni de téléphone réel; le viewport Chromium compact antérieur est limité à 500 px CSS; scan QR mobile impossible sans hébergement; le site reste un prototype et les informations légales/contact sont incomplètes.
- **Approbations attendues :** coordonnées et identité juridique du propriétaire, choix du domaine/nom, hébergement et éventuelle publication restent à décider avant mise en ligne.
- **Prochaine action :** une fois les éléments propriétaires fournis et le nom choisi, reprendre la revue sur téléphone/lecteur d’écran, décider d’une correction de dépendances compatible, puis préparer les métadonnées de domaine et les pages légales avant toute publication.

### 2026-12-21 — Phase 02 / enrichissement visuel et démos interactives

- **Objectif :** rendre le site plus vivant et faire découvrir concrètement le mini-site, l'audit local et le menu QR, en gardant les coordonnées de contact en attente.
- **Fichiers modifiés :** `site/src/layouts/BaseLayout.astro`, `site/src/pages/index.astro`, `site/src/pages/easyqr/index.astro`, `site/src/pages/easyqr/demo/index.astro`, `site/src/pages/demo-artisan/index.astro`, `site/src/pages/demo-audit/index.astro`, `site/src/components/InteractiveShowcase.astro`, `site/src/components/QRCodeDemo.astro`, `site/package.json`, `site/package-lock.json`, [[02-Roadmap/Phase-02-Site-LocalBoost]], [[02-Roadmap/Phase-03-Demonstrations]], [[03-Execution/Backlog]], [[00-Dashboard/Tableau-de-bord]], [[03-Execution/Journal-de-bord]].
- **Décisions prises :** ajouter des animations discrètes avec respect de `prefers-reduced-motion`; utiliser des onglets clavier et des filtres de menu accessibles; générer le QR côté navigateur avec la bibliothèque open source `qrcode`; marquer toutes les démos comme fictives.
- **Commandes et vérifications exécutées :** `npm install`; génération d'un PNG QR avec la bibliothèque dans Node; `npm run build`; requêtes HTTP de cinq routes; captures Chromium bureau/compact; contrôles Chromium du filtre menu, des onglets, des flèches clavier et du statut `QR prêt.`.
- **Résultats observés :** build statique réussi, 11 routes produites; les routes clés ont répondu HTTP 200; QR généré dans Chromium; filtre plats activé et boissons masquées; l'onglet audit s'active par clic et flèche droite. Les captures ont conduit à raccourcir le titre, corriger la pile des actions mobile et réduire l'espace avant les démos. Le mode compact Chromium headless a un viewport CSS minimal de 500 px. Les coordonnées restent absentes et aucune soumission n'est envoyée.
- **Risques / limites :** le QR local encode l'adresse locale et ne sera scannable depuis un téléphone qu'après hébergement; le test multi-appareils n'est pas encore possible. Chromium headless impose au moins 500 px CSS, donc la capture compacte ne représente pas exactement un téléphone de 390 px CSS. Quatre vulnérabilités modérées transitive `css-what` restent à traiter sans rétrogradation forcée d'Astro. Les noms de marque restent provisoires.
- **Approbations attendues :** aucune pour continuer le prototype. Coordonnées, identité légale, nom/domaine et publication restent des éléments préalables au lancement public.
- **Prochaine action :** compléter les métadonnées Open Graph/sitemap et la revue accessibilité/sécurité, puis chercher une correction de dépendances compatible avant de considérer la Phase 02 terminée.

### 2026-12-21 — Phase 01 et début Phase 02 / identité et prototype web

- **Objectif :** produire l'identité de travail, les maquettes, puis une prévisualisation locale à coût minimal.
- **Fichiers modifiés :** [[README]], [[01-Strategie/Identite-et-maquettes]], [[04-Architecture/Decisions]], [[04-Architecture/Architecture-cible]], [[02-Roadmap/Phase-00-Decouverte]], [[02-Roadmap/Phase-01-Identite-maquette]], [[02-Roadmap/Phase-02-Site-LocalBoost]], [[03-Execution/Backlog]], [[00-Dashboard/Tableau-de-bord]], `site/`.
- **Décisions prises :** l'utilisateur a demandé de poursuivre au coût minimal; Astro statique est retenu pour un prototype local sans compte fournisseur. Direction visuelle A retenue comme base de travail. LocalBoost/EasyQR restent des noms provisoires après la recherche d'usages existants.
- **Commandes et vérifications exécutées :** découverte de Node 24.14.1 déjà installé; `npm install` avec accès réseau autorisé; `npm run build` avec `ASTRO_TELEMETRY_DISABLED=1` et `XDG_CONFIG_HOME=/tmp/localboost-astro-config`; prévisualisation sur localhost; requêtes HTTP vers `/`, `/services/`, `/visibilite-locale/`, `/easyqr/`, `/tarifs/`, `/contact/`, `/mentions-legales/`, `/confidentialite/`; `npm audit`.
- **Résultats observés :** build Astro réussi, 8 pages statiques; les 8 routes ont renvoyé HTTP 200; pas de formulaire, analytics, backend ou transfert de données.
- **Risques / limites :** audit npm signale 4 vulnérabilités modérées dans `css-what` transitif via `svgo`; la correction proposée nécessite une rétrogradation majeure d'Astro vers 5.15.9 et n'a pas été appliquée. Pas de test visuel multi-viewport ni lecteur d'écran; coordonnées de contact et mentions légales manquantes; nom de marque et domaines à vérifier officiellement; pas de déploiement.
- **Approbations attendues :** aucune question bloquante pour continuer le prototype; avant publication, le propriétaire doit fournir les coordonnées/identité légale et choisir des noms/domaine utilisables.
- **Prochaine action :** poursuivre la revue responsive/accessibilité locale et traiter la dépendance transitive sans rétrograder Astro, puis produire les premières démos fictives dans leur périmètre séparé.

### 2026-12-21 — Phase 00 / découverte et gestion Obsidian

- **Objectif :** inventorier le projet, comparer les options techniques et laisser une recommandation vérifiable dans le coffre.
- **Fichiers modifiés :** [[02-Roadmap/Phase-00-Decouverte]], [[04-Architecture/Decisions]], [[04-Architecture/Architecture-cible]], [[03-Execution/Backlog]], [[00-Dashboard/Tableau-de-bord]], [[03-Execution/Journal-de-bord]].
- **Décisions prises :** aucune décision technique n'a été adoptée; ADR-002 est une proposition en attente. Confirmation que le dossier contient déjà la configuration Obsidian.
- **Commandes et tests exécutés :** lecture des notes et `.obsidian/app.json`, `.obsidian/core-plugins.json`; `git --version`; vérification `command -v` et versions Node/npm/Python; recherche des manifests applicatifs; vérification de `git status` (échec car pas de dépôt Git). Recherche web des pages officielles de tarifs/fonctions Carrd, Framer, WordPress.com, Astro et Cloudflare.
- **Résultats observés :** Git 2.51.0, Node.js 20.20.2, npm 10.8.2, Python 3.14.7; pas de manifeste de code; skills projet présents; coffre Obsidian déjà configuré. Comparatif et liens sources consignés dans [[02-Roadmap/Phase-00-Decouverte]].
- **Risques / limites :** tarifs en USD, hors éventuelles taxes et conversion; domaine et fournisseur de formulaire non chiffrés; rôles spécialisés Codex non confirmés localement; aucun dépôt Git pour l'instant; les noms de marque ne sont pas vérifiés.
- **Approbations attendues :** valider ou refuser Astro + Cloudflare, préciser budget et temps disponible, et confirmer le choix avant toute Phase 01.
- **Prochaine action :** l'utilisateur consulte le rapport Phase 00 et répond aux décisions en attente; ensuite seulement préparer la Phase 01.
