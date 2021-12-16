# Database Migration

The Scrypted database can be copied to another PC by migrating the `volume`. The `volume` path depends on your current installation method:

* Docker
   * the directory mapped with the `-v` argument.
* Docker Compose
   * the directory mapped under `volumes`.
* npx
   * `~/.scrypted/volume`
* git checkout
   * `cd /path/to/checkout/of/scrypted`
   * the volume is located in `server/volume`

Copy the `volume` to your new host, and place it in the appropriate location.

# User Reset

If you get locked out of Scrypted but still have administrator access to the server, you can reset all users by stopping the Scrypted service, and setting the environment variable `SCRYPTED_RESET_ALL_USERS=true`. Start the server, create a new user, then stop the server and remove the environment variable (or it will reset again on reboot!).