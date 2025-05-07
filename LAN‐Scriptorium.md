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

1. NGINX.conf --> max upload size up to 1000M 
2. Needed bugfix for new installion --> docker-compose yaml/docker compose override fix + conf.d nginx.conf fix 
3. docker-compose.override.yaml --> autostart for container, healthchecks for necessary container 