# Application TPBlanc

Application full-stack composée d'un frontend React et d'un backend Koa.js, orchestrée avec Docker Compose.

## 📋 Structure du projet

- **TPBlanc** : Application frontend React + TypeScript + Vite

  - Build avec Vite et servi via nginx
  - Port : 80

- **TPBlanc_back** : API backend Koa.js
  - Serveur Node.js avec Koa
  - Port : 3000

## 🚀 Prérequis

Avant de lancer l'application, assurez-vous d'avoir installé :

- [Docker](https://www.docker.com/get-started) (version 20.10 ou supérieure)
- [Docker Compose](https://docs.docker.com/compose/install/) (version 2.0 ou supérieure)

Vérifiez l'installation avec :

```bash
docker --version
docker compose version
```

## 🏃 Lancement de l'application

### Étape 1 : Lancer les services avec Docker Compose

Depuis la racine du projet, exécutez :

```bash
docker compose up --build
```

Cette commande va :

- Construire les images Docker pour le frontend et le backend
- Démarrer les deux conteneurs
- Exposer les services sur les ports configurés

### Étape 2 : Accéder à l'application

Une fois les conteneurs démarrés, vous pouvez accéder à :

- **Frontend** : http://localhost
- **Backend API** : http://localhost:3000

## 🔧 Commandes utiles

### Lancer en arrière-plan (détaché)

```bash
docker compose up -d --build
```

### Arrêter les services

```bash
docker compose down
```

### Voir les logs

```bash
docker compose logs -f
```

### Voir les logs d'un service spécifique

```bash
docker compose logs -f app      # Frontend
docker compose logs -f back     # Backend
```

### Reconstruire les images

```bash
docker compose build --no-cache
```

## 📡 Endpoints de l'API

Le backend expose les endpoints suivants :

- `GET /` - Message de bienvenue
- `GET /count` - Incrémente et retourne un compteur (données persistantes dans `data.json`)
- `GET /health` - Vérification de l'état du serveur
- `GET /hello` - Message de salutation

## 🐳 Architecture Docker

- **app** (frontend) :

  - Build multi-stage (Node.js pour le build, nginx pour servir)
  - Conteneur : `app_front`
  - Port : 80
  - Réseau : `customNetwork`

- **back** (backend) :

  - Image Node.js Alpine
  - Conteneur : `app_back`
  - Port : 3000
  - Volume : `data` monté sur `/app/data` (pour la persistance des données)
  - Réseau : `customNetwork`

- **Volumes** :

  - `data` : Volume Docker pour stocker les données persistantes (fichier `data.json`)

- **Réseaux** :
  - `customNetwork` : Réseau personnalisé pour la communication entre les services

## 🔍 Dépannage

### Les ports sont déjà utilisés

Si les ports 80 ou 3000 sont déjà utilisés, modifiez les ports dans le fichier `compose.yaml` :

```yaml
ports:
  - 8080:80 # Frontend sur le port 8080
  - 3001:3000 # Backend sur le port 3001
```

### Reconstruire après des modifications

Si vous avez modifié le code, reconstruisez les images :

```bash
docker compose down
docker compose up --build
```

### Vérifier l'état des conteneurs

```bash
docker compose ps
```

## 📝 Notes

- Le frontend est configuré pour communiquer avec le backend via la variable d'environnement `VITE_API_URL` (définie dans `compose.yaml`)
- Les deux services redémarrent automatiquement en cas d'erreur (`restart: always`)
- Le frontend est servi en mode production via nginx après le build
- **Persistance des données** : Le compteur de la route `/count` est sauvegardé dans le volume Docker `data` via le fichier `data.json`. Les données sont conservées même après la suppression du conteneur
- **Réseau personnalisé** : Les services communiquent via le réseau `customNetwork` pour une meilleure isolation et gestion réseau
