This is a Raspberry Pi specific Docker configuration that enables hardware accelerated video.

## Pi Setup

Install Raspbian Lite.

## GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
  * Set it as high as possible. E.g, `256` for Raspberry Pi 4.
4. `Finish` and Save. Reboot your Pi.

Continue by completing the [generic Linux Docker instructions](https://github.com/koush/scrypted/wiki/Docker#docker-generic-linux).
