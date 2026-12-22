---
title: Prévisualisation Cloudflare Pages
status: préparation locale — aucun déploiement
---

# Préparer une prévisualisation Cloudflare Pages

## Analyse du projet

- **Dépôt Git local :** racine `localBoost`; branche courante `main`, suivie par `origin/main`.
- **Application :** `LocalBoost-EasyQR/site`, Astro 7 en génération statique (`output: 'static'`). Pas de serveur, fonction Cloudflare ou adaptateur Astro requis.
- **Dépendances :** `astro`, `qrcode`; lockfile npm présent dans le dossier du site.
- **Node :** version demandée par `package.json` ≥ 22.23.4; `site/.nvmrc` épingle `24.14.1`, pris en charge par l'image de build Pages.
- **Build vérifié :** `npm run build`, sortie `site/dist`, 11 pages.
- **Fonctionnalités réseau :** aucun formulaire actif, analytics, backend ou envoi de données.
- **Indexation :** `BaseLayout.astro` ajoute `noindex, nofollow` par défaut. Les 11 HTML générés contiennent cette balise. Pages ajoute également `X-Robots-Tag: noindex` aux déploiements preview selon sa documentation; vérifier l'en-tête réel après connexion.
- **Données sensibles :** le scan de code n'a révélé ni clé API ni secret. `.gitignore` exclut `.env`, clés privées, `secrets/`, données client et sorties de build.

## État Git à traiter avant la connexion

Au moment de la vérification, `LocalBoost-EasyQR/site/` est présent localement mais non suivi par Git (`??`). `origin/main` ne contient pas encore ce dossier. Cloudflare ne pourra donc pas construire cette version depuis GitHub tant que le site n'aura pas été poussé sur une branche.

Pousser une branche de prévisualisation contenant les fichiers du projet, puis ouvrir une pull request vers `main`. Ne pas fusionner cette pull request pour conserver la séparation entre preview et production. Examiner `git status` avant tout commit pour ne pas envoyer de `.env`, export, secret ou fichier privé.

## Prévol obligatoire avant de créer le projet Pages

La connexion Git peut lancer immédiatement un build de la branche configurée en production. Une branche de prévisualisation séparée ne garantit pas, à elle seule, qu'aucun build de production ne démarre lors de la création du projet. Avant de cliquer sur le dernier bouton de création/connexion, vérifier dans l'interface Cloudflare quelle branche sera déployée et si la création déclenche un build. Si Cloudflare ne permet pas de confirmer une configuration sans déploiement de production, s'arrêter là : ne pas créer le projet tant que le propriétaire n'autorise pas ce premier déploiement. Un build qui échoue est tout de même une tentative de déploiement.

## Paramètres Cloudflare Pages

Lors de la création du projet depuis le dépôt GitHub :

| Paramètre | Valeur |
|---|---|
| Framework preset | Astro |
| Production branch | `main` |
| Root directory | `LocalBoost-EasyQR/site` |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Build environment | `NODE_VERSION=24.14.1` (ou laisser Pages lire `site/.nvmrc`) |

Activer les builds preview sur les branches non-production. La pull request depuis la branche de prévisualisation produira une URL temporaire distincte; ne pas la fusionner. Cloudflare crée une URL preview pour une pull request du dépôt connecté et les changements suivants actualisent cette preview.

Les URL preview sont publiques par défaut : toute personne qui possède l'URL peut les ouvrir. Ne pas y placer de données client, coordonnées privées ou secrets. Si l'accès doit être limité, activer Cloudflare Access pour les previews et vérifier ensuite son comportement; le `noindex` n'est pas un contrôle d'accès.

## Connexion GitHub → Cloudflare

1. Vérifier/pousser la branche `site-preview` sur le dépôt GitHub. Garder `main` comme branche de production et ne pas fusionner la pull request.
2. Dans Cloudflare, ouvrir **Workers & Pages → Create application → Pages → Connect to Git**.
3. Choisir GitHub et autoriser l'application **Cloudflare Workers & Pages**. Dans GitHub, limiter l'installation au seul dépôt LocalBoost si possible.
4. Sélectionner le dépôt et appliquer les paramètres ci-dessus.
5. Dans **Settings → Builds & deployments → Branch control**, confirmer `main` comme branche de production et les previews activées pour les branches non-production.
6. Ouvrir la pull request `site-preview` → `main`; attendre le build et ouvrir l'URL preview publiée par Cloudflare.
7. Ne pas fusionner la pull request et ne pas ajouter de domaine personnalisé pendant les tests.

Comme GitHub ne contient pas encore le dossier `site/`, le build de `main` échouera vraisemblablement avec la racine configurée. Ne pas s'appuyer sur cet échec comme barrière de sécurité : la plateforme a quand même tenté le déploiement. Appliquer le prévol ci-dessus avant la création du projet.

## Vérifications sur l'URL preview

- [ ] Le build Cloudflare se termine sans erreur.
- [ ] Les 11 routes répondent HTTP 200 : `/`, `/services/`, `/visibilite-locale/`, `/easyqr/`, `/easyqr/demo/`, `/demo-artisan/`, `/demo-audit/`, `/tarifs/`, `/contact/`, `/mentions-legales/`, `/confidentialite/`.
- [ ] Tester navigation, boutons, onglets, filtres et liens internes; aucun formulaire n'est présent à ce stade.
- [ ] Sur plusieurs largeurs et un vrai téléphone, vérifier navigation, débordements, lisibilité, focus clavier et animations réduites.
- [ ] Ouvrir `/easyqr/demo/`; confirmer que le QR est généré et encode l'URL de cette preview. Le scanner depuis un téléphone ne peut être vérifié qu'après obtention de l'URL preview HTTPS.
- [ ] Vérifier `noindex, nofollow` dans le HTML de chaque page et `X-Robots-Tag: noindex` sur l'URL preview (`curl -I <URL>`).
- [ ] Vérifier à nouveau le dépôt poussé : aucune clé, `.env`, donnée client, formulaire ou envoi réel.
- [ ] Garder le formulaire et les canaux email/téléphone/WhatsApp inactifs jusqu'à l'ajout des coordonnées et de la notice correspondante.

## Publication définitive — procédure à suivre après accord explicite

1. Compléter les coordonnées, l'identité de l'éditeur, les mentions légales et la notice de confidentialité avec les vraies informations.
2. Valider le contenu, les prix, le périmètre des services et la version anglaise avant de présenter l'offre aux clients internationaux.
3. Exécuter le build et refaire les vérifications d'accessibilité, téléphone, liens et QR.
4. Choisir la branche de production, relire la pull request et ne la fusionner qu'après accord explicite.
5. Remplacer `prototype.invalid` dans `astro.config.mjs` par le vrai domaine quand il sera choisi; configurer sitemap/canonical si requis.
6. Retirer `noindex` seulement après accord explicite et juste avant la publication définitive; contrôler les métadonnées après déploiement.
7. Ajouter un domaine personnalisé uniquement si le propriétaire en possède un. L'hébergement statique Pages peut rester dans les quotas gratuits; l'achat d'un domaine éventuel n'est pas compris.

## Coût et limites

Le site est purement statique et ne demande pas de Pages Functions. Les requêtes d'actifs statiques sont gratuites; le plan Free documente notamment 500 builds par mois et 20 000 fichiers par site. Les limites et offres doivent être revérifiées dans la documentation au moment de la connexion.

Sources : [configuration de build](https://developers.cloudflare.com/pages/configuration/build-configuration/), [image de build et version Node](https://developers.cloudflare.com/pages/configuration/build-image/), [connexion GitHub](https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/), [previews Pages](https://developers.cloudflare.com/pages/configuration/preview-deployments/), [limites Pages](https://developers.cloudflare.com/pages/platform/limits/) et [coût des actifs statiques](https://developers.cloudflare.com/pages/functions/pricing/).
