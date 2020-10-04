* Docker is a containerization program. It runs software on top of the host os instead of a hypervisor and another os.\
* Some commands to know:
* docker ps - shows running containers
* docker-compose up - starts the docker yaml file in the current directory. If -d is added it is run as a daemon
* docker-compose down -v turns off docker containers and destroys volumes attached to them
* docker exec -it (container name) /bin/bash - starts a bash session on the container. Essentially drops you to terminal in it.
