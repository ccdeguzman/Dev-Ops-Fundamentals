### Docker CLI Part I
Make sure Docker desktop is running.
```
docker pull ubuntu              <-- Pull Ubuntu image from Docker Hub

docker run ubuntu
```
Docker will also download an image if it does not exist when running `docker run 'IMAGE'` for example: `docker run nginx`
Docker will also create a new container whenever `docker run 'IMAGE'` and immediately starts it.

To run a container that has been created:
```
docker ps -a                    <-- Run this to list containers on your system (running or stopped)

--Then, copy the CONTAINER ID of desired container--

docker start 'CONTAINER ID'     <-- This will start the container

docker ps                       <-- List currently running container

--It should list the desired container--

docker ps --filter name='NAME'  <-- This will filter running containers using desired name. Helpful when there are many container that are running.
```
Stopping or removing ALL containers:
```

docker ps -q                    <-- This returns list of container IDs

docker stop $(docker ps -q)     <-- This will stop running containers

docker rm $(docker ps -q)       <-- This will remove running containers by docker ps -q, but Docker won't remove running containers unless they're stopped first
```
