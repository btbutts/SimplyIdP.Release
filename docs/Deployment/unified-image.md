# Unified Image

Every node type runs from the **same container image**, `ghcr.io/btbutts/simplyidp-unified-img`. The image holds no SimplyIdP software: it holds a small start-up script, the tools to verify a download, and the public key a release must be signed with. Which node a container becomes is decided by one setting, `SIMPLYIDP_NODE_TYPE` (`coordinator` or `admin-host`; `agent` follows).

## What happens at start

1. **Nothing installed yet** (an empty install volume): the container downloads the signed release manifest from `SIMPLYIDP_RELEASE_URL` (default `https://info.simplyidp.com`), checks its signature against the public key in the image, picks this node type's archive, checks its size and SHA-256 against the manifest, refuses an unsafe archive, unpacks it beside (never over) anything else and switches `current` to it in one step. It then carries on into the next case.
2. **Something installed**: no network at all. The container starts the installed program and nothing of the start-up script stays running (a tiny init, `dumb-init`, and the node).

A failed or partial download never leaves a half install. The program runs as an unprivileged user.

## Settings

| Variable | Meaning |
|---|---|
| `SIMPLYIDP_NODE_TYPE` | `coordinator` or `admin-host` (required) |
| `SIMPLYIDP_RELEASE_URL` | Where releases are published. The manifest is `<it>/release/manifest.json` (default `https://info.simplyidp.com`) |
| `SIMPLYIDP_INSTALL_DIR` | The install folder, default `/opt/simplyidp`. **Keep it on a volume** so a recreated container keeps its install |

## Why one image

There is nothing to rebuild when SimplyIdP is updated: a new release is a new signed download, and the image changes only rarely. What a node trusts is the signature on the manifest, never the connection it arrived over, so a mirror would be as safe as the official site.

The image is built for `linux-arm64` today; `linux-x64` follows with the x64 release builds.
