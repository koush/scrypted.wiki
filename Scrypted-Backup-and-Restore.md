The Scrypted database can be copied to another PC by migrating the `volume`. The `volume` path depends on your current installation method:

* Docker
   * the directory mapped with the `-v` argument. Typically `/home/<username>/.scrypted/volume` if you followed a guide.
* Docker Compose
   * the directory mapped under `volumes`. Typically `/home/<username>/.scrypted/volume` if you followed a guide.
* npx
   * `~/.scrypted/volume`
* git checkout
   * `cd /path/to/checkout/of/scrypted`
   * the volume is located in `server/volume`

Copy the `volume` to your new host, and place it in the appropriate location.
