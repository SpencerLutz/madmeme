## Database

Prod uses the shared MongoDB Atlas cluster (free tier) for the homelab, not a mongo inside the Kubernetes cluster. The
app gets its connection string from the `mongo-atlas` secret (key `uri`) in the `app-madmeme` namespace. Its login can
read and write only the `madmeme` database. Setup and admin details are in levilutz-core's SETUP.md ("Shared MongoDB
(Atlas)").

Local dev (`docker compose`) still runs its own mongo container.

### Back up

From any machine with `mongodump` and the connection string:

```bash
mongodump --uri "$MONGO_URI" --db madmeme --gzip --archive > madmeme-dump.gz
```

### Restore

```bash
mongorestore --uri "$MONGO_URI" --nsInclude "madmeme.*" --gzip --archive < madmeme-dump.gz
```

Dumps of the `madmeme` database never include database logins (those live in Atlas), so restoring one can't change
how the app authenticates.
