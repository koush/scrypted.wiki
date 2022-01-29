## 1. Check Raspbian Version

Install the latest Raspbian Lite (no UI).

If you are already running Raspbian **Lite** version by running `cat /etc/os-release` in a shell on your Pi. If you are running Raspbian Buster, you should [update to the latest version of Raspbian](https://www.raspberrypi.com/documentation/computers/getting-started.html) by doing a brand new installation. You may also apply [upgrade the OS in place](https://www.tomshardware.com/how-to/upgrade-raspberry-pi-os-to-bullseye-from-buster), but this is error prone and not recommended.

If upgrading is not possible, use the `koush/scrypted:16` docker image if you encounter any startup errors.

## 2. Preparing the Raspberry Pi

```sh
sudo apt update && sudo apt upgrade
```

## 3. GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
  * Set it as high as possible. E.g, `256` for Raspberry Pi 4.
4. `Finish` and Save. Reboot your Pi.

#### Installation

Install using one of the following methods:
 * [Docker](https://github.com/koush/scrypted/wiki/Installation:-Docker-Linux)
   * This is the recommended method. Local installation may interfere with other software, like Homebridge, Home Assistant, or HOOBS.
 * [Local Installation](https://github.com/koush/scrypted/wiki/Installation:-Linux)
