* docker info >> show you details and information about docker like how many image you have and how many container running and stopped
* docker run (container name) >> download and start the container  
* docker run -d (container name) >> same as run but it will run the container in the background  
* docker run --name (container name) >> same as run but it will run the container with the custom name you provide  
* docker run -e (container name) >> -e command will pass envirnmental variable inside the container  
* docker run (container name):(tag number) >> it will run specific version of the container  
* docker run -it (container name) >> it will run the container with interaction option , for example when you run this with linux it will let you in the container  
* docker attach (container name or ID) >> bring the background container to the front , it use with previos command  
* docker ps >> shows running container  
* docker stats >> shows the preformance , CPU , RAM usage of all containers  
* docker top (container name) >> shows running proccess in the container  
* docker ps -a >> shows running and stopped container  
* docker kill (container name) >> to force stop running conrainer  
* docker stop (container name) >> to stop running conrainer  
* docker start (container name) >> to start running conrainer  
* docker rm (container name) >> remove the container but not the image , it also remove it from ps command  
* docker system prune >> it will delete all containers with images  
* docker rmi (image name) >> remove image   
* docker images >> shows downloaded images  
* docker history (image ID) >> it will tell you how this images has been build in dockerfile  
* docker port (container name)>> shows all ports open inside the container   
* docker pull (image name) >> same as run but it only download the image without running\  
* docker exec (container name) (command) >> run specific command within the running container and shows the output  
* docker search (image name) >> it will search for all simmilir image in the repository  
* docker inspect (container name) >> it will give you more information abount the container such as networking and hard drive  
* docker logs (container name) >> it will display the logs from the conrainer   
* docker build -t dockerid/AnyApplicationName:latest .  >> this mean build an image and put a name for it which is (AnyApplicationName) following by : latest for version  
* docker-compose up >> to build a docker compose  
* docker-compose down >> to distroy the docker compose  

### port mapping:
* docker run -P mappingPort(443):actualPort(80) >> with this option we will access the service using our (host IP:443)  

### volume:
* docker volume create (AnyName) >> to create docker volume and put it in local host TheDefaultDir( "/var/lib/docker/volumes/portainer_data/_data")  
* docker volume rm (VolumeName) >> to remove volumes  
* docker run -v (myLocalCreatedVolume OR local path):(dockerContainerHomeDirectory) >> to map the container home directory with Local Directory  
* docker run -v (ContainerPath) >> if we dont need to map path inside container to our local  

### Dockerfile:
* docker build (path of Dockerfile File) >> we use this if our docker build file named [Dockerfile)  
* docker build -f (name of file if its different from Dockerfile) (path) >> we use this if our docker build file named anything other than [Dockerfile)  

### Docker Networking:
* docker network ls >> shows all networks in docker  
* docker network inspect (networkName) >> to give you all detail of the network  

docker swarm:
docker swarm init >> to active docker swarm on the host

### Dockerfile instruction

FROM (Base image:TAG) >> choose the base image for your app  
    
RUN (Shell command) >> to execute any shell command , example: yum update , mkdir , cd  

CMD (app name) >> to run the software contained in the image , NOTE:only one CMD can use per dockerfile  
  
EXPOSE (port number) >> to expose the application in specific port  
  
ENV (values) >> to add envirnmental variable  
  
ADD & COPY (file path) >> to copy files from host machine to the container  
  
WORKDIR (directory) >> to go to the specific directory when need to use run or cmd command  
  
  
### Docker Compose  
  
* Docker compose build >> to build the compose component  
* Docker compose up >> to bring the containers up  
* docker compose >> to bring the containers down  

version: '3'  
services:  
>  jenkins: # here to use any name FYI  
 >>   container_name: jenkins #container name  
>>    image: jenkins/docker #image that will be used  
 >>   build: #if we have Dockerfile we need to build it  
>>      context: ./pipeline #the path for Dockerfile  
>>      Dockerfile: Dockerfile.dev #if we have Dockerfile with defferent name  
>>      args: #if i have envirnmtal variable need to pass to dockerfile  
 >>>       USER_NAME: admin  
>>>        URL: http://google.com  
>>    ports: # to map ports  
>>>      - "8080:8080"   
>>    volumes: #to mount volume  
>>>      - $PWD/jenkins_home:/var/jenkins_home  
>>>      - /var/run/docker.sock:/var/run/docker.sock  
>>    networks: #to create a network and assign the container to the network  
>>>      - net  