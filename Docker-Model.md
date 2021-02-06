# Docker containers

The WICEN dmr deployment is done as a set of docker containers. Each container represents a piece of the solution, several other combinations were tested including running all apps on a single server, kubernetes deployment, multiple nodes in a docker swarm.

The current build is

* ipscbridge
* dmrmonitor
* dmrparrot
* hbbridge
* hblink3

Each of these containers is built on another container layer.

* dmrhblinkpy2 - minimal linux build for python 2 with ssl pieces
* hblinkpy3 - minimal build for python3 with ssl pieces

By creating these underlying layers the actual code deployment and container build for each of the dmrlink containers above is simplified.

The python software for each of the servers is held in github repositories. There is a small amount of code fixing and localisation to meet the needs of the wicen deployment. 

The docker containers are deployed using a docker-compose.yml file. This pulls the images from an Amazon Elastic Container Registry.
