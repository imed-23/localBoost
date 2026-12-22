---
title: Identité et maquettes — proposition de travail
status: à-valider
tags: [design, UX, phase-01]
---

# Identité et maquettes — proposition de travail

> [!warning] Noms provisoires
> « LocalBoost » et « EasyQR » restent des noms de travail. Une recherche web préliminaire a révélé plusieurs usages actifs de LocalBoost, y compris en France, et des offres QR sous EasyQR. Ne pas acheter de domaine, déposer une marque ni publier sous ces noms avant les vérifications INPI/EUIPO, domaines et décision de nom. Voir [[04-Architecture/Decisions]].

## But et cible

Présenter une offre numérique compréhensible aux restaurants, cafés, artisans et commerces de proximité, sans jargon ni promesse de résultat. L'action attendue est une demande de devis par email ou téléphone; aucune donnée n'est collectée dans un formulaire pour le prototype.

## Deux directions visuelles

### A — Atelier de proximité (recommandée)

- Impression : accessible, fiable, calme et concrète.
- Couleurs : bleu nuit `#14213D` pour titres et boutons; vert pétrole `#0F766E` pour accents; fond `#F6F8F7`; blanc `#FFFFFF`; texte secondaire `#475569`.
- Typographie : `system-ui`, sans police distante ni licence payante; graisse 700 pour titres, 400/500 pour lecture.
- Formes : cartes à coins doux, séparateurs fins, icônes SVG simples et cohérentes.
- Images : captures ou illustrations originales des démonstrations fictives, identifiées comme telles; pas de banques d'images coûteuses.

### B — Studio éditorial

- Impression : plus premium, plus éditoriale.
- Couleurs : graphite `#1F2937`, bleu franc `#2563EB`, fond ivoire `#FAF9F6`, accent sable `#E9D8A6`.
- Typographie : `system-ui`; grands titres alignés à gauche, mise en page plus asymétrique.
- Formes : grilles ouvertes, grandes captures d'écran, moins de cartes.

### Choix de travail

Utiliser A pour le premier prototype : palette lisible et composants rapides à reproduire sans achat. B reste une alternative si les premiers retours demandent une image plus haut de gamme. Ce choix est une décision de travail pour accélérer le projet, pas une validation juridique des marques.

## Accessibilité visuelle

Contraste calculé selon la formule WCAG pour les couleurs de la direction A : bleu nuit/blanc **15,97:1**; vert pétrole/blanc **5,47:1**; texte secondaire/blanc **7,58:1**; bleu nuit/fond pâle **14,98:1**. Les associations testées dépassent le minimum AA de 4,5:1 pour texte normal. Ne pas utiliser le vert seul pour distinguer un état; associer libellé et icône. Garder focus clavier visible, taille de texte de base au moins 16 px, cibles tactiles autour de 44 px, HTML sémantique et alternatives textuelles pour les images informatives.

## Principes de contenu

- Dire ce qui est livré et ce qui ne l'est pas, avec des prix marqués « prix de test indicatifs ».
- Dire « améliorer la clarté et la cohérence de votre présence en ligne », jamais promettre rang Google, appels ou chiffre d'affaires.
- Signaler que le client fournit/valide les informations publiées; prix, ingrédients, allergènes et traductions d'un menu restent à sa validation.
- Démonstrations fictives visiblement étiquetées « exemple fictif ».
- Pas d'avis, logos clients, certifications ou chiffres de performance inventés.
- Les noms de services tiers sont mentionnés comme catégories, pas comme intégrations confirmées.

## Arborescence proposée

1. Accueil (`/`)
2. Sites et pages web (`/sites-web/`)
3. Visibilité locale et fiche Google (`/visibilite-locale/`)
4. EasyQR — menus et catalogues (`/easyqr/`)
5. Services complémentaires (`/services-complementaires/`) — présentation limitée aux prestations effectivement maîtrisées
6. Tarifs (`/tarifs/`)
7. Contact (`/contact/`)
8. Mentions légales et confidentialité — à compléter avant mise en ligne

Navigation principale : Sites web, Visibilité locale, EasyQR, Tarifs; bouton « Parler de mon projet ». Pied de page : services, contact, mentions et note « exemples fictifs » pour les démos.

## Proposition de valeur et contenus

### Accueil

**Titre :** Des outils numériques simples pour les petites entreprises.

**Texte :** Sites vitrines, présence locale et menus QR : des prestations au périmètre clair, adaptées aux commerces, restaurants et artisans. Vous gardez vos comptes et validez les informations avant publication.

**Actions :** « Voir les services » et « Parler de mon projet ».

### Services

**Titre :** Un besoin précis, un livrable défini.

Présenter les services en blocs : problème courant, contenu de la prestation, limites et prix indicatif. Toute intervention sur un compte externe se fait avec l'autorisation et la validation du client.

### EasyQR

**Titre :** Un menu mobile accessible depuis un QR code.

**Texte :** Une page menu organisée par catégories, consultable sur téléphone, avec un QR code renvoyant vers cette page. Le restaurateur fournit ou valide les prix, descriptions, ingrédients, allergènes et traductions. Pas de paiement ou commande en ligne inclus.

### Tarifs

**Titre :** Des prix de test, des limites explicites.

Afficher les prix du tableau existant avec la mention en tête « Hypothèses indicatives à tester — devis selon le périmètre; frais éventuels de domaine ou de services tiers distincts ». Garder les abonnements mensuels clairement séparés des prestations ponctuelles.

### Contact

**Titre :** Décrivez votre besoin en quelques lignes.

Au prototype : lien `mailto:` et coordonnées à renseigner par le propriétaire. Pas de faux email, pas de formulaire sans protection et notice de confidentialité. Champs futurs si un formulaire est ajouté : nom (optionnel), email, type de besoin, message; pas de téléphone obligatoire.

## Public, problème, livrable et limite des offres

Les prix ci-dessous reprennent les hypothèses du [[01-Strategie/Offres-et-tarifs]]; ils ne constituent pas une grille commerciale validée.

| Offre / public | Problème ciblé | Livrable de test | Limites à montrer | Prix indicatif actuel |
|---|---|---|---|---:|
| Audit Google, commerce/artisan | Fiche difficile à évaluer ou incohérente | Diagnostic PDF et plan d'actions | Diagnostic à partir des informations accessibles; aucun classement promis | 49 € |
| Optimisation Google, commerce local | Informations de fiche incomplètes | Une fiche mise à jour avec contenus validés | Le client garde le compte; catégories et changements soumis à validation | 129 € |
| Suivi Google, commerce local | Mises à jour régulières oubliées | Deux posts, suivi défini et rapport simple | Pas de garantie d'avis, visibilité ni résultat; abonnement à préciser | 49 €/mois |
| Mini-site, artisan/TPE | Absence de présentation web claire | Une page longue, responsive, contact, deux cycles de corrections | Contenus fournis/validés par client; domaine et frais tiers séparés | 299 € |
| Landing page, activité avec une offre | Offre/CTA difficiles à trouver | Une page focalisée avec un CTA | Une offre, périmètre et corrections à convenir | 149–249 € |
| WhatsApp Business, commerce/TPE | Réponses et infos répétitives | Profil, message d'accueil/absence, réponses rapides et catalogue simple | Mise en place guidée; pas d'automatisation de messages sortants | 79 € |
| Catalogue numérique, commerce | Catalogue difficile à partager/actualiser | Page ou PDF structuré | Contenu et droits des visuels fournis/validés | 89–149 € |
| Carte de visite numérique, indépendant | Coordonnées éparpillées | Page contact simple et QR | Pas de CRM ni suivi des scans promis | 29–49 € |
| Menu QR simple, restaurant | Menu papier peu pratique à mettre à jour | Page menu et QR code | Prix/allergènes validés par restaurateur; pas de commande/paiement | 149 € |
| Menu QR multilingue, restaurant touristique | Menu non disponible dans d'autres langues | Page multilingue et QR | Traductions relues et validées par restaurateur | 199 € |
| QR de collecte d'avis, commerce | Lien d'avis difficile à retrouver | QR vers le lien officiel et supports imprimables | Ne sollicite pas d'avis positifs; conformité aux règles de la plateforme | 49 € |
| Carte de fidélité, commerce/resto | Besoin d'un support de fidélité simple | Configuration d'une solution existante et formation | Dépendance et frais fournisseur à préciser; pas de plateforme maison | 149–249 € |
| Carte de membre, association/commerce | Besoin d'un identifiant numérique simple | Carte et QR d'identification | Aucune donnée sensible exposée; données personnelles à minimiser | 99–199 € |
| Campagne promotionnelle, commerce | Promotion ponctuelle difficile à structurer | Une campagne sur un canal | Base et consentements légaux requis; aucun envoi lancé sans accord | 79–149 € |
| Menu 3D, restaurant | Présentation visuelle de quelques plats | Prototype à chiffrer | Droits, quantité, qualité et maintenance à valider avant prix | À chiffrer après prototype |
| Automatisation simple, TPE | Tâche répétitive déjà comprise manuellement | Un workflow borné, testé et documenté | Seulement après validation manuelle; fournisseurs/frais explicités | 149–299 € |

## Wireframes texte

Les blocs en ordre vertical s'empilent sur mobile. Aucun élément n'exige de survol souris.

### Accueil

**Bureau (12 colonnes)**

```text
[Logo provisoire] [Sites] [Visibilité locale] [EasyQR] [Tarifs] [Parler de mon projet]
-------------------------------------------------------------------------------
[H1 + paragraphe + 2 CTA (7 col.)]       [Illustration originale de 3 livrables (5)]
-------------------------------------------------------------------------------
[Titre: Services clairs] [carte Site] [carte Google] [carte EasyQR]
-------------------------------------------------------------------------------
[Comment ça se passe: 1. Besoin  2. Périmètre/devis  3. Livraison validée]
-------------------------------------------------------------------------------
[Démonstrations fictives: mini-site] [audit fictif] [menu fictif]
-------------------------------------------------------------------------------
[CTA contact]                                      [Pied de page + mentions]
```

**Mobile (1 colonne)**

```text
[Logo] [Menu accessible]
[H1]
[Texte court]
[CTA primaire pleine largeur] [CTA secondaire]
[Illustration]
[Cartes services empilées]
[Étapes]
[Démos fictives empilées]
[CTA contact] [Pied de page]
```

### Services

**Bureau :** barre de navigation → titre et introduction → liens d'ancrage (Site / Google / WhatsApp / Catalogue) → sections en alternance « problème + livrable » et « inclus / limites / prix » → processus en trois étapes → CTA.

**Mobile :** nav compacte → titre → cartes/sections en une colonne → détails et limites visibles sans accordéon obligatoire → CTA répété après les sections.

### EasyQR

**Bureau :** nav → H1 et bénéfice prudent à gauche, aperçu original de menu mobile à droite → 3 étapes de fonctionnement → exemple fictif avec label toujours visible → contenu pris en charge / fourni par le restaurateur → limites (pas de commande/paiement) → prix et CTA.

**Mobile :** nav → H1 → aperçu menu → étapes → démo fictive → responsabilités et limites → prix → CTA.

### Tarifs

**Bureau :** nav → titre avec mention « prix de test » → commutateur ponctuel/mensuel (facultatif, sans cacher les prix) → grille de cartes 3 colonnes, avec limites synthétiques → frais externes et périmètre commun → CTA devis.

**Mobile :** nav → titre et avertissement visible → cartes en colonne, prix près du nom de l'offre, inclus/exclus en liste → CTA sous chaque bloc de catégorie. Éviter les tableaux nécessitant un défilement horizontal.

### Contact

**Bureau :** nav → titre et texte court (6 colonnes) → coordonnées/liens réels renseignés par propriétaire (6 colonnes) → étapes suivantes → pied de page confidentialité/mentions.

**Mobile :** nav → titre → phrase de contexte → bouton email et éventuellement téléphone/WhatsApp réellement validés → attentes de réponse formulées sans délai inventé → pied de page. Si formulaire ajouté plus tard : labels permanents, consentement/notice adaptés, erreurs près des champs, anti-spam et vérification serveur.

## Composants et règles responsive

- En-tête avec logo texte provisoire, navigation, lien d'action; menu mobile au clavier avec état annoncé.
- Bouton principal sombre à contraste élevé; bouton secondaire contour; focus visible de 3 px.
- Cartes avec titre, résumé, prix, limites; pas de texte crucial dans une image.
- Largeur de lecture de paragraphe limitée; grille 12 colonnes desktop, 1 colonne mobile, bascule vers tablette autour de 48 rem.
- Contenu sans dépendance au hover; zoom navigateur jusqu'à 200 % sans perte de fonction; pas de mouvement décoratif nécessaire.
- Icônes SVG accompagnées d'un libellé ou `aria-hidden` si décoratives.

## Relecture UX et risques

Relecture effectuée en mode UX/contenu : titres orientés besoins, CTA explicites, prix qualifiés de tests, exclusions visibles, parcours sans formulaire obligatoire, démos identifiées comme fictives. Risques restants : les noms semblent déjà occupés; offres et tarifs non vérifiés commercialement; coordonnées de contact, mentions légales et identité juridique manquantes; descriptions factuelles de prestations à valider avant publication; aucun test utilisateur réel effectué.

## Critères d'acceptation et statut

- Deux directions comparées; direction A sélectionnée comme base de travail à coût minimal.
- Sitemap et wireframes bureau/mobile pour Accueil, Services, EasyQR, Tarifs et Contact documentés.
- Chaque offre existante dispose d'un public, problème, livrable, limites et prix de test ou « à chiffrer ».
- Contrastes de texte principaux calculés; règles mobile, clavier et contenus alternatifs notées.
- Noms explicitement signalés comme non disponibles à conclure et nécessitant vérification officielle.
- Phase 01 reste **à-valider** pour noms et identité publique; les maquettes sont prêtes à servir au prototype local.

## Sources de vérification des noms

- Recherche web exploratoire : [LocalBoost — offre française existante](https://www.thelocalboost.fr/cgv), [LocalBoost Agency en France](https://localboostagency.fr/a-propos/), [EasyQR menu](https://www.easyqr.menu/), [EasyQR.io](https://easyqr.io/).
- Recherche juridique de marque à faire dans les bases officielles : [INPI — données et recherche marques](https://data.inpi.fr/) et [EUIPO — outils de recherche disponibilité](https://www.euipo.europa.eu/en/help-centre/tm/faq-search-availability). L'EUIPO précise qu'une absence de résultat n'exclut pas un risque.
- Disponibilité `.fr` à contrôler via [Whois Afnic](https://whois.afnic.fr/); aucun domaine n'a été réservé ni déclaré disponible dans ce rapport.
