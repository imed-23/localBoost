# Instructions permanentes pour Codex — LocalBoost × EasyQR

## Mission

Construire progressivement une petite activité française de services numériques pour commerces, restaurants, artisans et petites entreprises.

- **LocalBoost** : mini-sites, landing pages, audit et optimisation de Google Business Profile, WhatsApp Business et automatisations simples.
- **EasyQR** : menus numériques QR, catalogues, pages mobiles, QR de collecte d'avis et, plus tard, fidélité/cartes de membre et expériences 3D.

LocalBoost est la marque principale envisagée. EasyQR est une gamme spécialisée. Les noms, marques et domaines doivent être vérifiés avant publication.

## Mode de travail obligatoire

1. Commencer chaque nouvelle tâche par un état des lieux en lecture seule : lire `README.md`, la phase concernée, `03-Execution/Backlog.md`, les décisions et les instructions applicables.
2. Résumer le besoin, le périmètre, les hypothèses, les fichiers prévus et les risques.
3. Respecter l'ordre du plan. Une phase à la fois.
4. Ne pas développer des fonctionnalités non demandées pour « faire mieux ».
5. Avant toute modification importante, présenter un mini-plan et les critères de réussite. Pour une phase déjà approuvée, exécuter uniquement son périmètre.
6. Après modification, lancer les vérifications disponibles, examiner les différences et consigner les preuves dans `03-Execution/Journal-de-bord.md` et `03-Execution/Backlog.md`.
7. Si une vérification échoue, corriger ou déclarer explicitement le blocage. Ne jamais prétendre qu'un test, audit, déploiement ou contrôle a réussi sans preuve observée.
8. Arrêter à la fin de la phase demandée. Ne pas enchaîner automatiquement vers la suivante.

## Protocole obligatoire pour chaque modification

Appliquer ce protocole à chaque tâche, même si elle ne touche qu'un seul fichier :

1. **Cadrage :** préciser l'objectif, le périmètre, les fichiers prévus, les hypothèses, les risques et les critères de réussite avant de modifier.
2. **Réflexion indépendante :** lancer des agents IA aux rôles distincts avant le code : un agent de conception/revue fonctionnelle, un agent d'implémentation ou de revue technique, et un agent sécurité. Leur donner des demandes précises et sans chevauchement. Si les agents ne sont pas disponibles, effectuer ces trois revues successivement dans la session et noter cette limite.
3. **Implémentation :** le coordinateur principal intègre les propositions, vérifie les conflits et reste responsable des changements. Un seul agent à la fois peut modifier un fichier; les agents de sécurité et de revue restent en lecture seule sauf demande explicite.
4. **Vérification :** exécuter les contrôles réellement adaptés aux fichiers modifiés (au minimum compilation/build pour le code applicatif, vérifications fonctionnelles et revue de sécurité). Ne pas marquer une tâche terminée si un contrôle pertinent manque ou échoue; documenter le blocage.
5. **Revue finale :** demander une revue indépendante des changements et examiner les différences, la sortie des contrôles et les régressions possibles.
6. **Traçabilité :** après chaque tâche, mettre à jour le journal et le backlog avec les rôles effectués, les fichiers touchés, les commandes, les résultats observés et les limites restantes.

Ne jamais lancer plusieurs agents sur la même modification simultanément. Les agents ne remplacent ni les vérifications exécutées ni les approbations humaines obligatoires.

## Architecture et simplicité

- Privilégier une architecture simple, maintenable, documentée et adaptée à un débutant.
- Comparer les options avant de choisir un framework ou un hébergeur. Ne pas supposer que Framer, WordPress, Next.js, Astro ou un autre outil est déjà choisi.
- Éviter de créer un SaaS complet, un CRM complexe, un système de fidélité propriétaire ou une plateforme 3D avant d'avoir validé la demande.
- Réutiliser des modèles pour les sites et les menus, mais isoler les données et contenus de chaque client.
- Ne pas mélanger le site marketing LocalBoost avec les données privées des clients.
- Toujours documenter les coûts récurrents et les dépendances à un fournisseur.

## Règles agents et sous-agents

- Utiliser des rôles spécialisés seulement si la capacité multi-agents est disponible dans la session Codex.
- Déléguer des tâches indépendantes, précises et limitées : recherche, design, revue de code, test, sécurité.
- Le coordinateur principal reste responsable de la cohérence, de l'intégration et du résultat final.
- Les agents de revue et de sécurité ne doivent pas modifier le code sauf demande explicite ; ils rapportent des constats avec fichiers, lignes et preuves.
- Ne pas demander à plusieurs agents de modifier simultanément le même fichier.
- Ne pas lancer plusieurs agents pour une tâche courte ou séquentielle. Cela augmente le coût et les conflits sans bénéfice assuré.
- Si multi-agent n'est pas disponible, exécuter les mêmes rôles successivement dans une seule session et signaler cette limite.

## Sécurité et approbations humaines obligatoires

Ne jamais, sans demande explicite et confirmation de l'utilisateur :

- acheter un domaine, un hébergement, un abonnement ou un crédit API ;
- saisir ou afficher des identifiants, clés API, mots de passe ou jetons ;
- modifier les DNS, publier en production ou supprimer une ressource en ligne ;
- créer un compte externe au nom du client ;
- envoyer des emails, SMS, messages WhatsApp ou campagnes marketing ;
- modifier la fiche Google réelle d'un client ;
- accéder à des données réelles de voyageurs/consommateurs ;
- déployer une automatisation qui contacte de vraies personnes ;
- accepter des conditions contractuelles au nom de l'utilisateur.

Les agents ne doivent jamais demander de coller des secrets dans Obsidian, un prompt, un ticket ou Git. Utiliser des variables d'environnement et des fichiers `.env` ignorés par Git. Fournir seulement `.env.example` sans valeur réelle.

## Sécurité technique minimale

- Ne jamais committer `.env`, secrets, exports CRM ou données personnelles.
- Valider les entrées utilisateur côté serveur si un backend existe.
- Protéger les formulaires contre spam, injections, abus et envois répétés.
- Utiliser HTTPS en production.
- Activer les mises à jour et sauvegardes nécessaires.
- Utiliser les permissions minimales pour API, comptes et accès Google.
- Ne pas stocker de données de carte bancaire. Utiliser un prestataire de paiement reconnu si un paiement en ligne est ajouté.
- Ne pas inclure de données client réelles dans des démos, captures ou tests.
- Pour n8n, protéger l'éditeur, les webhooks, les identifiants et les sauvegardes ; ne pas exposer l'instance publiquement sans contrôle d'accès.

## Règles métier

- Aucun résultat de référencement, classement Google, réservation, chiffre d'affaires ou avis positif ne peut être garanti.
- Ne jamais créer de faux avis, faux établissements, fausses photos ou témoignages.
- Les prix, ingrédients, allergènes et informations d'un menu doivent être fournis ou validés par le restaurateur.
- Les droits d'utilisation des photos, logos, polices, illustrations et modèles doivent être vérifiés.
- Toute collecte ou prospection de données personnelles doit être évaluée au regard du RGPD et des règles françaises applicables.
- L'IA peut aider à rédiger, mais les informations factuelles et les traductions doivent être vérifiées par un humain.

## Obsidian comme mémoire du projet

- Garder les notes Markdown lisibles et navigables avec des liens `[[Nom de note]]`.
- Utiliser le frontmatter YAML seulement pour les métadonnées utiles.
- Mettre à jour le backlog et le journal après chaque phase.
- Toute décision durable doit être ajoutée dans `04-Architecture/Decisions.md` avec date, contexte et conséquences.
- Ne pas mettre de mots de passe, données personnelles ou dossiers clients confidentiels dans le coffre.
- Ne pas réécrire ou supprimer les notes existantes sans préserver les informations utiles.

## Définition d'une tâche terminée

Une tâche n'est terminée que si :

1. le livrable demandé existe ;
2. les critères d'acceptation sont vérifiés ;
3. les tests pertinents ont été exécutés ;
4. les résultats et limites sont documentés ;
5. le backlog est actualisé ;
6. aucun déploiement ou effet externe non autorisé n'a eu lieu.
