Basically the container and the data expose solved the execution of the app, and for the other two problems (building, distribution) docker use images.
The images are the templates to create a containers its similar in POO to a classes.

With ```docker image ls``` we can see all the images that we have:

![image](https://user-images.githubusercontent.com/16966767/161875085-580606a2-c1f9-4fee-b6bf-975f5b7aaa59.png)

**NOTE:** When we run a container docker search the image in docker hub and if this image isn't in our host docker download the image and create the container based in this image, finally run the container, but if the image exist in our docker just create a container based in the image and run the container. 

**NOTE:** When we download a image from docker-hub and don't write the version by default, docker get the latest version, we cha see the version of our images in the TAG part in docker image ls.

An image is composed by layers, each line of downloading when we download an image is a layer, docker divide the image in layers to be more efficient, parallelizing the images, docker download the image from docker hub: https://hub.docker.com/

In docker hub we can see the diverent version or tags of each image for example for ubuntu image:

![image](https://user-images.githubusercontent.com/16966767/161880223-bdd35909-9da8-4b0a-b7e4-0e6265c03c60.png)

We can get images from the docker-hub or for a private repositories, to get image from docker hub we use:

 ```docker pull imageName:version```

![image](https://user-images.githubusercontent.com/16966767/161879393-505bb90e-e218-4794-b5d0-c8ffd7f547f5.png)

![image](https://user-images.githubusercontent.com/16966767/161880337-b7c51a68-63f7-4331-9047-c0029d4cc247.png)

We need to consider that docker save all the image that we downloaded in our host, so we need to have only the necessary image for the space.

# Create a image

For create a image we need to use a dockerfile the process to create an image is:
1. create the dockerfile, that its a file that describe the steps to create this image
2. build the dockerfile, with this the image is created

Usually in the steps into dockerfile we create many different containers, so an image can run many different type of containers, the most simple images are the images that create base containers like ubuntu, mongo, python, etc. In similar concepts to views in android, one image can contain other images simples.

![image](https://user-images.githubusercontent.com/16966767/161882291-6673e665-5413-461e-b5ef-09632ace0a4f.png)

## Creating an image

1. first we create a /images folder where into we create a Dockerfile

![image](https://user-images.githubusercontent.com/16966767/161883045-e44c5c66-5a26-41c8-9815-497f9bd9ac35.png)

2. now create the Dockerfile, when we create a image we need to start from base image in this case from ubuntu and after we create a file into this.

![image](https://user-images.githubusercontent.com/16966767/161883940-7bfabc4d-4aa7-4125-822f-ac5f648908a3.png)

3. now we build the Dockerfile to build the image with the command:

```
docker build -t nameImage:versionImage pathDockerfile
```

In this case we run this command into /images folder so the path is "."

![image](https://user-images.githubusercontent.com/16966767/161885731-e2d2885a-aad4-4235-9238-c8441cbfa9c7.png)

**NOTE: ** The name of the image and the version must be in lowercase so we can use - to separate words.

Each step in the Dockerfile is a layer in this case we have 2 layers:
 
![image](https://user-images.githubusercontent.com/16966767/161885971-808af8d0-534a-41c7-b2c7-0557ea1dbf6a.png)

And now we can see the image in docker image ls:

![image](https://user-images.githubusercontent.com/16966767/161886047-1d9e560c-3a24-402d-9fc2-d64f336484ba.png)

## Layers in image

![image](https://user-images.githubusercontent.com/16966767/161886140-9ca02635-110a-41f4-84f9-6b34e241cf7e.png)

**NOTE:** An image is a layer sets, so when we do the command build this buid point to the last layer (touch file), this layer point to the up layer (FROM ubuntu)
and this layer point to the ubuntu:latest in docker hub(because we dont define the version into Dockerfile). Each layer is a difference with the before layer similar to git.

4. Finally we create a container based in this image:

![image](https://user-images.githubusercontent.com/16966767/161889149-4f4d338b-3a97-4e81-bd20-ac6e7c437ede.png)

And into this container we can find the file hi-angel.txt that we order to create as layer into Dockfile.

## Publish our image

1. To publish our image first we need to login into docker with:

```
docker login
```

![image](https://user-images.githubusercontent.com/16966767/161889419-3e2c7f9f-f89a-49bf-a23d-a46bd8dd4f7e.png)

2. Now we need to change the name to our image to a standar name in docker this standar name have this format:

```
usernameDocker/nameImageBase:ourVersionofImageBase
```

To change the name and version of a image we use : 

```
docker tag currentName:currentVersion newName:newVersion
```

![image](https://user-images.githubusercontent.com/16966767/161890145-21a3b5ba-a08d-4866-9981-c58db2f95fbb.png)

When we do this we dont create a new image we only create a new tag, one tag is a name that point the last layer of an image so in this case we have 2 tags that points to the last layer (touch file), but not 2 images.

![image](https://user-images.githubusercontent.com/16966767/161890286-cf2a7c8f-e116-4135-8f8f-f9ec557a1cf1.png)

3. And now as to get the repository we use pull, similar to git to publish a repository we use "push", so : 

```
docker push nameImage:tagImage
```

![image](https://user-images.githubusercontent.com/16966767/161891004-3f666b8e-ea5f-4a2b-99d4-c7fb1e8d4557.png)

Docker only push the layer (touch file), because docker has the other layers (FROM ubuntu) in the original repositories.

**NOTE:** Now if we have 1 image and this image don't have activity in 6 months docker hub will delete it.

## Layout system

An image in docker is a set of layouts, we can underestand how is compose an image with its Dockerfile, in dockerhub the public images has a public Dockerfile

![image](https://user-images.githubusercontent.com/16966767/162102262-944464e8-786b-43f4-a2b3-4b38245d1deb.png)

Each command into Dockerfile create a new layout, in the case on ubuntu latest has 3 layers:

![image](https://user-images.githubusercontent.com/16966767/162102808-05f5eab1-be09-40ce-808a-c8b3c2c2e110.png)

We can see the layers of an image in the console with the command "history"

![image](https://user-images.githubusercontent.com/16966767/162103303-5a18c3ea-a16e-4e16-bd4c-12cb8a8c917e.png)

We can see that in our image we have 3 layout, and the layout with need more processor is the fist layout.

### Dive

There are a tool called dive, we can install this tool here : https://github.com/wagoodman/dive, after installed dive with this we can see all features of an image like : layouts and the changes in each layout in the image:

![image](https://user-images.githubusercontent.com/16966767/162108610-3513e3b5-c323-443b-91fa-580b99603a3b.png)

Now we can see more detail of the image:

![image](https://user-images.githubusercontent.com/16966767/162108056-0a27a7ef-eeb5-4cb6-885a-49dd8a80e5f0.png)

When we push tab we go to the right panel and in the menu of this right panel we can choose what we can see of the image by default is all selected in this pannel:

![image](https://user-images.githubusercontent.com/16966767/162108272-9996044d-0095-4c0b-974e-7d2ce555a01a.png)

But we can use ctrl to unselected what we want, for this case we only select "added and atribute" with  this only show the files that are modified in this layout, so if we select the last layout (layout touch) we can see the file:

![image](https://user-images.githubusercontent.com/16966767/162108578-30d42acd-1a3c-40d0-88ec-3abe05c1927c.png)

Now in our Dockerfile we add other layout when we delete the file created into ubuntu:

![image](https://user-images.githubusercontent.com/16966767/162108822-c6d3d7c0-b6ce-4a7e-853b-40f19a8acca6.png)

Now we build the new image:

![image](https://user-images.githubusercontent.com/16966767/162108962-ef9fd4bd-9cd9-4824-b7dc-90ee58be150d.png)

Now we see the image with dive: 

![image](https://user-images.githubusercontent.com/16966767/162109023-7a3c366b-9194-451e-b5f1-c2bf9bceee0d.png)

![image](https://user-images.githubusercontent.com/16966767/162109366-f3a07c9f-4a22-4249-9412-a7bec7b4c712.png)

We see that the last if a create a file and after in other layout I delete this file , I will create 2 layout (the layouts not delete themselves), the system of layout of docker is similar to commits in git, each layout is a difference compared with the before layout.

This practice to create a file in one layout and delete in other is a bad practice use space when we create the file that after we deleted and in one container when we install libraries or dependencies the space is important, usually the ideal is the less quantity of layouts and if we want to install one library in a container and after delete some files we do that in only 1 command or in only 1 layout. The layouts are immutable, so if docker find one layout with this id execute will be created faster.

## Conclusion

In conclusion the images are the names that point to one layout when this layout can or not point to other layout.

**NOTE:** One container is created based on an image, but docker add a mutable layout for a container in this mutable layout is saved all changes that we do in our container, like add files, things in interactive mode, etc.

![image](https://user-images.githubusercontent.com/16966767/162112611-3cee18c7-c926-4cde-bb7b-187828623be1.png)

**NOTE:** We cant modify the layout of an image when the image was built except the mutable layout.

We can became changes in the mutable layout in immutable with docker commit, similar to GitHub save the state of changes in a tag in this mutable layout but in this case like immutable so this immutable data committed now its a new layout.

