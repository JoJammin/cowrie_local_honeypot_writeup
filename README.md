# cowrie_local_honeypot_writeup
Before beginning my DevOps project, I'm running a local instance of Cowrie as a docker container on my Arch-Linux distribution.
# Cowrie Local Docker Image setup
### JoJammin website coming soon, a blog for all of my project write-ups to live. 

### This is my build log/documentation in order, including the decisions I made in the order I made them for learning purposes.
### A version of this in a more efficient/followable order will exist in my threat intel writeup for my DevOps version of this project.
I began by creating a local project directory, /Projects/cowrie_docker
Anything I need to test can be staged here.
From there, I ran
sudo docker pull cowrie/cowrie
which downloaded an existing docker image onto my system.
I verified Docker was running, using 
systemctl status docker

To start my docker container, I ran :
docker run -d \
--name cowrie \
-p 127.0.0.1:2222:2222 \
cowrie/cowrie:latest

As a note, this binds the honey-pot to my loopback address at 127.0.0.1, it is not exposed to the internet for security reasons,
as this is an exercise in gaining familiarity with cowrie. 

Verified that the container deployment was successful by running 
docker ps
Which shows all running docker containers.

I ran the command 
docker logs -f cowrie
Which allows me to track standard output and standard error on the cowrie container through my terminal. 
Helpful for troubleshooting and observing activity on the honeypot.
From there, I opened a second window and connected using
ssh -p 2222 root@127.0.0.1
Which connected to my cowrie container. If your connection is successful, congratulations, successful cowrie container deployment!
The logs -f command allowed me to track standard outputs and errors on the container, which will be good for the future DevOps project where I have this visualized in Kibana.

After my initial connection was successful, I exited and began executing python from the Docker container by running
docker exec -it cowrie /usr/bin/python3
This allowed me to inspect the docker container's directory structure by running 
import os
os.getcwd()
os.listdir(".")

Further gaining familiarity with cowrie and docker, I copied Cowrie's /etc directory from its docker container to my local project directory
docker cp cowrie:/cowrie/cowrie-git/etc .
There was no .cfg file, so I made one.
nano etc/cowrie.cfg
[honeypot]
hostname = devops-lab

From here, I copied /etc/cowrie.cfg from my local project directory /Projects/cowrie_docker to cowrie's /etc folder within the docker container
The goal here was to practice editing Cowrie's docker container manually before switching to bind mounts, which will be the foundation of my DevOps CyberThreatIntel project

docker cp ./etc/cowrie.cfg cowrie:/cowrie/cowrie-git/etc/cowrie.cfg
docker restart cowrie (Necessary to reflect updated .cfg file)

Cowrie's configuration system uses layered configuration, bundled default configuration settings are contained in 
cowrie.cfg.dist
To overwrite individual settings to your preferences, you'll need to make a cowrie.cfg file in a separate directory, and copy it over. 
Cowrie will give priority to your custom mounted cowrie.cfg file over cowrie.cfg.dist.
This allows you to make customizations in a fashion that minimizes configuration drift. 

As a last step before moving this from provisioning this into Microsoft Azure using Terraform, I familiarized myself with bind mounts.
Bind mounts automate updating cfg files so you don't need to run the copy command every time you want to update or modify your configuration.

### Mount Volume
Before I could create a new bind-mounted container, I thought it would be best to create a new Docker volume, cowrie-data, which will serve as persistent storage
for both the logs I've created during my initial cowrie container and the new bind mounted cowrie container.

### Commands for creating new docker volume
docker volume create cowrie-data
docker volume ls
/ cowrie data
docker volume inspect cowrie-data
"CreatedAt": "2026-11-25T15:01:07-08:00",
"Driver": "local",
"Labels": null,
"Mountpoint": "/var/lib/docker/volumes/cowrie-data/_data",
"Name": "cowrie-data",
"Options": null,
"Scope": "local

Now that the volume exists, it's time to close my cowrie container and populate my new volume with data.

docker stop cowrie
docker rename cowrie cowrie-backup

### Identify where my runtime data is stored on prior container

OLD_VAR=$(docker inspect cowrie-backup \
  --format '{{json .Mounts}}' \
  | jq -r '.[] | select(.Destination == "/cowrie/cowrie-git/var") | .Name')
Run echo"$OLD_VAR" to confirm your source volume is correct prior to migration.
### Migrate data to new volume
docker run --rm --network none \
  --mount type=volume,source="$OLD_VAR",target=/old,readonly \
  --mount type=volume,source=cowrie-data,target=/new \
  alpine:3.22 cp -a /old/. /new/

## Time to create new container, bind mounted config and volume mounted logs.
docker run -dp 127.0.0.1:2222:2222 --name=cowrie \
--mount type=bind,source="$(pwd)/etc/cowrie.cfg",target=/cowrie/cowrie-git/etc/cowrie.cfg,readonly \
--mount type=volume,source=cowrie-data,target=/cowrie/cowrie-git/var \
cowrie/cowrie:latest

## Verifying successful bind mount!
To verify that the bind mount was successful, we are going to 
* ssh into the Cowrie container, verify the current hostname | ssh -p 2222 root@127.0.0.1
* Take your local config file and edit the hostname, in my case from hostname=devopslab to hostname=bindmounttest
* Restart Cowrie | docker restart cowrie
* ssh back in, and confirm that the hostname is bintmounttest, done without manually copying your config file from your local directory to cowrie's docker container.

## Next, onto Terraform and the Cloud!

