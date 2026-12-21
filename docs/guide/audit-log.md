# Audit log

Admin-only, under **Settings → Audit log**. An append-only record of who did what, and of what Wharf did on its own: sign-in/sign-out (local and SSO), container restart/stop, a stack's whole lifecycle (create/deploy/undeploy/delete/rename/trigger/branch and compose path/image and certificate policy/secrets), hosts (approve/reject/rename/address), users, Git connections, registry credentials, SSO configuration, the volume file browser, volume backups, secret connections and references, vulnerability scanning, and the deployments Wharf starts by itself (a new commit seen by polling, an automatic image update, a renewed certificate).

| Column | What it shows |
|---|---|
| Time | When it happened |
| User | Who did it — the signed-in username, or a fixed name when nobody clicked: `webhook` for a deploy triggered by an external Git host, `polling` for one started by a new commit on a polling stack, `auto-update` for one started by an image or certificate policy set to auto, `agent` for a secret resolution during a deploy |
| Action | A short machine-readable label, e.g. `stack.deploy`, `user.role_change` |
| Target | What it acted on — a stack name, a username, a host id |
| Detail | Whatever else is worth knowing, e.g. the new role, the trigger mode switched to, the short commit of a polled deploy (`commit 0123456`), or the service, image and new digest of an automatic update |

A secret, password, or token value never appears here, in any column — only that the action happened. Setting a registry credential logs the host and username, never the password; configuring SSO logs the issuer and client id, never the client secret.

## Filtering

A free-text box filters by whatever's visible in the table — user, action, or target — client-side, no page reload. The page itself shows the 500 most recent entries currently in the log.

## Retention

By default nothing is ever deleted. A panel below the log lets you set how many days to keep entries for, per category — sign-in/sign-out, containers, stacks, hosts, users, Git connections, registry credentials, SSO, images, volumes, networks, notifications, backup, secrets, vulnerability scanning, and volume backups each have their own independent setting. Leave a category blank or at `0` and it's kept forever; that's the default for every category until you change it. A background check runs once a day and prunes whatever's now older than its category's limit.

There's no single global setting — a homelab that only cares about container restarts for a week but wants every stack-lifecycle event kept indefinitely sets those two differently, rather than picking one number for everything.

## What Wharf does by itself

A deployment Wharf starts on its own is recorded the same way as one you start, under a fixed user so it is easy to tell apart:

| Action | User | Target and detail |
|---|---|---|
| `stack.deploy_polling` | `polling` | The stack, and the short commit it moved to |
| `stack.image_update_auto` | `auto-update` | The stack, and the service, image and short digest of the update |
| `stack.image_update_blocked` | `auto-update` | The stack, and the service, the short digest and why an [update was held back](/guide/image-policies#hold-back-an-update-that-is-worse) (the numbers, applied → new). Once per digest |
| `stack.image_update_ungated` | `auto-update` | The stack, and the service and why the gate could not judge an update that went ahead (scanning off, a failed scan, nothing to compare with). Once per digest |
| `stack.cert_update_auto` | `auto-update` | The stack, and for each [certificate](/guide/infisical-certificates#redeploy-when-a-certificate-is-renewed) that was renewed, its common name and the Infisical ids of the old and the new one (`api.example.com: <old id> → <new id>`), never a value |
| `stack.deploy_webhook` | `webhook` | The stack |
| `volume_backup.run` | `backup-schedule` | The job, and the run it started (a manual run is under the user who clicked) |
| `volume_backup.browse_download` | The user who clicked | The job, with the volume, the path and the start of the snapshot id (never the content) |
| `volume_backup.repository_unlock` | The user who clicked | The job, and whether *stale locks* or *all locks* were removed, with the host |
| `backup.scheduled_run` | `backup-schedule` | The object written to the bucket and its size, or why it failed (a manual run is under the user who clicked). Never a key |

Only a deploy that was actually queued is logged. The first check of a new polling stack, which only records a starting point, is not; neither is an automatic update skipped because a deployment of that stack is already waiting. The stack's own page still lists every deployment with its trigger (`polling`, `image-update`, `cert-update`, `webhook`, `manual`).

Enrolling and rotating agents is logged too, in the *Hosts* category, under a fixed name because no signed-in user is involved:

| Action | User | Target and detail |
|---|---|---|
| `host.approve` | `enrollment-token` | The host id, when a [single-use enrollment token](/guide/hosts) approved the agent without a click (approving by hand is under your own name) |
| `host.rotate_cert` | `agent:<host id>` | The host id, and the fingerprint of the certificate the agent announced when it [rotated its own](/guide/hosts#certificate-rotation) |
| `host.enroll_refused` | `agent` | The certificate fingerprint, and why: an invalid, expired or already used enrollment token, or too many pending enrollments. At most one entry per reason every 5 minutes, so a flood on the agent port cannot fill the log |
| `host.purge_pending` | `system` | How many pending hosts were removed because nobody approved them within `WHARF_PENDING_TTL` |

Generating an enrollment token (`host.enrollment_token`) is logged under your own name.

What you do by hand from a stack's page is logged under your own name, in the same category: `stack.image_policy_change` and `stack.cert_policy_change` when you set a policy (the certificate's name and the policy, e.g. `api.example.com -> auto`), and `stack.image_update_apply` and `stack.cert_update_apply` when you click **Apply**. `stack.image_policy_change` also covers the apply window and the gate (`web window -> 02:00-05:00`, `web gate -> worse`), and an **Apply anyway** on a held-back update is logged as `stack.image_update_apply` with *applied anyway* and what the gate had found. Turning the [exploitation data](/guide/vulnerability-scanning#exploitation-data) on, off or refreshing it is `scan.threat_intel_enable`, `scan.threat_intel_disable` and `scan.threat_intel_refresh`.

## What isn't logged

What Docker does to a container without anyone asking Wharf — a crash, an out-of-memory kill, a restart under its own `restart:` policy, a container started by hand — is not an action by a user, so it is not here: it is in the [events journal](/guide/events), which also records what an auto-heal restarted. Changing which container alerts are sent is logged (`notifications.alerts_change`). An agent that goes dark is a [notification](/guide/notifications), not an audit entry. Read-only actions (viewing a page, listing containers), and a few flows where landing on a brand-new page is already the confirmation — creating a stack or a Git connection takes you straight to it, which is proof enough without a duplicate log line.
