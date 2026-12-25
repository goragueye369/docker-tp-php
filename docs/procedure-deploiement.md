\# Procédure de déploiement

À exécuter dans le dossier du projet, avec Docker Desktop lancé.



\## 1. Préparation et lancement (1.0.0)

```powershell

Copy-Item .env.example .env

docker pull goragueye3/mon-app-php:1.0.0

docker pull goragueye3/mon-app-php:1.1.0

docker tag goragueye3/mon-app-php:1.0.0 mon-app-php:1.0.0

docker tag goragueye3/mon-app-php:1.1.0 mon-app-php:1.1.0

$env:APP\_VERSION="1.0.0"

docker compose up -d --no-build

```



\## 2. Diagnostic

```powershell

docker compose ps

docker compose logs --tail 30 web

docker inspect tp-php-web-1 --format "{{json .State.Health}}"

Invoke-RestMethod http://localhost:8080/health.php

```



\## 3. Mise à jour vers 1.1.0

```powershell

$env:APP\_VERSION="1.1.0"

docker compose up -d --no-build

docker compose ps

```



\## 4. Rollback vers 1.0.0

```powershell

$env:APP\_VERSION="1.0.0"

docker compose up -d --no-build

docker compose ps

```



\## 5. Nettoyage

```powershell

docker compose down

docker image rm mon-app-php:1.0.0 mon-app-php:1.1.0

Remove-Item Env:APP\_VERSION

```

