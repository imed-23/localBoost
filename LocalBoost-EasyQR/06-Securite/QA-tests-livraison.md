---
title: QA, sécurité et livraison
---

# QA, sécurité et livraison

## Tests fonctionnels

- [ ] Navigation et liens internes/externes.
- [ ] Formulaires : champs obligatoires, formats incorrects, états de succès et erreur.
- [ ] Responsive : téléphone, tablette, ordinateur.
- [ ] QR code : URL correcte, HTTPS, lisibilité, cible stable.
- [ ] Menu : catégories, prix et libellés identiques aux données approuvées.
- [ ] CTA : téléphone, email ou WhatsApp corrects.
- [ ] Pages légales disponibles selon le besoin.

## Accessibilité

- [ ] Navigation clavier.
- [ ] Focus visible.
- [ ] Contraste adéquat.
- [ ] Titres dans un ordre logique.
- [ ] Images avec textes alternatifs utiles.
- [ ] Champs avec labels.
- [ ] Messages d'erreur compréhensibles.
- [ ] Ne pas utiliser uniquement la couleur pour transmettre une information.

## Performance et SEO

- [ ] Images optimisées et dimensions définies.
- [ ] Pas de script tiers inutile.
- [ ] Titres et descriptions de page propres.
- [ ] Sitemap/robots selon la stack.
- [ ] Canonical si nécessaire.
- [ ] Aucun contenu de démonstration indexé par erreur comme client réel.

## Sécurité

- [ ] Aucun secret dans Git ou bundle client.
- [ ] Dépendances analysées.
- [ ] Contrôles d'accès vérifiés.
- [ ] Entrées utilisateur validées.
- [ ] Pas de données personnelles dans logs excessifs.
- [ ] HTTPS et configuration serveur vérifiés.
- [ ] CORS et cookies configurés selon besoin.
- [ ] Sauvegarde et restauration testées si contenu dynamique.

## Commandes de vérification

Les commandes doivent être adaptées à la stack réellement choisie en phase 00. Ne pas inventer des commandes qui n'existent pas dans `package.json` ou l'outillage retenu. Exemples possibles :

- lint ;
- typecheck ;
- tests unitaires ;
- tests e2e ;
- audit de dépendances ;
- scan de secrets ;
- build de production.

## Revue indépendante

QA et sécurité doivent vérifier les changements indépendamment de l'agent qui les a écrits. Si le multi-agent est indisponible, ouvrir une nouvelle session Codex avec le prompt de revue.

## Critères de blocage

Ne pas lancer si :
- un secret est exposé ;
- un défaut critique/élevé non traité existe ;
- les données du menu n'ont pas été validées ;
- le formulaire collecte des données sans information adaptée ;
- le site ou l'automatisation accède à un compte sans autorisation ;
- le retour arrière est impossible pour une modification risquée ;
- une dépendance payante ou un coût récurrent n'est pas accepté.
