This is a Raspberry Pi specific Docker configuration that enabled hardware accelerated video.

## Docker

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run --network host -v $(pwd)/scrypted:/server/volume --device /dev/video10:/dev/video10 --device /dev/video11:/dev/video11 --device /dev/video12:/dev/video12 koush/scrypted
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
        devices:
            - /dev/video10
            - /dev/video11
            - /dev/video12
        volumes:
            # LOCAL_STORAGE is the path on host to where the database will be written
            - LOCAL_STORAGE/scrypted:/server/volume
```