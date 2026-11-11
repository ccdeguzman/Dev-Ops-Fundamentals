# Useful Commands
Commands to run for running docker

---

### Run Docker
Replace IMAGE with desired image.
`docker run IMAGE`

---

### Inspect Running Containers
- See all running container:
`docker ps`
- To see the container's log output:
Replace 'IMAGE' with actual IMAGE name
`docker logs IMAGE`
- Follow logs in real time:
`docker logs -f IMAGE`
- Press CTRL+C to stop following the logs

---

### Stop Docker
Replace NAME with name of the desired container
`docker stop NAME`
