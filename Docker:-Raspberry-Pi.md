This is a Raspberry Pi specific Docker configuration that enables hardware accelerated video.

## Pi Setup

Install Raspbian Lite.

## GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
  * Set it as high as possible. E.g, `256` for Raspberry Pi 4.
4. Return to the `Main Menu`. Navigate to `Advanced Options`.
  * Select `GL Driver`.
  * Select `GL (Fake KMS) Open GL Desktop Driver`
5. `Finish` and Save. Reboot your Pi.

Continue onto the next step using Docker or Docker Compose, per your preference.

## Docker

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run \
  --privileged \
  --network host \
  -d --restart unless-stopped \
  -e LD_LIBRARY_PATH=/opt/vc/lib \
  -v /opt/vc:/opt/vc \
  -v ~/.scrypted/volume:/server/volume koush/scrypted
```

## Docker Compose

```yaml
version: '3.5'

services:
    scrypted:
        privileged: true
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped
        network_mode: host
        environment:
            - TZ=America/Seattle
            - LD_LIBRARY_PATH=/opt/vc/lib
        volumes:
            - ~/.scrypted/volume:/server/volume
            - /opt/vc:/opt/vc

```

## Scrypted Management Console

Open https://localhost:10443/ (Change localhost as necessary to the IP address of the server)

## Auto Updates

Use [Watchtower](https://containrrr.dev/watchtower/) to automatically update your Scrypted Docker image.


## Notes

Hardware accelerated can be enabled on older Rasbpians with:

`  -e SCRYPTED_FFMPEG_PATH_ENV_VARIABLE=SCRYPTED_RASPBIAN_FFMPEG_PATH \`


or


`            - SCRYPTED_FFMPEG_PATH_ENV_VARIABLE=SCRYPTED_RASPBIAN_FFMPEG_PATH`