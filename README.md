# Prometheus setup for pi5/qnap

Run grafana and prometheus in a container with the data stored on NAS via NFS.

* export storage location r/w from NAS
* update .env with the IP address of the NFS server
* update docker-compose.yml to create a volume from the NFS location
* `docker compose up -d`
* connect to port 3000. Note that it can take a long time (minutes) for the setup to come up initially

## Getting data

* install node-connector on linux boxes
* update prometheus.yml with the new "job"
* restart containers
