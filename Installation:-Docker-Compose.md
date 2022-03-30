
Using docker compose instead of the command line is recommended. You can install it with `brew install docker-compose` (Mac) or `sudo apt install docker-compose` (Debian/Linux).

Create the following file `docker-compose.yml`.

```yaml
version: "3.5"

services:
    scrypted:
        image: koush/scrypted
        container_name: scrypted
        restart: unless-stopped
        network_mode: host
        volumes:
            - ~/.scrypted/volume:/server/volume
        logging:
            driver: "json-file"
            options:
                max-size: "10m"
                max-file: "10"

    # watchtower manages auto updates. this is optional.
    watchtower:
        image: containrrr/watchtower
        restart: unless-stopped
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
            - /root/.docker/config.json:/config.json
        # check for updates once a day (interval is in seconds)
        command: --interval 86400 --cleanup
```

After creating the file, run `docker-compose up`.

Scrypted is now running at: https://localhost:10443/

Note that it is `https` and that you'll be asked to approve/ignore the website certificate.
