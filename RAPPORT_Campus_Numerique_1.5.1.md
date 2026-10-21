# Rapport — Campus Numérique 1.5.1 « Sécurité et fluidité »

Date : 21 octobre 2026

## Périmètre

Cette version est préparée à partir de l’archive fournie par l’utilisateur. Elle conserve le stockage SQLite existant : aucune migration PostgreSQL n’a été ajoutée et aucune modification n’a été appliquée au service Render en ligne.

## Modifications principales

### Connexion et sessions
- Conservation du mécanisme serveur qui ne garde qu’une seule session active par identifiant : une nouvelle connexion invalide l’ancienne au prochain accès protégé.
- Ajout d’un marqueur propre à l’onglet et contrôle serveur des requêtes protégées ; les liens et formulaires ordinaires de l’onglet courant conservent ce marqueur, tandis qu’un nouvel onglet doit se reconnecter.
- Ajout d’une détection de doublon par `BroadcastChannel` lorsque le navigateur permet la communication entre onglets, afin de détecter un marqueur `sessionStorage` cloné lors d’une duplication.
- Les pages authentifiées ne sont pas mises en cache. Les en-têtes de sécurité existants sont complétés.

**Limite à connaître :** les navigateurs contrôlent la duplication d’onglets et la copie de leur état local. Aucun site web ne peut garantir une isolation parfaite de chaque onglet face à toutes les fonctions de duplication du navigateur. La limitation serveur à une session active par compte reste le contrôle principal ; la liaison par onglet est une défense supplémentaire.

### Demandes et priorités
- Les demandes d’accès aux cours en attente font maintenant partie de la file prioritaire du propriétaire, avec compteur et accès direct à leur traitement.
- Le compteur apparaît aussi dans la surveillance administrateur.
- Le tableau de bord de gestion actualise les compteurs environ toutes les cinq secondes, suspend l’interrogation lorsque l’onglet est en arrière-plan et rafraîchit au retour. Il s’agit d’une actualisation périodique, pas d’un flux WebSocket.

### Notifications du bot
- Ajout de notifications « Bot Campus » pour l’enregistrement, la réception et le traitement des demandes d’accès aux cours.
- La demande prévient l’étudiant et le propriétaire ; la décision du propriétaire est ensuite notifiée à l’étudiant.
- La console affiche une alerte lorsqu’une file prioritaire augmente.

### Interface et utilisation
- Mise en évidence de l’action « Demander l’accès aux cours » dans la navigation et accès direct depuis la console du propriétaire.
- Réduction de messages techniques qui ne sont pas nécessaires aux utilisateurs.
- Amélioration des messages de surveillance et du retour visuel en cas de nouvelle action prioritaire.

## Contrôles réalisés

- `python -m py_compile app.py tests/test_app.py` : réussi.
- `python -m compileall -q .` : réussi.
- Analyse Jinja des 83 gabarits, avec enregistrement du filtre applicatif `fromjson` pour le contrôle statique : aucune erreur.
- Contrôle syntaxique avec Node.js des scripts intégrés aux gabarits : aucune erreur dans les gabarits concernés.
- Vérification statique des références `url_for` de `app.py` : aucune référence de route applicative inconnue.
- Vérification de l’archive de livraison : à confirmer au moment du packaging.

## Contrôle non exécuté

Les tests d’intégration Flask n’ont pas pu tourner dans l’environnement de préparation : le module Flask n’y est pas installé et il n’a pas été possible d’y obtenir la dépendance. Les contrôles statiques ne remplacent pas ces tests, ni une vérification dans un vrai navigateur. Avant mise en production, lancer dans un environnement disposant des dépendances :

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests
```

Puis vérifier manuellement : connexion, ouverture d’un deuxième onglet, deuxième connexion avec le même compte, soumission d’une demande d’accès, apparition en priorité, décision du propriétaire et notification de l’étudiant.

## Mise en service

Cette archive est une version préparée, pas un déploiement. Le site Render et le dépôt GitHub n’ont pas été modifiés par ce travail. Conserver une copie du dépôt courant avant de remplacer les fichiers, puis publier l’archive seulement après les vérifications ci-dessus. Ne jamais publier de variables secrètes, de base SQLite réelle, de clés privées ou de fichier `.env`.
