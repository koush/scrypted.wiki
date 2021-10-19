This is a Raspberry Pi specific Docker configuration that enables hardware accelerated video.

## GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
4. Set it as high as possible. E.g, 256 for Raspberry Pi 4.
5. Reboot your Pi.

Continue onto the next step using Docker or Docker Compose, per your preference.

## Docker

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run \
  --network host \
  --device /dev/video10:/dev/video10 \
  --device /dev/video11:/dev/video11 \
  --device /dev/video12:/dev/video12 \
  -d --restart unless-stopped \
  -v ~/scrypted:/server/volume koush/scrypted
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
            - ~/scrypted:/server/volume

```


## Docker Configuration Notes

The following video devices must be forwarded in Docker for hardware acceleration to be available:

```yaml
- /dev/video10
- /dev/video11
- /dev/video12
```

These devices are forwarded in the sample configurations above.
