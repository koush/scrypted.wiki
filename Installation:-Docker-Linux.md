## Mac/Windows Disclaimer

Be aware that Docker is intended for use on Linux based host operating systems. Docker on Mac or Windows will have limited functionality due to host networking (`--network host`) not being properly supported by Docker for Mac/Windows on those platforms: namely, HomeKit pairing will fail. It is possible, however, to use bridged networking in Hyper-V or VMWare Fusion, and then run Docker in the Linux VM.

1. Install Docker if necessary.
2. Install [Watchtower](https://containrrr.dev/watchtower/) to automatically update your Scrypted Docker image after installation.
3. Run the following in Terminal to install Scrypted:

```sh
# pull the image
docker pull koush/scrypted
# run the image, saving the database and configuration files in a subdirectory named "scrypted"
docker run \
  --network host \
  -d --restart unless-stopped \
  -v ~/.scrypted/volume:/server/volume koush/scrypted
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.
