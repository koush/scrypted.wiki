To use a custom SSL Certificate, do the following:
 1. Set an environment variable `SCRYPTED_HTTPS_OPTIONS_FILE` that points to a JSON file with a config.
 2. The JSON file contains [the options](https://nodejs.org/api/tls.html#tlscreatesecurecontextoptions) used during creation of the node https server.

A sample can be found here: https://github.com/koush/scrypted/blob/main/server/test/test-cert.json