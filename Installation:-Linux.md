This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-linux.sh) will download all the dependencies, including node 16, python, and install Scrypted as a service.

Use the Copy button in the snippet below to copy the entire script, and then paste the contents into Terminal to install Scrypted.

```sh
mkdir -p ~/.scrypted
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-linux.sh > ~/.scrypted/install-scrypted-dependencies-linux.sh
chmod +x ~/.scrypted/install-scrypted-dependencies-linux.sh
sudo SERVICE_USER=$USER ~/.scrypted/install-scrypted-dependencies-linux.sh
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.