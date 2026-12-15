# Cours Docker : le projet Inception (42)

Oct 22, 2026 · @Arnaud

## Vue d'ensemble

Le projet Inception consiste à monter, dans une machine virtuelle, une pile WordPress de trois conteneurs que tu construis toi-même, avec NGINX comme seule porte d'entrée en HTTPS.

Chaque service a son Dockerfile, son image (du même nom que le service) et son conteneur. Un fichier `docker-compose.yml`, lancé par ton `Makefile`, assemble le tout.

### Les trois services

| Service (= nom de l'image) | Contenu | Port dans le réseau Docker | Volume |
| --- | --- | --- | --- |
| nginx | NGINX seul, TLS 1.2 ou 1.3 | 443, le seul port publié sur la machine | site WordPress (en lecture seule) |
| wordpress | WordPress + php-fpm, sans NGINX | 9000 (FastCGI) | site WordPress |
| mariadb | MariaDB seul, sans NGINX | 3306 | base de données |

### Les règles du jeu

- Tout se fait dans une machine virtuelle ; la configuration est dans `srcs/`, le `Makefile` à la racine du dépôt.
- Un Dockerfile par service, écrit par toi ; aucune image toute faite, sauf Alpine ou Debian comme base.
- Base = avant-dernière version stable d'Alpine ou de Debian ; le tag `latest` est interdit.
- Aucun mot de passe dans un Dockerfile ni dans Git ; variables dans un `.env`, secrets Docker pour le confidentiel.
- Interdits : `network: host`, `--link`, `links:` et toute commande qui boucle (`tail -f`, `sleep infinity`, `while true`, `bash`). La clé `networks:` doit au contraire apparaître dans le compose.
- Deux volumes nommés (base de données, fichiers du site) dont les données vivent dans `/home/<login>/data`.
- Redémarrage automatique après un crash ; site joignable sur `<login>.42.fr`.
- À la racine : `USER_DOC.md` et `DEV_DOC.md`.

### Trois corrections à tes notes

1. **C'est le nom d'utilisateur de l'admin, pas son mot de passe.** Le sujet interdit « admin » et « administrator » (toutes casses) dans le nom d'utilisateur de l'administrateur WordPress. Le mot de passe n'a pas cette contrainte, mais il doit rester secret.
2. **Trois points « recommandés » sont obligatoires :** NGINX seul point d'entrée sur le port 443, le redémarrage après un crash, et l'usage d'un fichier `.env`.
3. **Seuls les secrets Docker sont « fortement recommandés »,** mais tout identifiant trouvé dans Git hors secrets correctement configurés fait échouer le projet.

## Ton lexique en une phrase

Chaque terme de tes notes tient en une phrase ; la colonne « Voir » renvoie au chapitre qui le détaille.

| Terme | En une phrase | Voir |
| --- | --- | --- |
| WordPress | Logiciel de gestion de contenu écrit en PHP, qui range ses articles et ses réglages dans une base de données et ses fichiers sur disque. | WordPress + php-fpm |
| Docker | Outil qui lance des applications dans des conteneurs isolés, créés à partir d'images. | Conteneur vs VM |
| Image | Modèle en lecture seule, fait de couches empilées, à partir duquel on crée des conteneurs. | Images et Dockerfile |
| Build | Action de fabriquer une image en exécutant les instructions d'un Dockerfile. | Images et Dockerfile |
| Conteneur | Instance en cours d'exécution d'une image : un processus isolé, avec son propre système de fichiers, son réseau et sa liste de processus. | Conteneur vs VM |
| Dockerfile | Fichier texte qui décrit, instruction par instruction, comment construire une image ; il en faut un par service. | Images et Dockerfile |
| Docker Compose | Outil qui décrit et lance plusieurs conteneurs, avec leurs réseaux et leurs volumes, depuis un seul fichier YAML. | Docker Compose |
| docker-compose.yml | Ce fichier YAML : services, réseaux, volumes et secrets de la pile. | Docker Compose |
| Alpine / Debian | Les deux seules images de base que le sujet autorise à télécharger depuis Docker Hub. | Alpine ou Debian |
| Volume | Stockage persistant géré par Docker, qui survit à la suppression du conteneur. | Volumes |
| Bind mount | Dossier de la machine hôte monté tel quel dans un conteneur. | Volumes |
| Daemon | Programme qui tourne en continu en arrière-plan (nginx, mariadbd, php-fpm). | Daemons et PID 1 |
| PID 1 | Premier processus du conteneur : s'il s'arrête, le conteneur s'arrête ; c'est lui qui reçoit le signal de `docker stop`. | Daemons et PID 1 |
| Hacky patch | Astuce qui garde un conteneur en vie artificiellement (`tail -f`, `sleep infinity`) au lieu de lancer le vrai service. | Daemons et PID 1 |
| TLS | Protocole qui chiffre et authentifie les échanges web (le S de HTTPS) ; seules les versions 1.2 et 1.3 sont acceptées. | NGINX |
| NGINX | Serveur web qui termine le TLS, sert les fichiers statiques et transmet le PHP à php-fpm. | NGINX |
| php-fpm | Gestionnaire de processus qui exécute le code PHP à la demande de NGINX, via le protocole FastCGI. | WordPress + php-fpm |
| MariaDB | Système de base de données relationnelle, dérivé de MySQL, qui stocke les données de WordPress. | MariaDB |
| Redis | Base clé-valeur en mémoire, utilisée en bonus comme cache d'objets de WordPress. | Bonus |
| Serveur FTP | Serveur de transfert de fichiers ; en bonus, il donne accès au volume du site. | Bonus |
| Secret | Donnée confidentielle montée en fichier dans `/run/secrets/` plutôt que passée en variable d'environnement. | Secrets vs variables |

## Conteneur vs machine virtuelle

Une machine virtuelle embarque un système complet avec son propre noyau ; un conteneur partage le noyau de la machine hôte et n'isole que ses processus.

C'est ce partage qui rend le conteneur léger : il démarre en quelques secondes et pèse de quelques Mo à quelques centaines de Mo.

| Critère | Machine virtuelle | Conteneur Docker |
| --- | --- | --- |
| Ce qui est isolé | une machine entière, matériel simulé compris | un ou plusieurs processus |
| Noyau | un noyau invité par VM | le noyau de l'hôte, partagé |
| Piloté par | un hyperviseur (VirtualBox, KVM, VMware) | le moteur Docker |
| Poids typique | plusieurs Go | quelques Mo à quelques centaines de Mo |
| Démarrage | de quelques dizaines de secondes à quelques minutes | moins d'une seconde à quelques secondes |
| Isolation | forte, frontière matérielle | plus faible, même noyau |
| Usage typique | faire tourner un système complet | empaqueter une application et ses dépendances |

### Comment Docker isole sans noyau propre

Docker s'appuie sur trois fonctions du noyau Linux :

- **Les namespaces** donnent à chaque conteneur sa propre vue des processus (PID), du réseau, des points de montage et du nom d'hôte.
- **Les cgroups** limitent les ressources d'un conteneur : processeur, mémoire, entrées-sorties.
- **Un système de fichiers en couches** (overlayfs) empile l'image en lecture seule et une fine couche inscriptible propre au conteneur.

### Pourquoi une VM et des conteneurs dans ce projet

La VM est l'hôte Linux sur lequel tu installes Docker avec les droits administrateur et où tu modifies `/etc/hosts`, sans toucher à ta machine réelle. Les trois services tournent dans des conteneurs à l'intérieur de cette VM.

Retiens la phrase du sujet : un conteneur n'est pas une VM. Pas de `systemd`, pas de SSH pour y entrer, pas de `tail -f` pour le garder allumé : il vit exactement aussi longtemps que son processus principal.

## Images, conteneurs et Dockerfile

Une image est un modèle en lecture seule ; un conteneur est une instance vivante de cette image, avec une fine couche inscriptible par-dessus. C'est le rapport entre une recette et un plat.

### Le cycle complet

1. Tu écris un `Dockerfile` (la recette).
2. `docker build`, ou `build:` dans Compose, le transforme en **image**.
3. `docker run`, ou `docker compose up`, crée un **conteneur** à partir de l'image.
4. Quand le conteneur est supprimé, sa couche inscriptible disparaît ; l'image reste. D'où les volumes pour les données.

Trois pièces à distinguer : le client `docker` (la commande que tu tapes), le démon `dockerd` (le moteur qui construit et exécute) et le registre (Docker Hub), un dépôt d'images distant.

### Les instructions d'un Dockerfile

| Instruction | Rôle |
| --- | --- |
| `FROM` | Image de départ : ici Alpine ou Debian, avec un tag précis. |
| `RUN` | Exécute une commande pendant le build, par exemple installer des paquets ; crée une couche. |
| `COPY` | Copie des fichiers du dossier de build vers l'image (configuration, scripts). |
| `ENV` | Définit une variable d'environnement non confidentielle, inscrite dans l'image. |
| `ARG` | Variable disponible seulement pendant le build. |
| `EXPOSE` | Documente le port d'écoute ; ne publie rien. |
| `WORKDIR`, `USER` | Dossier courant et utilisateur des instructions suivantes. |
| `ENTRYPOINT` | Le programme qui démarre le conteneur ; les arguments de `docker run` viennent après lui. |
| `CMD` | Arguments par défaut de l'ENTRYPOINT, ou commande par défaut ; remplaçable à `docker run`. |
| `HEALTHCHECK` | Commande qui indique si le service est en bonne santé. |

### Trois idées à maîtriser

**Les couches et le cache.** Chaque `RUN` ou `COPY` crée une couche mise en cache. Si une ligne change, toutes les suivantes sont reconstruites. Place en haut ce qui change rarement (installation des paquets) et en bas ce qui change souvent (tes fichiers de configuration). `docker build --no-cache` force une reconstruction complète.

**La forme exec.** `CMD ["nginx", "-g", "daemon off;"]` (crochets, guillemets doubles) lance le programme directement. La forme shell `CMD nginx -g 'daemon off;'` passe par `/bin/sh -c` : le shell devient PID 1 et ne transmet pas les signaux d'arrêt. Utilise toujours la forme exec.

**Le contexte de build.** Docker envoie au démon le dossier indiqué par `build:` ; `COPY` ne peut lire que ce qui s'y trouve. Un fichier `.dockerignore` exclut ce qui n'a rien à y faire.

### Un exemple minimal

```dockerfile
FROM debian:bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends nginx \
 && rm -rf /var/lib/apt/lists/*

COPY conf/nginx.conf /etc/nginx/nginx.conf

EXPOSE 443
CMD ["nginx", "-g", "daemon off;"]
```

- Le tag `bookworm` est précis ; il ne vaut pas `latest`.
- Un seul `RUN` enchaîne mise à jour, installation et nettoyage : une couche, sans les index `apt` qui alourdissent l'image.
- `--no-install-recommends` évite les paquets facultatifs.
- `daemon off;` garde NGINX au premier plan (voir le chapitre sur PID 1).

### Bonnes pratiques à appliquer

- Un service = un Dockerfile = une image = un conteneur, et l'image porte le nom du service.
- Un tag précis dans `FROM` ; jamais `latest`, ni l'absence de tag, qui vaut `latest`.
- Aucun mot de passe dans le Dockerfile : ni en `ENV`, ni en `ARG`, ni en `RUN`. Ces valeurs restent lisibles dans l'historique de l'image (`docker history`).
- Le service tourne au premier plan, en forme exec, et écrit ses journaux sur la sortie standard et la sortie d'erreur pour que `docker logs` les montre.
- Ne copie dans l'image que le nécessaire.

### Ce que « pas de Docker Hub » veut dire

Interdit : tirer des images toutes faites, comme `FROM wordpress`, `FROM nginx`, `FROM mariadb` ou `image: wordpress` sans `build:`. Autorisé : télécharger Alpine ou Debian comme base, puis tout installer toi-même avec `apt` ou `apk`. Le sujet exclut explicitement ces deux images de l'interdiction.

## Alpine ou Debian : l'avant-dernière version stable

À la date du 22 octobre 2026, l'avant-dernière version stable est Debian 12 « bookworm », ou Alpine 3.23. Choisis une famille et garde-la pour les trois services.

| Critère | Debian | Alpine |
| --- | --- | --- |
| Version stable actuelle | 13 « trixie » (mise à jour 13.7 du 12 sept. 2026) | 3.24 (dernière révision 3.24.3) |
| **Avant-dernière stable, celle du sujet** | **12 « bookworm »**, sortie le 10 juin 2023 | **3.23**, branche du 3 déc. 2025 |
| Ligne `FROM` | `FROM debian:bookworm` | `FROM alpine:3.23` |
| Durée de vie | support complet terminé le 11 juil. 2026, puis LTS jusqu'au 30 juin 2028 | dépôt `main` supporté jusqu'au 1er nov. 2027 ; dépôt `community` plus maintenu depuis la sortie de la 3.24 |

Sources : [Debian Releases](https://www.debian.org/releases/index.en.html) et [Alpine release branches](https://alpinelinux.org/releases/), consultées le 22 octobre 2026.

La règle bouge avec le temps. Alpine publie une version en mai et une en novembre : si la 3.25 sort avant ta soutenance, l'avant-dernière devient la 3.24. Debian 14 « forky » n'a pas de date de sortie, donc bookworm reste l'avant-dernière pour l'instant. Revérifie ces deux pages la veille de ta soutenance.

### Debian ou Alpine, en pratique

| Critère | Debian 12 | Alpine 3.23 |
| --- | --- | --- |
| Bibliothèque C | glibc | musl |
| Image de base | environ 100 Mo | quelques Mo |
| Installer un paquet | `apt-get install -y --no-install-recommends`, puis `rm -rf /var/lib/apt/lists/*` | `apk add --no-cache` |
| Shell | bash disponible | ash (BusyBox), pas de bash |
| Paquets PHP et MariaDB | `php8.2-fpm`, `mariadb-server` (PHP 8.2 et MariaDB 10.11 sur bookworm) | `php8x-fpm`, `mariadb` : la version est dans le nom, cherche avec `apk search` |
| Point d'attention | image plus lourde, build plus long | les paquets PHP vivent en général dans `community`, plus maintenu sur la 3.23 ; binaires glibc parfois incompatibles |

Pour débuter, Debian est le plus simple : paquets figés, noms prévisibles, documentation abondante. Alpine donne des images minuscules, au prix d'un peu d'adaptation. Les extraits de ce cours utilisent Debian 12 ; l'équivalent Alpine est signalé quand il diffère.

## Docker Compose et docker-compose.yml

Docker Compose décrit toute la pile (services, réseau, volumes, secrets) dans un fichier YAML et la démarre avec une seule commande : `docker compose up`.

Utilise la commande moderne `docker compose`, avec un espace. L'ancien `docker-compose` avec un tiret est abandonné, et la clé `version:` en tête de fichier est obsolète : n'en mets pas.

### Les commandes à connaître

| Commande | Effet |
| --- | --- |
| `docker compose up -d --build` | Construit les images si besoin, crée et démarre les conteneurs en arrière-plan. |
| `docker compose down` | Arrête et supprime les conteneurs et le réseau ; les volumes restent. |
| `docker compose down -v` | Fait pareil et supprime aussi les volumes déclarés. |
| `docker compose ps` | Liste les services et leur état. |
| `docker compose logs -f nginx` | Suit les journaux d'un service. |
| `docker compose exec wordpress sh` | Ouvre un shell dans un conteneur qui tourne. |
| `docker compose build --no-cache` | Reconstruit les images sans utiliser le cache. |
| `docker compose config` | Affiche le fichier après remplacement des variables : utile pour déboguer. |

Ton `Makefile` les appelle avec l'option `-f srcs/docker-compose.yml`, puisque le fichier n'est pas à la racine du dépôt.

### Le fichier du projet

```yaml
services:
  mariadb:
    build: ./requirements/mariadb
    image: mariadb:1.0
    container_name: mariadb
    restart: unless-stopped
    env_file: .env
    secrets:
      - db_password
      - db_root_password
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - inception
    healthcheck:
      test: ["CMD", "mariadb-admin", "ping", "--silent"]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 10s

  wordpress:
    build: ./requirements/wordpress
    image: wordpress:1.0
    container_name: wordpress
    restart: unless-stopped
    env_file: .env
    secrets:
      - db_password
      - wp_admin_password
      - wp_user_password
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - inception
    depends_on:
      mariadb:
        condition: service_healthy

  nginx:
    build: ./requirements/nginx
    image: nginx:1.0
    container_name: nginx
    restart: unless-stopped
    env_file: .env
    ports:
      - "443:443"
    volumes:
      - wordpress_data:/var/www/html:ro
    networks:
      - inception
    depends_on:
      - wordpress

networks:
  inception:
    driver: bridge

volumes:
  mariadb_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /home/${LOGIN}/data/mariadb
  wordpress_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /home/${LOGIN}/data/wordpress

secrets:
  db_password:
    file: ../secrets/db_password.txt
  db_root_password:
    file: ../secrets/db_root_password.txt
  wp_admin_password:
    file: ../secrets/wp_admin_password.txt
  wp_user_password:
    file: ../secrets/wp_user_password.txt
```

### Ce qu'il faut remarquer

- `build:` + `image:` : l'image est construite depuis ton Dockerfile puis nommée comme le service, avec un tag explicite, jamais `latest`.
- `restart: unless-stopped` relance le conteneur après un crash.
- `env_file: .env` injecte les variables du `.env` dans le conteneur. Le même `.env`, lu automatiquement par Compose, remplit aussi les `${LOGIN}` du fichier.
- `ports` n'apparaît que sur nginx : c'est la seule porte d'entrée.
- `networks:` est déclaré en bas et chaque service s'y connecte ; ni `network_mode: host`, ni `links:`.
- Les volumes nommés sont déclarés en bas avec `driver_opts` (voir le chapitre sur le stockage) ; les secrets viennent de fichiers (voir le chapitre sur les secrets).
- `depends_on` avec `service_healthy` fait attendre WordPress jusqu'à ce que MariaDB réponde, sans boucle ni `sleep`.
- Compose préfixe les noms de réseau et de volume par celui du projet, ici le dossier `srcs` : `docker volume ls` affichera `srcs_mariadb_data`.

## Daemons, PID 1 et « hacky patches »

Dans un conteneur, le service est le processus PID 1 et il doit rester au premier plan : quand il s'arrête, le conteneur s'arrête avec lui.

### Qu'est-ce qu'un daemon ?

Un daemon est un programme qui tourne en continu, en arrière-plan et sans terminal : nginx, php-fpm, mariadbd, sshd, dockerd. Le « d » final est une convention.

Sur un serveur classique, le daemon se détache lui-même : il se duplique, quitte le terminal, et un superviseur comme `systemd` le surveille et le relance. C'est un bon modèle sur un serveur. Dans un conteneur, c'est un piège : Docker ne surveille qu'un seul processus, PID 1. S'il se détache et quitte, Docker conclut que le service est terminé et arrête le conteneur.

Docker joue lui-même le rôle de superviseur : il relance (`restart:`) et il collecte les journaux (`docker logs`). Il faut donc lancer chaque daemon au premier plan.

| Service | À éviter (détaché ou via un intermédiaire) | À utiliser (premier plan) |
| --- | --- | --- |
| NGINX | `nginx` seul, `service nginx start` | `nginx -g 'daemon off;'` |
| php-fpm | `php-fpm8.2` seul | `php-fpm8.2 -F` |
| MariaDB | `service mariadb start`, `mysqld_safe` (un script qui devient PID 1 à la place de MariaDB) | `mariadbd --user=mysql` |

### PID 1 : le processus qui porte le conteneur

PID 1 a trois propriétés particulières sous Linux.

1. **Sa mort arrête tout.** Quand PID 1 se termine, le noyau tue les autres processus du conteneur.
2. **Il ignore les signaux par défaut.** Un `SIGTERM` n'a d'effet sur PID 1 que si le programme a installé un gestionnaire. `docker stop` envoie `SIGTERM`, attend 10 secondes, puis envoie `SIGKILL`.
3. **Il doit ramasser les orphelins.** Les processus enfants terminés dont le parent a disparu restent des zombies si PID 1 ne les récupère pas.

NGINX, php-fpm et MariaDB installent leurs gestionnaires de signaux : s'ils sont eux-mêmes PID 1, `docker stop` les arrête proprement, base de données comprise. Si PID 1 est un shell qui a lancé le service comme enfant, le shell ne transmet pas le signal : tu attends 10 secondes, puis le service est tué brutalement.

### La bonne façon de lancer un service

Le motif du projet : `ENTRYPOINT` = ton script d'initialisation, `CMD` = le daemon au premier plan. Le script se termine par `exec "$@"`.

```dockerfile
COPY tools/entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["nginx", "-g", "daemon off;"]
```

```sh
#!/bin/sh
set -e

# initialisation : configuration, certificat, base de données...

exec "$@"
```

`"$@"` représente le `CMD`. `exec` remplace le shell par ce programme : le daemon hérite de PID 1 et reçoit directement les signaux.

Pour vérifier qui est PID 1 dans un conteneur :

```sh
docker exec nginx cat /proc/1/cmdline | tr '\0' ' '
```

Tu dois y lire le daemon lui-même, jamais `sh`, `bash` ou `tail`.

### Les « hacky patches » interdits

| Bidouille | Ce qu'elle fait | Pourquoi c'est une mauvaise idée |
| --- | --- | --- |
| `tail -f /dev/null` | Garde le conteneur allumé artificiellement. | Le service n'est plus PID 1 ; s'il plante, le conteneur reste « vivant » et `restart:` ne se déclenche jamais. |
| `sleep infinity` | Même effet. | Même problème. |
| `while true; do sleep 1; done` | Boucle sans fin. | Consomme du processeur, ignore les signaux et cache l'état réel du service. |
| `bash` ou `sh` comme commande finale | Occupe le conteneur avec un shell. | Sans terminal, il quitte aussitôt ; avec un terminal, il ne sert aucun service. |

La règle vise aussi les scripts d'entrée : aucune commande lancée par un ENTRYPOINT ne doit boucler à l'infini. Pour attendre MariaDB, n'écris pas de boucle : utilise `depends_on` avec un `healthcheck`.

### Redémarrage après un crash

Le sujet exige que les conteneurs redémarrent après un crash. C'est le rôle de `restart:` dans le fichier Compose.

| Politique | Comportement |
| --- | --- |
| `no` | Ne redémarre jamais (valeur par défaut). |
| `on-failure` | Redémarre seulement si le code de sortie n'est pas 0 ; on peut limiter les essais (`on-failure:5`). |
| `always` | Redémarre toujours ; un conteneur arrêté à la main repart quand le démon Docker redémarre. |
| `unless-stopped` | Comme `always`, mais un conteneur arrêté à la main reste arrêté. |

`unless-stopped` ou `always` conviennent. Le mécanisme ne marche que si le service est vraiment PID 1 : c'est sa mort qui déclenche le redémarrage.

Pour tester, tue le processus principal depuis la machine hôte, puis lis le compteur de redémarrages :

```sh
sudo kill -9 $(docker inspect -f '{{.State.Pid}}' nginx)
docker inspect -f '{{.RestartCount}}' nginx
docker ps
```

Un `docker stop` est un arrêt manuel, pas un crash : il ne déclenche pas la politique.

## Réseau : bridge vs host

Un réseau bridge isole tes conteneurs dans un réseau virtuel privé avec un DNS interne ; le réseau host supprime cette isolation, et le sujet l'interdit.

| Critère | Réseau bridge (celui du projet) | Réseau host (interdit) |
| --- | --- | --- |
| Pile réseau | une pile par conteneur, reliées par un pont virtuel | celle de la machine hôte, partagée |
| Adresse IP | une IP privée par conteneur | celle de l'hôte |
| Noms de services | les conteneurs se joignent par leur nom (`mariadb`) | aucune résolution de nom |
| Ports | joignables de l'extérieur seulement s'ils sont publiés avec `ports:` | tout port ouvert dans le conteneur l'est sur l'hôte |
| Isolation | oui | aucune |

Sont interdits : `network_mode: host`, `--network host`, `--link` et `links:`. La clé `networks:` doit au contraire figurer dans le fichier Compose.

### Le DNS interne

Sur un réseau que tu déclares toi-même, Docker fournit un DNS intégré : `mariadb` désigne l'adresse du conteneur mariadb. C'est ce qui permet à WordPress de se connecter avec `--dbhost=mariadb:3306` et à NGINX d'écrire `fastcgi_pass wordpress:9000;`.

Sur le réseau `bridge` créé par défaut, cette résolution par nom n'existe pas. C'est pour cela que le projet déclare un réseau nommé.

### Les anciens liens : `--link` et `links:`

Avant les réseaux nommés, `--link` inscrivait le nom d'un autre conteneur dans `/etc/hosts` et ajoutait des variables d'environnement. Ce mécanisme est abandonné : un réseau nommé le remplace.

### Ports publiés et ports exposés

- `ports: "443:443"` publie le port 443 du conteneur sur le port 443 de la machine hôte : c'est ce qui rend le service joignable de l'extérieur. Seul nginx en a besoin.
- `EXPOSE` dans un Dockerfile et `expose:` dans Compose ne font que documenter un port ; ils ne publient rien.
- Dans un même réseau, tous les ports d'un conteneur sont joignables par les autres conteneurs. Le port 9000 de php-fpm et le port 3306 de MariaDB restent donc invisibles depuis l'extérieur : NGINX est bien la seule porte d'entrée.

### Vérifier

```sh
docker network ls
docker network inspect srcs_inception
docker exec wordpress getent hosts mariadb
docker ps
```

- `getent hosts mariadb` doit afficher l'adresse IP du conteneur mariadb.
- `docker ps` ne doit montrer un port publié (`0.0.0.0:443->443/tcp`) que sur nginx.
- Depuis l'hôte, `curl -k https://<login>.42.fr` répond ; `curl http://<login>.42.fr` (port 80) et une connexion au port 3306 doivent échouer.

## Stockage : volumes nommés vs bind mounts

Le système de fichiers d'un conteneur disparaît avec lui ; tes deux volumes nommés conservent la base et le site, et leurs données atterrissent dans `/home/<login>/data`.

### Pourquoi des volumes

La couche inscriptible d'un conteneur est supprimée avec lui : `docker rm`, `docker compose down`, reconstruction. Sans volume, tu perdrais la base de données et les fichiers WordPress à chaque reconstruction.

### Volume nommé, bind mount, tmpfs

| Critère | Volume nommé | Bind mount | tmpfs |
| --- | --- | --- | --- |
| Défini par | un nom (`mariadb_data`) | un chemin de l'hôte | aucun chemin |
| Géré par | Docker (`docker volume ...`) | toi | le noyau, en mémoire |
| Emplacement par défaut | `/var/lib/docker/volumes/<nom>/_data` | exactement le chemin donné | la mémoire vive |
| Contenu initial | copié depuis l'image au premier montage si le volume est vide | le dossier de l'hôte masque le contenu de l'image | vide |
| Dépendance à l'hôte | aucune arborescence imposée | un chemin précis de l'hôte | aucune |
| Cycle de vie | survit au conteneur ; supprimé par `down -v` ou `docker volume rm` | Docker ne supprime jamais le dossier de l'hôte | disparaît à l'arrêt |
| Dans le projet | **exigé** pour la base et le site | interdit pour ces deux stockages | non utilisé |

### L'astuce du sujet : un volume nommé qui vit dans /home/login/data

Le sujet veut des volumes nommés, visibles avec `docker volume ls`, dont les données sont dans `/home/<login>/data`. Un volume nommé ordinaire range ses données sous `/var/lib/docker/volumes/`. Pour changer l'emplacement, on passe des options au pilote `local` :

```yaml
volumes:
  mariadb_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /home/${LOGIN}/data/mariadb
```

Docker garde un vrai volume nommé : il a un nom et `docker volume inspect` le décrit. Le pilote `local` monte simplement le dossier `device` à la place de son dossier par défaut. Dans le service, tu écris seulement `mariadb_data:/var/lib/mysql`, comme pour n'importe quel volume nommé.

Quatre pièges à connaître :

1. Le dossier `device` doit exister avant `docker compose up`, sinon Docker échoue. Ton `Makefile` fait un `mkdir -p` des deux dossiers.
2. Les fichiers appartiennent à l'utilisateur du conteneur (`mysql`, `www-data`) : il faut `sudo` pour les supprimer depuis l'hôte.
3. `docker compose down -v` supprime le volume Docker mais pas le contenu du dossier de l'hôte. Pour repartir de zéro, vide aussi `/home/<login>/data/mariadb` et `/home/<login>/data/wordpress`.
4. Ne compte pas sur la copie du contenu de l'image : tes scripts d'entrée créent la base ou téléchargent WordPress quand le dossier est vide.

### Qui monte quoi

| Volume | Monté dans | Par |
| --- | --- | --- |
| `mariadb_data` | `/var/lib/mysql` | mariadb |
| `wordpress_data` | `/var/www/html` | wordpress (lecture et écriture) et nginx (`:ro`, lecture seule) |

NGINX a besoin des fichiers du site pour servir les images, les feuilles de style et les scripts, et pour dire à php-fpm quel fichier PHP exécuter.

### Vérifier

```sh
docker volume ls
docker volume inspect srcs_wordpress_data
ls -al /home/<login>/data/wordpress
```

Dans la sortie de `docker volume inspect`, cherche le pilote `local` et les `Options` : `device` pointe vers `/home/<login>/data/wordpress` et `o` vaut `bind`.

## Secrets vs variables d'environnement

Une variable d'environnement est visible par quiconque inspecte le conteneur ; un secret Docker est un fichier lisible seulement dans `/run/secrets/`. Le sujet impose un fichier `.env` et recommande fortement les secrets pour tout ce qui est confidentiel.

### Ce que chacun expose

| Critère | Variable d'environnement | Secret Docker |
| --- | --- | --- |
| Forme | variable du processus | fichier monté en lecture seule dans `/run/secrets/<nom>` |
| Visible avec `docker inspect` | oui | non |
| Visible avec `env` ou `/proc/<pid>/environ` | oui | non |
| Héritée par les processus enfants | oui | non |
| Lisible dans l'image si elle est posée par `ENV` ou `ARG` | oui, avec `docker history` | jamais : monté à l'exécution |
| Rôle dans le projet | configuration non sensible | mots de passe |

### Qui range quoi

| Donnée | Où | Pourquoi |
| --- | --- | --- |
| Nom de domaine, nom de la base, noms d'utilisateurs, e-mails, titre du site | `srcs/.env` | pas confidentiel, pratique à modifier |
| Mots de passe de la base, de root, de l'administrateur et de l'utilisateur WordPress | fichiers dans `secrets/` | confidentiel |

### Le .env joue deux rôles

1. Compose le lit automatiquement pour remplacer `${LOGIN}` et les autres variables écrites dans `docker-compose.yml`.
2. `env_file: .env` copie ses lignes comme variables d'environnement dans le conteneur.

```sh
# srcs/.env
LOGIN=wil
DOMAIN_NAME=wil.42.fr

MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser

WP_TITLE=Inception
WP_ADMIN_USER=wil_boss
WP_ADMIN_EMAIL=wil@example.com
WP_USER=wil_author
WP_USER_EMAIL=author@example.com
```

`WP_ADMIN_USER` ne doit contenir aucune variante de « admin » ou « administrator ».

### Déclarer et lire un secret

```yaml
services:
  mariadb:
    secrets:
      - db_password

secrets:
  db_password:
    file: ../secrets/db_password.txt
```

Dans le conteneur, le secret est le fichier `/run/secrets/db_password`. Ton script d'entrée le lit au démarrage :

```sh
DB_PASSWORD="$(cat /run/secrets/db_password)"
```

Le mot de passe n'apparaît donc ni dans le Dockerfile ni dans l'environnement du conteneur. N'affiche jamais cette variable avec `echo` : elle finirait dans `docker logs`.

Avec Compose seul, un secret est un fichier de l'hôte monté dans le conteneur ; il n'est pas chiffré. Son intérêt est de ne figurer ni dans l'environnement ni dans l'image. Docker Swarm va plus loin : il chiffre les secrets au repos et les livre en mémoire.

### Garder les secrets hors de Git

Le sujet est net : tout identifiant, clé d'API ou mot de passe trouvé dans le dépôt, hors secrets correctement configurés, fait échouer le projet.

- Ajoute `.env` et `secrets/` au fichier `.gitignore`, et versionne un `srcs/.env.example` qui ne contient que des valeurs factices.
- Vérifie l'historique, pas seulement l'état courant : un mot de passe commité puis supprimé reste visible dans `git log -p`. Cherche-le avec `git log -p | grep -i password`.
- Si un secret a fuité, change-le, puis nettoie l'historique ou repars d'un dépôt propre.
- Donne des droits stricts aux fichiers : `chmod 600 secrets/*`.

```gitignore
.env
secrets/
```

## Service 1 : NGINX avec TLS 1.2 ou 1.3

NGINX est la seule porte d'entrée de la pile : il reçoit le HTTPS sur le port 443, sert les fichiers statiques du site et transmet les pages PHP à php-fpm.

### TLS en trois idées

- **Chiffrement :** personne entre le navigateur et NGINX ne peut lire le trafic.
- **Authentification :** le certificat prouve que le serveur est bien celui du domaine demandé.
- **Intégrité :** toute modification en route est détectée.

SSL et les versions 1.0 et 1.1 de TLS sont dépréciées. Le sujet n'accepte que TLS 1.2 et TLS 1.3, la plus récente.

Le domaine `<login>.42.fr` n'existe pas sur Internet : aucune autorité de certification ne peut signer ton certificat. Tu le génères toi-même avec OpenSSL (certificat auto-signé). Le navigateur affiche alors un avertissement que tu acceptes une fois ; `curl -k` l'ignore.

### Le chemin d'une requête

1. Le navigateur résout `<login>.42.fr` grâce à `/etc/hosts`, puis ouvre une connexion TLS sur le port 443.
2. NGINX déchiffre la requête. Pour une image ou une feuille de style, il lit le fichier dans `/var/www/html` et répond.
3. Pour un fichier `.php`, NGINX ne sait pas l'exécuter : il le transmet à `wordpress:9000` avec le protocole FastCGI.
4. php-fpm exécute le code, interroge MariaDB, puis renvoie la page à NGINX, qui la chiffre vers le navigateur.

### Les trois fichiers

Le Dockerfile (`srcs/requirements/nginx/Dockerfile`) :

```dockerfile
FROM debian:bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends nginx openssl gettext-base \
 && rm -rf /var/lib/apt/lists/*

COPY conf/nginx.conf.template /etc/nginx/templates/nginx.conf.template
COPY tools/entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 443
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["nginx", "-g", "daemon off;"]
```

Le script d'entrée (`tools/entrypoint.sh`) :

```sh
#!/bin/sh
set -e

SSL_DIR=/etc/nginx/ssl
mkdir -p "$SSL_DIR"

if [ ! -f "$SSL_DIR/server.crt" ]; then
    openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
        -keyout "$SSL_DIR/server.key" \
        -out "$SSL_DIR/server.crt" \
        -subj "/C=FR/O=42/CN=${DOMAIN_NAME}"
fi

envsubst '${DOMAIN_NAME}' < /etc/nginx/templates/nginx.conf.template > /etc/nginx/nginx.conf

exec "$@"
```

La configuration (`conf/nginx.conf.template`) :

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /dev/stderr warn;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    access_log /dev/stdout;

    server {
        listen 443 ssl;
        server_name ${DOMAIN_NAME};

        ssl_certificate     /etc/nginx/ssl/server.crt;
        ssl_certificate_key /etc/nginx/ssl/server.key;
        ssl_protocols       TLSv1.2 TLSv1.3;

        root  /var/www/html;
        index index.php;

        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        location ~ \.php$ {
            include fastcgi_params;
            fastcgi_pass wordpress:9000;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
}
```

### Ce qu'il faut remarquer

- `daemon off;` garde NGINX au premier plan : il est PID 1.
- `ssl_protocols TLSv1.2 TLSv1.3;` est la ligne que l'évaluateur cherchera.
- Un seul `listen`, sur 443 : le port 80 n'est pas ouvert.
- `fastcgi_pass wordpress:9000;` : le nom `wordpress` est résolu par le DNS du réseau Docker.
- NGINX et WordPress montent le même volume au même chemin `/var/www/html` : `SCRIPT_FILENAME` désigne un fichier que php-fpm doit retrouver au même endroit.
- NGINX ne lit pas les variables d'environnement dans sa configuration : `envsubst` remplace `${DOMAIN_NAME}` avant le lancement, et seulement cette variable, pour laisser `$uri` et les autres intactes.
- Le certificat est créé au premier démarrage : la clé privée ne reste pas figée dans une couche de l'image.
- Les journaux vont sur `/dev/stdout` et `/dev/stderr`, donc dans `docker logs`.
- Sur Alpine : `apk add --no-cache nginx openssl gettext`, et `user nginx;` dans la configuration.

### Vérifier

```sh
docker exec nginx nginx -t
curl -kI https://<login>.42.fr
nmap --script ssl-enum-ciphers -p 443 <login>.42.fr
curl -I http://<login>.42.fr
```

- `nginx -t` confirme que la syntaxe de la configuration est correcte.
- `curl -kI` doit renvoyer une réponse HTTP en HTTPS (200 ou 302).
- `nmap` liste les versions acceptées : seules `TLSv1.2` et `TLSv1.3` doivent apparaître.
- La dernière commande doit échouer : rien n'écoute sur le port 80.
- `openssl s_client -connect <login>.42.fr:443 -tls1_2` ouvre une session en TLS 1.2 ; avec `-tls1_3`, en TLS 1.3.

## Service 2 : WordPress + php-fpm

Ce conteneur exécute php-fpm, qui fait tourner le code PHP de WordPress à la demande de NGINX ; WordPress est téléchargé et installé au premier démarrage avec wp-cli.

### Les trois briques

- **WordPress** est l'application PHP, dont les fichiers vivent dans `/var/www/html`.
- **php-fpm** est un processus maître qui gère un groupe de processus de travail exécutant le PHP. Il écoute en TCP sur le port 9000 et parle FastCGI.
- **wp-cli** est un outil en ligne de commande qui installe et configure WordPress sans passer par l'assistant web.

### Les trois fichiers

Le Dockerfile (`srcs/requirements/wordpress/Dockerfile`) :

```dockerfile
FROM debian:bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      php8.2-fpm php8.2-cli php8.2-mysql php8.2-curl php8.2-gd \
      php8.2-mbstring php8.2-xml php8.2-zip php8.2-intl \
      curl ca-certificates mariadb-client \
 && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL -o /usr/local/bin/wp \
      https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar \
 && chmod +x /usr/local/bin/wp \
 && mkdir -p /run/php /var/www/html \
 && sed -i 's|^error_log = .*|error_log = /proc/self/fd/2|' /etc/php/8.2/fpm/php-fpm.conf

COPY conf/www.conf /etc/php/8.2/fpm/pool.d/www.conf
COPY tools/entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

WORKDIR /var/www/html
EXPOSE 9000
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["php-fpm8.2", "-F"]
```

La configuration du groupe de processus (`conf/www.conf`) :

```ini
[www]
user = www-data
group = www-data
listen = 9000
pm = dynamic
pm.max_children = 10
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
catch_workers_output = yes
```

Le script d'entrée (`tools/entrypoint.sh`) :

```sh
#!/bin/sh
set -e

DB_PASSWORD="$(cat /run/secrets/db_password)"
WP_ADMIN_PASSWORD="$(cat /run/secrets/wp_admin_password)"
WP_USER_PASSWORD="$(cat /run/secrets/wp_user_password)"

cd /var/www/html

if [ ! -f wp-load.php ]; then
    wp core download --allow-root
fi

if [ ! -f wp-config.php ]; then
    wp config create --allow-root \
        --dbname="$MYSQL_DATABASE" --dbuser="$MYSQL_USER" \
        --dbpass="$DB_PASSWORD" --dbhost=mariadb:3306
fi

if ! wp core is-installed --allow-root; then
    wp core install --allow-root \
        --url="https://$DOMAIN_NAME" --title="$WP_TITLE" \
        --admin_user="$WP_ADMIN_USER" --admin_password="$WP_ADMIN_PASSWORD" \
        --admin_email="$WP_ADMIN_EMAIL" --skip-email
fi

if ! wp user get "$WP_USER" --allow-root > /dev/null 2>&1; then
    wp user create "$WP_USER" "$WP_USER_EMAIL" --allow-root \
        --role=author --user_pass="$WP_USER_PASSWORD"
fi

chown -R www-data:www-data /var/www/html

exec "$@"
```

### Ce qu'il faut remarquer

- `php-fpm8.2 -F` garde php-fpm au premier plan : il est PID 1.
- `listen = 9000` remplace le socket Unix proposé par Debian. NGINX est dans un autre conteneur et joint php-fpm par le réseau, donc en TCP.
- `mkdir -p /run/php` est indispensable : php-fpm y écrit son fichier PID et refuse de démarrer sans ce dossier.
- Les quatre tests `if` rendent le script répétable. Après un crash et un redémarrage, il ne réinstalle rien et ne recrée pas les utilisateurs.
- `chown` donne les fichiers à `www-data`, l'utilisateur des processus de travail : sans lui, WordPress ne peut pas écrire (téléversements, extensions).
- Le mot de passe de la base finit en clair dans `wp-config.php`, dans le volume sur l'hôte. C'est le fonctionnement normal de WordPress, et ce fichier n'est pas dans Git.
- `--url` doit correspondre exactement à l'adresse que tu tapes dans le navigateur, sinon WordPress redirige vers la mauvaise adresse.
- Il faut deux utilisateurs : l'administrateur (son nom ne contient pas « admin ») et un auteur.

### Vérifier

```sh
docker exec wordpress wp user list --allow-root
docker exec wordpress cat /proc/1/cmdline | tr '\0' ' '
docker compose -f srcs/docker-compose.yml logs wordpress
```

- `wp user list` doit montrer deux comptes, dont un seul avec le rôle administrator.
- Dans le navigateur, `https://<login>.42.fr` affiche le site et `https://<login>.42.fr/wp-admin` la page de connexion.
- « Error establishing a database connection » signale un mauvais hôte (`mariadb`), un mauvais mot de passe ou un utilisateur SQL qui n'a pas le droit de se connecter depuis un autre conteneur.

## Service 3 : MariaDB

MariaDB stocke tout ce qui n'est pas un fichier : articles, pages, commentaires, comptes et réglages de WordPress. Ce conteneur ne contient que lui.

MariaDB est un système de base de données relationnelle (des tables interrogées en SQL), né d'une copie de MySQL. Ses commandes restent compatibles, d'où des outils qui s'appellent encore `mysql`.

### Les trois fichiers

Le Dockerfile (`srcs/requirements/mariadb/Dockerfile`) :

```dockerfile
FROM debian:bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends mariadb-server mariadb-client \
 && rm -rf /var/lib/apt/lists/* \
 && mkdir -p /run/mysqld \
 && chown mysql:mysql /run/mysqld

COPY conf/50-server.cnf /etc/mysql/mariadb.conf.d/50-server.cnf
COPY tools/entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 3306
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["mariadbd", "--user=mysql"]
```

La configuration (`conf/50-server.cnf`) :

```ini
[mysqld]
user         = mysql
bind-address = 0.0.0.0
port         = 3306
datadir      = /var/lib/mysql
socket       = /run/mysqld/mysqld.sock
```

Le script d'entrée (`tools/entrypoint.sh`) :

```sh
#!/bin/sh
set -e

DB_ROOT_PASSWORD="$(cat /run/secrets/db_root_password)"
DB_PASSWORD="$(cat /run/secrets/db_password)"

mkdir -p /run/mysqld
chown -R mysql:mysql /run/mysqld /var/lib/mysql

if [ ! -d /var/lib/mysql/mysql ]; then
    mariadb-install-db --user=mysql --datadir=/var/lib/mysql > /dev/null
fi

if [ ! -d "/var/lib/mysql/${MYSQL_DATABASE}" ]; then
    mariadbd --user=mysql --bootstrap << EOF
FLUSH PRIVILEGES;
CREATE DATABASE IF NOT EXISTS ${MYSQL_DATABASE};
CREATE USER IF NOT EXISTS '${MYSQL_USER}'@'%' IDENTIFIED BY '${DB_PASSWORD}';
GRANT ALL PRIVILEGES ON ${MYSQL_DATABASE}.* TO '${MYSQL_USER}'@'%';
ALTER USER 'root'@'localhost' IDENTIFIED BY '${DB_ROOT_PASSWORD}';
FLUSH PRIVILEGES;
EOF
fi

exec "$@"
```

### Ce qu'il faut remarquer

- `mariadbd --user=mysql` lance le serveur lui-même, au premier plan. Ni `service`, ni `mysqld_safe`. Grâce à `exec`, il est PID 1.
- `bind-address = 0.0.0.0` est indispensable : Debian n'écoute par défaut que sur `127.0.0.1`, et WordPress, dans un autre conteneur, ne pourrait pas se connecter. Le port 3306 n'est pourtant pas publié sur la machine hôte.
- `mariadb-install-db` prépare le dossier de données quand le volume est vide. `--bootstrap` exécute du SQL sans démarrer le serveur complet : pas de processus en arrière-plan, pas de boucle d'attente.
- Le test sur le dossier de la base rend l'initialisation répétable : elle ne s'exécute qu'au premier démarrage.
- Le premier `FLUSH PRIVILEGES;` est nécessaire en mode bootstrap pour charger les tables de droits avant `CREATE USER`.
- Deux comptes SQL : `root`, avec son propre mot de passe, et l'utilisateur de WordPress, dont les droits se limitent à sa base. C'est le principe du moindre privilège.
- Le nom de la base doit être simple (lettres, chiffres, `_`), car il n'est pas entouré de guillemets inverses.
- Le dossier du volume appartient à root sur l'hôte : le `chown` du script le confie à `mysql`.
- L'attente de MariaDB par WordPress est assurée par le `healthcheck` du fichier Compose, qui s'appuie sur `mariadb-admin ping`.

### Vérifier

```sh
docker exec -it mariadb mariadb -u root -p
```

Puis, à l'invite SQL :

```sql
SHOW DATABASES;
SELECT user, host FROM mysql.user;
SELECT user_login FROM wordpress.wp_users;
```

- `SHOW DATABASES;` doit lister la base de WordPress.
- `mysql.user` doit contenir l'utilisateur SQL de WordPress.
- `wp_users` montre les deux comptes WordPress.
- `ls /home/<login>/data/mariadb` sur l'hôte doit montrer le dossier de la base : c'est la preuve que le volume contient les données.
