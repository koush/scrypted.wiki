This [script](https://github.com/koush/scrypted/blob/main/docker/install-scrypted-docker-compose.sh) will download all the dependencies, including docker (this can be skipped, see below) and the docker-compose.yml and install Scrypted as a service.

Use the Copy button in the snippet below to copy the entire script, and then paste the contents into Terminal to install Scrypted.

```sh
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-docker-compose.sh | sudo SERVICE_USER=$USER bash
```

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.

## docker-compose.yml location

The [docker-compose.yml](https://github.com/koush/scrypted/blob/main/docker/docker-compose.yml) is stored at `~/.scrypted/docker-compose.yml`.

## Docker Installation

Running the script will attempt to install docker. If you already have docker installed and wish to skip this step, define the environment variable `SKIP_DOCKER_INSTALL` when running the script:

```
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-docker-compose.sh | SKIP_DOCKER_INSTALL=true sudo -E SERVICE_USER=$USER bash
```
