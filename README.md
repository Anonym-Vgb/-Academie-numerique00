# Campus Numérique — version 1.5.1

Campus Numérique est une plateforme académique Flask destinée aux élèves, aux tuteurs et au propriétaire du campus. Cette livraison prépare les fonctionnalités commerciales tout en laissant le **mode commercial désactivé par défaut**.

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
