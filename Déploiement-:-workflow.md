# Workflow de Déploiement - OpenYourMath V2

Ce document décrit le processus complet pour déployer une nouvelle version de l'application OpenYourMath V2.

La philosophie de ce déploiement est de construire une **image Docker immuable** sur une machine de développement, puis de déployer cette image unique en production. Ce processus est fiable, reproductible et rapide.

**Technologies utilisées :**
- **Docker & Docker Compose** : Pour la conteneurisation et l'orchestration.
- **GitHub Container Registry (GHCR)** : Pour héberger nos images Docker privées/publiques.
- **Caddy Server** : Comme reverse proxy pour la gestion automatisée du HTTPS via Let's Encrypt.

---

## 1. Prérequis (À vérifier une seule fois)

### Sur votre machine locale :
- [ ] **Node.js** et **pnpm** installés.
- [ ] **Docker Desktop** installé et en cours d'exécution.
- [ ] **Git** installé et configuré.
- [ ] Un **Personal Access Token (PAT)** GitHub avec les permissions `read:packages` et `write:packages`.

### Sur votre VPS :
- [ ] Un système d'exploitation Linux (ex: Ubuntu 22.04).
- [ ] **Docker** et **Docker Compose** installés.
- [ ] **Git** installé.

### Services externes :
- [ ] Le nom de domaine (`openyourmath.org`) pointe vers l'adresse IP de votre VPS via un enregistrement DNS de type `A`.

---

## 2. Configuration Initiale (À faire une seule fois)

### Sur votre machine locale :
1.  **Se connecter au registre de conteneurs de GitHub :**
    Ouvrez un terminal et lancez cette commande. Utilisez votre nom d'utilisateur GitHub et votre **Personal Access Token** comme mot de passe.
    ```bash
    docker login ghcr.io -u automathproject
    ```

### Sur votre VPS :
1.  **Cloner le dépôt du projet :**
    ```bash
    git clone https://github.com/automathproject/openyourmath.git openyourmath-v2
    cd openyourmath-v2
    ```

2.  **Créer le `Caddyfile` :**
    Créez le fichier de configuration pour Caddy.
    ```bash
    nano Caddyfile
    ```
    Collez le contenu suivant à l'intérieur :
    ```caddy
    openyourmath.org, www.openyourmath.org {
        reverse_proxy app:3000
    }
    ```

3.  **Vérifier le `docker-compose.yml` :**
    Assurez-vous que le fichier `docker-compose.yml` cloné depuis votre dépôt contient bien la configuration pour `caddy` et `app`. Il ne devrait pas être nécessaire de le modifier à cette étape.

---

## 3. Workflow de Mise à Jour (À faire à chaque déploiement)

Ce processus est à suivre à chaque fois que vous souhaitez déployer une nouvelle version du site.

### Phase A : Sur votre Machine Locale (Préparation)

1.  **Récupérer les dernières modifications du code** (si vous travaillez en équipe) :
    ```bash
    git pull
    ```

2.  **(Optionnel) Mettre à jour les dépendances :**
    ```bash
    pnpm install
    ```

3.  **Lancer le pré-build complet du contenu :**
    Cette commande unique exécute les tâches lentes : parsing du LaTeX, compilation des TikZ en SVG, et construction de la base de données.
    ```bash
    pnpm build:content
    ```
    Cette étape peuple les dossiers `/cache`, `/static/artifacts` et `/data`.

4.  **Construire et Pousser l'image Docker :**
    Choisissez un nouveau numéro de version sémantique (ex: `2.0.1`, `2.1.0`).

    ```bash
    # Définir la nouvelle version
    VERSION=2.0.0

    # Construire l'image avec le tag de la nouvelle version
    docker build -t ghcr.io/automathproject/openyourmath:$VERSION .

    # Pousser l'image vers le registre de GitHub
    docker push ghcr.io/automathproject/openyourmath:$VERSION
    ```
    Le build doit être très rapide car il ne fait qu'assembler les fichiers déjà générés.

### Phase B : Sur votre VPS (Déploiement)

1.  **Se connecter au VPS :**
    ```bash
    ssh votre_user@votre_ip
    ```

2.  **Aller dans le dossier du projet :**
    ```bash
    cd /home/automathproject/openyourmath-v2
    ```

3.  **Mettre à jour la configuration pour utiliser la nouvelle image :**
    Éditez le fichier `docker-compose.yml` pour changer le tag de l'image.
    ```bash
    nano docker-compose.yml
    ```
    Modifiez la ligne `image:` pour le service `app` :
    ```yaml
    # ...
    app:
      image: ghcr.io/automathproject/openyourmath:2.0.0 # <-- Mettre à jour la version ici
    # ...
    ```

4.  **Déployer la nouvelle version :**
    Ces deux commandes suffisent.
    ```bash
    # Télécharge la nouvelle image depuis le registre
    docker-compose pull

    # Recrée le conteneur 'app' avec la nouvelle image, sans temps d'arrêt notable
    docker-compose up -d
    ```

**Votre site est mis à jour !**

---

## 4. Commandes Utiles pour le Dépannage

- **Voir les logs de l'application en temps réel :**
  ```bash
  docker-compose logs -f app