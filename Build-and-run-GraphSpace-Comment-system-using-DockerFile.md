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
2. What are the required code changes to use this docker? Explain the purpose of each file added to the code base.
3. How can a Django app running in a docker instance interface with Apache?
4. How can a developer run this docker build on their local machines and test their code changes? Explain the process.
