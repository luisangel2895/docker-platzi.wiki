For understand development in docker we need to fork and clone the repository https://github.com/platzi/docker, we can see that this repository is node application that is connected to mongo

![image](https://user-images.githubusercontent.com/16966767/162289573-8e4ca0f1-211a-4f71-8ee1-0b41a0b99397.png)

This app create an API that get the data from mongo db, if the connection is successful appears the message "Me conecte a la DB!".

Now we analyze our Dockerfile:

![image](https://user-images.githubusercontent.com/16966767/162290064-4120dd7e-0b5a-4e23-a83a-e9032baefd9a.png)

1. FROM ->first get the image of node v12
2. COPY-> copy all files of this current folder (.) to /usr/src/ path into the node container.
3. WORKDIR -> enter into the folder /usr/src
4. RUN -> execute the command ```npm install```
5. EXPOSE -> expose the port 3000 of the container, later we can use this port to connect with the container.
6. CMD -> execute the command : ```node index.js```, CMD is similar to RUN but is common use CMD to run a container, so we can write CMD in 2 ways:
- CMD["node", "index.js"] -> recommended standard way called exec form
- CMD node index.js -> obsolete

Now we build the image from into the folder:

![image](https://user-images.githubusercontent.com/16966767/162293575-3bf4d11c-83e6-4325-9dee-68be7641c15f.png)

We can see that after the image is downloaded, docker start to add the layouts, and finally we can see our image created.

Now we run the container with a extra flag (--rm), with this flag when the container stop running automatically will be deleted.

![image](https://user-images.githubusercontent.com/16966767/162299673-e95d87c8-f663-4b91-b7e7-8351589af3bc.png)

Finally our port 3000 in our host is connected with port 3000 in the container, so we can see in our host:

![image](https://user-images.githubusercontent.com/16966767/162300314-6fd6aade-55b7-4ddb-a582-4dcdf3c61828.png)
