# Déploiement final — Campus Numérique 1.6.1

Cette archive regroupe les changements des étapes 1 à 8. Déploie cette version comme un commit unique dans le dépôt GitHub relié à Render.

## Avant de déployer

1. Fais une sauvegarde/export de la base PostgreSQL actuelle et conserve le code source précédent pour pouvoir revenir en arrière.
2. Dans Render → service `campus-numerique` → **Environment**, conserve les variables déjà configurées. Ne publie jamais leurs valeurs.
3. Vérifie particulièrement `DATABASE_URL` (base PostgreSQL persistante), `VAGABOND_SECRET_KEY` et `VAGABOND_OWNER_REGISTRATION_PIN`. Le code propriétaire doit être long, privé et non trivial; ne le mets pas dans GitHub.
4. `render.yaml` définit `pip install -r requirements.txt` et la commande Gunicorn de démarrage. Ne remplace pas la commande par une commande locale.
5. Vérifie que la branche déployée contient bien `app.py`, `templates/`, `static/`, `requirements.txt` et `render.yaml`.

## Déploiement

- Décompresse l’archive et publie le contenu du dossier `Campus_Numerique_1.6.1` dans le dépôt GitHub relié au service Render, sans ajouter un niveau de dossier imbriqué par erreur.
- Commit/push les fichiers puis attends que Render termine le build et que le service passe à **Live**.
- Consulte les logs de démarrage; aucune erreur d’import, de migration ou de connexion à la base ne doit subsister.
- Ouvre `/health` sur le domaine du site. Vérifie `status: ok` et que `database` indique `postgresql` lorsque `DATABASE_URL` est configurée. Si le service indique SQLite alors que tu attends PostgreSQL, arrête les essais commerciaux et corrige la configuration avant de continuer.
- Connecte-toi avec le propriétaire existant. Si la base a été remplacée ou est neuve, crée le compte propriétaire avec le code configuré, puis vérifie immédiatement la connexion et les rôles.

## Tests de fumée après déploiement

1. Inscription/connexion et déconnexion pour propriétaire, administrateur, tuteur et étudiant de test.
2. Autorisations : un utilisateur ne doit pas accéder aux pages, médias ou messages privés d’un autre compte.
3. Examen d’un cours avec ses médias, rejet et remboursement de frais de soumission.
4. Aperçu des médias autorisés puis achat d’un cours payant avec contrôle du solde, du journal et de l’accès accordé. Ne teste qu’avec des comptes et montants fictifs.
5. Portefeuille, demandes/transferts de jetons, chat individuel/général, notifications, Radar Live, retour navigateur et thèmes clair/sombre.
6. Vérifie les journaux Render et `/health` après redémarrage.

## Limites à ne pas ignorer

- Les tests de contrat et contrôles statiques sont passés dans l’environnement de préparation, mais la suite complète d’intégration n’a pas pu être exécutée ici car Flask n’y est pas installé. Une validation sur Render et, idéalement, sur un environnement de test est nécessaire avant l’ouverture publique.
- Les chemins de fichiers sous `/tmp` sont éphémères. Les médias, pièces jointes et preuves peuvent disparaître lors d’un redémarrage même si les lignes correspondantes sont conservées dans PostgreSQL. Configure un stockage de fichiers durable avant d’utiliser la plateforme avec de vrais documents ou paiements.
- Ne lance pas la réinitialisation du campus en production sans sauvegarde vérifiée : l’opération est destructive.
- Le fichier `render.yaml` peut déclarer des variables à renseigner manuellement (`sync: false`). Vérifie les variables dans le tableau de bord Render; ne partage aucune valeur secrète.
