Now we see how the container can access to data to the host, to for example:
- we have a data that many containers need to use.
- the container need to data for login, etc.

## By default

By default if we have data into a container like a database and after we delete the container, all the data will be deleted as this examples

- Create and run a mongo container

![image](https://user-images.githubusercontent.com/16966767/161546559-228802ba-71bf-4c65-9132-cef6f2c29da9.png)

![image](https://user-images.githubusercontent.com/16966767/161546846-592795d8-1604-4986-97ac-3cfa07715cf6.png)

- Now we enter into the container in the interactive mode

![image](https://user-images.githubusercontent.com/16966767/161547016-b257c88e-4784-4ef5-ab66-5c3f0844af66.png)

- And now we create a table users with a data and after we delete the container, all the information into this container is deleted 

![image](https://user-images.githubusercontent.com/16966767/161547857-03ea3ace-f0e7-4406-8ccb-1f4d09df3f84.png)

## Bind Mounts

With bind mount we can do that one folder into host computer are mounted into our container so whatever changes into this folder from the host computer happened in this folder into the container and whatever change into this folder from the container happened in the folder in the host, its like a pointer into both bolder.

- First we create a folder and copy the path of this folder

![image](https://user-images.githubusercontent.com/16966767/161549948-42f10242-3660-4013-bd29-23bf2c280796.png)

- Now with the flag -v we create a bind mount when we create a container, when we do a bind mount we do :

```
-v path-folder-computer:path-folder-container
```

![image](https://user-images.githubusercontent.com/16966767/161550850-fe2956ae-2eab-44db-a85b-fd44314ffe19.png)

We connect with /data/db because into mongo container this is the path when mongo container save the database, so in this case we connect this folder that exist into mongo container with our folder in the host.

- And now if we add a table into mongo container this table will be added in the folder of /data/db in mongo container so in the folder of the host too

![image](https://user-images.githubusercontent.com/16966767/161551758-d590f696-e10c-4532-967e-c7fb5daf2156.png)

- And now if we delete the container the data of the databases of the container is still saved in our folder in the host

![image](https://user-images.githubusercontent.com/16966767/161552865-d1c48c2e-d552-4b69-9838-35314b07e213.png)

- And now we can create other mongo container and bind this folder in the host for this new container have the before database

![image](https://user-images.githubusercontent.com/16966767/161553347-f58e602e-9bb7-42eb-a15b-5e001f40ad4e.png)

- Finally we can see the table created in the before database into this container.

![image](https://user-images.githubusercontent.com/16966767/161553616-e84b55fa-f4ef-40fe-bd11-5fe08fc9b35a.png)


**NOTE:** Basically the bind mount is like a connection into a folder in our host and a folder into a container but bind mount give to container the total access to the folder in the host, so if the folder in the host is a root folder and the container isn't very trustworthy probably this generate security problems for our host.

# Volumes

This is the standard to manage data in docker, this way appears recently for the security problems with bind mount, docker create a space into the host that only docker can access  from docker, but this space that create docker is placed into docker, With volumes we can be more organized too.

Docker by default create a volumes when we create a containers, to see the list of volume we use:

![image](https://user-images.githubusercontent.com/16966767/161672221-0f0e51d2-4854-4dad-b9b3-d71cee8faab4.png)

We can create a volume with "docker volume create name" like this:

![image](https://user-images.githubusercontent.com/16966767/161672319-327dd6fd-90d8-49ef-855a-b0eac706b810.png)

Now we create a mongo container and mount a volume in /data/db to mound a volume in docker we need to use "--mound src="nameVolume, dst="pathContainer" so:

![image](https://user-images.githubusercontent.com/16966767/161703334-1baabc81-14a2-45e0-a477-8b109c21e841.png)

If we inspect this container we can see in the mount section this volume:

![image](https://user-images.githubusercontent.com/16966767/161703497-2a1ef68e-9e5b-4cd6-bbf2-651485738a9a.png)

![image](https://user-images.githubusercontent.com/16966767/161703468-370ee395-6fdd-4d31-8a05-ce67f69be419.png)

Now we add a data into mongo container:

![image](https://user-images.githubusercontent.com/16966767/161704017-66819cc5-6ee1-4a22-82cc-61b9efc65b6c.png)

Now to see the working of the volumes I delete the container and I create a new mongo container mounted with this volume.

![image](https://user-images.githubusercontent.com/16966767/161704370-a058a56c-38fa-4efa-bab0-ef39a78a83ca.png)

We can see that the data saved in the volume still exist in this new volume, so this is currently the best way to share information between containers.

# Insert and Extract files

We can copy file from the host to the container for that we can use "cp command", first we see how to copy a file from the host into a folder /testing in ubuntu container:

![image](https://user-images.githubusercontent.com/16966767/161824793-ce0d5581-a867-4155-943a-8733b7ba6d60.png)

From the host we create a file prueba.txt and sent this file to the folder /testing into the ubuntu container with the name test.txt, the command cp use this structure:

```bash
docker cp PathfileHost nameContainer:/pathFileContainer (if this path dont exist into the container docker will create it)
```

![image](https://user-images.githubusercontent.com/16966767/161838124-956eb9ef-4193-49ca-bf89-461f1c9a6026.png)

Now we delete prueba.txt and we copy the testing folder from the container to the host in the folder /localtesting the structure is similar:

```bash
docker cp nameContainer:/pathContainer PathfileHost
```
So the cp command is : ```cp pathFrom pathTo  ``` and we use ":" for paths in the container.

![image](https://user-images.githubusercontent.com/16966767/161838706-dfa42bd4-a79b-42cc-a1f1-a7dd42cf400b.png)

**NOTE:** We can use docker cp in all container inclusive in the turned off containers.

# Difference into mount-bind and volume

![image](https://user-images.githubusercontent.com/16966767/161839360-6e9393de-f622-4931-9311-ed7843a89169.png)

We can see that the a container have 3 ways to access to system files in the host:
- bind mount -> container are linked directly with a files system of the host
- volume ->  container are linked to a volumes that are a space of memory into the host created by docker when only docker have access to this space of memory
- tmpfs mount (only avaliable in linux host) -> is like a volume that only exist in the memory of the container, so if the container are deleted this volume disappear, we use this when we need to save script to test the container like antivirus, etc.

In we use usually this types for:
- bind mount -> development, fast test
- volume -> share data into containers
- tmps mount -> save script to test the containers

**Next >> [Images](Images)**