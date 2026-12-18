# Image update policies

On a stack's page, every image its services use gets a row under **Images** — except a service [built from the repository](/guide/stacks#services-built-from-the-repository) (it has a `build:` section: what it runs is made on the host, there is no registry digest to follow) and one already pinned to a digest in the compose file itself (`image: nginx@sha256:...`). There's no "latest digest" to check against a fixed one, so Wharf doesn't track it here at all; it just deploys exactly what the compose file says, same as `docker compose` would.

For everything else:

| Policy | Behavior |
|---|---|
| **Pinned** | Never checked. The default. |
| **Auto** | Redeployed automatically once the next scheduled check finds the registry's digest has moved. |
| **Propose** | Just flags "update available" here for you to apply by hand. |

A single global check runs every 15 minutes — not per stack, not configurable — and covers every tracked image across every stack in one pass, deduplicated by image reference so ten stacks on the same base image collapse into one registry call, not ten. Pinned images are skipped entirely; they're never part of that pass at all.

This needs a registry that speaks the Docker Registry v2 protocol — Docker Hub, GHCR, GitLab, Azure Container Registry, or a self-hosted Harbor/Nexus/Distribution all work, discovered dynamically via the registry's own `WWW-Authenticate` challenge rather than hardcoded per vendor. For a private image, add a matching credential under [Registry](/guide/registries) first.

![Images panel on a stack page, showing a pending update](/screenshots/image-policies.png)

The same registry credentials are also what an agent uses to `docker login` before pulling on every deploy, whether the stack lives in Git or was authored in Wharf — see [Registry](/guide/registries).

## Declare them in the compose file

Instead of the selectors on the stack's page, a service can say it in its labels, so the setting is reviewed in Git like the rest:

```yaml
services:
  nextcloud:
    image: nextcloud:30
    labels:
      wharf.update.policy: auto
      wharf.update.window: "sat,sun 02:00-05:00 Europe/Paris"
      wharf.update.block: worse
```

| Label | Values |
|---|---|
| `wharf.update.policy` | `pinned`, `auto` or `propose` |
| `wharf.update.window` | When an **Auto** update may be applied: [`days `]`HH:MM-HH:MM`[` zone`] — see below |
| `wharf.update.block` | `never` (the default) or `worse`: see [Hold back an update that is worse](#hold-back-an-update-that-is-worse) |

They are read after every successful deployment, so a change takes effect at the stack's next deploy. **A setting the compose file declares is the source of truth**: the stack page shows it locked (*set by the compose file*) and refuses to change it. Remove the label and the setting is the page's again, with the value it last had. A value Wharf cannot read is ignored and shown under the service's name, so a typo never fails a deployment that has already succeeded.

## Apply window

An **Auto** policy redeploys as soon as it sees a new digest, which can be the middle of the afternoon. A window restricts that to the hours you choose:

| Window | Means |
|---|---|
| `02:00-05:00` | Every day, from 02:00 to 05:00 |
| `sat,sun 22:00-04:00` | Saturday and Sunday nights; a window that crosses midnight belongs to the day it **starts** on, so this one ends at 04:00 on Sunday and Monday |
| `mon-fri 01:30-04:00 Europe/Paris` | Weekdays, in that time zone (a range may wrap the week: `fri-mon`) |

The zone is optional and is the controller's (its `TZ`) when left out. Outside the window the update stays available (*Waiting for window* on the stack page) and the first check inside the window applies it. **Apply** is a person acting: it ignores the window. A window only concerns **Auto**; **Propose** never applies by itself.

## Hold back an update that is worse

With [vulnerability scanning](/guide/vulnerability-scanning) on, an **Auto** policy can refuse an update that would make things worse. Set the gate to **Hold back if worse** on the stack's page, or `wharf.update.block: worse`. It is off by default and per service.

It compares the scan of the image that would come next with the scan of the one that is running, and holds the update back when the new image has:

- more **fixable critical** vulnerabilities, or
- more **fixable critical and high** ones together, or
- a vulnerability on the [known-exploited list](/guide/vulnerability-scanning#exploitation-data) that the running image does not have (only when exploitation data is on).

It does not hold back an image because it has vulnerabilities: nearly every image has some, and a barrier that always trips gets switched off within a week. A vulnerability the running image already has is not a reason. A held-back update shows *Held back* with the numbers (applied → new), a notification goes out once, and the audit log records it.

- **Apply anyway** on the row goes ahead. The audit log records the update as *applied anyway* with what it overrode. A manual deployment is never held back.
- **If the new image has not been scanned yet**, Wharf starts the scan and the update waits for it; nothing is applied meanwhile.
- **If there is nothing to judge by** — scanning is off, the new image's scan failed, or the running image has no scan to compare with — the update goes ahead, and the audit log (`stack.image_update_ungated`) and a notification say why. A scanner that is down must not also stop you from fixing a flaw by updating.
