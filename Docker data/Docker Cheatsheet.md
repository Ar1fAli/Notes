Of course! Here is a comprehensive Docker cheatsheet covering the most common commands and concepts, perfect for quick reference.

### Container Lifecycle & Management

These are the commands you'll use most frequently to run, inspect, and manage your containers.

|Command|Description|
|---|---|
|`docker run <image>`|Creates and starts a new container from an image.|
|`docker run -d <image>`|Runs the container in detached (background) mode.|
|`docker run -p <host_port>:<container_port> <image>`|Maps a port on the host to a port in the container.|
|`docker run --name <container_name> <image>`|Assigns a custom name to the container.|
|`docker run -it <image> /bin/sh`|Starts an interactive shell inside the container.|
|`docker run --rm <image>`|Automatically removes the container when it exits.|
|`docker run -v <host_path>:<container_path> <image>`|Mounts a host directory (volume) into the container.|
|`docker ps`|Lists all running containers.|
|`docker ps -a`|Lists all containers, including stopped ones.|
|`docker stop <container_id_or_name>`|Gracefully stops a running container.|
|`docker start <container_id_or_name>`|Starts a stopped container.|
|`docker restart <container_id_or_name>`|Restarts a container.|
|`docker rm <container_id_or_name>`|Removes a stopped container.|
|`docker rm -f <container_id_or_name>`|Force-removes a running container.|
|`docker logs <container_id_or_name>`|Fetches the logs of a container.|
|`docker logs -f <container_id_or_name>`|Follows the log output in real-time.|
|`docker exec -it <container_id_or_name> <command>`|Executes a command inside a running container.|
|`docker inspect <container_id_or_name>`|Displays low-level information about a container.|
|`docker kill <container_id_or_name>`|Immediately stops a container (sends `SIGKILL`).|

---

### Image Management

Commands for finding, building, and cleaning up Docker images.

|Command|Description|
|---|---|
|`docker images` or `docker image ls`|Lists all images on the host.|
|`docker pull <image_name>:<tag>`|Downloads an image from a registry (e.g., Docker Hub).|
|`docker build -t <image_name>:<tag> .`|Builds an image from a `Dockerfile` in the current directory.|
|`docker rmi <image_id_or_name>`|Removes an image.|
|`docker tag <source_image>:<tag> <target_image>:<tag>`|Creates a new tag for an existing image.|
|`docker push <repository>/<image_name>:<tag>`|Pushes an image to a remote registry.|
|`docker history <image_name>`|Shows the build history and layers of an image.|
|`docker login`|Logs in to a Docker registry.|
|`docker logout`|Logs out from a Docker registry.|

---

### Dockerfile Instructions

The most common instructions used inside a `Dockerfile`.

|Instruction|Description|
|---|---|
|`FROM <image>`|Sets the base image for subsequent instructions.|
|`WORKDIR /app`|Sets the working directory for `RUN`, `CMD`, `COPY`, etc.|
|`COPY <src> <dest>`|Copies new files or directories from the host into the container.|
|`ADD <src> <dest>`|Similar to `COPY`, but can also handle remote URLs and unpack tarballs.|
|`RUN <command>`|Executes any commands in a new layer on top of the current image.|
|`CMD ["executable", "param1"]`|Provides defaults for an executing container. Can be overridden from `docker run`.|
|`ENTRYPOINT ["executable", "param1"]`|Configures a container that will run as an executable. Harder to override than `CMD`.|
|`EXPOSE <port>`|Informs Docker that the container listens on the specified network ports at runtime.|
|`ENV <key>=<value>`|Sets a persistent environment variable.|
|`VOLUME ["/data"]`|Creates a mount point for externally mounted volumes.|

---

### Docker Compose

For defining and running multi-container Docker applications. These commands are run in the same directory as your `docker-compose.yml` file.

| Command                                        | Description                                                      |
| ---------------------------------------------- | ---------------------------------------------------------------- |
| `docker-compose up`                            | Creates and starts all services defined in `docker-compose.yml`. |
| `docker-compose up -d`                         | Creates and starts services in detached mode.                    |
| `docker-compose up --build`                    | Forces a rebuild of the images before starting services.         |
| `docker-compose down`                          | Stops and removes containers, networks, and default volumes.     |
| `docker-compose down -v`                       | Stops and removes containers, networks, AND named volumes.       |
| `docker-compose ps`                            | Lists the containers for the current project.                    |
| `docker-compose logs`                          | Displays logs from all services.                                 |
| `docker-compose logs -f <service_name>`        | Follows logs for a specific service.                             |
| `docker-compose exec <service_name> <command>` | Executes a command in a running service container.               |
| `docker-compose build`                         | Builds or rebuilds the images for services.                      |
| `docker-compose pull`                          | Pulls the latest images for the services.                        |
| `docker-compose restart`                       | Restarts all services.                                           |

---

### Volume & Network Management

For managing data persistence and container communication.

|Command|Description|
|---|---|
|**Volumes**||
|`docker volume create <volume_name>`|Creates a named volume.|
|`docker volume ls`|Lists all volumes.|
|`docker volume inspect <volume_name>`|Displays detailed information on a volume.|
|`docker volume rm <volume_name>`|Removes a volume.|
|**Networks**||
|`docker network create <network_name>`|Creates a new bridge network.|
|`docker network ls`|Lists all networks.|
|`docker network inspect <network_name>`|Displays detailed information on a network.|
|`docker network connect <network> <container>`|Connects a container to a network.|
|`docker network disconnect <network> <container>`|Disconnects a container from a network.|

---

### System & Cleanup

Commands to clean up your system and free up disk space. **Use with caution!**

|Command|Description|
|---|---|
|`docker system prune`|Removes all stopped containers, dangling images, and unused networks.|
|`docker system prune -a`|Removes all unused images (not just dangling ones) and all stopped containers.|
|`docker system prune --volumes`|Prunes volumes in addition to containers, images, and networks.|
|`docker system df`|Shows Docker disk usage.|
|`docker container prune`|Removes all stopped containers.|
|`docker image prune`|Removes all dangling images.|
|`docker volume prune`|Removes all unused local volumes.|
|`docker network prune`|Removes all unused networks.|