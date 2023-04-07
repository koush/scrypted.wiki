Scrypted should only be installed on a Raspberry Pi 4 or later. Earlier models have poor networking performance and insufficient memory. They and are not suitable for continuous video streaming.

## 1. Check Raspbian Version

Install the latest Raspbian **Lite 64 bit** (no UI) using the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on a memory card.
  * If you are already running Raspbian **Lite 64 bit** , verify it is the latest version by running `cat /etc/os-release` in a Terminal. If you are running Raspbian Buster, you should [update to the latest version of Raspbian](https://www.raspberrypi.com/documentation/computers/getting-started.html) by doing a brand new installation. You may also apply [upgrade the OS in place](https://www.tomshardware.com/how-to/upgrade-raspberry-pi-os-to-bullseye-from-buster), but this is error prone and not recommended.

<!---
## 2. GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
  * Set it as high as possible. E.g, `256` for Raspberry Pi 4.
4. `Finish` and Save. Reboot your Pi.
-->


## 2. Installation

Your Raspberry Pi is now ready. Continue with one of the generic [Linux Installation](https://github.com/koush/scrypted/blob/main/README.md#installation) options.
