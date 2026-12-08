## Resources
[Docker lessons](https://www.stephane-robert.info/docs/conteneurs)
[Docker video](https://m.youtube.com/watch?v=pg19Z8LL06w&pp=ygUZY29udGFpbmVyIGRvY2tlciB0dXRvcmlhbA%3D%3D&ra=mv)

## Commands

If the user is not in the ``docker`` group, add ``sudo`` before each commands.

``` bash
# 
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

# exec a command in a container
docker exec <container name> <command>
```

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