## Setting up Wikilink (externallinks) on Wikimedia Debian server, using staging as an example.
1. Log into [Horizon](http://horizon.wikimedia.org/) and create a new instance with image: Debian and flavour: m1.small
1. Create a web proxy to enable http access to the instance.
1. Shell into the instance
1. Install docker ([https://docs.docker.com/engine/install/debian](https://docs.docker.com/engine/install/debian))
1. Install docker-compose ([https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/))
1. Become root
    1. `sudo su root`
1. Create a shared user to manage docker services.
    1. `adduser wikilink --disabled-password --quiet ||:`
    1. `usermod -aG docker wikilink`
1. Clone the externallinks repo
    1. `cd /srv`
    1. `git clone https://github.com/WikipediaLibrary/externallinks.git`
1. Check out appropriate branch.
    1. `cd /srv/externallinks`
    1. `git checkout staging`
1. Copy template.env to .env, and edit to add real values.
    1. `cp template.env .env`
    1. `vim .env`
1. Set permissions.
    1. `chown -R wikilink:wikilink /srv/externallinks`
1. `su wikilink` - become service user
1. Create a swarm.
    1. `docker swarm init`
1. Deploy. Note the config command which allows use of .env in swarm.
    1. `cd /srv/externallinks`
    1. `docker stack deploy -c <(docker-compose config) staging`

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
