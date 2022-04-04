# Docker

Standard to development, distribute and execute applications, in software we have 3 big problems:

- Building &#8594; how create a software the big part is how to write a code.
- Distribution &#8594; how to put the artifacts in the necessary hardware like (servers, desktop, phone, (when we create an app this creation builded a artifact like binary, file.jar, apk).
- Execution &#8594; how run this software in this hardware, in specific how to run the artifact in the pc servers, or phones (the pc, phone or server when we write our code is different to the pc, phone or server in production).

## Problems in Building

- Environment of development &#8594; each developer have different environment like version of packages, version of node, python, version of code, etc
- Dependencies &#8594; all team need to use the same dependencies like same frameworks, libraries
- Environment of running &#8594; version of node, or version when the code will run
- Most similar to productive environment &#8594; try to create the most similar environment like the productive environment, for example if one app will be run in Linux and use Linux files or paths, we need to consider user Linux to development
- External services &#8594; have the good versions of databases or other services that will be connected with our app.

## Problems in Distribution

- Divergence in the repositories &#8594; this means that if our app have different artifacts probable each artifact will need a different repository (site that storage the artifact like app store, Linux server, firebase, etc.)
- Divergence of artifacts &#8594; one project can have many different type of artifacts
- version &#8594; how we put the version of the artifact, usually we use SEMBLER for version (its the GitHub system)

## Problems in Execution

- Compatibility with the environment productive &#8594; how when we run our app our app have the necessary dependencies as dependencies of SO, dependencies of node in Linux, etc.
- Availability of external services &#8594; our databases in production is compatible with our database that we development in developing
- Resources in hardware &#8594; if our server in production have the same resources that our server in development

We need to simulate this conditions in development to don't have this problems, for this exist docker that we can building, distribute and execute our app in whatever environment solving all problems.

# Docker vs virtualization

## Virtualization

To solve the problems we used to use virtualization, but the virtualization have some problems:

- Weight &#8594; the SO Weight Gb, if we have many VM with the same SO probable we have 6 times the same files of the SO and when we want to run the Vm we need to run one per one and its a important time if we have real time applications.
- Administration cost &#8594; we need to install updates, firewall per each vm
- Many formats &#8594; there are many formats of VM such as VDI, VMDK, VHD and we can have problems of compatibility of some formats with in our server.

## Docker

Docker user containers to build, execute and distribute software, the container have advantages:

- Flexibles &#8594; whatever app can build into a container
- Loss weight &#8594; the container re-use the kernel of SO
- Portables &#8594; run the app in the same way in whatever server, pc or mobile, se we can build local and we don't have any problem in a server of production or other pc or phone.
- Independent &#8594; each container container a software and each container are independent to other
- Scalable &#8594; we can clone containers with the same code and functionality so fast
- Secure &#8594; into the container we only can access to the system into container, but not to other container or the server or general machine, etc.

![Screenshot_1](https://user-images.githubusercontent.com/16966767/161458226-7ede531f-14bd-4dc8-9aa6-ca969f4aa5fe.png)

# Docker Desktop

By default docker run into native Linux so when we install docker in windows and mac , docker create a Linux vm when into this create a containers, this is the case even in wsl, docker run like native just in Linux distributions.

Now in the terminal we can use those commands:

```bash
docker --version -> show the version of docker
docker info -> information about our docker installation like :  kernel Linux , ram memory, etc.
```

# Arquitecture of Docker

![Screenshot_2](https://user-images.githubusercontent.com/16966767/161458264-81a3626c-9e41-4e7d-a04b-517a13b72f3a.png)

As we can see docker is composed by:

- Docker daemon &#8594; its a heart of docker, is a service, this service manage all process into docker such as create containers, networks, volumes, etc. this service interactive with the SO for the different process in docker.
- REST API &#8594; the communicate from docker-cli to docker service is for a REST API, we can communicate a remote machine with our docker service with this REST API but docker daemon have access in a dep part of the SO so we need to be so carefully if we do it.
- Docker cli &#8594; interface line of command of docker, we use this to use docker by default we use the Linux package as docker cli, but there are packages in many languages of docker cli like python, node, etc.
  This packages are created to when we need to communicate our app with docker service, for example if we want to create a docker container with node into our app.

As the image in docker we have 4 identities:

- Containers &#8594; when we run our apps.
- Images &#8594; artifacts that docker create per each container to distribute the containers.
- Data volumes &#8594; security access to a files in the host machine.
- Network &#8594; are the networks that allow communicate containers to container, and containers with external servers.

**Next page** >>>> [Containers](Containers)