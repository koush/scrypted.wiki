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
