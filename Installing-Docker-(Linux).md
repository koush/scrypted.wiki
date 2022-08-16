Run the following in Terminal to install Docker:

```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
# add current user to docker group
sudo usermod -aG docker $USER
newgrp docker
# you may need to log out and back in to apply the user changes.
```

Docker is now installed. You can continue with the [Scrypted Installation](https://github.com/koush/scrypted/wiki/Installation:-Docker-Linux).