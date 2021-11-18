This guide provides step-by-step instructions to show you how to install Scrypted on Docker as a service so it will automatically start on boot.

- [Prerequisites](#prerequisites)
- [Install Scrypted](#install-scrypted)
  * [Step 1: Ensure Docker Compose is installed](#step-1-ensure-docker-compose-is-installed)
  * [Step 2: Create Docker Compose Manifest](#step-2-create-docker-compose-manifest)
- [Configuration Reference](#configuration-reference)

# Prerequisites

Before you get started, make sure you have the following ready:

* A Linux host with [Docker installed](https://docs.docker.com/install/) or a NAS that supports Docker.

For a quick start you can use following commands:

```
curl -fsSL https://get.docker.com -o get-docker.sh # FOLLOW ON SCREEN INSTRUCTIONS (`usermod -aG docker ${USER}`)
apt-get install docker-compose
```

* Scrypted **does not work** when running in Docker for Mac or Docker for Windows due to [this](https://github.com/docker/for-mac/issues/68) and [this](https://github.com/docker/for-win/issues/543).

### Synology Users:

* [Scrypted with Docker on Synology DSM](https://github.com/koush/scrypted/wiki/Docker_SynologyNAS)

# Install Scrypted

The [Scrypted Docker image](https://github.com/koush/scrypted) supports `amd64`, `armv7` and `arm64` host architectures. The correct image for your system will automatically be downloaded.

## Step 1: Ensure Docker Compose is installed

[Docker Compose](https://docs.docker.com/compose/install/) is the easiest way to start and maintain your Scrypted Docker image. Make sure you have the latest version of the `docker-compose` command installed on your system.

See https://docs.docker.com/compose/install/ for instructions.

## Step 2: Create Docker Compose Manifest

After ensuring Docker Compose is installed create a new file named `docker-compose.yml` that contains the following:
It is best to create this docker-compose.yml file in a newly created Directory. (e.g. /home/user/scrypteduser/scrypted)
This way your config will be stored in /home/user/scrypteduser/scrypted/scrypted

```yml
version: '3.5'
services:
    scrypted:
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped # auto start
        network_mode: host
        #devices:
        #  - /dev/vchiq:/dev/vchiq # add hw video accelerators and usb devices to pass through
        environment:
            - TZ=Europe/Vienna # adjust to your TZ
        volumes:
            - ./scrypted:/server/volume # ./scrypted will be your data volume, created in the same folder
        healthcheck: # this will give you a meaningful container status
          test: ["CMD", "curl", "-f", "-k", "-L", "https://localhost:10443/"]
          interval: 1m30s
          timeout: 10s
          retries: 3
          start_period: 40s
```

## Step 3: Start Scrypted

Run the following command to start the Scrypted Docker container:

```
docker-compose up -d
```

## Complete: Login to the Scrypted UI

The Scrypted web interface will allow you to install, remove and update plugins and manage other aspects of your Scrypted service.

Login to the web interface by going to `http://<ip address of your server>:10443`.

To find the IP address of your server you can run:

```
hostname -I
```

To upgrade the Scrypted docker image you will need to download the latest version of the Docker image. This can be done using the following commands:

```shell
# run these commands from the same directory you created the docker-compose.yml file in
docker-compose pull
docker-compose up -d
```

After running these commands your Scrypted Docker container will automatically restart if there was an update available.

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Scrypted using the instructions below.

|                       | File Location / Command                      |
|-----------------------|----------------------------------------------|
| **Storage Path**      | `/server` (inside container)                 |
| **Restart Command**   | `docker restart scrypted`                    |
| **Stop Command**      | `docker stop scrypted`                       |
| **Start Command**     | `docker start scrypted`                      |
| **View Logs Command** | `docker logs -f scrypted`                    |