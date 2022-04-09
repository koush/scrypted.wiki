This wiki page is currently under construction and not complete.

Do not use this page for install.  Instead, use other wiki links on the sidebar.

# How to access Scrypted GUI
After successful installation Scrypted is accessible at: https://localhost:10443/ (or IP address of your host).

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.

# Installation
Docker (via `docker compose`) is the preferred install method.

## Linux Docker
1. [Install Docker](https://github.com/koush/scrypted/wiki/Install-and-Uninstall-(work-in-progress)#install-docker-linux) if necessary. The following steps assume you added your user to the docker group.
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

Docker is now installed. You can continue with the [Scrypted Installation](https://github.com/koush/scrypted/wiki/Install-and-Uninstall-(work-in-progress)#linux-docker).


# Local Install (without Docker)

## MacOS
1. Install [node 16](https://nodejs.org/en/download/).
2. Install [Homebrew](https://brew.sh).
3. Copy and paste the following script into Terminal to complete the installation of Scrypted itself.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-mac.sh | bash
```

## Linux
This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-linux.sh) will download all the dependencies, including node 16, python, and install Scrypted as a service. Use the copy to clipboard button to copy the script below and then paste it into a terminal.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-linux.sh | sudo SERVICE_USER=$USER bash
```





## (Advanced) Local Install for Linux/Mac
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
```

### Installation Notes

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
After uninstall for Linux or Mac, do not forget to [Cleanup (Delete Local Files)](https://github.com/koush/scrypted/wiki/Install-and-Uninstall-(work-in-progress)#cleanup)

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
