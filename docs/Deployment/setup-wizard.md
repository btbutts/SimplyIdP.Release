# Setup Wizard

Open the Admin Host by name, for example `https://globaladmin.simplyidp.com` (mapped to `SIMPLYIDP_ADMIN_HOST_IP` in your DNS or `hosts` file; it listens on 443 and nothing is port-forwarded), and accept the self-signed certificate warning. The Host keeps that certificate with its node identity, so restarts serve the same one until it expires or the public wildcard certificate replaces it.

Never browse by IP address, and browse from a machine other than the Docker engine's own (a macvlan container cannot be reached from the machine that runs it).

The wizard has six steps:

1. **Setup code**: the code from the Coordinator's log. It proves you are the person setting this up.
2. **Discovered nodes**: each node that found the Coordinator shows as a card. Compare the Platform Root CA fingerprint with the one in each node's log, then **Approve** the node, or **Reject** one you do not recognise: its certificates are revoked and its address is ignored until you allow it again.
3. **Database**: host `database` (or `database1.<internal domain>`), SSH port 22, PostgreSQL port 5432, user `postgres` and the one-time password from the database log. **Compare the SSH host-key fingerprint the wizard shows with the one in the database log** before confirming. The Coordinator then has the database make its own key, installs its Platform CA certificate and switches it to certificate-only access.
4. **Organization and Public Hosts**: your organization's name, then the **Public Hosts**: the domain the IdP serves (for example `simplyidp.com`), the name of the Tenant Admin Console (default `admin`) and of the sign-in page (default `login`). Each name shows the full address it will have as you type, and the Global Admin Console's address is shown as `globaladmin.<domain>`. It is not exposed to the internet: point that name at the Admin Host in your own DNS. `www.<domain>` and the bare domain are the product page, served by the Agent; they need no setting.
5. **First administrator**: the Global administrator you will sign in with.
6. **Review**, then **Confirm and finish setup**. The Coordinator saves everything, moves the adopted nodes into the database and restarts itself into full operation; the page reloads to the sign-in screen.

Sign in as the administrator you just made. The wizard and first-time enrolment never appear again.

## Changing the public names

The names can be seen in the Global console under **Enrollment**, **Public Hosts**, and changed there only until the first tenant exists: after that a tenant's address is its passkey RP ID and is in cookies and certificates, so a rename would be a migration. Instead of the wizard, a deployment can seed the same values with `SIMPLYIDP_PLATFORM_DOMAIN`, `SIMPLYIDP_LOGIN_LABEL` and `SIMPLYIDP_ADMIN_LABEL` (used once, when no setting is stored yet).
