# Campus Numérique 1.4.0 — configuration avant le redéploiement

**Le déploiement est volontairement en pause.** Ce guide sert à vérifier les paramètres avant d’envoyer la version au dépôt GitHub puis à Render.

## Variables Render

Conserver les chemins temporaires de l’offre gratuite :

- `VAGABOND_DATA_DIR=/tmp/vagabond_city/data`
- `VAGABOND_DB=/tmp/vagabond_city/data/vagabond_city.sqlite3`
- `VAGABOND_UPLOADS_DIR=/tmp/vagabond_city/uploads`
- `VAGABOND_PRIVATE_ACCESS=0`
- `VAGABOND_HTTPS=1`
- `VAGABOND_OWNER_REGISTRATION_PIN` : code privé pour créer l’unique compte propriétaire, stocké uniquement dans Render Environment.
- `VAGABOND_SECRET_KEY` : conserver la valeur actuelle ; ne jamais la publier.
- `VAPID_PRIVATE_KEY` et `VAPID_PUBLIC_KEY` : garder les clés actuelles si Web Push est activé, sans publier la clé privée.

Ne mets jamais de PIN ni de clé secrète dans GitHub, les guides ou les captures d’écran publiques.

## Première création du propriétaire

Si aucun propriétaire n’existe, ouvre Inscription, coche l’option de création du compte propriétaire, saisis le code privé configuré dans Render et termine la création. Une fois le propriétaire créé, cette option doit disparaître. Garde le code confidentiel et renouvelle-le après la mise en place si nécessaire.

## Mode gratuit et mode commercial

Le paramètre `commercial_mode` reste à `0` par défaut. Le propriétaire active le mode commercial depuis **Gestion commerciale** seulement après avoir contrôlé les paramètres. Valeurs par défaut prévues : 1 jeton = 100 FCFA, numéro Orange Money `54513398`, frais d’échange élève 0 %, frais tuteur 5 %, publication permanente tarifée en jetons. Tous ces paramètres modifiables sont accessibles au propriétaire.

Les paiements Orange Money sont contrôlés manuellement dans cette version : le reçu photo est une pièce justificative, pas une preuve bancaire automatisée. Ne crédite les jetons qu’après vérification effective de la réception sur le compte Orange Money. Une validation automatique nécessite l’accès à une API marchande officielle et sa configuration confidentielle.

## Médias et cours

- Les images et vidéos dans les chats et salons de séance sont visibles aux participants sans attente de certification, puis restent disponibles à l’examen du propriétaire.
- Le propriétaire peut certifier un média en enregistrant un motif/label précis, ou le refuser avec un motif. Une certification visible signifie « contrôlé par le propriétaire », sans garantir à elle seule la qualité pédagogique absolue.
- Un cours permanent doit avoir une vidéo de présentation et des informations de prix pour soumission ; l’élève voit l’aperçu du contenu et le prix avant de payer. La publication payante exige la certification prévue par le circuit de modération.
- Chaque séance tutorée possède un journal pédagogique, un fil d’échange et un export CSV accessibles aux participants et au propriétaire selon les permissions prévues.

## Documents tuteurs, réclamations et jugement

Les documents de diplôme et de CNIB sont privés et réservés au propriétaire. Traite-les comme des documents d’identité sensibles : limite les téléchargements, évite de les partager et n’utilise pas ces pièces à d’autres fins que la vérification du dossier. Le propriétaire traite les réclamations et les dossiers de jugement ; cinq signalements issus d’au moins trois personnes peuvent déclencher une convocation, mais pas une sanction automatique.

## Limite de l’offre gratuite

`/tmp` est éphémère : la base SQLite, les comptes, les messages et les fichiers peuvent être perdus au redémarrage ou au redéploiement Render. **Avant de confier les transactions et pièces d’identité à de vrais utilisateurs, mets en place une base de données et un stockage de fichiers durables, ainsi que des sauvegardes privées.**

## Vérification et tests

Le contrôle de compilation Python, l’analyse des gabarits Jinja, le contrôle des noms de routes, le service worker et l’exécution du schéma SQL sont décrits dans le rapport de version. Les tests d’intégration Flask doivent encore être lancés dans un environnement avec les dépendances installées avant la production.
