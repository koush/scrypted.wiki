## Prerequisites

* Node v16 (other versions, including v17, may not work)
* Other various dependencies can be found in the Scrypted [Linux Dockerfile](https://github.com/koush/scrypted/blob/main/docker/Dockerfile.common) or the [Mac install script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-mac.sh).

## Run in Terminal (Linux/Mac)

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

Create a Launch Daemon:

```
cat << EOF | sudo tee -a /Library/LaunchDaemons/com.scrypted.server.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>RunAtLoad</key>
        <true/>
    <key>KeepAlive</key>
        <true/>
    <key>Label</key>
        <string>com.scrypted.server</string>
    <key>ProgramArguments</key>
        <array>
             <string>/opt/homebrew/bin/npx</string>
             <string>-y</string>
             <string>scrypted</string>
             <string>serve</string>
        </array>
    <key>WorkingDirectory</key>
         <string>/Users/$(whoami)/.scrypted</string>
    <key>StandardOutPath</key>
        <string>/Users/$(whoami)/.scrypted/scrypted.log</string>
    <key>StandardErrorPath</key>
        <string>/Users/$(whoami)/.scrypted/scrypted.log</string>
    <key>UserName</key>
        <string>$(whoami)</string>
    <key>EnvironmentVariables</key>
        <dict>
            <key>PATH</key>
                <string>/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
            <key>HOME</key>
                <string>/Users/$(whoami)</string>
        </dict>
</dict>
</plist>
EOF
sudo chown root:wheel /Library/LaunchDaemons/com.scrypted.server.plist
sudo launchctl load /Library/LaunchDaemons/com.scrypted.server.plist
sudo launchctl start /Library/LaunchDaemons/com.scrypted.server.plist
```

![Users___Groups](https://user-images.githubusercontent.com/73924/138226109-ae8582f6-b6cb-42c9-8d7d-c91d62bb0c9e.jpg)


## Installation Notes

`npx scrypted serve` will install scrypted to your `$HOME/.scrypted`, and will contain the following directories:
  * `volume` - the database
  * `node_modules` - the app
