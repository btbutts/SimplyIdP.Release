# Adding Nodes

Enrolment is **off** after setup: the enrolment port is not even listening. To add a node, open **Enrollment** in the Admin Console, choose the kind of node, and start it within ten minutes. It appears in the list for you to approve, and the window then closes by itself. An optional passphrase (the node reads it from `SIMPLYIDP_ENROLLMENT_SECRET`) and an address allow-list are set on the same page.

## Adding a second Coordinator

A second (third, ...) Coordinator is an equal of the first: it holds the same Platform Root CA, so any Coordinator can issue, verify and revoke certificates, and the Agent and the Admin Host keep working when one of them stops. It is added **after** first-time setup, through the same adoption window as any node:

1. In the Admin Console open **Enrollment** and open an adoption window for a **Coordinator**. Optionally set an adoption passphrase (off by default); if you do, put the same value in `SIMPLYIDP_ENROLLMENT_SECRET` for the new Coordinator.
2. Start it. It names the first Coordinator in `SIMPLYIDP_SEED_COORDINATORS`, which is what makes it join instead of starting a fleet of its own:

   ```bash
   docker compose --profile ha up -d identity-coordinator-2
   ```

3. It appears on the **Enrollment** page as "Waiting for your approval". **Compare the Platform Root CA fingerprint** the page shows with the one in the new Coordinator's log, then **Approve**. Approving hands that Coordinator the Platform Root CA's **private key** and the shared secrets, so only approve a Coordinator you started yourself.
4. It receives them, stops, and the container's restart policy starts it again in normal operation. It then appears in Fleet health next to the first Coordinator.

It gets its own data volume and its own master key (`SIMPLYIDP_MASTER_KEY_2`, defaulting to the first one's); never share the first Coordinator's CA volume. The join bundle is handed out **once** per approved Coordinator: if one has to start over, delete it on the **Enrollment** page and adopt it again.

## Multicast discovery

A node (Agent, Admin Host, a new Coordinator) that is given **no** `SIMPLYIDP_SEED_COORDINATORS` asks the network "is there a Coordinator out there?" on multicast `239.255.255.1:18444` (one network segment, never routed), saying who it is. `SIMPLYIDP_DISCOVERY=off` switches all of this off.

- **An established Coordinator never announces by itself** unless you have opened an adoption window (then it announces that window's kind of node, and stops when the window ends). It does answer a new node's question, even with no window open, with where an adoption window's listener will be. The enrolment API stays closed until you open a window.
- **Turn the answering off** with **Ignore unsolicited enrollment requests from new fleet nodes** on the Enrollment page (off by default). With it on, a Coordinator answers only while you have a window open for that kind of node. The setting is shared by every Coordinator.
- **A new Coordinator asks first.** If an established Coordinator answers, it never makes a Platform CA of its own: it tries to enrol at the Coordinator named in the answer, every 10 seconds, and becomes a member once you open a window for Coordinators and approve it. If nobody answers, it starts a new fleet. If two new Coordinators start together, only the one with the lowest random id creates the fleet.
- **What a node hears is only a hint.** It accepts only its own kind of node and names under its own internal domain, still proves the passphrase (if one is set), shows you the Platform Root CA fingerprint to compare and waits for your approval. A configured seed always wins.

**Known limit:** a Coordinator that is still in first-time setup admits no Coordinators, so a second new Coordinator started during that time would create a fleet of its own. Finish the setup, or name the seed, before starting another.

## Rotating keys

On the **Enrollment** page, **Rotate keys** asks an adopted node to make new keys and swap to a new certificate while it keeps running; nodes also do this by themselves in the last third of a certificate's life. The database's certificate is renewed over SSH the same way and can be rotated from the same page.
