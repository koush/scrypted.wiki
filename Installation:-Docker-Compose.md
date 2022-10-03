1. [Install Docker](https://github.com/koush/scrypted/wiki/Installing-Docker-(Linux)) if necessary. The following steps assume you added your user to the docker group.
2. Use the Copy button in the snippet below to copy the entire script, and then paste the contents into Terminal to install Scrypted.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-dependencies-linux.sh | sudo SERVICE_USER=$USER bash
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.

## Advanced

The [docker-compose.yml](https://github.com/koush/scrypted/blob/main/docker/docker-compose.yml) is stored at `~/.scrypted/docker-compose.yml`.