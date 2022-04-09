**Do not use this page for install**.  Instead, use other wiki links on the sidebar.

This wiki page is currently under construction and is not complete.

# How to access Scrypted GUI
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


# Uninstall
Uninstall method depends on how you installed Scrypted.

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
