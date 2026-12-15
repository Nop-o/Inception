## Resources
[Docker lessons](https://www.stephane-robert.info/docs/conteneurs)
[Docker video](https://m.youtube.com/watch?v=pg19Z8LL06w&pp=ygUZY29udGFpbmVyIGRvY2tlciB0dXRvcmlhbA%3D%3D&ra=mv)

## Commands

If the user is not in the ``docker`` group, add ``sudo`` before each commands.

``` bash
# launch/handle multiple containers
docker compose

# list all running processor, add -a to show all container 
docker ps

# download an image artifact from docker hub
docker pull <image>

# create a container with a specific port in background (-d)
docker run -d --name <container name> -p <machine port:image port> <image name: image version>

# list container logs
docker logs <container name>

# stop a container
docker stop <container name>

# destroy a stopped container
docker rm <container name>

# exec a processor to a running container
docker exec <container name> <command>

# create an image
docker build -t <build context dir> (-f)

# see the image logs
docker history <image>

# inspect a container
docker container inspect <container name>

# get which program is PID 1
docker exec <container> cat /proc/1/comm

# get container ports
docker port <container name>

# get files changed (A: added, C: changed, D: deleted)
docker diff <container name>

# copy a file or a dir
docker cp <container name>:<source path> <dest path>

# verify copy
docker exec <container name> cat <source path> | diff - <dest path>
```
Everything before the image name is for docker, the rest is for the launched program

Which deamon answer my request ? :
docker context show
docker context inspect --format '{{.Endpoints.docker.Host}}'

container status: created, running, paused, exited, restarting, removing and dead.


runtime:
Composé de 3 couches:
- dockerd + CLI: reçoit les commandes
- containerd: le daemon qui gère les conteneurs et appèle le daemon bas niveau
- runc: le second dameon qui communique avec le noyau et démarre les processeurs

image:
Composé de 2 éléments:
- couches: ensemble de fichiers ajoutés ou modifiés par rapport à la précédente. Elles sont empilés.
- config: variables d'environnement, commande par défaut, utilisateur,  labels et des paires clé-valeur de métadonnées


Docker contructer: Buildkit
garder en cache les dépendences: RUN --mount=type=cache,target=<dir>
.dockerignore: à la racine du projet

Dockerfile creation (5 steps):
- From: select the image base (alpine:3.24.3 hash -> minimal system)
ex: FROM alpine:3.24.3@sha256:be2656061b536c1883c4034790e21d0a09c5aaaf51968b89368a3c0371ea2c9a

- WORKDIR: create the work dir and goes inside
ex: WORKDIR /app

- RUN: execute a command during the construction and 
ex: RUN apk add --no-cache python3

- COPY: add extra files or dir for the build for more context. FIrst is source and second destination
ex: COPY . .

- CMD: register the default docker run command (can be replaced during )
ex: CMD ["python3", "bulletin.py"]



<!--
--rm: delete container when pid 1 stops
dockerd: docker deamon
-it: ajoute un terminal avec l'entrée standard
exit: quitter le terminal
$A: lighter docker ps listing
--memory: limit the memory used (ex: 256m -> Mo // g -> Giga)
--cpus: limit the max processing time (0.5 -> half of a heart)
-e <SETTING NAME>=<value>  OU --env-file <file>
-> printenv <SETTING NAME> OU docker container inspect <container name> --format '{{json .Config.Env}}'
-->

docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}}' essai-limites
### Docker error
If a docker command failed, docker run returns you it's exit code.
It stores it in ``$?`` variable. You can just echo the variable -> ```echo "exit error: $?"```.

Error list:
- 125: Docker error itself
- 126: The command exist but can't be used right now
- 127: The command doesn't exist



### NGINX
port: 443
reverse proxy

### Wordpress
port: 9000

### MariaDB
port 3306

## Script
notions: ENTRYPOINT et CMD


## Dockerfile

• FROM : définit l'image de base.
• WORKDIR : fixe le dossier de travail dans le conteneur.
• COPY : copie vos fichiers locaux vers l'image.
• CMD : indique la commande lancée au démarrage du