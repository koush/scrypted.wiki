Running on Docker is highly recommended on Linux, but option is not available on Windows or Mac.
Below are the instructions to run Scrypted locally.

## Run Locally

### Prerequisites

* Node v16 (other versions, including v17, may not work)

### Linux Prerequisites

```sh
sudo apt install libavahi-compat-libdnssd-dev
```

### Raspberry Pi
- Install nodejs 16 with `sudo apt install curl && curl -sSL https://deb.nodesource.com/setup_16.x | sudo bash -`
- Prepare packages with `sudo apt install ffmpeg libavahi-compat-libdnssd-dev nodejs gcc g++ make -y`
- Install npx if needed `sudo npm install -g npx`
- Install Scrypted with `npx -y scrypted serve`
- Create `scrypted.service` in `/etc/systemd/system/` with the following contents:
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
- Enable the service with: `sudo systemctl enable scrypted.service && sudo systemctl start scrypted.service`

### Run in Terminal (Linux/Mac)


```sh
# Mac M1 (Apple Silicon) should uncomment the next line to switch to x64 mode
# arch -x86_64 zsh

# install npx if you don't have it
npm install -g npx

# install and start the scrypted server
npx -y scrypted serve

# visit https://localhost:9443/ in a browser
```

## Running on Boot

### Mac

```
# create a login script
echo npx -y scrypted serve > ~/scrypted-serve.sh
chmod +x ~/scrypted-serve.sh
```

![Users___Groups](https://user-images.githubusercontent.com/73924/138226109-ae8582f6-b6cb-42c9-8d7d-c91d62bb0c9e.jpg)


## Installation Notes

`npx scrypted serve` will install scrypted to your `$HOME/.scrypted`, and will contain the following directories:
  * `volume` - the database
  * `node_modules` - the app
