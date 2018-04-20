# Docker tutorial notes

<https://www.keycdn.com/blog/docker-tutorial>

If you're working on a web project, challenge is that all the devs use their own computers that run different hardware and operating systems.

It's hard to ensure a consistent experience if everyone on the team is using a different device. 

So you can use virtual machines

Or a more lightweight solution, Docker containers

Docker lets you: 

* pack
* ship
* run

applications in lightweight containers that are totally hardware independent.

>The open-source software container platform makes it easier for devs using different machines to collaborate on code.

You can also run multiple apps side by side in isolated containers if you wanted. 

## Containers

>Containers bundle everything an app needs (e.g. libraries, dependencies etc) into one package

**Unlike VMs, containers do NOT fully emulate an operating system.**

They are easier to set up than VMs, and are self-contained systems that include all the basic elements required to make `software function optimally on any machine running any OS`

Awesome for collaboration as they ensure an app will perform consistently for everyone, no matter the machine or OS. 

## Docker 

Docker is a platform that makes the most of containers (which have been around for a while).

Docker brought containers into the mainstream by providing standard APIs and creating communities for devs to share their container libraries/recipes.

Docker containers are lightweight (and therefore scalable) and can be deployed:

* on any device
* on any VM
* on the cloud

If you want you can even separate parts of your system into their own containers (e.g. a container for Nginx, a container for MongoDB etc) - these ones already have free Docker images that you can install super easily with a shell command.

## Docker terms

* `Images` - blueprints for containers
* `Docker Hub` - registry of Docker images that anyone can use. If you want you can host your own Docker registries to share your images
* `Docker Daemon` - background service running on the host (so my Mac in this instance), for building, running and distributing containers
* `Docker Client` - command line tool used to interact with Docker Daemon (can use graphical UI tools like Kitematic if you want) 

## Setting Docker up

This tutorial used the Free Community Edition of Docker. 

>Docker CE for Mac is an easy-to-install desktop app for building, debugging, and testing Dockerized apps on a Mac. Docker for Mac is a complete development environment deeply integrated with the Mac OS Hypervisor framework, networking, and filesystem. Docker for Mac is the fastest and most reliable way to run Docker on a Mac.

* Docker CE for Mac sets-up a complete Docker development environment for the Mac. 
* An integrated Docker platform and also tools `Docker Command line`, `Docker Compose`, & `Docker Notary` command line.

Once i'd installed Docker CE, I ran: 

	docker run hello-world
	
So the Docker Client (command line tool) contacted the Docker Daemon, which couldn't find the hello-world:latest image locally, so pulled the 'hello-world' image from the Docker Hub.

Then, the Docker Daemon created a new contained from that image, which runs the executable that produces the output I saw in terminal saying hello.

The Docker Daemon streamed that output to the Docker client, which sent it to my terminal. 


## Images

Back to: <https://www.keycdn.com/blog/docker-tutorial>

>Every Docker container is based on an image. 

* Think of a Docker image as a snapshot of a running application. 
* And like a git repo, Docker images can exist in multiple versions with committed changes. 

You can cook up your own image from scratch, or obtain images from the Docker hub (and then use them or build on them).

You can search for images on the command line using the `docker search` command. You can also use the `docker images` command to see which images are already available locally.

#### 2 main types of images

1. Base/parent images - simply provide an OS user space
2. Child images - build on the base images to provide additional functionality.

Also: 
* Official images by the Docker team
* User images - by community members

>When using Docker, you'll typically use base images built by others, to create your own child images for your containers.

## Creating a container using Docker

So this is how to use Docker to package an application into a container. 

The demo shown in <https://www.keycdn.com/blog/docker-tutorial> was to use Docker to package an app into a container that runs MongoDB in the latest version of Ubuntu. 

1. Create a Dockerfile (longest part of the prep work)

Can use sublime text for this. `The Dockerfile is a script with the recipe/instructions for creating a new child image from an existing base image`. 

So we'd want to pull the Ubuntu base image - if you don't provide a version, it pulls the latest one. 

	FROM ubuntu 
// pulls the Ubuntu base image. 

	MAINTAINER Chris R
// Essential to declare author of the Dockerfile

	RUN apt-get update
// Not always necessary but make it a habit to update the app's repository list.
	<https://askubuntu.com/questions/222348/what-does-sudo-apt-get-update-do>

>`RUN apt-get update` doesn't actually install new versions of software, but downloads the package lists from the repositories and "updates" them to get information on the newest versions of packages and their dependencies. It will do this for all repositories and PPAs.

	RUN apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
// Set the arguments and commands for downloading MongoDB (see MongoDB docs). Bit above is package verification key.

	RUN echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | tee /etc/apt/sources.list.d/mongodb.list
//Also need to then add MongoDB to the repo sources list

	RUN apt-get update
// Run command to update the repo sources list again

	RUN apt-get install -y mongodb-10gen
	RUN mkdir -p /data/db
// Install MongoDB package and create the default data directory

	EXPOSE 27017
	CMD ["--port 27017"]
// Set the default port for MongoDB

	ENTRYPOINT usr/bin/mongod
// Finally set a default container command

2. Build an image

		docker build -t my_mongodb .
// t flags the image. 

		docker build --help
// See your options for images
	
3. Running MongoDB (i.e. create an actual container)

So we are creating a container than runs an instance of MongoDB in Ubuntu. 

Make sure you name your container, or Docker assigns a random alphanumeric ID.

	sudo docker run -name my_first_mdbb_instance -i -t my_mongodb

The app should now function fine on any computer. 

You can grab your Docker IDs via: 

	sudo docker ps -l
	
# Helpful Docker commands

	docker stop containerName
	// To stop a container
	
	docker start containerName
	
	docker exec ....
	// You can use this to run commands inside a running Docker container.
	
# Helpful container notes

>Create containers that are easy to stop, destroy and build anew with minimum configuration. Ideally, you’ll be reusing a lot of the same code.

Add a .dockerignore File

Don't install unrequited packages - e.g. your database image doesn't need a text editor

So Docker images (i.e. the container blueprints) are made up of intermediate layers designed to increase usability, decrease disk usage and speed up the building process by caching each step along the way. To help this process: 

* limit your layers when making Dockerfiles, and make them as readable and non-complex as possible
* To take advantage of layer caching, keep code least likely to change at the top of your Dockerfiles.


Sort multi-line arguments alphanumerically - helps you avoid duplicate packages and future alterations much easier.

One concern per container - this helps to keep containers scalable and reusable. **So you could have an APPLICATION STACK consisting of separate containers and images for your database and in-memory cache.**

If you do have multiple containers that depend on each other, use [Docker Container Networks](https://docs.docker.com/engine/userguide/networking/) to facilitate communication between the containers. 
	
