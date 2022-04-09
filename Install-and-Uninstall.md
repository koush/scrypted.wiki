**Do not use this page for install**.  Instead, use other wiki links on the sidebar.

This wiki page is currently under construction and is not complete.

# How to access after Install
After successful installation Scrypted is accessible at: https://localhost:10443/ (or IP address of your host).

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.

# Installation
Docker (via `docker compose`) is the preferred install method.

## Docker Compose (Mac/Debian/Linux)

Using docker compose instead of the command line is recommended. You can install it with `brew install docker-compose` (Mac) or `sudo apt install docker-compose` (Debian/Linux).  This assumes you have installed `Docker` and `Docker Compose`.

Create the following file `docker-compose.yml`.

```yaml
version: "3.5"

services:
    scrypted:
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped
        network_mode: host
        volumes:
            - ~/.scrypted/volume:/server/volume
        logging:
            driver: "json-file"
            options:
                max-size: "10m"
                max-file: "10"

    # watchtower manages auto updates. this is optional.
    watchtower:
        image: containrrr/watchtower
        restart: unless-stopped
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
            - /root/.docker/config.json:/config.json
        # check for updates once a day (interval is in seconds)
        command: --interval 3600 --cleanup
```

After creating the file, run `docker-compose up`.


## Linux Docker
1. [Install Docker](https://github.com/koush/scrypted/wiki/Install-and-Uninstall#install-docker-linux) if necessary. The following steps assume you added your user to the docker group.
2. Install Watchtower. This will handle autoupdates of Scrypted.

```
docker run \
  -d --restart unless-stopped \
  --name watchtower \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower \
  --interval 3600 --cleanup
```

3. Run the following in Terminal to install Scrypted:

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run \
  --network host \
  -d --restart unless-stopped \
  -v ~/.scrypted/volume:/server/volume \
  koush/scrypted
```

## Install Docker (Linux)
Run the following in Terminal to install Docker:

```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker
# you may need to log out and back in to apply the user changes.
```

Docker is now installed. You can continue with the [Scrypted Installation](https://github.com/koush/scrypted/wiki/Install-and-Uninstall#linux-docker).


## Docker for QNAP NAS
Start "Container Station" and select "Create" search for scrypted, select koush/scrypted and press "Install" 

![Install Screen](https://sanity.fail/Scrypted/Install.png)

It will show the general settings, please press "Advanced Settings" 

![Advanced Settings](https://sanity.fail/Scrypted/Container.png)

Select "Shared Folder" tab and press "Add" from the Volume on Host, choose a folder on the nas where you would like to store all files used by Scrypted (that way all settings will survive upgrades of the docker image). Specify the Mount Point as `/server/volume`.

![Volume](https://user-images.githubusercontent.com/13804067/158689753-2450ba34-6a9e-4b20-9f6d-973112e63005.png)

Then choose the "Network" tab and change the "Network Mode" to "Host"

![Network Mode](https://sanity.fail/Scrypted/Network-Mode.png) 

Select "Create" and you will see the summary, press "Ok" and you can now connect to Scrypted at https://{IP of nas}:10443/ 

![Summary Page](https://sanity.fail/Scrypted/Summary.png)

## Docker Synology
[List of Synology NAS that can run docker](https://www.synology.com/en-global/dsm/packages/Docker)

Before you start, make sure the homekit and apple devices with home app can access the synology. If you can't access the Synology, make sure to turn off the Synology's firewall under "Control Panel > Security > Firewall" or make exception for all ports for them. Homekit uses dynamic ports to access the scrypted.

Start Docker and select "Registry" search for scrypted, select koush/scrypted and press "Download"
![Picture of download-page](http://scrypted.jorgen.net/img/1_download.png)

When the docker image is downloaded, select it and press "Launch"
![Picture of launch-page](http://scrypted.jorgen.net/img/2_launch.png)

It will show the general settings, please press "Advanced Settings"
![Picture of general settings-page](http://scrypted.jorgen.net/img/3_general_settings.png)

Select "Volume" tab and press "Add Folder", choose a folder on the nas where you would like to store all files used by Scrypted (that way all settings will survive upgrades of the docker image), and set the Mount path to /server/volume 
![Picture of launch-page](http://scrypted.jorgen.net/img/5_adv_vol.png)

Then choose the "Network" tab and select "Use the same network as Docker host" 
![Picture of launch-page](http://scrypted.jorgen.net/img/6_adv_network.png)

Press "Apply" and you will see the summary, press done and if you selected "Run this container after the wizard is finished" you can now connect to Scrypted at https://{IP of nas}:10443/
![Picture of launch-page](http://scrypted.jorgen.net/img/7_summary.png)


## Docker UnRAID
Additional documentation is needed, but Docker on Unraid is supported.

Follow the generic [Docker instructions](https://github.com/koush/scrypted/wiki/Install-and-Uninstall#linux-docker) as a general guide to set up your container. 

You can also install the unofficial Scrypted app from the Docker App Store: 

<img width="299" alt="image" src="https://user-images.githubusercontent.com/34662383/157692525-b8fe2443-7f06-482f-a8b1-5f006d24d2ab.png">

Then, set the network type to `br0` to provide Scrypted its own IP address on your network.

<img width="914" alt="image" src="https://user-images.githubusercontent.com/34662383/157691875-61fca2ba-32c6-450e-865f-5122bda4b2d6.png">

## Docker ReadyNAS
First of all, you need **Intel-based ReadyNAS** (tested on ancient ReadyNAS Ultra 2) and ReadyNAS OS.

Looks like Netgear almost abandoned ReadyNAS(OS) so it can be tricky to install and run Docker.

### Install Docker for ReadyNAS
The only (easy) way to get Docker is to install Docker CE CLI from ReadyNAS OS store or from [.deb package](https://github.com/Mhynlo/readynas-docker-cli) thru ReadyNAS OS web-interface (Main menu - Apps - Upload).

IMAGE1_TBD

In same way we can install Portainer (web-interface for Docker) [from here](https://github.com/Mhynlo/readynas-portainer). Beware, version from ReadyNAS store is broken and will not install!

### Portainer setup

You should manually add a container to store Scrypted data.

IMAGE2_TBD

### Scrypted setup

* Containers — Add container

IMAGE3_TBD

**Basic settings**

* Name: koush/scrypted:latest (Registry: DockerHub)
* Always pull the image: Yes
* Publish all exposed ports: Yes
* Port mapping: host 10443 — container 10443 (TCP)

**Advanced container settings**

* Volumes - Map additional volume — (here add a container from step LINK_HERE_TBD)
* Restart policy — always (or Unless stopped, you choose)

Last one step is to press big blue "Deploy the container" button

## Docker Desktop
Docker Desktop for Mac/Windows is **not supported**.

Docker Desktop for Mac or Windows will have limited functionality due to host networking (`--network host`) not being properly supported by Docker for Mac/Windows on those platforms: namely, HomeKit pairing will fail. It is possible, however, to use bridged networking in Hyper-V or VMWare Fusion, and then run Docker in the Linux VM.





## Local Install (without Docker)

### MacOS
1. Install [node 16](https://nodejs.org/en/download/).
2. Install [Homebrew](https://brew.sh).
3. Copy and paste the following script into Terminal to complete the installation of Scrypted itself.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-mac.sh | bash
```

### Linux
This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-linux.sh) will download all the dependencies, including node 16, python, and install Scrypted as a service. Use the copy to clipboard button to copy the script below and then paste it into a terminal.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-linux.sh | sudo SERVICE_USER=$USER bash
```

### Raspberry Pi
**Check Raspbian Version**

Install the latest Raspbian Lite (no UI) using the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on a memory card.
  * If you are already running Raspbian **Lite**, verify it is the latest version by running `cat /etc/os-release` in a Terminal. If you are running Raspbian Buster, you should [update to the latest version of Raspbian](https://www.raspberrypi.com/documentation/computers/getting-started.html) by doing a brand new installation. You may also apply [upgrade the OS in place](https://www.tomshardware.com/how-to/upgrade-raspberry-pi-os-to-bullseye-from-buster), but this is error prone and not recommended.

<!---
2. GPU Setup

Set your GPU Memory as high as possible.

1. Run `sudo raspi-config`
2. Select `Performance Options`
3. Select `GPU Memory`.
  * Set it as high as possible. E.g, `256` for Raspberry Pi 4.
4. `Finish` and Save. Reboot your Pi.
-->

**Installation**

Your Raspberry Pi is now ready. Continue with one of the generic [Linux Installation](https://github.com/koush/scrypted/blob/main/README.md#installation) options.


### (Advanced) Local Install for Linux/Mac
**Prerequisites**
* Node v16 (other versions, including v17, may not work)
* Other various dependencies can be found in the Scrypted [Linux Dockerfile](https://github.com/koush/scrypted/blob/main/docker/Dockerfile.common) or the [Mac install script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-mac.sh).

**Run in Terminal (Linux/Mac)**

```sh
# Verify node version ~v16.13.0
node -v

# node should come with "npx".
# install and start the scrypted server
npx -y scrypted serve
```

**Installation Notes**

`npx scrypted serve` will install scrypted to your `$HOME/.scrypted`, and will contain the following directories:
  * `volume` - the database
  * `node_modules` - the app


### (Advanced) Windows Install

WSL2 (Windows Subsystem For Linux) is the current recommended installation for Windows. There are very few users using this method, and it is not well documented.

**Main steps**

1. [Install and enable WSL2](https://docs.microsoft.com/en-us/windows/wsl/install).
2. Install Scrypted using the standard [Linux Installation](https://github.com/koush/scrypted#installation) instructions. Alternatively, install with the standard [Docker Linux](https://github.com/koush/scrypted/wiki/Installation:-Docker-Linux) instructions (see below for more details on setting up Docker).
3. Use [this Powershell script](https://gist.github.com/bjia56/72de79008cf6cb3f35830dc38f198234) to set the appropriate Windows Firewall rules and port forward the host to WSL2. **Edit line 15 `$ports` to include the ports you want to forward: 10443 for accessing the scrypted UI.**

_Note that this script requires Administrative privileges, and must be run after each boot since WSL2 may change its IP._ If you must switch users to run this (i.e. WSL2 is running under a non-administrator account), then the script will not be able to detect WSL2's IP. Run the following manually in WSL2 to get the IP:
```bash
ip addr | grep -Ee 'inet.*eth0'
```

Then replace lines 5-10 with:
```powershell
$remoteport = "<WSL2 IP from above>"
```

**Setting up Docker on Windows**

Docker can be installed either with [Docker Desktop](https://docs.docker.com/desktop/windows/install/), or `docker-ce` within your WSL2 distribution. Alternatively, you can use [`podman`](https://podman.io/) in WSL2, though this has not yet been tested.

The following instructions are for setting up `docker-ce` only. These steps assume you are using Ubuntu.

1. Open up WSL2, either using `bash.exe` or `wsl.exe`.
2. Configure the upstream `docker-ce` repository:
```bash
source /etc/os-release
curl -fsSL https://download.docker.com/linux/${ID}/gpg | sudo apt-key add -
echo "deb [arch=amd64] https://download.docker.com/linux/${ID} ${VERSION_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
```
3. Install `docker-ce`:
```bash
sudo apt install docker-ce docker-ce-cli containerd.io
```
Optional: Install `docker-compose`:
```bash
sudo apt install docker-compose
```
4. Add your user account to the `docker` group:
```bash
sudo usermod -aG docker $USER
```
5. Start Docker service:
```bash
sudo service docker start
```
Optional: Add a `docker-start.bat` file to your Windows startup folder (press "WindowsKey+R", then run "shell:startup") with the following contents:
```
wsl.exe -u root -e bash -c "service docker start"
```
This will ensure that Docker service is started every time your Windows machine reboots.

# Uninstall
Uninstalling Scrypted depends on how Scrypted was installed.

## Docker

Simply stop the container.

```sh
# get container id
docker ps
docker kill <id>
```

## Local
After uninstall for Linux or Mac, do not forget to [Cleanup (Delete Local Files)](https://github.com/koush/scrypted/wiki/Install-and-Uninstall-(work-in-progress)#cleanup-delete-local-files)

### Linux

```sh
sudo systemctl stop scrypted.service
sudo rm /etc/systemd/system/scrypted.service
```

### Mac

Unload and delete the LaunchAgent and restart your computer:
```
launchctl unload ~/Library/LaunchAgents/app.scrypted.server.plist 
rm ~/Library/LaunchAgents/app.scrypted.server.plist
```

### Cleanup (Delete Local Files)
After Scrypted is stopped, the local files can be found and removed:

```sh
sudo rm -rf ~/.scrypted
```
