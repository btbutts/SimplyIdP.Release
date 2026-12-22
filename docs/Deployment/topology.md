# Topology

## The nodes

- **Agent** (`1..N`): the only internet-facing node. It terminates public TLS, finds the tenant from the host name, serves the sign-in and self-service pages, passes SAML and OpenID Connect requests to the Coordinators, and forwards a tenant administrator to the tenant console.
- **Coordinator** (`1..N`): stateless apart from its database. All Coordinators are equals: each holds the same Platform Root CA, so any of them can issue, verify and revoke certificates, and the rest keep working when one stops.
- **Admin Host**: serves the administration consoles and forwards their requests to a Coordinator.
- **Database**: PostgreSQL. The control-plane database and the tenant databases use different roles (`simplyidp` and `simplyidp_provisioner`) so they can later be placed on different servers.

## Who talks to whom

- Browsers talk to the Agent (sign-in, self-service, tenant consoles) and to the Admin Host (the Global console).
- Nodes talk to each other over **mutual TLS**: every node holds a certificate from the Platform CA and is pinned to its role. A Coordinator accepts an Agent only as an Agent.
- A person's identity is a token minted by a Coordinator, and every request is bound to a tenant by that token.
- Only the Coordinators and the Agent talk to the database, over a network that nothing else is attached to.

## Names

Two separate families of names are used, and neither needs public DNS to start with:

- **Internal** (`SIMPLYIDP_INTERNAL_DOMAIN`, default `internal.simplyidp.com`): `coordinator1.internal.simplyidp.com`, `adminhost1...`, `agent1...`, `database1...`. Docker's own DNS answers for them between the containers. They are used only between nodes, never by a browser.
- **Browser**: the domain you enter in the Setup Wizard (for example `simplyidp.com`). `globaladmin.<domain>` is the Global console, `admin.<domain>` the tenant console, `login.<domain>` the self-service site. Until your DNS answers for them, add them to the `hosts` file of the machine whose browser you use.

Always browse by name, never by IP address: the Admin Host decides what each name may reach from the name the browser asked for.

## The network

The Coordinators, the Admin Host and the Agent sit on one **macvlan** network, so each has its own address on your LAN: nothing is published or port-forwarded, other machines reach the Admin Host and the Agent at their own addresses, and nodes find each other by multicast on that segment. This needs a Linux Docker engine with a real LAN interface (a Linux host, or a VM with a bridged network). A container on a macvlan network cannot be reached from the machine that runs it; use another machine's browser.

The database is **not** on the LAN. It is only on an internal network shared with the Coordinators and the Agent.
