Running on Docker is highly recommended on Linux, but option is not available on Windows or Mac.
Below are the instructions to run Scrypted locally.

### Linux Installation (including Raspberry Pi)

This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-linux.sh) will download all the dependencies, including node 16, python, and install Scrypted as a service. Use the copy to clipboard button to copy the script below and then paste it into a terminal.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-linux.sh | sudo SERVICE_USER=$USER bash
```

Scrypted is running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.