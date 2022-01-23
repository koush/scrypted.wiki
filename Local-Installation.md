Running on Docker is highly recommended on Linux, but option is not available on Windows or Mac.
Below are the instructions to run Scrypted locally.

### Linux Installation (including Raspberry Pi)

**Please be aware that a local installation will download Node 16 which may cause problems with other software that relies on older versions of Node.**

This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-linux.sh) will download all the dependencies, including node 16, python, and install Scrypted as a service. Use the copy to clipboard button to copy the script below and then paste it into a terminal.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-linux.sh | sudo SERVICE_USER=$USER bash
```

### Mac Installation

This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-mac.sh) does **NOT** install [node 16](https://nodejs.org/en/download/) or [Homebrew](https://brew.sh). You must install those yourself prior to running this script. Use the copy to clipboard button to copy the script below and then paste it into a terminal.

This script will download all other dependencies. See below for manual instructions.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-mac.sh | bash
```

You can make this Scrypted start automatically by creating a [Login Script](https://github.com/koush/scrypted/wiki/Local-Installation-(Advanced)#mac).

## Scrypted Management Console

Open https://localhost:10443/ (Change localhost as necessary to the IP address of the server).

## Local Installation (Advanced Users)

Other operating systems or detailed notes are available [here](https://github.com/koush/scrypted/wiki/Local-Installation-(Advanced)). **This is for reference purposes or custom installation only. This is not necessary if you were able to complete the steps above.**
