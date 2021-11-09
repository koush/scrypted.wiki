The Scrypted database can be copied to another PC by migrating the "volume". The volume location depends on your current installation method:

* Docker
   * the directory mapped with the `-v` argument.
* npx
   * `~/.scrypted/volume`
* git checkout
   * `cd /path/to/checkout/of/scrypted`
   * the volume is located in `server/volume`

