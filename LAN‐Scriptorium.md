**Description**

Escriptorium Instance in a closed off Subnetwork; Only reachable at the workplace 

**Workstation** 

* OS: Linux 
* RAM: 64 GB (upgradeable)
* CPU: Intel i7 14700 (20 Cores, 28 Threads)
* GPU (not yet - but possible)
* 1 TB SSD
* 8 TB HDD

**Necessary Changes**

_1. Needed bugfix for new installion --> docker-compose fix + conf.d nginx.conf fix. _

Step 1: Download nginx.conf folder from [here](https://github.com/glossIT/transformations/tree/main/LanScriptorium_Necessities/conf.d) <br/>
Step 2: While Escriptorium/the containers are running > Locate nginx container files > replace conf.d with new conf.d folder
*  If Necessary up the upload amount (client_max_body_size) in nginx file to higher amount
*  Save nginx.conf file somewhere findable
*   `docker cp <path to nginx.conf> escriptorium-nginx-1:/etc/nginx/conf.d` to copy the nginx file in the right container place <br/>

Step 3: Change the docker-compose yaml file with the docker-compose file [here](https://github.com/glossIT/transformations/tree/main/LanScriptorium_Necessities/DockerFiles)

Step 4: docker compose restart or docker compose up -d; 

The webpage should now be visible.

 _2. docker-compose.override.yaml_ 

For container restarting options, as well as container healthchecks, there is a docker-compose.override.yaml [here](https://github.com/glossIT/transformations/tree/main/LanScriptorium_Necessities/DockerFiles)


autostart for container, healthchecks for necessary container 