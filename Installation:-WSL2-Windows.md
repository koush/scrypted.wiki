WSL2 (Windows Subsystem For Linux) is the current recommended installation for Windows. There are very few users using this method, and it is not well documented.

## Main steps

1. [Install and enable WSL2](https://docs.microsoft.com/en-us/windows/wsl/install).
2. Install Scrypted using the standard [Linux Installation](https://github.com/koush/scrypted#installation) instructions. Alternatively, install with the standard [Docker Linux](https://github.com/koush/scrypted/wiki/Installation:-Docker-Linux) instructions (see below for more details on setting up Docker).
3. [Enable bridged networking](https://develmonk.com/2021/06/05/easiest-wsl2-bridge-network-without-hyper-v-virtual-network-manager/) for WSL2.
   - Alternatively: Use [this Powershell script](https://gist.github.com/bjia56/72de79008cf6cb3f35830dc38f198234) to set the appropriate Windows Firewall rules and port forward the host to WSL2. **Edit line 15 `$ports` to include the ports you want to forward: 10443 for accessing the scrypted UI.** (Note that this option retains the NAT that WSL2 uses, and does not allow Scrypted to open arbitrary high-number ports on the host for certain components like local network WebRTC.)

        _Note that this script requires Administrative privileges, and must be run after each boot since WSL2 may change its IP._ If you must switch users to run this (i.e. WSL2 is running under a non-administrator account), then the script will not be able to detect WSL2's IP. Run the following manually in WSL2 to get the IP:
        ```bash
        ip addr | grep -Ee 'inet.*eth0'
        ```

        Then replace lines 5-10 with:
        ```powershell
        $remoteport = "<WSL2 IP from above>"
        ```

## Setting up Docker on Windows

Docker can be installed either with [Docker Desktop](https://docs.docker.com/desktop/windows/install/), or `docker-ce` within your WSL2 distribution. Alternatively, you can use [`podman`](https://podman.io/) in WSL2, though this has not yet been tested.

The following instructions are for setting up `docker-ce` only. These steps assume you are using Ubuntu.

1. Open up WSL2, either using `bash.exe` or `wsl.exe`.
2. Configure the upstream `docker-ce` repository:
```bash
source /etc/os-release
curl -fsSL https://download.docker.com/linux/${ID}/gpg | sudo apt-key add -
echo "deb [arch=amd64] https://download.docker.com/linux/${ID} ${VERSION_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
```
3. Install `docker-ce`:
```bash
sudo apt install docker-ce docker-ce-cli containerd.io
```
Optional: Install `docker-compose`:
```bash
sudo apt install docker-compose
```
4. Add your user account to the `docker` group:
```bash
sudo usermod -aG docker $USER
```
5. Start Docker service:
```bash
sudo service docker start
```
Optional: Add a `docker-start.bat` file to your Windows startup folder (press "WindowsKey+R", then run "shell:startup") with the following contents:
```
wsl.exe -u root -e bash -c "service docker start"
```
This will ensure that Docker service is started every time your Windows machine reboots.