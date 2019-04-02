### Running Docker
The reason we have a docker setup is to make it easier for you to run GraphSpace on your local machine. Follow these steps to build and run the graphspace docker image on your machine to setup the comment system locally:
1. Install Docker
 
   Check out [How To Install and Use Docker on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) to learn how to install Docker on Ubuntu instances.

2. Install Docker-compose

   Check out [How To Install Docker Compose on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-16-04) to learn how to install Docker Compose on Ubuntu instances.

3. Clone the GraphSpace repo

   `git clone -b comment-system https://github.com/bruce-wayne99/GraphSpace.git`

4. Go to GraphSpace repo.


5. Purging all dangling and unused images, containers, volumes, and networks

   ``` 
   # These commands work for Ubuntu 16.04
   sudo docker system prune
   sudo docker system prune -a
   ```

6. Run docker 
   ```
   sudo docker-compose up
   ```
7. Go to `0.0.0.0:8002` in your browser to access GraphSpace.


## Questions that documentation needs to address

1. How did you create this docker build?
- I have created this docker build with the help of [Dockerfile](https://docs.docker.com/engine/reference/builder/). A Dockerfile is a text file that has a series of instructions on how to build your image. It supports a simple set of commands that we can use in our Dockerfile.
- On a whole, a Dockerfile helps in building an image with packages installed inside it, here I have used the Dockerfile to install all the necessary dependencies and packages to run GraphSpace.  
 - For packages such as redis, elasticsearch we have to configure them first before using. So, we keep a set of configuration files and copy them to the necessary locations for updating the configuration once the image is built successfully.
- I have included a script which runs once the image has been built successfully which copies the necessary configuration files, creates database and starts the GraphSpace server.
- Finally we have to forward the port to our local machine on which the docker container is running so that we can use the application in our browser on localhost.
- I have used [Docker Compose](https://docs.docker.com/compose/) to integrate the process of building the image, configuring the installed packages, running the GraphSpace server and forwarding the port.
2. What are the required code changes to use this docker? Explain the purpose of each file added to the code base.
3. How can a Django app running in a docker instance interface with Apache?
4. How can a developer run this docker build on their local machines and test their code changes? Explain the process.
