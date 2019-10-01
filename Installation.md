### Prerequisites
* Docker version 17.06.2-ce or greater 
* Docker Compose version 1.14.0 or greater 
* Go programming language 1.9.x
* Node.js - version 8.9.x or greater (Node.js version 9.x is not supported at this time)
* Python 2.7

### Installation steps
1. To avoid any conflict with the prevoius network, kill docker containers and remove docker images (Please note that that this will take down all of your containers and removes all images which has container name starting with dev)
* docker kill $(docker ps -q)
* docker rm $(docker ps -aq)
* docker rmi $(docker images dev-* -q)
2. Navigate to the ``attributebased`` directory 
3. Start the Fabric Network and javascript version of attributebased chaincode by running:
    ``./startFabric javascript``
    
4. Go to ``javascript`` and run ``npm install``

### Demonstration

6. To enroll an admin user, run ``node enrollAdmin.js``

7. With the enrolled admin, register another user with ``node registerUser.js``
8. Run ``node index.js`` file to run the web application. I your terminal you should see the message "app is listening on port 3000 ..."
9. In your browser go to the address ``localhost:3000``. 
Now you record subjects and resources attributes and policies in JSON format on the ledger. Query the stored data. And check the access permissions based on stored data and given rule.





