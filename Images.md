Basically the container and the data expose solved the execution of the app, and for the other two problems (building, distribution) docker use images.
The images are the templates to create a containers its similar in POO to a classes.

With ```docker image ls``` we can see all the images that we have:

![image](https://user-images.githubusercontent.com/16966767/161875085-580606a2-c1f9-4fee-b6bf-975f5b7aaa59.png)

**NOTE:** When we run a container docker search the image in docker hub and if this image isn't in our host docker download the image and create the container based in this image, finally run the container, but if the image exist in our docker just create a container based in the image and run the container. 

**NOTE:** When we download a image from docker-hub and don't write the version by default, docker get the latest version, we cha see the version of our images in the TAG part in docker image ls.

