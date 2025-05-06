`sudo apt install docker-ce`

`docker pull nginx:1.19.10` 			Pull nginx version 1.19.10 from dockerhub repo  
`docker run nginx:1.19.10`		Run nginx version 1.19.10 - Pulls image if does not exist already  
`docker run -d nginx`					Run image in detatch mode (background)  
`docker run -p8080:80 nginx`		Run nginx and forward host port 8080 to container port 80  
`docker run --name <NAME> nginx`	Run docker image and name it 

`docker stop <CONTAINER_ID|NAME>`	Stop container with ID     
`docker start <CONTAINER_ID|NAME>` Start container with ID (Does not run an image)   

`docker images` 						List all images downloaded  
`docker ps	`						List running containers  
`docker ps -a	`					List all running or stopped containers  

`docker rm CONTAINER_ID	`			Remove container  
`docker rmi IMAGE_NAME`				Remove image  


### TROUBLESHOOTING  
`docker logs <CONTAINER_ID|NAME>`  
`docker exec -it <CONTAINER_ID> /bin/bash	`Run interactive terminal to container   


### NETWORKING  
`docker network create <NAME>`  
`docker run --network <NAME> <IMAGE_NAME>`  

### DOCKER COMPOSE - put commands inside a docker compose yaml file for execution  
`docker-compose -f file.yaml up`  
`docker-compose -f file.yaml down`  

### DOCKERFILE - create an docker image
`docker build -t my_app:1.0 .	`	Create a docker image my_app with the tag 1.0 from the dockerfile located in the current directory  



`docker pull dpage/pgadmin4`  
`docker run -p 80:80 \`    
    `-e 'PGADMIN_DEFAULT_EMAIL=pgadmin@domain.com' \`  
    `-e 'PGADMIN_DEFAULT_PASSWORD=password' \`  
    `-d dpage/pgadmin4`  