## Setting up Wikilink (externallinks) on Wikimedia servers
1. Log into [Horizon](http://horizon.wikimedia.org/) and create a new instance with image: Debian and flavour: m1.small
2. Associate a DNS hostname with the instance’s IP
3. Shell into the instance
4. Install docker ([https://docs.docker.com/engine/install/debian](https://docs.docker.com/engine/install/debian))
5. `sudo usermod -aG docker <your-user>` - add yourself to the docker group
6. `sudo adduser wikilink` - create a common user for convenience of access for all project members 
7. `sudo usermod -aG docker wikilink` -  add the common user to the docker group
8. `sudo su wikilink` - switch to the common user
9. `cd ~` - change directory to the common user’s home
10. `git clone https://github.com/WikipediaLibrary/externallinks.git` - clone the externallinks repo
11. `cd <repo_name>` - cd into the branch
12. Switch to the appropriate branch name ([help on setting remote and pulling](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes))
13. `docker swarm init` - create a swarm
14. `cp template.env .env` - copy the template.env to .env, where we’ll add some real values
15. Now’s the time to make changes (to the values within <>) to the .env file:
```
DJANGO_SETTINGS_MODULE=extlinks.settings.<local>
DJANGO_DB_HOST=db (or tasks.staging_db)
MYSQL_DATABASE=extlinks_db
MYSQL_ROOT_PASSWORD=<links>
REPLICA_DB_USER=<user>
REPLICA_DB_PASSWORD=<password>
TWL_API_TOKEN=<token>
```
16. `docker stack deploy -c <your-docker-compose>.yml <your_service_prefx>` - deploy your stack

### To update your images
Setup cron jobs; one for cleanup and a couple of others to update the images from Docker Hub (one for the app itself and one for eventstream)
1. `17 6 * * * docker system prune -a -f; docker volume rm $(docker volume ls -qf dangling=true)` - at 06:17 (just some random time) everyday force remove all unused images and stopped containers 
2. `*/5 * * * *  docker pull wikipedialibrary/externallinks:app<_branch_staging> >/dev/null && docker service update --image "wikipedialibrary/externallinks:app<_branch_staging>" "<staging_externallinks_app>"`- pull the appropriately named app image from docker to check its validity and discard. Now do a service update knowing the image is valid.
3. `*/5 * * * *  docker pull wikipedialibrary/externallinks:eventstream<_branch_staging> >/dev/null && docker service update --image "wikipedialibrary/externallinks:eventstream<_branch_staging>" "<staging_externallinks_eventstream>"` - similar to above pull the appropriately named evenstream image from docker to check its validity and discard. Now do a service update knowing the image is valid.

You should be all set.

### Some helpful commands: 
1. `watch -n 30 docker logs -f $(docker ps -a -q -f name=<staging_migrate> | head -n 1) ` - watch the docker logs for the container at the top of the given service name at an interval of 30 seconds
2. `docker ps` - lists all running containers
3. `docker service ls` - lists all services

## Pipeline – GitHub Workflows to Docker Hub
1. The [workflow](https://github.com/WikipediaLibrary/externallinks/blob/staging/.github/workflows/dockerpublish.yml) performs two distinct sets of operations – testing/migrating and pushing.
2. Push is permitted only when the tests and migrations pass and the commit is performed on certain branches (staging and master). 
3. Push tags two images (app and eventstream) and pushes them to Docker Hub.
4. We tag the same image twice, once with the branch name and once with the sha of the commit. This allows us to revert back to a previous image since images with branch names as their tags are overwritten on Docker Hub.
5. We use GitHub secrets to store our secrets. DOCKER_USERNAME and DOCKER_PASSWORD are the credentials of the shared user: wikipedialibrarybot

