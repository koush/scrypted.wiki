Below are the basic steps to run Scrypted in Docker. **See the specific guides below for hardware accelerated video setup.**

## Mac/Windows Disclaimer

Be aware that Docker is intended for use on Linux based host operating systems. Docker on Mac or Windows will have limited functionality due to host networking (`--network host`) not being properly supported by Docker for Mac/Windows on those platforms: namely, HomeKit pairing will fail. It is possible, however, to use bridged networking in Hyper-V or VMWare Fusion, and then run Docker in the Linux VM.

## Guides

* [Synology NAS](https://github.com/koush/scrypted/wiki/Docker:-Synology-NAS)
* [Raspberry Pi](https://github.com/koush/scrypted/wiki/Docker:-Raspberry-Pi)
* [ReadyNAS](https://github.com/koush/scrypted/wiki/Docker:-ReadyNAS)

## Docker (Generic Linux)

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run \
  --network host \
  -d --restart unless-stopped \
  -v ~/.scrypted/volume:/server/volume koush/scrypted
```

## Docker Compose

Using docker compose is recommended. You can install it with `brew install docker-compose` (Mac) or `sudo apt install docker-compose` (Debian/Linux).

Create the following file `docker-compose.yml`, and then run `docker-compose up`.

```yaml
version: '3.5'

services:
    scrypted:
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped
        network_mode: host
        environment:
            - TZ=America/Seattle
        volumes:
            - ~/.scrypted/volume:/server/volume
```

## Scrypted Management Console

Open https://localhost:10443/ (Change localhost as necessary to the IP address of the server)

## Auto Updates

Use [Watchtower](https://containrrr.dev/watchtower/) to automatically update your Scrypted Docker image.