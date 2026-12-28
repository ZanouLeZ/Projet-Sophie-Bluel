# Sophie Bluel – Portfolio dynamique d'une architecte

> Projet 3 du parcours **Développeur Web** d'OpenClassrooms : *Créez une page web dynamique avec JavaScript*
> Bloc de compétences RNCP38145BC02 – Développer les fonctionnalités front-end et back-end d'une solution informatique

## But du projet

Finaliser le site d'une architecte d'intérieur, Sophie Bluel. La page doit devenir dynamique grâce à JavaScript : les travaux sont récupérés depuis une API, et l'architecte peut se connecter pour gérer elle-même sa galerie.

L'API (dossier `Backend`) est fournie avec le projet ; le travail porte sur le front-end.

## Compétences ciblées

- Récupérer les données utilisateurs dans le JavaScript via des formulaires
- Gérer les événements utilisateurs avec JavaScript
- Manipuler les éléments du DOM avec JavaScript

## Fonctionnalités

- Affichage de la galerie à partir des données de l'API
- Filtrage des travaux par catégorie
- Connexion et déconnexion de l'administratrice (jeton conservé dans le `localStorage`)
- Mode édition affiché après la connexion
- Modale de gestion : suppression d'un travail, ajout d'un travail avec aperçu de l'image
- Mise à jour de la galerie sans rechargement de la page

## Technologies

- **Front-end** : HTML, CSS, JavaScript (modules ES, Fetch API, FormData), sans framework
- **Back-end fourni** : Node.js, Express, Sequelize, SQLite, JWT, Multer, Swagger

## Structure

```
.
├── FrontEnd/
│   ├── index.html
│   ├── index.js                  # Affichage, événements et modales
│   ├── services/
│   │   ├── api.service.js        # Travaux et catégories
│   │   └── auth.service.js       # Connexion et jeton
│   └── assets/                   # Styles et images
└── Backend/                      # API fournie
```

## Routes de l'API utilisées

| Méthode | Route | Accès | Rôle |
| --- | --- | --- | --- |
| GET | `/api/works` | public | Liste des travaux |
| POST | `/api/works` | connecté | Ajout d'un travail |
| DELETE | `/api/works/:id` | connecté | Suppression d'un travail |
| GET | `/api/categories` | public | Liste des catégories |
| POST | `/api/users/login` | public | Connexion |

## Lancer le projet

Prérequis : Node.js et npm.

```bash
git clone https://github.com/ZanouLeZ/Projet-Sophie-Bluel.git
cd Projet-Sophie-Bluel/Backend
npm install
npm start
```

L'API écoute sur http://localhost:5678 et sa documentation Swagger est disponible sur http://localhost:5678/api-docs/.

Laisser ce terminal ouvert, puis servir le dossier `FrontEnd` avec un serveur local, par exemple l'extension Live Server de VS Code. Un serveur est nécessaire, car le code utilise des modules JavaScript.

Le compte de test est indiqué dans le [README du back-end](Backend/README.md).

## Auteur

Alexandre Zanelly – [GitHub](https://github.com/ZanouLeZ)
