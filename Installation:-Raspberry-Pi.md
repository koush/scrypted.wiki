## 1. Check Raspbian Version

Install the latest Raspbian Lite (no UI).
  * If you are already running Raspbian **Lite** version by running `cat /etc/os-release` in a shell on your Pi. If you are running Raspbian Buster, you should [update to the latest version of Raspbian](https://www.raspberrypi.com/documentation/computers/getting-started.html) by doing a brand new installation. You may also apply [upgrade the OS in place](https://www.tomshardware.com/how-to/upgrade-raspberry-pi-os-to-bullseye-from-buster), but this is error prone and not recommended.

## 2. GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
  * Set it as high as possible. E.g, `256` for Raspberry Pi 4.
4. `Finish` and Save. Reboot your Pi.

## 3. Installation

Your Raspberry Pi is now ready.

Install using one of the following methods:
 * [Docker](https://github.com/koush/scrypted/wiki/Installation:-Docker-Linux) - This is the recommended method. Local installation may interfere with other software, like Homebridge, Home Assistant, or HOOBS.
 * [Docker Compose](https://github.com/koush/scrypted/wiki/Installation:-Docker-Compose)
 * [Local Installation](https://github.com/koush/scrypted/wiki/Installation:-Linux) - Use this if Docker scares you or whatever.
