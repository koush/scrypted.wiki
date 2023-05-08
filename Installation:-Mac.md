This [script](https://github.com/koush/scrypted/blob/main/install/docker/install-scrypted-dependencies-mac.sh) will download all the dependencies, including node, python, and install Scrypted as a service.

1. Install [Homebrew](https://brew.sh).
2. Use the Copy button in the snippet below to copy the entire script, and then paste the contents into Terminal to install Scrypted.

```sh
mkdir -p ~/.scrypted
curl -s https://raw.githubusercontent.com/koush/scrypted/main/install/docker/install-scrypted-dependencies-mac.sh > ~/.scrypted/install-scrypted-dependencies-mac.sh 
bash ~/.scrypted/install-scrypted-dependencies-mac.sh
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.
