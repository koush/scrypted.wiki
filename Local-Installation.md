Running on Docker is highly recommended on Linux, but option is not available on Windows or Mac.
Below are the instructions to run Scrypted locally.

## Run Locally

### Prerequisites

* Node v16 (other versions, including v17, may not work)

### Linux Prerequisites

```sh
sudo apt install libavahi-compat-libdnssd-dev
```

### Run in Terminal


```sh
# Mac M1 (Apple Silicon) should uncomment the next line to switch to x64 mode
# arch -x86_64 zsh

# checkout source
git clone https://github.com/koush/scrypted.git

# switch to the server directory and get dependencies
cd scrypted/server
npm install

# run
npm run git-serve

# visit https://localhost:9443/ in a browser
```

## Starting on Boot

### Mac

Add `scrypted/server/bin/scrypted-login-script-mac.sh` to your Login Items:

![Users___Groups](https://user-images.githubusercontent.com/73924/138057520-636a5d46-6d8a-455a-b15d-77630824dfd7.jpg)
