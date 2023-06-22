# Docker

Stop the container.

```sh
docker ps
# the previous command will print the container ids for Scrypted and Watchtower (if in use).
# replace scrypted-id and watchtower-id below with those values.
docker kill scrypted-id watchtower-id
```

# Docker Compose

Stop the compose services.

```sh
cd ~/.scrypted
docker compose down
```

# Local Installation

## Linux

```sh
sudo systemctl stop scrypted.service
sudo rm /etc/systemd/system/scrypted.service
```

## Mac

Unload and delete the LaunchAgent and restart your computer:
```sh
launchctl unload ~/Library/LaunchAgents/app.scrypted.server.plist 
rm ~/Library/LaunchAgents/app.scrypted.server.plist
```

## Windows

Stop and delete the service in Command Prompt or PowerShell:
```powershell
sc.exe stop scrypted.exe
sc.exe delete scrypted.exe
```

## Delete Scrypted Configuration

After Scrypted is stopped, the local configuration files can be found and removed:

```sh
sudo rm -rf ~/.scrypted
```
