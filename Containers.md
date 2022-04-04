# Containers

Run hello-world container this container just print a text.

```bash
docker run hello-world

Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db29710123e: Pull complete
Digest: sha256:bfea6278a0a267fad2634554f4f0c6f31981eea41c553fdf5a83e95a41d40c38
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

To run a hello-world container, this container dont exist in our system so docker search it in docker-hub, downloaded, create a container and run it.

## Whats a container?

Is like a ligther virtual machine, but in diference to virtual machine the containers its a logic unit.

A container its a group of process that run into the SO, we can define the limitation of the containers like:

- files or other containers that the container can access
- ram that use the container
- size of storage

## State of docker

```bash
docker ps -> to show the container that are running now

docker ps -a -> to see all container that we have
    CONTAINER ID   IMAGE         COMMAND    CREATED              STATUS                          PORTS     NAMES
    cfe4753b08b0   hello-world   "/hello"   About a minute ago   Exited (0) About a minute ago             compassionate_murdock
    39dc021e2d4e   hello-world   "/hello"   About an hour ago    Exited (0) About an hour ago              festive_pike

docker inspect cfe4753b08b0 -> to see all configuration of container with this id
    [
        {
            "Id": "cfe4753b08b0767f5a18b52f5e6eacf871cfac57373dcd1fb12115b46c128dbe",
            "Created": "2022-04-03T03:01:42.7114536Z",
            "Path": "/hello",
            "Args": [],
            "State": {
                "Status": "exited",
                "Running": false,
                "Paused": false,
                "Restarting": false,
                "OOMKilled": false,
                "Dead": false,
                "Pid": 0,
                "ExitCode": 0,
                "Error": "",
                "StartedAt": "2022-04-03T03:01:43.2800488Z",
                "FinishedAt": "2022-04-03T03:01:43.2789947Z"
            }, ...

docker inspect festive_pike -> to see all configuration of container with its name

docker run --name hello-angel hello-world -> to create and run a container with a specific name in this case "hello-angel"

NOTE: We don't have 2 containers with the same name

docker rename hello-angel hola-angel -> this rename a name of a container in this case change the name to hola-angel

docker rm cfe4753b08b0 -> to delete a container with a id or a name
docker rm hola-angel

docker container prune -> to delete all container thar are turned off

```

### Runing ubuntu into a container

```bash
docker run ubuntu

docker ps -a
    CONTAINER ID   IMAGE     COMMAND   CREATED         STATUS                     PORTS     NAMES
    2c040835f71b   ubuntu    "bash"    8 seconds ago   Exited (0) 7 seconds ago             bold_euclid
```

**NOTE:** COMMAND is the process that run the container when the container start running (in this case is bash), and the response of this process is the STATUS (in this case 0 in linux 0 means successfull other numers are a warnings or errors.)
This process in specific run the bash in linux and dont receive any parameters (any command linux as sudo su, etc) so finish the process and return STATUS 0.

So now we create other linux container using the interactive mode.
Probable in this mode send us to the container to put manually the COMMAND so we inter into linux SO.

```bash
docker run -it ubuntu -> we create a container with interactive mode
    root@7ebb9f16f694:/# cat /etc/lsb-release
    DISTRIB_ID=Ubuntu
    DISTRIB_RELEASE=20.04
    DISTRIB_CODENAME=focal
    DISTRIB_DESCRIPTION="Ubuntu 20.04.4 LTS"
    root@7ebb9f16f694:/# exit -> to exit to this container
```

Now if we open other terminal we can the containers that are running now:

```bash
docker ps
    CONTAINER ID   IMAGE     COMMAND   CREATED         STATUS         PORTS     NAMES
    7ebb9f16f694   ubuntu    "bash"    4 minutes ago   Up 4 minutes             sharp_bhabha
```

## Lifecycle of cantainers

When we write exit into linux, this sent exit to COMMAND bash and this finish the process of the container so the container are turned off.

Each container run as a service in the SO executing the "main process of the container" defined in COMMAND, so when a main process fail or stop the container will turn off. The container like linux can have many services inner but only when the main process of the container will stop or fail the container will turn off.

We can define the COMMAND that we want to the container running writing the command after the name of the container.

**NOTE:** In general --detach or -d not link the standar input and standart output of the container, so the container run in background.

```bash
docker run --name linux-angel -d ubuntu tail -f /dev/null -> with this command we define as main process "tail -f /dev/null"
    this  command in linux only print infinitve times void space, so with this we are running continuouing the linux (this is only for example)
docker ps
    CONTAINER ID   IMAGE     COMMAND               CREATED         STATUS         PORTS     NAMES
    39d690b8ec64   ubuntu    "tail -f /dev/null"   5 seconds ago   Up 4 seconds             linux-angel
    -> we can see that now the main process in COMMAND is "tail -f /dev/null"
```

If we have a contaier that is running now we can execute a command into this container with: docker exec

```bash
docker exec -it linux-angel bash -> with this we use the interactive mode and execute bash command in the linux container that we have, remember that this add a new process but "tail -f /dev/null" is still the main process
    root@39d690b8ec64:/# ps -aux -> to see all services into the container
    USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
    root         1  0.0  0.0   2544   580 ?        Ss   03:54   0:00 tail -f /dev/null
    root         7  0.7  0.0   4108  3428 pts/0    Ss   04:08   0:00 bash
    root        15  0.0  0.0   5892  2844 pts/0    R+   04:09   0:00 ps -aux
    -> we see the main process "tail -f /dev/null" and the process bash

    root@39d690b8ec64:/# kill -9 -16 -> we exit to the interactive mode with bash in the container, because with this we kill the prcess bash

    NOTE: into the container we cant kill the container: kill -9 1 dont work
    NOTE: the main process always will have PID 1 into the container
```

If we want to stop a container thar is running :

```bash
docker stop linux-angel -> we stop with the name or id of the container
```

### If you have linux computer or server

If we have a linux server or linux pc , this process into the container is a process or services in the pc or server, so we can do:

```bash
docker inspect --format '{{.State.Pid}}' linux-angel -> this return the process into linux server or pc
    1885
kill -9 1885 -> now we can kill the process from the server or computer, and we can see that our linux container are turned off
```

## Expose Containers

Now we see how use a container from outsite the container, for this we use a nginx container.

```bash
docker run -d --name proxy nginx -> when this container is creating inmediatly start to running, so in this case to runnning the container in background

docker ps
    CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS     NAMES
    2d3887d77cf7   nginx     "/docker-entrypoint.…"   47 seconds ago   Up 43 seconds   80/tcp    proxy
    -> we can see that this container are running in port 80/tcp, but this port is the port 80 of the container
```

Now we connet the port 9080 of my computer with the port 80 of the container for that we need to use --publish or -p to connect this ports:

```bash
docker run --name proxy -d -p 9000:80 nginx

docker ps
    CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                  NAMES
    0d93e6588c92   nginx     "/docker-entrypoint.…"   16 seconds ago   Up 15 seconds   0.0.0.0:9000->80/tcp   proxy

docker logs proxy -> we can see the last logs of one container with name or id

docker logs -f proxy -> we can see the logs in real time
```

**NOTE:** As we can if we exit with ctl+c into "docker logs" the container still running because this logs isnt the main process, so its a best practice first create a container and after run the logs

We can see logs is see in real time but the only n number of last logs for that we can use tail, like this:

```bash
docker logs --tail 10 -f proxy
```

**[Basic Concepts](Basic-Concepts) << Prev**-----------------------------------------------------------------------------**Next >> [Data in Docker](Data-in-Docker)**