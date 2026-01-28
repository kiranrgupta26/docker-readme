# Docker

---

## What is an Docker Image
Image includes everything an applications needs to run.
eg:
- cut down OS
- Third party libraries
- application files
- environemnt files

## What is an Docker Container:
Provides an isolated environment to run that image. Its just a process.

To list down docker images
`docker ps`

---

## Start new container from an image
- docker run -it image-name

Each container has its own write layer.

## Dockerfile:
- contains instructions for building the image.

## Dockerfile Commands
- **FROM** -> for specifying the base image
- **WORKDIR** -> for specifying the working directory
- **COPY** -> for copying files and directories
- **ADD** -> for copying files and directories
- **RUN** -> for executing operating system commands
- **ENV** -> for setting environment variables
- **EXPOSE** -> for telling container that our application is starting an a specific port.
- **USER** -> to specify the user that should run the application.
- **CMD** -> to specify which command to run when we start the container.
- **ENTRYPOINT** -> to specify which command to run when we start the container.

---

## Dockerfile Example
`FROM node:14.16.0-alpine3.13`

## To Build the Docker Image
`docker build -t react-app .`
here -t means tagging the image with the name "react-app" and "." means where it will find the docker file , and it means current directory.

## To list down docker images
`docker image ls`

### To start the image in bash , so that we can look into the file system of the node image environment.
`docker run -it react-app bash` -> here after the image name, means which command to run while starting this container.

some images doesnt come with bash,like alphine (it comes with shell)

`docker run -it react-app sh` -> (now we are doing shell session inside the container)

now we can type:
ls
node --version


## Copy the application files inside the image
### Dockerfile

`COPY package.json /app/`
`COPY package*.json /app/`

copy everything from current directory to app directory
`COPY . /app/`

We can also make the app as a WORKDIR
`WORKDIR /app`
`COPY . .`

If the file has a space in between, we can use a [] for COPY command
eg:
`COPY ["hello world.txt","."]` -> this can be multiple files also

**ADD** has *2* additional features.

add file from a url also.
if we have a compressed file, ADD will automatically uncompressed it and add to destination folder.

---

list the files and directory to ignore by docker , it will no longer transfer this large directory to docker engine.

```
.dockerignore
node_modules/
```

---

## Install project dependency.

using RUN command
using this command , we can execute any command we do in our terminal session.

`RUN npm install`
if we want to install python on this image then
`RUN apt install python` -> alphine does not have apt command, we can use apk, check the documentation for this, depending of type of Linux image we are using.

---

## Setting Environment Variables

`ENV API_URL = http://api.myapp.com/`

---

## Exposing Ports

ports will be open on the container and not on the host.
thats why we can run multiple containers on the same machine.
But the port on the host will not automatically be mapped to host port.

`EXPOSE 3000`  -> this is just a documentation line that this container will listen on port 3000.

---

## Setting the Users

useradd command in the iterative mode in shell mode.

`RUN addgroup app && adduser -S -G app app`  -> first app in adduser is group name, next app is the username.
`USER app`  -> so all the following commands will be executed as app user.

---

## Defining Entrypoints
Also has 2 forms.
to override the default command.

if we write 
`docker run image-name echo hello`	
This command will overide the CMD in dockerfile

But we can override the ENTRYPOINT in docekerfile while running a container.

for this we have to use --entrypoint option.
`docker run image-name --entrypoint`

So use ENTRYPOINT whenever we are sure that this is the command we want to use to execute while starting a container, no exception.
---

Just to run the image as an container without an interative mode.

`docker run image-name`
`docker run image-name npm start`  -> command to run after starting the container

or 

in Dockerfile
Shell form of CMD instruction. -> will execute the command inside a seperate shell. it is location in /bin/sh

`CMD npm start`  -> if we have multiple CMD command , only the last one will take effect.

RUN instruction is a build time instruction, it is executed at the time of building the image.
so while building the image we are installing the dependencies and storing this dependencies in the image.

CMD is a runtime instruction.So it is executed when starting a container.

Execute form -> will execute it directly, no need to spin up a new shell process.it make faster to clean up resouces when stoping a container.
`CMD ["npm","start"]`

---

## Why Build are Slow - Optimizing Builds

Image is a collection of layers.

`docker history image-name`

if the layer is not changed, docker will re use the same data from the cache layer.

```
COPY package*.json .
RUN npm install
COPY . .  -> always be re built
```

---

## Removing Images

`docker image prune`

`docker container prune` -> to remove all stopped container

`docker image rm image-name_or_image-id` -> multiple image name separeted by space

---

## Tags

Two ways to tag a image.

1. while building the image
	`docker build -t image-name:tag .`
	
the same image can have multiple tags

2. Tag the image after the Build
	`docker image tag image-name_or_id:tag`
	
If we want are latest tag to point to our latest build.
`docker image tag image_id_or_name:latest`  -> here we are using the latest tag for our latest build image.

---

## Sharing images

`docker image tag image_id docker_hub_respository_name:2`

To push code to dockerhub
`docker login`
`docker push docker_hub_respository_name:2`

---

## Saving and Loading images

If you want to run your docker image on another machine without using dockerhub.

`docker image save -o react-app.tar react-app:3`   -> save image called react-app:3 as react-app.tar or zip on windows.

`docker image load -i react-app.tar`

---

# Working with containers

---

## Starting container

To view running containers

`docker ps`

To run the docker Image
`docker run react-app:3`

`docker run -d react-app:3` -> in detach mode, means the container is going to run in background.

To give running container name instead of a default one.
`docker run -d --name blue-sky react-app:3`

---

## Viewing the Logs

`docker logs container_id`

if your docker is contiunously producing output.

use -f -> means follow log output.

`docker logs -f container_id`

---

## Publishing Ports

`docker run -d -p 3000:3000 --name c1 react-app`  -- host_port_number: container_port_number

---

## Executing Commands in Running containers
exec -> To execute a command in a running container.

`docker exec c1 ls` -> can execute any operating system commands.

`docker exec -it cl sh`

---

## Stopping and starting containers

`docker stop container_id_or_name`

`docker start container_id_or_name`

start is used to start a stopped container. whereas run is used to start a new container, with new container id.

---

## Removing containers

`docker container rm container_name_or_id`
`docker rm container_name_or_id`

if the conatiner is still running , it will give you error.
you can stop the container and then remove.
or

you can *force remove* the container

`docker rm -f container_name_or_id`

If we want to view a specific container, we can filter using grep and pipe command
`docker ps -a | grep c1`

`docker container prune` -> to get rid of all stopped container in 1 go

---

## Persisting data using Volumes

storage outside of the container.

`docker volume`
`docker volume create app-data`

`docker volume inspect app-data`

`docker run -d -p 4000:3000 -v app-data:/app/data react-app` -> map the volumne to the file system path of the container.If that directory is not present , docker will automatically create it.

since the data directory os created by docker, it has root permission, and if we are using some other user in Dockerfile, it will not allowed you to write to that file.
so in docker file after `WORKDIR /app`
write 
`RUN mkdir data`
now this data directory has write permission also

now even if the container is deleted, the volume with the data will persist.

--- 

## Copying Files between the Host and Containers

copy the file from container to host.

`docker cp container_id:/app/log.txt . `  -> give the container id ,with semi colon and path to the file to be copied from container, and .(period) for host path(current directory)

Copy from host to container.

`docker cp file.txt container_id:/app` 

---
## Sharing source file to container
we can create a binding between host to our container.

`docker run -d -p 5000:3000 -v $(pwd):/app react-app`
So here we are using pwd, and since docker will think its a named volume , we wrap it with $ sign, so that it gets evaluated first.
we can still add named volume with -v options.

in react we have something called hot-reloading, so any changes in react app, gets automatically refreshed.

---

#Running Multi-Container apps

---

## Installing Docker compose

`docker-compose --version`  -> already on windows

---

## Cleaning up our workspace

`docker image ls -q`  -> to get only the id of the images
`docker image rm -f $(docker image ls -q)`  -> if some of the images is still in running containers, then it will give error, in that
case, remove the container first.

`docker container rm -f $(docker container ls -a -q)`  -> here we first clean the container, then the above image command.

---

docker-compose.yml
`docker-compose up`

---

## JSON and yaml format


---

## Creating a compose file

version:"3.8"  -> docker-compose expect this number to be a string.
services:
	frontend:
		build: ./frontend  ->this is where we will have docker file for frontend.
		ports:
			- 3000: 3000  -> host:container
	backend:
		build: ./backend
		ports:
			- 3001:3001
		environment:
			DB_URL : mongodb://database/vidly
	database:
		image: mongo:4.0-xenial  -> here we are taking the image directly from docker hub, thats why we are using image property.
		ports:
			- 27017: 27017
		volumes:
			- vidly:/data/db
	volumns:
		vidly:
		

this services name is arbitary, meaning we can name anything, like frontend -> web.

---

## Building images

`docker-compose build`
`docker images`

for full rebuild and not from the cache
`docker-compose build --no-cache`





