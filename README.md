# Bot Discord avec Système de Heartbeat pour Render

Ce projet est un bot Discord robuste avec un système de heartbeat intégré, optimisé pour fonctionner de manière stable sur des plateformes cloud comme Render.

## 🎯 Caractéristiques Principales

- **Bot Discord fonctionnel** avec commandes de base (!ping, !help, !serverinfo, !userinfo)
- **Système de heartbeat automatique** pour maintenir l'activité sur les plateformes cloud
- **Serveur web Flask** avec interface de monitoring en temps réel
- **Endpoints de santé** pour la surveillance automatique par Render
- **Reconnexion automatique** avec logique de backoff exponentiel
- **Serveur WSGI de production** (Waitress) pour de meilleures performances
- **Gestion robuste des erreurs** avec distinction entre erreurs fatales et temporaires

## 🏗️ Architecture

### Structure du Projet
```
├── main.py           # Application principale (orchestrateur)
├── bot.py            # Logic du bot Discord
├── requirements.txt  # Dépendances Python
├── .env.example      # Template des variables d'environnement
└── README.md         # Documentation
```

### Composants Principaux

1. **Bot Discord** (`bot.py`)
   - Gestion des commandes et événements Discord
   - Factory pattern pour créer des instances fraîches du bot

2. **Orchestrateur** (`main.py`)
   - Thread Discord pour le bot
   - Serveur web Flask pour le monitoring
   - Gestion des signaux et arrêt propre

3. **Monitoring Web**
   - Page de statut web responsive
   - Endpoints d'API pour la santé (`/health`, `/ready`, `/api/status`)
   - Auto-refresh toutes les 30 secondes

## 🚀 Configuration et Déploiement

### Variables d'Environnement Requises

```bash
DISCORD_TOKEN=your_discord_bot_token_here
PORT=5000  # Optionnel, défaut: 5000
```

### Installation Locale

1. Installer les dépendances :
```bash
pip install -r requirements.txt
```

2. Configurer le token Discord :
```bash
cp .env.example .env
# Éditer .env avec votre token Discord
```

3. Lancer l'application :
```bash
python main.py
```

### Déploiement sur Render

1. **Connecter le repository** à Render
2. **Configurer les variables d'environnement** :
   - `DISCORD_TOKEN` : Votre token de bot Discord
3. **Configurer le Health Check** :
   - Path: `/health`
   - Interval: 60 secondes
   - Timeout: 30 secondes
   - Grace Period: 120 secondes

## 📊 Endpoints de Monitoring

| Endpoint | Description | Utilisation |
|----------|-------------|-------------|
| `/` | Interface web de statut | Monitoring visuel |
| `/health` | Health check pour Render | Surveillance automatique |
| `/ready` | Readiness check | Vérification de préparation |
| `/api/status` | API JSON du statut | Intégrations externes |
| `/ping` | Ping simple | Test de connectivité |

## 🛠️ Fonctionnalités du Bot

### Commandes Disponibles

- `!ping` - Vérifier la latence du bot
- `!hello` - Message de salutation personnalisé
- `!help` - Afficher toutes les commandes
- `!serverinfo` - Informations sur le serveur
- `!userinfo [@utilisateur]` - Informations sur un utilisateur

### Événements Gérés

- **Connexion/Déconnexion** du bot
- **Arrivée/Départ** de membres
- **Gestion d'erreurs** des commandes
- **Statut personnalisé** du bot

## 🔧 Système de Heartbeat

Le système de heartbeat assure la continuité du service :

1. **Détection automatique** du statut du bot
2. **Période de grâce** de 2 minutes au démarrage
3. **Signalement d'état** via HTTP status codes
4. **Redémarrage automatique** par Render en cas de problème

### Logic de Santé

- **200 OK** : Bot en ligne ou dans la période de grâce
- **503 Service Unavailable** : Bot hors ligne > 2 minutes ou erreur fatale

## 🔄 Gestion des Erreurs

### Erreurs Fatales (Arrêt du bot)
- Token Discord manquant ou invalide
- Erreurs de configuration critiques

### Erreurs Temporaires (Reconnexion automatique)
- Problèmes de réseau
- Déconnexions Discord temporaires
- Erreurs de serveur Discord

## 📈 Surveillance

L'interface web affiche :
- **Statut en temps réel** du bot
- **Nombre de serveurs** connectés
- **Temps d'activité** depuis le premier démarrage
- **Nombre de reconnexions** effectuées
- **Dernière vérification** de statut

## 🛡️ Sécurité

- Variables d'environnement pour les secrets
- Pas de logging des tokens
- Gestion sécurisée des threads
- Headers de cache appropriés

## 🐛 Dépannage

### Bot ne se connecte pas
1. Vérifier le token Discord dans les variables d'environnement
2. S'assurer que le bot a les permissions requises
3. Vérifier les logs dans l'interface web

### Service redémarre fréquemment
1. Vérifier la période de grâce Render (recommandé: 120s)
2. Examiner les logs pour identifier les erreurs
3. Vérifier la stabilité de la connexion internet

## 📝 Contribution

Pour contribuer au projet :
1. Fork the repository
2. Créer une branche pour votre fonctionnalité
3. Tester thoroughly
4. Créer une pull request

## 📄 Licence

Ce projet est fourni à des fins éducatives et de démonstration.