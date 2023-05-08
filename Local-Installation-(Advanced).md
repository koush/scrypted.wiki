## Prerequisites

* Node v16 (other versions, including v17, may not work)
* Other various dependencies can be found in the Scrypted [Linux Dockerfile](https://github.com/koush/scrypted/blob/main/install/docker/Dockerfile.common) or the [Mac install script](https://github.com/koush/scrypted/blob/main/install/docker/install-scrypted-dependencies-mac.sh).

## Run in Terminal (Linux/Mac)

```sh
# Verify node version ~v16.13.0
node -v

# node should come with "npx".
# install and start the scrypted server
npx -y scrypted serve

# visit https://localhost:10443/ in a browser
```

## Installation Notes

`npx scrypted serve` will install scrypted to your `$HOME/.scrypted`, and will contain the following directories:
  * `volume` - the database
  * `node_modules` - the app
