# Docker Advanced Essentials Guide 🐳

This guide expands on core containerization mechanics, engine optimization, security protocols, and production workflows.

## 1. The Full Lifecycle & Architecture
Docker isolates processes by combining specific Linux kernel features:
* **Docker Client:** The CLI tool you use to send commands to the system.
* **Docker Daemon:** The background service that manages images and containers.
* **Docker Registry:** Cloud storage (like Docker Hub) for distributing images.
* **Namespaces:** Provides isolation for file systems, networks, and processes.
* **Control Groups (cgroups):** Restricts physical resource usage (RAM, CPU).

## 2. Expanded Commands Cheat Sheet

### Image Management
* `docker build -t <name>:<tag> .` - Build a tagged image from local files.
* `docker build --no-cache -t <name> .` - Build an image from scratch without cache.
* `docker images` - List all downloaded and built local images.
* `docker rmi <image-id>` - Delete a specific local image.
* `docker image prune` - Delete all unused, dangling local images.
* `docker history <image-name>` - See the layers and build steps of an image.
* `docker save -o <file.tar> <image>` - Export an image to a tar archive file.
* `docker load -i <file.tar>` - Import an image from a tar archive file.

### Container Management
* `docker run -d -p 8080:80 <image>` - Run detached container with custom port mapping.
* `docker run --name <my-app> <image>` - Run a container with a custom name.
* `docker run --rm <image>` - Run a container and auto-delete it when it exits.
* `docker run -e MY_VAR=value <image>` - Inject custom environment variables.
* `docker ps` - List all currently active containers.
* `docker ps -a` - List all local containers regardless of status.
* `docker start <container-id>` - Start an existing stopped container.
* `docker stop <container-id>` - Gracefully stop a running container.
* `docker kill <container-id>` - Forcefully stop a running container immediately.
* `docker restart <container-id>` - Stop and immediately restart a container.
* `docker rm <container-id>` - Delete a specific stopped container.
* `docker rm -f $(docker ps -aq)` - Force delete every single local container.

### Volume and Network Storage
* `docker volume create <vol-name>` - Create a persistent volume managed by Docker.
* `docker volume ls` - List all persistent data volumes.
* `docker volume prune` - Delete all unattached data volumes safely.
* `docker run -v <vol-name>:/data <image>` - Mount a named volume to a path.
* `docker run -v $(pwd):/app <image>` - Mount your local working directory (Bind Mount).
* `docker network create <net-name>` - Create an isolated software network.
* `docker network ls` - List all local internal Docker networks.
* `docker run --network <net-name> <image>` - Connect a container to a specific network.

### Debugging and Operations
* `docker logs <container-id>` - View application output logs.
* `docker logs -f --tail 100 <id>` - Stream and follow the last 100 log lines.
* `docker exec -it <container-id> sh` - Open an interactive shell inside a container.
* `docker exec -it <container-id> bash` - Open a Bash shell (if available).
* `docker top <container-id>` - Display active processes running inside a container.
* `docker stats` - View live CPU, memory, and network usage metrics.
* `docker inspect <container-id>` - View low-level JSON details of an object.
* `docker port <container-id>` - View mapped port configurations.
* `docker cp <local-path> <id>:<path>` - Copy files from local machine into container.
* `docker cp <id>:<path> <local-path>` - Extract files from container to local machine.

### System Cleanup
* `docker system df` - Show disk space breakdown used by Docker components.
* `docker system prune` - Delete all unused containers, networks, and images.
* `docker system prune -a --volumes` - Complete wipe of all cached data and volumes.

## 3. Advanced Multi-Stage Dockerfile Template
Place a file named `Dockerfile` (no extension) in your project root to build secure, optimized production images:

```dockerfile
# --- Stage 1: Build and compile application ---
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# --- Stage 2: Final minimal production environment ---
FROM nginx:1.25-alpine
WORKDIR /usr/share/nginx/html

# Copy only compiled files from Stage 1 to reduce size
COPY --from=builder /app/dist .

EXPOSE 80
USER nginx
CMD ["nginx", "-g", "daemon off;"]
```

