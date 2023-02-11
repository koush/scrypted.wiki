Windows Installation is still experimental. Please report any issues.

This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-dependencies-win.ps1) will download all the dependencies, including Node.js, Additional Tools for Node.js, Python, and install Scrypted as a service.

1. Open a **PowerShell Terminal** by clicking Start, type "Windows PowerShell (Run as Administrator)"

<img width="640" alt="image" src="https://user-images.githubusercontent.com/484912/214436582-56d64e70-90ee-4199-a465-7b4d4d1311d3.png">

2. Use the Copy button in the snippet below and paste it into Powershell to [allow execution of unsigned scripts](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.3).

```powershell
Set-ExecutionPolicy Unrestricted
```

3. Use the Copy button in the snippet below to copy and paste it into Powershell to install Scrypted.

```powershell
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-win.ps1'))
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.


## Firewall

After installation, a firewall permission dialog may be shown. This must be set to allow all networks, including public networks.
  * If this prompt does not show up, you **must** go to the Windows Firewall settings and allow `Node.js JavaScript Runtime` and `Python` to communicate with `Private` and `Public` networks as shown below.

<img width="640" alt="image" src="https://user-images.githubusercontent.com/73924/218274908-aafc89e7-e3a1-423c-8b6d-57551d61a78b.png">
