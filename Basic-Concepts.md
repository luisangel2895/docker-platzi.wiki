# DOCKER

Standard to development, distribute and execute aplications, in software we have 3 big problems

- Building -> how create a software the big part is how to write a code.
- Distribution -> how to put the artifacts in the nessesary hardware like (servers, desktop, phone, (when we create an app this creation builded a aritfact like binary, file.jar, apk)
- Execution -> how run this software in this hardware, in especific how to run the artifact in the pc servers, or phones (the pc, phone or server when we write our code is diferent to the pc, phone or server in production).

## Building -> problems in the building:

- environment of development -> each developer have diferente enviroment like version of packages, version of node, python, version of code, etc
- dependencies -> all team need to use the same dependencies like same frameworks, liraries
- enrironment of runing -> version of node, or version when the code will run
- most similar to productive environment -> try to create the most similar environment like the productive environment, for example if one app will be run in linux and use linux files or paths, we need to consider user linux to development
- external services -> have the good versions of databases or other services that will be connected with our app.

## Distribution -> problems in the distribution

- divengencie in the repositories -> this means that if our app have diferents artifacts probable each articaft will need a diferent repository (site that storage ehte artifact like app store, linux server, firebase, etc)
- divengencie of artifacts -> one project can have many diferent type of artifacts
- version -> how we put the version of the artifact, usually we use SEMBLER for version (its the github system)

## Execution -> problems in execution

- compatibility with the invironment productive -> how when we run our app our app have the nessesary dependencies as dependencies of SO, dependencies of node in linux, etc
- disponibility of external services -> our databses in production is compatible with our database that we development in developing
- resources in hardware -> if our server in production have the same resources that our server in development

We need to simulate this conditions in development to dont have this problems, for this exist docker that we can building, distribute and execute our app in whatever environment solving all problems.

# Docker vs virtualization

## Virtualization

To solve the problems we used to use virtualization, but the virtualizacion have some problems:

- weigth -> the SO wigth Gb, if we have many VM with the same SO probable we have 6 times the same files of the SO and when we want to run the Vm we need to run one per one and its a important time if we have real time aplications.
- administration cost -> we need to install updates, firewall per each vm
- many formats -> there are many formats of VM such as VDI, VMDK, VHD and we can have problems of compatibility of some formats with in our server.

## Docker

Docker user containers to build, execute and distribute software, the container have advantages:

- flexibles -> whatever app can build into a container
- loss weigth -> the contianer re-use the kernel of SO
- portables -> run the app in the same way in whatever server, pc or mobile, se we can build local and we dont have any problem in a server of production or other pc or phone.
- independent -> each container container a software and each container are independent to other
- scalable -> we can clone containers with the same code and funcionality so fast
- secure -> into the container we only can acess to the system into container, but not to other container or the server or general machine, etc

![image-docker]()

# Docker Desktop

By defaul docker run into native linux so when we install docker in windows and mac , docker create a linux vm when into this create a containers, this is the case even in wsl, docker run like native just in linux distributions.

Now in the terminal we can use those commands:

```linux
docker --version -> show the version of docker
docker info -> information about our docker instalation like :  kernel linux , ram memory, etc
```

# Arquitecture of Docker

![docker-arquitecture]()

As we can see docker is composed by:

- docker deamon -> its a heart of docker, is a service, this service manage all process into docker such as create containers, networks, volumes, etc this service interactive with the SO fot the diferent process in docker.
- REST API -> the comunicate from docker-cli to docker service is for a REST API, we can comunicate a remote machine with our docker service with this REST API but docker daemon have access in a dep part of the SO so we need to be so carefull if we do it.
- docker cli -> interface line of command of docker, we use this to use docker by default we use the linux package as docker cli, but there are packages in many languages of docker cli like python, node, etc.
  This packages are created to when we need to comunicate our app with docker service, for example if we want to create a docker container with node into our app.

Aas the image in docker we have 4 identities:

- containers -> when we run our apps
- images -> artifacts that docker create per each container to distribute the containers
- data volumes -> security access to a files in the anfitrion machine
- network -> are the networks that allow comunicate containers to container, and containers with external servers.
