# Campus Numérique — version 1.5.4 (version de travail)

Campus Numérique est une plateforme académique Flask destinée aux élèves, aux tuteurs et au propriétaire du campus. Cette livraison prépare les fonctionnalités commerciales tout en laissant le **mode commercial désactivé par défaut**.


## Supervision professionnelle des appels (1.5.4 — version de travail)

- Le centre propriétaire `/owner/surveillance` affiche les appels audio/vidéo en cours et propose une mosaïque de trois fenêtres maximum. Le propriétaire doit sélectionner un motif et rejoindre explicitement le flux en mode réception seule.
- Le fait qu’un responsable rejoigne la supervision est annoncé aux participants, visible dans la liste des participants et journalisé. Aucun enregistrement audio/vidéo n’est créé. La console présente les événements de chat sous forme de métadonnées; elle n’affiche pas en continu le contenu des messages privés, qui reste accessible via les outils de modération appropriés.
- Les connexions de supervision utilisent la signalisation WebRTC existante. Certains réseaux mobiles / pare-feu peuvent nécessiter un serveur TURN, qui n’est pas inclus dans cette version.

## Rétention des chats et de leurs médias

La page propriétaire **Paramètres de Bot Campus** permet de configurer la durée de conservation :

- **Médias des chats : 15 minutes par défaut**, réglables de 1 minute à 30 jours. Le nettoyage concerne uniquement les pièces jointes des chats (général, privé, groupes, espaces de travail et messages de séance), quelle que soit leur décision de certification.
- **Messages textuels : 30 jours par défaut**, réglables de 1 à 3650 jours. Cette option est indépendante de la durée de rétention des médias.
- Un bouton propriétaire permet de lancer manuellement le nettoyage selon les paramètres enregistrés.

Les comptes, les données système, les données d’apprentissage, les vidéos et ressources des cours, les paiements, les résultats, les journaux d’activité, les documents de groupe et les fichiers pédagogiques ne sont pas ciblés par le nettoyage des chats. Lorsque les messages anciens sont supprimés, leurs pièces jointes associées sont également nettoyées pour éviter les fichiers orphelins.

Le contrôleur s’exécute périodiquement environ chaque minute lorsque le processus Render fonctionne. Si l’instance gratuite passe en veille, aucun code ne peut s’exécuter pendant cette période ; le nettoyage reprend après le réveil. Le délai est donc approximatif, pas garanti à la seconde près.

## Fonctions principales

- Inscription gratuite pour les rôles Élève et Tuteur, avec suivi de statut séparé de la session connectée.
- Accès aux cours de base après demande ; le propriétaire peut attribuer un nombre défini de cours parmi les cours de base publiés.
- Vérification confidentielle des dossiers tuteurs (dernier diplôme et CNIB) accessible au propriétaire uniquement.
- Guides de prise en main par rôle, notifications internes et notifications Web Push facultatives.
- Mode commercial activable par le propriétaire : portefeuille en jetons, recharges Orange Money à vérification manuelle, caisses de séances de tutorat, ventes de cours permanents, demandes de conversion en FCFA et réclamations.
- Suivi confidentiel des transactions et journal interne d’audit accessible uniquement au propriétaire.
- Salon privé pour chaque séance de tutorat payante, avec messages, pièces jointes photo/vidéo, appel vocal WebRTC pendant le créneau réservé, certification du propriétaire et export CSV du journal pédagogique et des échanges. Le tuteur perd ses droits de salon à l’échéance ; les ressources de l’élève restent accessibles pendant 72 heures.
- Cours permanents avec vidéo de présentation obligatoire, prévisualisation du contenu et du prix avant achat ; les contenus payants doivent être certifiés avant publication.
- Dépôt de réclamations, dossiers de jugement à partir de signalements multiples et examen réservé au propriétaire.
- Contrôle pédagogique avant paiement : mini-cours, présence d’une activité du tuteur dans le journal et le chat, évaluation publiée et devoir d’au moins 10 questions complètes ; un règlement est bloqué si un prérequis manque.
- Laboratoires numériques et expériences pédagogiques.

## Base de données

Sur Render, l’application utilise PostgreSQL automatiquement si `DATABASE_URL` est configurée. Cette version exploite la variable déjà présente dans le service ; aucune nouvelle variable n’est requise. En local, si `DATABASE_URL` est absente, l’application conserve SQLite. Les données de l’ancien fichier SQLite ne sont pas copiées automatiquement dans PostgreSQL. Sur Render, vérifie `/health` : le JSON doit indiquer `"database":"postgresql"` après le déploiement.

Les données relationnelles PostgreSQL persistent, mais les fichiers uploadés restent éphémères tant que `VAGABOND_DATA_DIR` et `VAGABOND_UPLOADS_DIR` pointent vers `/tmp`. Prévoir un stockage de fichiers durable avant d’utiliser des preuves de paiement, médias ou documents d’identité avec de vrais utilisateurs.

## Développement local

Installer les dépendances :

```bash
python -m venv .venv
# Windows : .venv\\Scripts\\activate
# Linux/macOS : source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Ne lance pas `python app.py` en production. Utilise un serveur WSGI (par exemple Gunicorn) et les instructions du fichier `CONFIGURATION_AVANT_REDEPLOIEMENT.md`.

## Mode commercial

Le paramètre `commercial_mode` est à `0` par défaut. Le propriétaire peut l’activer dans **Gestion commerciale**. Le taux par défaut est de 1 jeton = 100 FCFA ; les frais de conversion par défaut sont de 0 % pour les élèves et de 5 % pour les tuteurs. Ces valeurs sont modifiables.

Les recharges demandent l’un des deux parcours : préparer un transfert puis joindre le reçu, ou joindre immédiatement la preuve d’un transfert déjà effectué. Une capture d’écran n’est jamais traitée comme une confirmation bancaire : le propriétaire doit contrôler le crédit réel dans l’historique officiel Orange Money avant d’attribuer les jetons. L’intégration automatique de paiement n’est pas active dans cette livraison.

Lors d’une séance, les jetons de l’élève sont réservés en caisse. Après acceptation, chaque participant indique la fin, puis répond à la confirmation : deux réponses positives règlent le tuteur, deux réponses négatives remboursent l’élève, des réponses contradictoires ouvrent un litige traité par le propriétaire. Le système conserve les historiques et l’audit des règlements.

## Version et tests

Voir `CHANGELOG.md`, `COMMERCIAL_SYSTEME.md` et `CONFIGURATION_AVANT_REDEPLOIEMENT.md`. Les contrôles statiques Python, Jinja, références de routes, scripts du service worker et schéma SQL sont documentés dans le rapport. Les tests d’intégration Flask n’ont pas été exécutés dans l’environnement de préparation où Flask et l’accès réseau aux dépendances ne sont pas disponibles.


## Marché du tutorat et séances synchrones (1.5.2 — version de travail)

- L’élève peut contacter directement un tuteur depuis l’annuaire et publier une demande de suivi.
- Les tuteurs commerciaux vérifiés peuvent répondre avec une candidature tarifée ; l’élève compare et choisit la proposition qui lui convient.
- Le tarif, la durée, le mode (audio, vidéo, salon privé ou combinaison) et les disponibilités font partie de la proposition.
- Le montant est placé en séquestre lors de la sélection, la séance est créée, puis le tuteur doit accepter. Un refus par le tuteur ou une annulation admissible restitue les jetons et rouvre la demande.
- Les salons privés sont disponibles uniquement dans une séance payante qui les inclut. Les appels audio/vidéo WebRTC existants ne sont pas enregistrés ; la plateforme conserve les données opérationnelles de session et la durée de participation.
- Le marché est accessible lorsque le propriétaire active le mode commercial depuis la gestion commerciale. Les candidatures sont réservées aux tuteurs dont le profil et les documents commerciaux ont été approuvés.
