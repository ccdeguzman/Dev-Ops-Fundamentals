# Running Containers
1. Run my first container
2. Understand the container lifecycle
    1. Discuss the different states a container can be in
    2. Understand which CLI commands result in which states
3. Explore the Docker CLI
    1. Demonstrate essential Docker CLI commands for managing containers and images
    2. Explain container behavior and Docker's management of short-lived vs. persistent containers
    3. Demonstrate commands for logging, running commands within containers, and executing shells.
    4. Introduce the Docker build process by creating a simple Dockerfile and building a custom Docker image.
4. Get help with the CLI

## Docker: Running My First Nginx Container
**Lab:** Running Nginx in Docker
**Exercise:** Creating and Managing an Nginx Container
**Hands-On Docker:** Nginx Web Server
### nginx
is a free, open-source high-performance HTTP web server, reverse proxy, load balancer, content cache, and mail proxy server.
```
docker pull nginx   <-- To download nginx image from Docker Hub

docker run nginx    <-- Starts an nginx container. You get to see container's logs in the terminal

docker run -d nginx <-- -d means container runs in DETACH mode

docker kill 'NAME'  <-- This immediately stops one or more running container. Replace 'NAME' with actual container name without the quotes

---Creates a container named web-server and runs it in the background. Maps host port 8080 to container port 80---
docker run -d -p 8080:80 --name web-server nginx

curl http://localhost:8080 OR go to the browser and search http://localhost:8080
CTRL+C to exit
```
