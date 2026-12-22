# Prototype web LocalBoost × EasyQR

Prototype statique local. Toutes les pages émettent `noindex, nofollow` par défaut. Les noms sont provisoires et le site n'est pas prêt à être publié : coordonnées, mentions légales, confidentialité et recherche des marques/domaines restent à compléter.

## Prérequis

- Node.js 24.14.1 (Astro actuel demande Node 22.23.4 ou ultérieur).
- npm fourni avec Node.

## Démarrer en local

```bash
nvm install
nvm use
npm install
npm run dev
```

Ouvrir ensuite `http://127.0.0.1:4321`. Aucun formulaire, suivi analytics, backend ou envoi de données n'est actif.

## Pages

- `/` — accueil
- `/services/` — services et limites
- `/visibilite-locale/` — prestations de visibilité locale
- `/easyqr/` — concept de menu QR et aperçu fictif
- `/easyqr/demo/` — menu fictif interactif et QR dynamique
- `/demo-artisan/` et `/demo-audit/` — démonstrations fictives dédiées
- `/tarifs/` — hypothèses de prix
- `/contact/` — emplacements à compléter
- `/mentions-legales/` et `/confidentialite/` — rappels de contenu manquant, non publiables en l'état

L'accueil montre quatre exemples interactifs par famille. Les pages Services et Tarifs présentent un aperçu visuel animé pour chacune des 15 offres. Les animations sont décoratives et désactivées si `prefers-reduced-motion` est activé; les aperçus restent lisibles sans JavaScript.

## Dépendance transitive corrigée

`package.json` force temporairement `css-what` en version `8.1.0` via `overrides`, en attendant qu'une plage compatible soit publiée par la chaîne Astro/SVGO. Cette version corrige les alertes npm relevées pour les versions antérieures. Le lockfile et une copie du projet ont été vérifiés avec `npm ci`, `npm run build`, `npm audit` et des cas SVGO contenant des sélecteurs CSS. Dans le dossier OneDrive actuel, l'installation a échoué sur un binding natif Rolldown et l'arbre installé ne correspond donc pas encore au lockfile; les commandes d'installation sont à retester dans l'environnement utilisateur. Revoir et supprimer l'override lorsqu'Astro/SVGO adopte une dépendance corrigée dans sa plage déclarée.

## Vérification de compilation

```bash
npm run build
```

Le résultat statique est généré dans `dist/` (ignoré par Git).

Le menu filtre ses articles côté navigateur et le QR est généré avec la bibliothèque open source `qrcode`. En local, il encode l'adresse locale; il n'est pas utilisable sur un téléphone avant hébergement.
