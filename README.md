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


# git installtion de projet 
1. clon ele depo 
   git clone ....
2. acceredr au dossier ......

2. BC3.1 : Installation et Configuration
Auteur : Patrick Jovani KAMGAING DOMEGNE
2.1. Environnement et Architecture Technique
L'infrastructure de CYNA est basée sur une architecture Full Stack TypeScript, garantissant une cohérence de typage du Frontend et Backend. L'application est séparée en deux dépôts Git distincts et entièrement conteneurisée pour assurer un déploiement rapide et identique sur n'importe quel environnement (développement, test, production).
2.2. Stack Technologique intégrée
Frontend : React.js avec Tailwind CSS.
Backend : Next.js (API Routes) écrit en TypeScript.
Base de données : MongoDB (NoSQL) géré via Docker.
Services tiers : Stripe (Paiements) et Mailtrap (Tests d'emails).
Versionnage & DevOps : Git (deux dépôts séparés) et Docker pour l'orchestration.
2.3. Prérequis Système
Docker et Docker Compose (version 2.0+)
Git
Un compte Stripe (clés de test) et un compte Mailtrap (identifiants SMTP).
2.4. Procédure de déploiement
Étape 1 : Récupération du projet (Deux dépôts)
Bash (Terminal)
# Récupération du Frontend
git clone  https://github.com/Nagoloum/Frontend_cyna.git 

# Récupération du Backend
git clone https://github.com/NYAMSI10/cyna_backend.git 

Étape 2 : Configuration des Variables d'Environnement
La sécurité de CYNA repose sur la séparation des secrets et du code. Créez un fichier .env.local à la racine du backend :
Extrait de code
# Database
MONGODB_URI= mongodb://localhost:27017/cynabackend

# Stripe (Clés de test)
STRIPE_SECRET_KEY= votre_cle_secrete_stripe_ici


# Mailtrap (SMTP)
MAILTRAP_USER= XXXXXXXXXXXXXX
MAILTRAP_PASS= XXXXXXXXXXXXXX

# App
NEXT_PUBLIC_BASE_URL=http://localhost:3000/API/docs 

Étape 3 : Lancement de l'infrastructure Docker
Cette commande construit les images (Next.js, MongoDB) et lance les services en arrière-plan.
Bash (Terminal)
docker-compose up -d --build

2.5. Vérification et Accès aux services
Service
Accès
Description
Application CYNA
http://localhost:3000/API/docs 
Interface client et API Next.js
Base de données
localhost:27017 
Instance MongoDB isolée
Console Stripe
dashboard.stripe.com 
Suivi des transactions de test
Boîte Mailtrap
mailtrap.io/inboxes 
Vérification des emails envoyés par CYNA

2.6. Maintenance et Logs
Pour surveiller le bon fonctionnement du backend TypeScript et de la base de données :
Visualiser les logs en direct : docker-compose logs -f
Accéder au shell du container Backend : docker exec -it cyna_backend sh
Arrêter proprement l'infrastructure : docker-compose down
