# Commands
These are commands to reference when needed.

### WSL on Terminal
- List installed environments
`wsl -l -v`
- Set default wsl
Replace the NAME with one of the NAME listed in the installed environement:
`wsl --set-default NAME` OR `wsl -s NAME`
example: `wsl --set-default Ubuntu` OR `wsl -s Ubuntu`

### Docker Labspace
Temporary Lab Environment
1. Start the labspace:
Run the following command in your terminal:
`docker compose -p labspace -f oci://dockersamples/labspace-container-getting-started up -d`
2. Open your browser:
Go to http://localhost:3030 to access the lab environment.
3. Tear down the labspace when finished:
When you're done, stop and remove the lab environment with:
`docker compose -p labspace down`
This workflow lets you quickly launch a Docker lab environment for experimentation and learning.

### Inspect Running Containers
- See all running container:
`docker ps`
- To see the container's log output:
Replace 'IMAGE' with actual IMAGE name
`docker logs IMAGE`
- Follow logs in real time:
`docker logs -f IMAGE`
- Press CTRL+C to stop following the logs

### Stop and Remoce Containers
- Once done with container, stop it:
Replace 'IMAGE' with actual IMAGE name
`docker stop NAME`
The container still exists after being stopped-it's just not running anymore. Check with:
`docker ps -a`
The `-a` flag shows all containers, including stopped ones.
- To remove the container entirely:
`docker rm NAME` 