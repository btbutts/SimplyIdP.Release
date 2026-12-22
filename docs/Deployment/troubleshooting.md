# Troubleshooting

| Message | Meaning and fix |
|---|---|
| `The Platform CA ... could not be decrypted. SIMPLYIDP_MASTER_KEY does not match` | `.env` holds a different key than the one the CA was created with. Restore the original key. For a throwaway test setup, start over (below). |
| The Admin Host keeps logging `Waiting for a Coordinator to admit this admin-host` | The Coordinator is not in first-time mode (setup is already complete) or is not up yet. After setup, adding a node needs an adoption window ([Adding Nodes](adding-nodes.md)). |
| The wizard says a node's name `does not resolve to an address` | A node's internal name must resolve to the address it calls from. Compose gives each node a matching network alias; check that `SIMPLYIDP_INTERNAL_DOMAIN` is the same everywhere. |
| You lost the setup code | It is printed each time the Coordinator starts in first-time mode. Restart the Coordinator (`docker compose restart identity-coordinator`) for a new one. |
| A node stops right after "Could not download" | The release address could not be reached or the download was interrupted. Start the container again; the install is only kept once it has been fully verified. |
| A node stops with exit code 65 | The release was refused: its signature, size or hash did not match, or the archive was unsafe. Nothing was installed. Check `SIMPLYIDP_RELEASE_URL`. |

## Starting over

This deletes the database, the Platform CA and every issued certificate. Use it only for a setup you can throw away:

```bash
docker compose down -v
```
