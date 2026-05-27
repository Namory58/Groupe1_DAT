# Groupe1_DAT
Rédaction du DAT pour la validation du bloc 3. 

# Introduction
Cyna commercialise des solutions de cybersécurité SaaS (SOC, EDR, XDR) pour protéger les infrastructures informatiques des professionnels et particuliers.
Pour automatiser sa croissance et la gestion de ses services, l’entreprise déploie un écosystème numérique articulé autour de trois piliers :

   Plateforme E-commerce : Souscription et gestion des abonnements.
   Application Mobile Hybride : Suivi des alertes en temps réel et mobilité.
   Back-office d’Administration : Pilotage commercial et gestion du catalogue.

Architecture Globale des Données
   
   Pour structurer cet écosystème, nous avons conçu un modèle de données permettant de lier les utilisateurs à leurs abonnements et aux services de sécurité souscrits.

   [ Modèle Conceptuel des Données (MCD) de la plateforme Cyna ]

Choix Technologiques 
   Pour la partie Front-end, le projet s’appuie sur React.js et Tailwind CSS. React.js permet de développer des composants réutilisables garantissant une interface cohérente, performante et facilement maintenable. En complément, Tailwind CSS facilite la création d’une interface moderne, responsive et adaptée aux différents supports.
   Concernant le Back-end, nous utilisons Nest.js associé à TypeScript. Cette architecture modulaire améliore l’organisation, la maintenabilité et l’évolutivité de l’application. De plus, TypeScript renforce la fiabilité du développement en réduisant les erreurs, tandis que Swagger permet de générer automatiquement la documentation des API.
   Pour la gestion des données, le choix s’est porté sur MongoDB avec Mongoose. MongoDB apporte une grande flexibilité pour le stockage des données, tandis que Mongoose assure leur validation et leur cohérence avant l’enregistrement.
   Le déploiement de l’application repose sur Docker ainsi qu’une chaîne CI/CD basée sur GitHub et Vercel, permettant d’automatiser les tests, les intégrations et les mises à jour de la plateforme.

Déploiement et Flux de Communication
   Cinématique d'un flux de données (Exemple d'authentification) Le schéma ci-dessous détaille le cycle de vie d'une requête, de la capture des données en FormData sur le 
   Frontend jusqu'à la persistance et la génération d'un token sécurisé par le Backend.

   [ Schéma des échanges entre le Frontend et le Backend ]

Enfin, les échanges entre les interfaces clientes et le serveur utilisent principalement le format FormData, afin de gérer efficacement l’envoi de données mixtes (textes et fichiers). Lorsqu’un utilisateur soumet un formulaire, les données sont capturées par React.js puis transmises via une requête HTTP POST vers l’API Nest.js. Le Back-end traite ensuite les informations reçues, effectue les validations nécessaires et enregistre les données dans MongoDB après validation par Mongoose.


# 🛠️ Installation et Configuration

Cette section décrit les étapes nécessaires pour installer, configurer et lancer localement l'écosystème complet de la plateforme **CYNA** (Frontend et Backend).

---

## 🏗️ Architecture & Prérequis Techniques

L'infrastructure de CYNA repose sur une architecture **Full Stack TypeScript**, garantissant une cohérence de typage et une maintenabilité optimale de bout en bout.

### 🧰 Stack Technologique Intégrée

* **Frontend** : [React.js](https://react.dev/) (Single Page Application) orchestré avec [Vite](https://vite.dev/) et stylisé avec [Tailwind CSS](https://tailwindcss.com/).
* **Backend** : [Nest.js](https://nestjs.com/) (Framework Node.js progressif) écrit en TypeScript avec validation de données robuste via `class-validator` et documentation d'API auto-générée par [Swagger](https://swagger.io/).
* **Base de Données** : [MongoDB](https://www.mongodb.com/) (NoSQL) modélisé et géré via l'ORM [Mongoose](https://mongoosejs.com/).
* **Services Tiers** : [Stripe](https://stripe.com/) pour la passerelle de paiement sécurisée et [Mailtrap](https://mailtrap.io/) pour l'interception et le test d'emails SMTP en développement.
* **DevOps** : [Docker](https://www.docker.com/) et [Docker Compose](https://docs.docker.com/compose/) pour l'isolation et la conteneurisation de la base de données.

### 📋 Prérequis Système

Avant de commencer, assurez-vous d'avoir installé les outils suivants sur votre poste :

* **Node.js** (version 18.x ou supérieure recommandée)
* **npm** (inclus avec Node) ou **yarn**
* **Docker Desktop** avec **Docker Compose** actif
* **Git** pour le clonage des dépôts

---

## 🚀 Procédure de Déploiement Pas à Pas

### 📥 Étape 1 : Récupération des Dépôts

CYNA est divisé en deux dépôts Git distincts pour séparer proprement le client et le serveur. Clonez les dépôts dans votre espace de travail :

```bash
# 1. Cloner le dépôt Frontend
git clone https://github.com/Nagoloum/Frontend_cyna.git

# 2. Cloner le dépôt Backend
git clone https://github.com/NYAMSI10/cyna_backend.git
```

---

### 🔑 Étape 2 : Configuration des Variables d'Environnement

La sécurité de CYNA repose sur une séparation stricte des secrets et du code. Chaque module requiert son propre fichier de configuration.

#### ⚙️ Configuration du Backend (`cyna_backend/.env`)
Créez un fichier `.env` à la racine du répertoire `cyna_backend` :

```env
# URL de connexion à la base de données MongoDB conteneurisée
DATABASE_URL=mongodb://localhost:27018/cynabackend

# Clé secrète de signature et expiration pour les jetons JWT
ACCESS_TOKEN_SECRET_KEY=votre_cle_secrete_jwt_ultra_robuste_ici
ACCESS_TOKEN_EXPIRE_TIME=30d

# Stripe (Clés secrètes de test)
STRIPE_SECRET_KEY=sk_test_...

# Configuration Mailtrap (SMTP pour les tests d'emails)
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USER=votre_identifiant_mailtrap
MAIL_PASSWORD=votre_mot_de_passe_mailtrap
```

> [!IMPORTANT]
> Notez que la base de données MongoDB configurée dans le fichier `docker-compose.yml` expose le port externe **27018** (qui mappe le port interne **27017** du conteneur). Veillez à utiliser `mongodb://localhost:27018/cynabackend` dans votre variable `DATABASE_URL` pour les accès hors conteneur.

---

### 🐳 Étape 3 : Démarrage du Conteneur MongoDB via Docker

Pour exécuter la base de données isolée en arrière-plan, rendez-vous dans le répertoire du backend et lancez Docker Compose :

```bash
cd cyna_backend
docker compose up -d
```

> [!TIP]
> Vous pouvez vérifier le bon fonctionnement du service de base de données à tout moment en exécutant la commande `docker compose ps`.

---

### ⚙️ Étape 4 : Lancement du Serveur Backend (Nest.js)

Une fois la base de données en cours d'exécution, installez les dépendances et démarrez l'API en mode développement :

```bash
# Se positionner dans le dossier backend (si ce n'est pas déjà fait)
cd cyna_backend

# Installer les dépendances
npm install

# Démarrer le serveur avec rechargement à chaud (Hot-Reload)
npm run start:dev
```

L'API s'initialise par défaut sur le port **3000**, et Swagger génère la documentation interactive.

---

### 💻 Étape 5 : Lancement du Client Frontend (React + Vite)

Ouvrez un nouveau terminal, placez-vous dans le dossier frontend, puis démarrez l'interface utilisateur :

```bash
cd Frontend_cyna

# Installer les dépendances
npm install

# Lancer le serveur de développement Vite
npm run dev
```

L'interface utilisateur de CYNA est maintenant accessible (par défaut à l'adresse `http://localhost:5173`).

---

## 🗺️ Cartographie des Services & Accès Locaux

| Service | Point d'accès | Description |
| :--- | :--- | :--- |
| **Interface Frontend** | `http://localhost:5173` | Interface utilisateur SPA React moderne |
| **Documentation API (Swagger)** | `http://localhost:3000/api/docs` | Point d'entrée de l'API et bac à sable de test des requêtes |
| **Base de Données MongoDB** | `localhost:27018` | Instance NoSQL isolée via Docker |
| **Console Stripe** | [dashboard.stripe.com](https://dashboard.stripe.com) | Suivi et validation des paiements et transactions de test |
| **Boîte de Réception Mailtrap** | [mailtrap.io/inboxes](https://mailtrap.io/inboxes) | Capture des e-mails transactionnels (confirmation de souscription, etc.) |

---

## 🛠️ Maintenance & Commandes Utiles

Pour surveiller, administrer et maintenir l'environnement de développement :

* **Visualiser les logs en temps réel (Docker)** :
  ```bash
  docker compose logs -f
  ```
* **Arrêter proprement la base de données** :
  ```bash
  docker compose down
  ```
* **Arrêter et purger les données persistantes (Remise à zéro complète)** :
  ```bash
  docker compose down -v
  ```
* **Exécuter les suites de tests unitaires** :
  ```bash
  npm run test
  ```
