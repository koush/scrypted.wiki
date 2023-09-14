### Desktop App Installation

Scrypted NVR on Windows must install the [Install](https://docs.scrypted.app/desktop-application.html) or [Migrate](https://docs.scrypted.app/migration.html#migrating-to-the-desktop-application) to the Desktop Application.  The Desktop App has GPU acceleration, is fully self contained with zero dependencies, and requires a license. The free version of Scrypted may be installed using the Command Line Installation below.

***


### Command Line Installation

This [script](https://github.com/koush/scrypted/blob/main/install/local/install-scrypted-dependencies-win.ps1) will download all the dependencies, including Node.js, Additional Tools for Node.js, Python, and install Scrypted as a service.

1. Open a **PowerShell Terminal** by clicking Start, type "Windows PowerShell" and click "Run as Administrator" option

<img width="939" alt="image" src="https://user-images.githubusercontent.com/484912/219327665-ff3e034f-6e94-4198-8b13-634257893169.png">

2. Use the Copy button in the snippet below and paste it into Powershell to [allow execution of unsigned scripts](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.3).

```powershell
Set-ExecutionPolicy Unrestricted
```

3. Press "y" to accept execution policy change

<img width="954" alt="image" src="https://user-images.githubusercontent.com/484912/219327937-d59cc345-2936-4e7e-ba6e-6f156a59c5f8.png">

4. Use the Copy button in the snippet below to copy and paste it into Powershell to install Scrypted.

```powershell
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/koush/scrypted/main/install/local/install-scrypted-dependencies-win.ps1'))
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.


## Firewall

After installation, a firewall permission dialog may be shown. This must be set to allow all networks, including public networks.
  * If this prompt does not show up, you **must** go to the Windows Firewall settings and allow `Node.js JavaScript Runtime` and `Python` to communicate with `Private` and `Public` networks as shown below.

<img width="640" alt="image" src="https://user-images.githubusercontent.com/73924/218274908-aafc89e7-e3a1-423c-8b6d-57551d61a78b.png">
