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

Unload and delete the LaunchAgent and restart your computer:
```
launchctl unload ~/Library/LaunchAgents/app.scrypted.server.plist 
rm ~/Library/LaunchAgents/app.scrypted.server.plist
```

## Windows

Run `node` in Terminal and paste/run the following:

```js
var Service = require('node-windows').Service;

var svc = new Service({
  name: 'Scrypted',
  description: 'Scrypted Home Automation',
  script: process.env.HOME + '\\service.js',
  env: [
    {
      name: "USERPROFILE",
      value: process.env.HOME
    },
  ]
});

svc.uninstall();
```

## Delete Local Files

After Scrypted is stopped, the local files can be found and removed:

```sh
sudo rm -rf ~/.scrypted
```
