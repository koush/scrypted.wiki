Below are the basic steps to run Scrypted in Docker. **See the specific guides below for hardware accelerated video setup.**

## Mac/Windows Disclaimer

Be aware that Docker is intended for use on Linux based host operating systems. Docker on Mac or Windows will have limited functionality due to host networking (`--network host`) not being properly supported by Docker for Mac/Windows on those platforms: namely, HomeKit pairing will fail. It is possible, however, to use bridged networking in Hyper-V or VMWare Fusion, and then run Docker in the Linux VM.

## Installing Docker (Linux)

If you do not have docker installed, you can install it easily with [this script](https://github.com/docker/docker-install).

```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker
# you may need to log out and back in to apply the user changes.
```

## Guides

If you're running on the specific hardware below, it is recommended to check the guide first for optimal settings.

* [Synology NAS](https://github.com/koush/scrypted/wiki/Docker:-Synology-NAS)
* [Raspberry Pi](#raspberry-pi)
* [ReadyNAS](https://github.com/koush/scrypted/wiki/Docker:-ReadyNAS)

There is also a [Video](https://www.youtube.com/watch?v=ybc1YE3aUdg&feature=youtu.be) available for general Linux/Pi installation.

## Docker

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run \
  --network host \
  --device=/dev/video10:/dev/video10 \
  --device=/dev/video11:/dev/video11 \
  --device=/dev/video12:/dev/video12 \
  -d --restart unless-stopped \
  -v ~/.scrypted/volume:/server/volume koush/scrypted
```

## Docker Compose

Using docker compose instead of the command line is recommended. You can install it with `brew install docker-compose` (Mac) or `sudo apt install docker-compose` (Debian/Linux).

Create the following file `docker-compose.yml`, and then run `docker-compose up`.

```yaml
version: '3.5'

services:
    scrypted:
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped
        network_mode: host
# uncomment to pass through hardware acceleration devices.
# this is generally not necessary, and not supported on some systems.
#        devices:
#            - /dev/video10:/dev/video10
#            - /dev/video11:/dev/video11
#            - /dev/video12:/dev/video12
        volumes:
            - ~/.scrypted/volume:/server/volume
        logging:
            driver: "json-file"
            options:
               max-size: "10m"
               max-file: "10"
```

## Scrypted Management Console

Open https://localhost:10443/ (Change localhost as necessary to the IP address of the server)

## Auto Updates

Use [Watchtower](https://containrrr.dev/watchtower/) to automatically update your Scrypted Docker image.

## Hardware Guides

### Raspberry Pi

This is the Raspberry Pi specific Docker configuration that enables hardware accelerated video.

#### Check Raspbian Version

You can check your Raspbian **Lite** version by running `cat /etc/os-release` in a shell on your Pi. If you are running Raspbian Buster, you should [update to the latest version of Raspbian](https://www.raspberrypi.com/documentation/computers/getting-started.html) by doing a brand new installation. You may also apply [upgrade the OS in place](https://www.tomshardware.com/how-to/upgrade-raspberry-pi-os-to-bullseye-from-buster), but this is error prone and not recommended.

If upgrading is not possible, use the `koush/scrypted:16` docker image if you encounter any startup errors.

#### Preparing the Raspberry Pi

```sh
sudo apt update && sudo apt upgrade
```

#### GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
  * Set it as high as possible. E.g, `256` for Raspberry Pi 4.
4. `Finish` and Save. Reboot your Pi.

#### Docker Installation

Continue by completing the [generic Linux Docker instructions](#docker).

