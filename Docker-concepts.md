# Concepts 

- Docker is a platform for developers and sysadmins to develop, deploy and run applications
  with containers.
- Use of Linux containers to deploy applications is called containerization
- Containers are :
	> Flexible  
	> Lightweight  
	> Interchangeable  
	> Portable  
	> Scalable  
	> Stackable  

## Images and Containers

- A container is launched by running an image. 
- An image is an executable package that includes everything needed to run 
  an application -- the code, a runtime, libraries, environment variables, 
  and configuration files.

## Installation Steps

- yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine
- yum install -y yum-utils device-mapper-persistent-data lvm2
- yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
- yum install docker-ce   
  Make sure the fingerprint is this : 060a 61c5 1b55 8a7f 742b 77aa c52f eb6b 621e 9f35
  This if for fraud protection.

# Introduction

## Architecture 

![](https://docs.docker.com/engine/images/engine-components-flow.png)

- Docker works on a client server model, where the docker-cli (client) interacts with the docker daemon (server) via a REST API. 
- The docker-cli manages components like images, container, volumes and network
- An image is a read only template of the instructions in Dockerfile. (This is what makes docker portable)
- A container is a runnable instance of the image.


## Docker hierarchy

- Stack
- Services
- Container

## Dockerfile

- It defines what goes in the env inside the container.
- Access to network interfaces and disk drives is virtualized inside this env.
- This env is isolated from the rest of your system, you need to map ports to the 
  outsie world and be specific about what files you want to "copy in" to that env.
- Build of this app defined in dockerfile will behave exactly the same wherever it runs.

## Pushing docker images to docker hub

- Create an account on docker and initiate a test repository
- Run the below commands for pushing
```
        > docker login (Might have to change DNS nameserver to 8.8.8.8 to resolve timeout issue)
	> docker tag image username/repo:tagname
	> docker push username/repo:tagname
```
- The notation for associating a local image with a repository on a registry is username/repository:tag. 
  The tag is optional, but recommended, since it is the mechanism that registries use to give Docker images a version

## Understanding Swarm 

- A swarm is a group of machines that are running docker and joined into a cluster.
- Once a swarm has been initiated, docker commands now are executed on this cluster by a swarm manager. Machines in a swarm can be either *physical* or *virtual*. Machines joined in a swarm are referred to as *nodes*.
- Swarm manager can use several strategies for running containers:
    > emptiest-node  
    > global  

## Understanding Stack 

- A stack is a group of interrelated services that share dependencies, and can be orchestrated and scaled together.
- A single stack is capable of defining and coordinating the functionality of an entire app. Though very complex applications may want to use multiple stacks.

NOTE : Use this link to check how to login into Google cloud instances https://cloud.google.com/compute/docs/instances/connecting-advanced#thirdpartytools 
