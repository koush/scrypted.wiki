Running on Docker is highly recommended on Linux, but option is not available on Windows or Mac.
Below are the instructions to run Scrypted locally.

### Linux Installation (including Raspberry Pi)

This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-linux.sh) will download all the dependencies, including node 16, python, and install Scrypted as a service. See
below for manual instructions.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-linux.sh | sudo SERVICE_USER=$USER bash -e
```

Scrypted should now be 

### Mac Installation

This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-mac.sh) does **NOT** install [node 16](https://nodejs.org/en/download/) or [Homebrew](https://brew.sh). Please do that before running.

This script will download all other dependencies. See below for manual instructions.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-mac.sh | bash -e
```

## Scrypted Management Console

Open https://localhost:10443/ (Change localhost as necessary to the IP address of the server).

## Run Locally

Other operating systems or manual installations follow below. **This is for reference purposes only. This is not necessary if you were able to complete the steps above.**

### Prerequisites

* Node v16 (other versions, including v17, may not work)
* Other various dependencies can be found in the Scrypted [Linux Dockerfile](https://github.com/koush/scrypted/blob/main/docker/Dockerfile.common) or the [Mac install script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-mac.sh).

### Run in Terminal (Linux/Mac)

```sh
# Verify node version ~v16.13.0
node -v

# node should come with "npx".
# install and start the scrypted server
npx -y scrypted serve

# visit https://localhost:10443/ in a browser
```

## Running on Boot

### Linux (including Raspberry Pi)

The Linux installation script above does this automatically. This is simply here for reference.

Create `scrypted.service` in `/etc/systemd/system/` with the following contents (replace the service user `pi` as appropriate):

```
[Unit]
Description=Scrypted service
After=network.target

[Service]
User=pi
Group=pi
Type=simple
KillMode=process
ExecStart=/usr/bin/npx -y scrypted serve
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Enable the service with:
```
sudo systemctl enable scrypted.service && sudo systemctl start scrypted.service
```

### Mac

Create a login script:

```
echo npx -y scrypted serve > ~/scrypted-serve.sh
chmod +x ~/scrypted-serve.sh

# older Macs (Catalina and prior), may need to name the file scrypted-serve.command
```

![Users___Groups](https://user-images.githubusercontent.com/73924/138226109-ae8582f6-b6cb-42c9-8d7d-c91d62bb0c9e.jpg)


## Installation Notes

`npx scrypted serve` will install scrypted to your `$HOME/.scrypted`, and will contain the following directories:
  * `volume` - the database
  * `node_modules` - the app
