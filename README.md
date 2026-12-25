# TP Docker PHP/Apache



Application PHP servie par Apache, livrée en versions 1.0.0 et 1.1.0.



## Fichiers

- index.php, info.php, health.php : pages de l'application

- Dockerfile, .dockerignore : construction de l'image

- compose.yaml, .env.example : lancement avec Docker Compose



## Prérequis

Docker Desktop avec WSL 2, PowerShell.



## Lancement

Les images viennent de Docker Hub (goragueye3/mon-app-php).



```powershell

docker pull goragueye3/mon-app-php:1.1.0

docker tag goragueye3/mon-app-php:1.1.0 mon-app-php:1.1.0

Copy-Item .env.example .env

$env:APP_VERSION="1.1.0"

docker compose up -d --no-build

```



Adresses : http://localhost:8080, /info.php et /health.php



Dépôt Git : https://github.com/goragueye369/docker-tp-php
