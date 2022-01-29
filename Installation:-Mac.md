### Mac Installation

This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-mac.sh) does **NOT** install [node 16](https://nodejs.org/en/download/) or [Homebrew](https://brew.sh). You must install those yourself prior to running this script. Use the copy to clipboard button to copy the script below and then paste it into a terminal.

This script will download all other dependencies. See below for manual instructions.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-mac.sh | bash
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.
