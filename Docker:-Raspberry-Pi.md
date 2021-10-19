This is a Raspberry Pi specific Docker configuration that enables hardware accelerated video.

## GPU Setup

Set your GPU Memory as high as possible.

To do this you can either use:
* The `raspi-config` command
* Edit your `/boot/config.txt`

### Option 1: raspi-config

Run `sudo raspi-config`, select `Performance Options` and then select `GPU Memory`.

Set it as high as possible, e.g, 256 for Raspberry Pi 4.

### Option 2: /boot/config.txt

Open `/boot/config.txt` in your favorite text editor (vi/nano...).

```sh
vi /boot/config.txt
```

and add a line to the end of the file with your wanted Gpu Memory Size:

```
gpu_mem=256
```

Reboot your Pi.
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
  -v /home/pi/scrypted:/server/volume koush/scrypted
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
            - /home/pi/scrypted:/server/volume
```


## Docker Configuration Notes

The following video devices must be forwarded in Docker for hardware acceleration to be available:

```yaml
- /dev/video10
- /dev/video11
- /dev/video12
```

These devices are forwarded in the sample configurations above.
