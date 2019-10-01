**Prerequisites**
* Docker version 17.06.2-ce or greater 
* Docker Compose version 1.14.0 or greater 
* Go programming language 1.9.x
* Node.js - version 8.9.x or greater (Node.js version 9.x is not supported at this time)
* Python 2.7

**Destroy the previous setups **
* docker kill $(docker ps -q)
* docker rm $(docker ps -aq)
* docker rmi $(docker images dev-* -q)
