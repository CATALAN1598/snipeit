# SNIPE-IT
## Docker avec base de données externe

Snipe-it est un logiciel OpenSource [Snipe-IT]('https://snipeitapp.com/') pour la gestion des actifs.

Cette application permet d'avoir un logiel de gestion d'actif léger.

L'éditeur nous mets à disposition un docker afin de déployer la solution.

Ce dépot permet d'installer snipe-it en docker avec une base de données MySQL (MariaDB) extene.

Ce dépot contient:

- docker-compose.orignal.yml: fichier original de l'éditeur.
- docker-compose.yml : fichier modifié pour l'installation d'uniquement l'applicatif. 

## Documentation Offcielle 

- [Documentation]('https://snipe-it.readme.io/docs/introduction')

## Installation

### Base de données

- Installation de MariaDB

`bash# sudo apt install mariadb-server -y`

- Connection au server

`bash# mysql -u root -p`

- Creation de la BDD

`mysql# CREATE DATABASE snipeit;`

- Creation de l'utilisateur

`mysql# CREATE USER 'snipeit'@'%' IDENTIFIED BY 'changeme1234';`

- Grant les privilèges

`mysql# GRANT ALL PRIVILEGES ON snipeit.* TO 'snipeit'@'%';`

- Application des droits

`mysql# FLUSH PRIVILEGE`

### L'applicatif

- Pull l'image original de snipe-it

`bash# docker pull snipeit/snipeit`

- Génération de votre clé d'application

`bash#i docker compose run --rm app php artisan key:generate --show `

- Adaptation du fichier d'environnement

Editer le fichier .env avec les bonnes valeurs. Référez-vous à la documentation officiel en cas de doute.

[ENV Configuration]('https://snipe-it.readme.io/docs/configuration')

- Docker compose avec le fichier modifié **docker-compose.yml**

`bash # docker compose up -d`


