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

## Check Raspbian Version

You can check your Raspbian version by running `cat /etc/os-release` in a shell on your Pi. If you are running Raspbian Buster, you  should update to the latest version of Raspbian. If this is not possible, must use the `koush/scrypted:16` docker image due to bugs in the Raspbian OS. Upgrading the OS is recommended.

## Docker Installation

Continue by completing the [generic Linux Docker instructions](https://github.com/koush/scrypted/wiki/Docker#docker-generic-linux).

