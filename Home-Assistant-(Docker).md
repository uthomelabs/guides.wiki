The following instructions assume you have a host ready to run docker containers. Please see: https://docs.docker.com/get-docker/ for instructions on setting up your docker host.

Installation with Docker is pretty straight-forward. Adjust the following command so that:

    /PATH_TO_YOUR_CONFIG points at the folder where you want to store your configuration and run it.

    MY_TIME_ZONE is a [tz database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), like TZ=America/Los_Angeles

```
docker run -d \
  --name homeassistant \
  --privileged \
  --restart=unless-stopped \
  -e TZ=MY_TIME_ZONE \
  -v /PATH_TO_YOUR_CONFIG:/config \
  --network=host \
  ghcr.io/home-assistant/home-assistant:stable
```
If you prefer to use docker compose:

```
version: '3'
services:
  homeassistant:
    container_name: homeassistant
    image: "ghcr.io/home-assistant/home-assistant:stable"
    volumes:
      - /PATH_TO_YOUR_CONFIG:/config
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
    privileged: true
    network_mode: host
```
Once the Home Assistant Container is running Home Assistant should be accessible using `http://<host>:8123` (replace with the hostname or IP of the system). You can continue with onboarding.