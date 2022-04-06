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

**NOTE: **The name of the image and the version must be in lowercase so we can use - to separate words.

Each step in the Dockerfile is a layer in this case we have 2 layers:
 
![image](https://user-images.githubusercontent.com/16966767/161885971-808af8d0-534a-41c7-b2c7-0557ea1dbf6a.png)

And now we can see the image in docker image ls:

![image](https://user-images.githubusercontent.com/16966767/161886047-1d9e560c-3a24-402d-9fc2-d64f336484ba.png)

## Layers in image

![image](https://user-images.githubusercontent.com/16966767/161886140-9ca02635-110a-41f4-84f9-6b34e241cf7e.png)


