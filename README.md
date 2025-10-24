# Snipe-it modifié

Snipe-it est un logiciel OpenSource ('https://snipeitapp.com/')[Snipe-IT] pour la gestion des actifs.

Cette application permet d'avoir un logiel de gestion d'actif léger.

L'éditeur nous mets à disposition un docker afin de déployer la solution.

Ce dépot permet d'installer snipe-it en docker avec une base de données MySQL (MariaDB) extene.

Ce dépot contient:

    - docker-compose.orignal.yml: fichier original de l'éditeur.
    - docker-compose.yml : fichier modifié pour l'installation d'uniquement l'applicatif. 

## Installation

### L'applicatif

Pull l'image original de snipe-it

`bash# docker pull snipeit/snipeit`

Génération de votre clé d'application

`bash# `

Docker compose avec le fichier modifié **docker-compose.yml**

`bash # docker compose up -d`


