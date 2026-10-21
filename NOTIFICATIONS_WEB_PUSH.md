# Notifications hors application — Vagabond City 1.0.1

Les notifications internes continuent de fonctionner sans aucune configuration supplémentaire. Les notifications reçues quand le site n’est pas ouvert utilisent le standard Web Push et nécessitent HTTPS, un navigateur compatible, l’autorisation de l’utilisateur et des clés VAPID configurées par le propriétaire.

## 1. Générer les clés VAPID (sur un ordinateur de confiance)

Dans le dossier du projet, ouvre un terminal et exécute :

```bash
python -m pip install -r requirements.txt
python generate_vapid_keys.py
```

Le script affiche deux lignes de configuration. Il ne crée aucun fichier de clé dans le dépôt ; garde la ligne `VAGABOND_VAPID_PRIVATE_KEY_B64` secrète.

## 2. Configurer Render

Dans **Render → service Vagabond City → Environment**, crée ou renseigne ces variables avec les valeurs imprimées par le script :

- `VAGABOND_VAPID_PUBLIC_KEY` : valeur publique imprimée.
- `VAGABOND_VAPID_PRIVATE_KEY_B64` : valeur privée encodée en base64 imprimée (confidentielle).
- `VAGABOND_VAPID_EMAIL` : une vraie adresse de contact que tu contrôles, sous la forme `mailto:ton-adresse@exemple.com`.
- `VAGABOND_OWNER_REGISTRATION_PIN` : une clé longue et unique pour le poste propriétaire. N’utilise pas `0209`.

Enregistre puis redéploie. Ne mets jamais la clé privée dans le JavaScript, dans un template ni dans GitHub.

## 3. Activer sur chaque appareil

Connecte-toi au site avec HTTPS, ouvre **Notifications**, sélectionne **Activer les notifications hors application**, puis accepte la demande du navigateur. Chaque utilisateur choisit lui-même s’il souhaite ces notifications. Pour les désactiver, utiliser le bouton de désactivation depuis le même appareil.

## Limite importante — Render gratuit

Le plan gratuit utilise un système de fichiers éphémère : les fichiers locaux, la base SQLite, les fichiers téléversés et les abonnements Web Push locaux peuvent être perdus au redémarrage, à la mise en veille ou au redéploiement. Les notifications hors application ne résolvent pas ce problème de stockage. Pour un vrai lancement public avec des données persistantes, connecte une base de données externe durable et un stockage fichiers persistant avant de traiter ce déploiement comme une production définitive.
