# Groupe1_DAT
Rédaction du DAT pour la validation du bloc 3. 
# Introduction
Cyna est une entreprise spécialisée dans la commercialisation de solutions de sécurité SaaS (SOC, EDR et XDR). Elle accompagne les professionnels du secteur informatique en leur fournissant des outils avancés de détection et de réponse aux menaces.
Afin d’accompagner sa croissance, Cyna met en place un écosystème numérique complet visant à automatiser la commercialisation et la gestion de ses services. Cette solution repose sur trois modules principaux :
Une plateforme e-commerce dédiée à la souscription et à la gestion des abonnements ;
Une application mobile hybride permettant le suivi des alertes et des services en mobilité ;
Un back-office d’administration destiné au pilotage commercial et à la gestion du catalogue.
Pour la partie Front-end, le projet s’appuie sur React.js et Tailwind CSS. React.js permet de développer des composants réutilisables garantissant une interface cohérente, performante et facilement maintenable. En complément, Tailwind CSS facilite la création d’une interface moderne, responsive et adaptée aux différents supports.
Concernant le Back-end, nous utilisons Nest.js associé à TypeScript. Cette architecture modulaire améliore l’organisation, la maintenabilité et l’évolutivité de l’application. De plus, TypeScript renforce la fiabilité du développement en réduisant les erreurs, tandis que Swagger permet de générer automatiquement la documentation des API.
Pour la gestion des données, le choix s’est porté sur MongoDB avec Mongoose. MongoDB apporte une grande flexibilité pour le stockage des données, tandis que Mongoose assure leur validation et leur cohérence avant l’enregistrement.
Le déploiement de l’application repose sur Docker ainsi qu’une chaîne CI/CD basée sur GitHub et Vercel, permettant d’automatiser les tests, les intégrations et les mises à jour de la plateforme.
Enfin, les échanges entre les interfaces clientes et le serveur utilisent principalement le format FormData, afin de gérer efficacement l’envoi de données mixtes (textes et fichiers). Lorsqu’un utilisateur soumet un formulaire, les données sont capturées par React.js puis transmises via une requête HTTP POST vers l’API Nest.js. Le Back-end traite ensuite les informations reçues, effectue les validations nécessaires et enregistre les données dans MongoDB après validation par Mongoose.

# git installtion de projet 
1. clon ele depo 
   git clone ....
2. acceredr au dossier ......
