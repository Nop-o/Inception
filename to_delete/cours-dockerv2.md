# Cours Docker : les bases pour démarrer Inception

> Ce cours explique les **concepts et les outils**. Il ne contient volontairement aucune solution du sujet
> (pas de Dockerfile, script, configuration NGINX/MariaDB/WordPress ni `docker-compose.yml` du projet).
> Les exemples utilisent des services génériques. Les sections « À toi de chercher » listent ce que tu dois
> trouver par toi-même dans la documentation.

---

## Sommaire

1. Conteneur vs machine virtuelle
2. Image, conteneur, registre : le vocabulaire
3. L'architecture client / serveur
4. Les commandes essentielles
5. Le Dockerfile
6. PID 1, signaux, démons et redémarrage
7. Volumes et stockage
8. Réseaux
9. Docker Compose
10. Variables d'environnement et secrets
11. Makefile, VM et domaine local
12. Méthode de débogage
13. Auto-évaluation avant la soutenance

---

## 1. Conteneur vs machine virtuelle

Un conteneur est un **processus Linux ordinaire**, isolé du reste du système par le noyau et lancé depuis une image. Ce n'est pas une machine virtuelle.

| | Machine virtuelle | Conteneur |
| --- | --- | --- |
| Isolation | Matérielle, via un hyperviseur | Au niveau du noyau (namespaces, cgroups) |
| Système | Un OS complet avec son propre noyau | **Partage le noyau de l'hôte** |
| Taille | Souvent des Go | De quelques Mo à quelques centaines de Mo |
| Démarrage | Dizaines de secondes à minutes | Moins d'une seconde à quelques secondes |
| Contenu | Tout l'OS + les services | Un processus principal + ses dépendances |

Ce qui rend l'isolation possible :

- **Namespaces** : chaque conteneur a sa propre vue des processus (`pid`), du réseau (`net`), des points de montage (`mnt`), du nom d'hôte (`uts`), des utilisateurs (`user`). C'est pour cela que le premier processus d'un conteneur a le PID 1.
- **cgroups** : limitent et mesurent les ressources (CPU, mémoire) d'un groupe de processus.
- **Système de fichiers en couches** (overlay2) : l'image est une pile de couches en lecture seule, le conteneur ajoute dessus une fine couche inscriptible.

Idée à retenir : la VM virtualise le **matériel**, Docker isole l'**espace utilisateur**. Un conteneur est léger mais moins isolé qu'une VM, puisqu'il partage le noyau.

---

## 2. Image, conteneur, registre : le vocabulaire

- **Image** : modèle immuable en lecture seule, composé de couches. Elle contient le système de fichiers et des métadonnées (commande par défaut, ports…).
- **Conteneur** : instance (en cours d'exécution ou arrêtée) d'une image. On peut en lancer plusieurs depuis la même image.
- **Dockerfile** : fichier texte, la recette qui décrit comment fabriquer une image. Chaque instruction crée une couche.
- **Registre** : dépôt d'images (Docker Hub est le plus connu).
- **Volume** : stockage persistant géré hors du cycle de vie du conteneur.
- **Réseau** : segment virtuel qui relie des conteneurs.

---

## 3. L'architecture client / serveur

Quand tu tapes `docker run ...`, la commande `docker` n'exécute rien elle-même. C'est un **client** (CLI) qui envoie une requête à un **démon**, `dockerd`, programme qui tourne en permanence en arrière-plan avec les droits root. C'est le démon qui construit les images et crée conteneurs, réseaux et volumes.

```
docker run ...   ──requête API──▶   dockerd   ──▶ conteneurs, réseaux, volumes
(client, CLI)     via un socket     (démon, root)
```

### Le socket Unix

Un socket Unix est un fichier spécial servant de point de communication entre deux processus de la même machine. Par défaut : `/var/run/docker.sock`.

```sh
ls -l /var/run/docker.sock
# srw-rw---- 1 root docker ... /var/run/docker.sock

curl --unix-socket /var/run/docker.sock http://localhost/containers/json
```

Le second appel renvoie la liste des conteneurs en JSON : c'est ce que `docker ps` demande en coulisses.

### Les droits d'accès

Le socket appartient à `root` et au groupe `docker`. Si ton utilisateur n'en fait pas partie, tu obtiens :

```
permission denied while trying to connect to the Docker daemon socket
```

Deux solutions : préfixer chaque commande par `sudo`, ou ajouter ton utilisateur au groupe `docker` puis te **reconnecter** (les groupes ne sont relus qu'à l'ouverture de session). Vérifie avec `groups`.

Point de sécurité : appartenir au groupe `docker` revient en pratique à être root sur la machine, car on peut lancer un conteneur qui monte tout le disque de l'hôte.

### Et `docker compose` ?

C'est un plugin du client, pas un second démon. Il lit un fichier YAML et le traduit en appels à l'API de `dockerd` (créer le réseau, les volumes, construire les images, démarrer les conteneurs).

### Conséquences pratiques

- Les conteneurs sont des enfants du **démon**, pas de ton terminal : ils continuent de tourner quand tu fermes ton shell.
- C'est `dockerd` qui surveille et relance les conteneurs (politique de redémarrage).
- En cas d'erreur de connexion : le démon tourne-t-il (`systemctl status docker`) ? As-tu accès au socket (`groups`) ?

---

## 4. Les commandes essentielles

### Images

| Commande | Rôle |
| --- | --- |
| `docker build -t nom:tag chemin/` | Construit une image depuis le Dockerfile du dossier |
| `docker images` | Liste les images locales |
| `docker history nom:tag` | Affiche les couches et leur taille |
| `docker rmi nom:tag` | Supprime une image |

### Conteneurs

| Commande | Rôle |
| --- | --- |
| `docker run -d --name c1 -p 8080:80 image` | Crée et démarre un conteneur en arrière-plan, avec publication de port |
| `docker ps` / `docker ps -a` | Liste les conteneurs en cours / tous |
| `docker stop c1` / `docker start c1` | Arrête / redémarre |
| `docker rm c1` (`-f` pour forcer) | Supprime un conteneur |
| `docker logs -f c1` | Affiche et suit la sortie du conteneur |
| `docker exec -it c1 sh` | Ouvre un shell dans un conteneur **déjà lancé** |
| `docker inspect c1` | Toute la configuration en JSON (IP, volumes, env…) |
| `docker top c1` | Processus qui tournent dans le conteneur |
| `docker cp c1:/chemin ./local` | Copie entre conteneur et hôte |

### Volumes, réseaux, nettoyage

| Commande | Rôle |
| --- | --- |
| `docker volume ls` / `inspect` / `rm` | Gère les volumes |
| `docker network ls` / `inspect` / `rm` | Gère les réseaux |
| `docker system prune -a` | Supprime tout ce qui est inutilisé (ajoute `--volumes` pour les volumes) |

### Compose

| Commande | Rôle |
| --- | --- |
| `docker compose -f chemin/compose.yml up -d --build` | Construit et démarre la stack |
| `docker compose -f chemin/compose.yml down` | Arrête et supprime conteneurs et réseau |
| `docker compose ... down -v` | Supprime aussi les volumes (**données perdues**) |
| `docker compose ... ps` / `logs -f` | État et logs |
| `docker compose ... config` | Affiche le YAML final avec variables résolues |
| `docker compose ... build --no-cache` | Reconstruit sans cache |

---

## 5. Le Dockerfile

Une suite d'instructions exécutées dans l'ordre ; chacune produit une couche mise en cache.

| Instruction | Rôle | Remarque |
| --- | --- | --- |
| `FROM image:tag` | Image de base | Toujours un tag précis, jamais `latest` |
| `RUN cmd` | Exécute une commande **pendant le build** | Installation de paquets, création de dossiers |
| `COPY src dest` | Copie des fichiers du contexte de build | À préférer à `ADD` |
| `WORKDIR /chemin` | Dossier de travail | Créé s'il n'existe pas |
| `ENV CLE=valeur` | Variable d'environnement dans l'image | **Jamais de secret** |
| `ARG nom` | Variable disponible seulement au build | Visible dans `docker history` |
| `EXPOSE 1234` | Documente le port d'écoute | Ne publie rien |
| `USER nom` | Utilisateur qui exécute la suite | |
| `ENTRYPOINT [...]` | Programme lancé au démarrage du conteneur | Le « quoi » |
| `CMD [...]` | Arguments par défaut de l'entrypoint | Peut être écrasé à l'exécution |

### RUN vs ENTRYPOINT / CMD

- `RUN` agit **à la construction** de l'image.
- `ENTRYPOINT` / `CMD` agissent **au démarrage** du conteneur.

Beaucoup d'erreurs viennent d'une configuration faite au mauvais moment. Réfléchis à ce qui existe (ou non) au moment du build : les volumes, par exemple, ne sont montés qu'au démarrage.

### Forme exec vs forme shell

```dockerfile
CMD ["programme", "arg"]     # forme exec (recommandée) : le programme est le PID 1
CMD programme arg            # forme shell : /bin/sh -c devient le PID 1
```

En forme shell, le shell est le PID 1 et ton programme est son enfant, ce qui perturbe la transmission des signaux (voir section 6).

### Cache de build

Docker réutilise une couche tant que son instruction et ses entrées n'ont pas changé ; dès qu'une couche change, toutes les suivantes sont reconstruites. Mets en haut ce qui change rarement (installation de paquets), en bas ce qui change souvent (tes scripts et configs).

### Exemple générique (sans rapport avec le projet)

```dockerfile
FROM debian:12
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
COPY hello.sh /usr/local/bin/hello.sh
ENTRYPOINT ["/usr/local/bin/hello.sh"]
```

### Bonnes pratiques

1. Regrouper les `RUN` liés avec `&&` et nettoyer les caches de paquets.
2. Un seul processus principal par conteneur.
3. Aucun secret dans le Dockerfile, `ENV` ou `ARG`.
4. Un `.dockerignore` pour exclure du contexte de build ce qui est inutile.
5. Image minimale : n'installer que ce que le service utilise.
6. Versions de base fixées.

### Le contexte de build

`docker build .` envoie le dossier au démon : `COPY` ne peut copier que ce qui s'y trouve, avec des chemins relatifs à ce dossier.

---

## 6. PID 1, signaux, démons et redémarrage

Un conteneur vit exactement aussi longtemps que son **processus principal** (PID 1). Quand il se termine, le conteneur s'arrête.

### Le rôle particulier du PID 1

- Le noyau n'applique **aucun gestionnaire de signal par défaut** au PID 1 : un `SIGTERM` que le programme n'a pas prévu de gérer est ignoré.
- `docker stop` envoie `SIGTERM`, attend 10 secondes par défaut, puis envoie `SIGKILL`.
- Si le PID 1 est un shell qui ne relaie pas le signal, ton service est tué brutalement après le délai.

### Démon et avant-plan

Un **démon** est un programme qui se détache du terminal et passe en arrière-plan. Dans un conteneur c'est un problème : le processus lancé se termine aussitôt, Docker croit que le conteneur a fini et l'arrête. Chaque service doit donc tourner **au premier plan**.

### Le rôle de `exec` dans un script d'entrée

Quand un script d'initialisation lance le service, finir par `exec service ...` fait **remplacer** le shell par le service (qui devient PID 1). Sans `exec`, le shell reste PID 1 et le service est son enfant.

```sh
#!/bin/sh
set -e
# ... préparation ...
exec mon-service --option
```

Vérification : `docker top <conteneur>` doit montrer ton service comme premier processus.

### Pourquoi éviter les astuces de maintien en vie

Les astuces du type `tail -f /dev/null`, `sleep infinity`, `while true` ou `bash` en commande principale gardent le conteneur vivant **même si le vrai service a planté** : la politique de redémarrage devient inutile, les signaux ne sont pas bien gérés et les logs du service ne remontent pas à `docker logs`.

### Politiques de redémarrage

| Valeur | Comportement |
| --- | --- |
| `no` (défaut) | Ne redémarre jamais |
| `on-failure` | Redémarre si le code de sortie est différent de 0 |
| `always` | Redémarre toujours (sauf après un `docker stop` manuel) |
| `unless-stopped` | Comme `always`, sans redémarrer un conteneur arrêté explicitement |

### Les logs

Pour que `docker logs` fonctionne, les services doivent écrire sur la sortie standard et d'erreur.

### À toi de chercher

- Pour chaque service que tu utilises, quelle option ou quel mode le fait rester au premier plan ? (page `man`, documentation officielle)
- Comment vérifier depuis l'hôte qu'un conteneur redémarre après un crash ?

---

## 7. Volumes et stockage

Le système de fichiers d'un conteneur disparaît avec lui. Un volume fait survivre les données à un `down` / `rm`.

| Type | Définition | Géré par | Usage |
| --- | --- | --- | --- |
| **Volume nommé** | Espace créé et géré par Docker (par défaut sous `/var/lib/docker/volumes/`) | Docker | Données persistantes d'une application |
| **Bind mount** | Un chemin précis de l'hôte monté tel quel | Toi (chemin hôte) | Développement, partage de code ou de config |
| **tmpfs** | Stockage en mémoire, perdu à l'arrêt | Docker | Données temporaires |

Comparaison (utile pour la soutenance) : un volume nommé est indépendant de l'arborescence de l'hôte et se gère avec `docker volume` ; un bind mount dépend d'un chemin précis de la machine, expose son système de fichiers et peut poser des problèmes de droits.

### Syntaxe générique

```yaml
services:
  app:
    image: mon-image
    volumes:
      - donnees:/chemin/dans/le/conteneur

volumes:
  donnees:
```

### Points d'attention

- Plusieurs conteneurs peuvent monter le **même** volume.
- Les fichiers créés dans un volume appartiennent à l'utilisateur du processus du conteneur, pas au tien : pense aux droits, y compris pour les supprimer depuis l'hôte.
- Un répertoire monté au démarrage **masque** ce que l'image contenait à cet endroit.

### À toi de chercher

- Un volume nommé peut-il stocker ses données à un emplacement **précis** de l'hôte tout en restant un volume nommé et pas un bind mount ? Cherche dans la documentation : *Docker volumes*, *local driver*, options de volume.
- Que se passe-t-il si le dossier cible n'existe pas sur l'hôte ? Qui doit le créer, et quand ?

---

## 8. Réseaux

Docker crée des réseaux virtuels isolés. Sur un réseau **bridge défini par l'utilisateur**, les conteneurs se joignent par **nom de service** grâce à un DNS intégré.

| Mode | Comportement |
| --- | --- |
| `bridge` (réseau défini) | Réseau privé isolé, résolution DNS par nom |
| `host` | Le conteneur partage la pile réseau de l'hôte, sans isolation |
| `none` | Aucune connectivité |

Comparaison (soutenance) : le réseau Docker isole les services, les nomme et n'expose que les ports publiés ; le mode `host` supprime l'isolation, risque des conflits de ports et expose directement tous les services.

### Publier un port vs l'exposer

- **Publier** (`ports: "hôte:conteneur"`) rend le port joignable depuis l'extérieur de Docker, via l'hôte.
- **Exposer** (`expose` / `EXPOSE`) documente le port et le rend joignable seulement depuis les autres conteneurs du réseau.

### Syntaxe générique

```yaml
services:
  web:
    image: image-web
    networks: [mon_reseau]
    ports:
      - "8080:80"
  api:
    image: image-api
    networks: [mon_reseau]      # joignable depuis "web" sous le nom "api"

networks:
  mon_reseau:
    driver: bridge
```

### À toi de chercher

- Comment vérifier quels ports sont réellement publiés ? (`docker ps`, `ss -tlnp`)
- Que liste `docker network inspect` et en quoi est-ce utile pour déboguer ?
- Pourquoi `links:` est-il considéré comme obsolète ?

---

## 9. Docker Compose

Compose décrit toute la stack (services, volumes, réseaux, secrets) dans un fichier YAML, puis la construit et la lance avec une commande.

### Les quatre blocs de premier niveau

| Bloc | Contenu |
| --- | --- |
| `services:` | Un bloc par conteneur |
| `volumes:` | Les volumes nommés |
| `networks:` | Les réseaux |
| `secrets:` | Les secrets |

La clé `version:` est obsolète avec Compose v2.

### Clés d'un service à connaître

`build`, `image`, `container_name`, `restart`, `ports`, `expose`, `networks`, `volumes`, `env_file`, `environment`, `secrets`, `depends_on`, `healthcheck`.

### `depends_on` ne veut pas dire « prêt »

`depends_on` garantit seulement l'ordre de **démarrage** des conteneurs, pas que le service à l'intérieur accepte déjà des connexions. Un service qui dépend d'une base de données peut démarrer avant qu'elle soit initialisée.

### À toi de chercher

- Comment faire attendre un service jusqu'à ce qu'un autre soit réellement prêt ? (`healthcheck` + `depends_on` avec `condition`, ou attente **bornée** dans un script)
- Quelle différence entre `build:` et `image:` ? Que se passe-t-il quand on met les deux ?
- Quelle différence entre l'interpolation `${VAR}` du fichier compose et `env_file:` ?
- Où Compose cherche-t-il le fichier `.env` par défaut ?

---

## 10. Variables d'environnement et secrets

### Ce qui va où

| Donnée | Emplacement |
| --- | --- |
| Configuration non sensible (noms, domaine, e-mails) | Fichier `.env` |
| Mots de passe, clés | Secrets Docker (fichiers) |
| Quoi que ce soit | **Jamais** dans un Dockerfile, ni en `ENV` / `ARG` |

Le `.env` et les fichiers de secrets doivent être dans le `.gitignore` **avant** le premier `git add`. Un mot de passe commité puis supprimé reste dans l'historique. Un fichier `.env.example` avec des valeurs factices peut être versionné.

### Deux usages d'un `.env` dans Compose

1. **Interpolation** : `${VARIABLE}` dans le YAML est remplacé à la lecture.
2. **`env_file:`** : chaque variable devient une variable d'environnement **dans le conteneur**.

Les variables d'environnement d'un conteneur sont visibles avec `docker inspect`, ce qui les rend inadaptées aux mots de passe.

### Secrets Docker

Un secret basé sur un fichier est monté en lecture seule sous `/run/secrets/<nom>` dans les conteneurs autorisés. Syntaxe générique :

```yaml
services:
  app:
    image: mon-image
    secrets: [mon_secret]

secrets:
  mon_secret:
    file: ./chemin/vers/fichier.txt
```

Le programme lit ensuite le fichier au démarrage (par exemple avec `cat /run/secrets/mon_secret`).

### Secrets vs variables d'environnement (soutenance)

| | Variables d'environnement | Secrets |
| --- | --- | --- |
| Stockage | Configuration du conteneur (`docker inspect`) | Fichier monté sous `/run/secrets/` |
| Visibilité | Fuite facile (logs, `env`, processus enfants) | Limitée aux services autorisés |
| Usage idéal | Configuration non sensible | Mots de passe, clés, jetons |

Sans Swarm, un secret Compose est en pratique un montage en lecture seule du fichier source : il n'est pas chiffré, sa sécurité repose sur les droits du fichier et sur le fait de ne pas le commiter.

---

## 11. Makefile, VM et domaine local

### Makefile

Il sert de point d'entrée unique : une commande doit construire et lancer toute la stack, une autre l'arrêter, une autre tout nettoyer. Les lignes de commande commencent par une **tabulation**.

À réfléchir pour ton Makefile :

- Quelles cibles te sont utiles ? (lancer, arrêter, relancer, nettoyer, tout réinitialiser, voir les logs)
- Quelles préparations faut-il faire **avant** de lancer Compose ? (dossiers, fichiers manquants)
- Quelles commandes de nettoyage sont dangereuses car elles touchent tout Docker sur la machine, pas seulement ton projet ?
- Comment indiquer à Compose où est ton fichier, tout en gardant le `.env` détecté ? (cherche l'option `-f` et la notion de *project directory*)
- Comment déclarer les cibles qui ne produisent pas de fichier ? (`.PHONY`)

### Machine virtuelle

Étapes générales : installer un OS Linux minimal, créer ton utilisateur, installer Docker Engine et le plugin Compose depuis la documentation officielle, ajouter ton utilisateur au groupe `docker`, installer `make` et `git`. Si ton navigateur est sur l'hôte et non dans la VM, il faudra rendre le port de la VM joignable (redirection de port ou réseau en mode pont).

### Nom de domaine local

Un nom comme `login.42.fr` n'existe pas dans le DNS public. Pour qu'il pointe vers ta machine, on utilise le fichier `/etc/hosts` de la machine qui ouvre le navigateur (droits root nécessaires). À toi de trouver la syntaxe d'une ligne de ce fichier (`man hosts`).

---

## 12. Méthode de débogage

| Symptôme | Où regarder |
| --- | --- |
| Le conteneur s'arrête immédiatement | `docker logs <nom>`, puis `docker ps -a` pour le code de sortie |
| Un service ne répond pas | `docker exec -it <nom> sh` puis tester depuis l'intérieur |
| Deux conteneurs ne se parlent pas | Même réseau ? Nom de service correct ? `docker network inspect` |
| Une modification de Dockerfile n'a aucun effet | Cache de build : `build --no-cache` |
| Une configuration d'initialisation « ne se rejoue pas » | Les données du volume existent déjà |
| `permission denied` sur des données | Propriétaire des fichiers du volume, utilisateur du processus |
| `address already in use` | Un autre processus utilise le port : `ss -tlnp` |
| Variable `.env` ignorée | `docker compose config` pour voir le résultat final |
| Nom de domaine non résolu | `/etc/hosts` sur la bonne machine, `ping` |

Méthode générale : un service à la fois, `docker logs` d'abord, `docker exec -it ... sh` ensuite, et **un seul changement par essai**. Teste chaque image isolément (`docker build` puis `docker run`) avant de les assembler avec Compose.

---

## 13. Auto-évaluation avant la soutenance

Questions auxquelles tu dois savoir répondre **avec tes propres mots**, sans réponse fournie ici : c'est à toi de les construire à partir de ce cours et de la documentation.

1. Quelle différence entre un conteneur et une machine virtuelle ? Entre une image et un conteneur ?
2. Que se passe-t-il, étape par étape, quand tu tapes `docker compose up` ?
3. Pourquoi un conteneur s'arrête-t-il quand son processus principal se termine ? Qu'est-ce que le PID 1 a de particulier ?
4. À quoi sert `exec` à la fin d'un script d'entrée ?
5. Pourquoi les astuces de maintien en vie (boucle infinie, `tail -f`) sont-elles une mauvaise pratique ?
6. Différence entre `RUN`, `CMD` et `ENTRYPOINT` ? Entre forme exec et forme shell ?
7. Volume nommé ou bind mount : différences, avantages, inconvénients ?
8. Docker network ou host network : différences et conséquences sur la sécurité ?
9. Secrets ou variables d'environnement : lesquels pour quel usage, et quelles limites ?
10. Différence entre publier et exposer un port ?
11. Comment les conteneurs se trouvent-ils entre eux sur un réseau défini ?
12. Que se passe-t-il pour tes données avec `down`, puis avec `down -v` ?
13. Pourquoi `depends_on` ne suffit-il pas à garantir qu'un service est prêt ?
14. Comment prouves-tu, avec des commandes, que ton installation respecte chaque règle du sujet ?
15. Si on te demande de modifier une ligne de configuration en direct, sais-tu retrouver où elle vit, la changer, reconstruire et tester en quelques minutes ?

### Rappels de méthode

- Relis le sujet **ligne par ligne** et note chaque exigence et chaque interdit, puis prévois comment tu le démontreras.
- Utilise la documentation officielle (docs.docker.com, pages `man`, documentation de chaque logiciel utilisé) comme source principale.
- Si tu utilises une IA, ne garde que ce que tu comprends et peux expliquer, fais relire ton travail par un pair, et décris honnêtement cet usage dans ton README.

---

## Ressources

- Documentation Docker : https://docs.docker.com
- Bonnes pratiques de Dockerfile : https://docs.docker.com/build/building/best-practices/
- Référence Compose : https://docs.docker.com/compose/
- Documentation des paquets Alpine : https://pkgs.alpinelinux.org/packages ; Debian : https://packages.debian.org
