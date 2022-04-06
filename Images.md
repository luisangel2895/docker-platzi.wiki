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

