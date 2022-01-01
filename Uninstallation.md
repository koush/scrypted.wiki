# Docker

Simply stop the container.

```sh
# get container id
docker ps
docker kill <id>
```

# Local Installation

## Linux

```sh
sudo systemctl stop scrypted.service
sudo rm /etc/systemd/system/scrypted.service
```

## Mac

Delete the [login script](https://github.com/koush/scrypted/wiki/Local-Installation-(Advanced)#mac) you created and restart your computer.

## Delete Local Files

After Scrypted is stopped, the local files can be found and removed:

```sh
sudo rm -rf ~/.scrypted
```
