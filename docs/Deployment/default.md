# Deploying SimplyIdP

SimplyIdP is a multi-tenant identity provider (SAML 2.0, SAML 1.1 and OpenID Connect) that you run yourself, as a small set of containers. Nothing customer-specific runs in a container: each tenant has its own PostgreSQL database.

## What you start

| Node | What it does |
|---|---|
| **Coordinator** | The core: sign-in protocols, tokens, multi-factor authentication, the certificate authority and the fleet. Run one, or more for high availability. |
| **Admin Host** | Serves the administration consoles (the Global console and, through the Agent, each tenant's console). |
| **Agent** | The only node the internet talks to: the sign-in and self-service pages, and the front door for the protocols. |
| **Database** | PostgreSQL, adopted by the Setup wizard. |

Read [Topology](topology.md) for how they connect, and [Unified Image](unified-image.md) for how the Coordinator and the Admin Host are installed.

## The steps

1. Prepare your network and the `.env` file: [Compose](compose.md).
2. Start the containers. Each node creates its own keys and asks the Coordinator for a certificate; no certificate is ever copied by hand.
3. Open the Admin Host in a browser and finish the [Setup Wizard](setup-wizard.md).
4. Add more nodes when you need them: [Adding Nodes](adding-nodes.md).

If something does not go as described, see [Troubleshooting](troubleshooting.md).
