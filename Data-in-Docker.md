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


**NOTE:** Basically the bind mount is like a connection into a folder in our host and a folder into a container but bind mount give to container the total access to the folder in the host, so if the folder in the host is a root folder and the container isnt very trustworthy probably this generate security problems for our host.

 

