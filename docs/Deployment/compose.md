# Compose

The stack is described by a Docker Compose file and a `.env` file next to it. Run every `docker compose` command from the folder that holds them.

## 1. Set `.env`

Copy `.env.example` to `.env` and edit it.

**`SIMPLYIDP_MASTER_KEY`** is the one setting you must choose: 64 hexadecimal characters, from `openssl rand -hex 32`. It encrypts the Platform CA and the Coordinator's secrets on disk. **Set it before the first start and never change it afterwards**: a different key cannot decrypt the existing CA. Keep a backup. `.env` holds secrets; never commit it.

| Setting | Meaning |
|---|---|
| `SIMPLYIDP_INTERNAL_DOMAIN` | The domain of the nodes' internal names (default `internal.simplyidp.com`). Never used by browsers |
| `SIMPLYIDP_ORG_NAME`, `SIMPLYIDP_ORG_EMAIL` | Shown on every node's certificate request; informational |
| `MACVLAN_PARENT` | The Docker engine's LAN interface, as seen inside the engine's machine (for example `eth0`) |
| `MACVLAN_SUBNET`, `MACVLAN_GATEWAY` | Your LAN's subnet and gateway |
| `MACVLAN_RANGE` | A small block of addresses nothing else uses and your router's DHCP will not hand out |
| `SIMPLYIDP_COORDINATOR1_IP`, `SIMPLYIDP_COORDINATOR2_IP`, `SIMPLYIDP_ADMIN_HOST_IP`, `SIMPLYIDP_AGENT_IP` | Fixed addresses inside `MACVLAN_RANGE` |
| `SIMPLYIDP_RELEASE_URL` | Where the Coordinators and the Admin Host download their release (default `https://info.simplyidp.com`); see [Unified Image](unified-image.md) |
| `POSTGRES_PASSWORD` | Optional: the database's `postgres` password (the Setup Wizard switches the database to certificate-only access) |
| `SIMPLYIDP_LOG_VERBOSE` | `true` shows whole exceptions in the console; the log file always has them |
| `SIMPLYIDP_PASSWORD_MAX_AGE_DAYS` | Days before a tenant person must choose a new password (0 = never) |

The `MACVLAN_*` values and the four addresses have no defaults because they are your LAN's.

## 2. Make the browser names resolve

Point the browser names at the Admin Host and Agent addresses from `.env`, in your DNS or in the `hosts` file of the machine you browse from, for example:

```
192.168.99.226 globaladmin.simplyidp.com
192.168.99.225 www.simplyidp.com simplyidp.com login.simplyidp.com
```

Add a line for each tenant name (`contoso.simplyidp.com`) as you create them.

**Public HTTPS for the Agent.** The Agent serves `https://` when it has a certificate: the platform's public wildcard certificate once the Global console has requested one (the Agent fetches it by itself), or a pair of files `default.crt` and `default.key` in the folder mounted at `/etc/simplyidp/tls`. Without either it serves plain HTTP on 8080, and a browser will not keep the sign-in cookie.

## 3. Start

```bash
docker compose up -d database identity-coordinator admin-host identity-agent
```

What happens by itself:

1. The Coordinator and the Admin Host download and verify their release the first time ([Unified Image](unified-image.md)).
2. The **Coordinator** starts in *first-time mode*: it has no database and no adopted nodes, so it opens a separate enrolment port (8444, open only during enrolment) and prints a **one-time setup code** to its log.
3. The **Admin Host** and the **Agent** each make their own private key and send a certificate request to the Coordinator by name. A private key never leaves its node.
4. The **database** waits to be adopted by the Setup Wizard.

Find the setup code, and the database's one-time SSH password and host-key fingerprint:

```bash
docker compose logs identity-coordinator | grep "Setup code"
docker compose logs database | grep -E "Password|SSH host key"
```

Next: the [Setup Wizard](setup-wizard.md).

## Volumes

Each node keeps its state in named volumes (`simplyidp_*_install`, `_data`, `_identity`, `simplyidp_pgdata`, `simplyidp_ca_store`, `simplyidp_logs`). Back up the database and the CA volume, together with your master key. `docker compose down -v` deletes all of them: do it only to start over.

## Where the tenant databases live

The wizard creates both database roles when it adopts the database. The stack's database image sets `max_connections = 200`. Each Coordinator keeps at most 40 connections to a database server, so a PostgreSQL server of your own needs `max_connections` of at least 40 per Coordinator, plus whatever else uses it.
