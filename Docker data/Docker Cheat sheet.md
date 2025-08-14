Here's an optimized Docker cheat sheet where each command is **individually click-to-copy** with clear explanations in Obsidian/Markdown format:

```markdown
# Docker Cheat Sheet

## Container Basics
```sh
docker run <image> 
```
> *Run a new container from an image*

```sh
docker run -d <image>
```
> *Run container in detached (background) mode*

```sh
docker run -it <image> sh
```
> *Run interactive shell in container*

```sh
docker ps
```
> *List running containers*

```sh
docker ps -a
```
> *List all containers (including stopped)*

```sh
docker stop <container>
```
> *Stop a running container*

```sh
docker start <container>
```
> *Start a stopped container*

```sh
docker restart <container>
```
> *Restart a container*

```sh
docker rm <container>
```
> *Remove a stopped container*

```sh
docker rm -f <container>
```
> *Force remove a running container*

```sh
docker logs <container>
```
> *View container logs*

```sh
docker logs -f <container>
```
> *Follow live logs (like tail -f)*

## Image Management
```sh
docker images
```
> *List downloaded images*

```sh
docker pull <image>
```
> *Download an image from registry*

```sh
docker build -t <name> .
```
> *Build image from Dockerfile in current dir*

```sh
docker rmi <image>
```
> *Remove an image*

```sh
docker image prune
```
> *Remove unused images*

## Networking
```sh
docker run -p 8080:80 <image>
```
> *Map host port 8080 to container port 80*

```sh
docker network ls
```
> *List all networks*

```sh
docker network inspect <network>
```
> *Show network details*

## Volumes
```sh
docker volume ls
```
> *List volumes*

```sh
docker volume create <name>
```
> *Create new volume*

```sh
docker volume rm <volume>
```
> *Remove a volume*
```

**Usage in Obsidian:**
1. Each code block is individually copyable with one click
2. Descriptions appear as blockquotes underneath
3. Organized by category for quick reference
4. Clean markdown formatting

Tip: In Obsidian, you can add `%%` comments at the end of lines if you want to hide the descriptions in reading view while keeping them in edit view.