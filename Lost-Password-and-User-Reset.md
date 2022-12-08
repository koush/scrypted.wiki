If you get locked out of Scrypted but still have administrator access to the server, you can reset all users by doing the following:

Create a file at `~/.scrypted/reset-login`:

```
touch ~/.scrypted/reset-login
```

Reload the login page to be prompted to create a new admin account.

These steps will keep your configuration intact, and only reset the users.