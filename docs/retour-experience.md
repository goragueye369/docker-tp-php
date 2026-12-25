\# Retour d'expérience



Cette activité m'a permis de suivre le cycle d'une application conteneurisée, depuis la vérification de Docker Desktop avec WSL 2 jusqu'à la publication de deux versions sur Docker Hub.



J'ai d'abord manipulé des images et des conteneurs avec Alpine et Nginx. J'ai compris qu'une modification faite dans un conteneur disparaît avec lui, alors qu'un Dockerfile rend la construction reproductible. J'ai ensuite construit une image PHP/Apache avec un healthcheck, puis comparé le bind mount, pratique pour développer, et l'instruction COPY, adaptée à la livraison.



J'ai rencontré quelques difficultés. J'ai d'abord lancé des commandes Windows dans le terminal Ubuntu au lieu de PowerShell. Lors de la publication, j'ai laissé le texte « <utilisateur> » dans la commande, puis je me suis trompé d'identifiant à la connexion. La lecture des messages d'erreur m'a aidé à corriger ces problèmes.



La partie la plus utile a été le versionnement. Avec Docker Compose et la variable APP\_VERSION, je suis revenu de la version 1.1.0 à la version 1.0.0 sans reconstruire les images. J'ai aussi retenu qu'il ne faut pas reconstruire une ancienne version à partir d'un code déjà modifié, car son contenu ne correspondrait plus à son tag.



Dans un prochain projet, j'utiliserai des tags explicites, je vérifierai le service après chaque déploiement et j'automatiserai ces étapes avec un pipeline, sans placer de secret dans le code.

