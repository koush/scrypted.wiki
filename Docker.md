Below are the basic steps to run Scrypted in Docker.

**See the specific guides below for hardware accelerated video setup.**

### Guides

* [Synology NAS](https://github.com/koush/scrypted/wiki/Docker:-Synology-NAS)
* [Raspberry Pi](https://github.com/koush/scrypted/wiki/Docker:-Raspberry-Pi)

## Docker

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run \
  --network host \
  -d --restart unless-stopped \
  -v $(pwd)/scrypted:/server/volume koush/scrypted
```

## Docker Compose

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
            # LOCAL_STORAGE is the path on host to where the database will be written
            - LOCAL_STORAGE/scrypted:/server/volume
```

## Docker Compose with Z-Wave USB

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
        devices:
            - /dev/ttyACM0
        volumes:
            # LOCAL_STORAGE is the path on host to where the database will be written
            - LOCAL_STORAGE/scrypted:/server/volume
```

