Windows Installation is still experimental. Please report any issues.

This [script](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip) will download all the dependencies, including node, python, and install Scrypted as a service.

1. [Install winget](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip). This is typically packaged with Windows on recent releases. 
2. During installation, a firewall permission dialog may be shown. This must be set to allow all networks, including public networks.
3. Use the Copy button in the snippet below to copy the entire script, and then paste the contents into a **PowerShell Terminal** to install Scrypted.

```sh
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-win.ps1'))
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.
