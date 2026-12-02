# Backup & Restore

Admin-only, under **Settings → Backup & Restore**. One file with everything that makes a controller *this* controller: every stack, host, user and audit entry, every stored secret and private key, and — critically — the controller's own identity, the certificate every enrolled agent has already pinned. Without that identity, restoring onto a fresh machine would force every agent to be re-enrolled from scratch; with it, they reconnect as if nothing happened.

## Downloading a backup

Taken live, safe to run any time — it doesn't pause or lock anything. An optional passphrase encrypts the whole file (using [age](https://age-encryption.org)'s passphrase mode); leave it blank for a plain file, which contains every secret and private key in the clear.

::: warning
There's no recovery if you lose the passphrase on an encrypted backup. Keep it somewhere separate from the file itself.
:::

## Restoring

Uploading a backup **stages** it — it doesn't apply immediately. The current data isn't touched until the controller restarts (`docker compose up -d --force-recreate`, or an equivalent restart of the container); this is deliberate, not a missing feature. Both databases are open live via SQLite connections and the identity is already bound into the running HTTPS listener by the time a restore is uploaded — none of that can be safely swapped out from under itself while the process keeps running.

On the next restart, the previously-live `wharf.db`, `keys.db`, and identity aren't deleted, only renamed aside with a timestamp suffix. A restore that turns out to be a mistake is recoverable by hand from the data directory, not gone for good.

## What's checked before it's staged

A backup is a `.tar.gz`, optionally wrapped in age encryption. Before anything is staged, Wharf checks it's a complete backup of the expected format — missing any of the databases, the identity files, or the manifest refuses the upload outright rather than staging something partial.

## Backing up Wharf itself

Everything that makes a controller *this* controller lives in its data volume, `/data` in the container: `wharf.db`, `keys.db` and the `identity/` folder. With the Compose file of the [quick start](/guide/quick-start) that volume is `wharf-data`, named `wharf_wharf-data` when the project folder is called `wharf`. Two things can copy it:

| | Download (above) | [Volume backup](/guide/volume-backups) of the data volume |
|---|---|---|
| **What it copies** | Both databases and the identity, in a consistent snapshot | The files of the volume, while the controller runs |
| **Encryption** | Your passphrase, or none | The repository password, always |
| **Where it goes** | Wherever you put the file | A SMB share, on a schedule |
| **To read it you need** | The file, and the passphrase if you set one | The share, and the repository password |

**Rely on the download.** The volume backup is an ordinary named-volume backup and it works, but it copies the SQLite files while Wharf is writing to them, which can leave a copy that does not open cleanly. And the repository password that decrypts it is kept in the `keys.db` it contains: lose the machine, and a copy of that password kept only inside Wharf goes with it. If you also use a volume backup of the controller as a second line, keep the repository password in a password manager, from the day you create the destination.

Keep these **away from the machine**, since none of them can be recovered from it once it is gone:

- the downloaded file, and its passphrase, kept apart from each other;
- if you use a volume backup of the controller: the repository password, and the SMB share's server, share, folder, user name and password;
- the Compose file and the `.env` next to it. `WHARF_ADMIN_USER` and `WHARF_ADMIN_PASSWORD` are only used to create the first account of a controller that has none, but Compose will not start without them.

What is not in the data volume is not in either backup: the agents' own folders on their hosts (`/opt/wharf-agent/identity` and `/opt/wharf-agent/stacks` in the usual install) are bind mounts. If the machine you lose also ran an agent, enroll that agent again on the new one.

## When the machine is lost

Both routes below start from a machine with Docker, the Compose file and the `.env`. Nothing needs the old controller.

### From a downloaded backup

1. Start a fresh controller with `docker compose up -d`. It comes up empty, with only the account from `.env`.
2. Sign in, and under **Settings → Backup & Restore → Restore from a backup**, choose the file, give the passphrase if there is one, and **Stage restore**.
3. Restart the controller: `docker compose up -d --force-recreate`. The data of the backup replaces everything, the accounts included, so sign in with an account from the backup.
4. The agents reconnect on their own, since the restored identity is the certificate they pinned. They find the controller at the address they were given with `--controller`: keep that address on the new machine, or update the agents.

### From a volume backup, without Wharf

Use this when the only copy you have is a volume backup of the controller's data volume. The Wharf interface cannot restore anything here, since a new controller starts with no destinations, so the data is restored with plain restic, from any machine with Docker. You need the repository password and the share's details.

The commands below are the ones the agent runs for a restore, and they work as written in a POSIX shell or in PowerShell. Replace `NAS`, `SHARE`, `USER`, `SMB_PASSWORD`, `FOLDER`, `HOST_ID`, `REPO_PASSWORD` and `SNAPSHOT_ID`.

1. Have Docker mount the share as a temporary volume, the way the agent does. It needs no `cifs` tooling on the machine:

   ```bash
   docker volume create --driver local --opt type=cifs --opt device=//NAS/SHARE --opt o=addr=NAS,username=USER,password=SMB_PASSWORD,vers=3.0 recovery-repo
   ```

2. Find the host id. Each host has its own repository, a folder named after it under the destination's folder (leave out `/FOLDER` if the destination has none):

   ```bash
   docker run --rm -v recovery-repo:/repo alpine ls /repo/FOLDER
   ```

3. List the snapshots of the controller's volume and note the id of the one you want:

   ```bash
   docker run --rm -e "RESTIC_PASSWORD=REPO_PASSWORD" -v recovery-repo:/repo restic/restic:0.18.1 -r /repo/FOLDER/HOST_ID snapshots --tag volume:wharf_wharf-data
   ```

4. Restore it into a new volume. The `:/volumes/wharf_wharf-data` after the id puts the volume's files at the root of the target, without the folders around them:

   ```bash
   docker volume create wharf_wharf-data
   ```

   ```bash
   docker run --rm -e "RESTIC_PASSWORD=REPO_PASSWORD" -v recovery-repo:/repo -v wharf_wharf-data:/restore restic/restic:0.18.1 -r /repo/FOLDER/HOST_ID restore SNAPSHOT_ID:/volumes/wharf_wharf-data --target /restore
   ```

5. Remove the temporary volume. Its options hold the share's password, which `docker volume inspect` shows:

   ```bash
   docker volume rm recovery-repo
   ```

6. Start the controller from the Compose file, in a folder named `wharf` so that Compose finds the volume you just filled (it would otherwise create an empty one). As with a downloaded backup, the agents then reconnect on their own, at the address they were given with `--controller`.

To restore any other volume without Wharf, see [Without Wharf](/guide/volume-backups#without-wharf).
