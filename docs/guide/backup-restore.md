# Backup & Restore

Admin-only, under **Settings → Backup & Restore**. One file with everything that makes a controller *this* controller: every stack, host, user and audit entry, every stored secret and private key, and — critically — the controller's own identity, the certificate every enrolled agent has already pinned. Without that identity, restoring onto a fresh machine would force every agent to be re-enrolled from scratch; with it, they reconnect as if nothing happened.

## Downloading a backup

Taken live, safe to run any time — it doesn't pause or lock anything. An optional passphrase encrypts the whole file (using [age](https://age-encryption.org)'s passphrase mode); leave it blank for a plain file, which contains every secret and private key in the clear.

::: warning
There's no recovery if you lose the passphrase on an encrypted backup. Keep it somewhere separate from the file itself.
:::

## Scheduled backup to S3

The same backup, taken on a schedule and written to an [S3 destination](/guide/volume-backups#prepare-a-bucket-s3) by the controller itself, so the file you would otherwise have to remember to download lands in a bucket every night (on a NAS, with [versitygw](/guide/volume-backups#a-nas-that-only-speaks-smb-versitygw), as an ordinary file in a folder you can see). Under **Settings → Backup & Restore → Scheduled backup to S3**:

| Field | Meaning |
|---|---|
| Destination | An S3 destination you have already added. A SMB share is not offered: the controller cannot mount one |
| Schedule | 5-field cron, in controller time. `30 3 * * *` is every night at 3:30 |
| Keep | The newest N backups are kept, older ones are removed after each successful upload. 0 keeps everything |
| Encryption key | Wharf makes a key pair on the first save, or you paste your own age public key |

The archives are written to `<prefix>/controller-backups/wharf-controller-<date>-<time>.tar.gz.age` in the destination's bucket, next to the volume backups of the hosts, and only files with that exact name are ever removed. **Test the destination** writes a small object there and removes it, which proves the key can write; **Back up now** takes one at once. The history shows the last backups with their result, size and object name. A failed backup is explained, recorded, and sent to your [notification](/guide/notifications) target.

::: warning The private key is shown once, and it is the only way back
These backups are **always encrypted, to a public key**. The controller keeps only the public half, so neither a stolen bucket nor the controller itself can open what has been uploaded. The private half (`AGE-SECRET-KEY-1…`) is shown **once**, when the key is made. Put it in a password manager or print it, **away from the controller**: if the machine is lost, a copy kept on it is lost with it, and the backups in the bucket can then never be opened. Making a new key pair later only protects the next backups; the old ones still need the old private key.
:::

If the controller is down at the scheduled time, that backup is not taken, and nothing says so: check the history now and then, or watch the bucket. The next one runs normally.

To restore from one: fetch the file from the bucket (any S3 client, or the NAS folder), then follow [From a downloaded backup](#from-a-downloaded-backup) and paste the **private key** in the *Passphrase or private key* field. Without Wharf, with the [age](https://github.com/FiloSottile/age) tool: save the key to a file and run `age -d -i key.txt wharf-controller-….tar.gz.age > backup.tar.gz`; the archive holds `wharf.db`, `keys.db` and `identity/`, to be put in a fresh controller's data folder.

## Restoring

Uploading a backup **stages** it — it doesn't apply immediately. The current data isn't touched until the controller restarts (`docker compose up -d --force-recreate`, or an equivalent restart of the container); this is deliberate, not a missing feature. Both databases are open live via SQLite connections and the identity is already bound into the running HTTPS listener by the time a restore is uploaded — none of that can be safely swapped out from under itself while the process keeps running.

On the next restart, the previously-live `wharf.db`, `keys.db`, and identity aren't deleted, only renamed aside with a timestamp suffix. A restore that turns out to be a mistake is recoverable by hand from the data directory, not gone for good.

## What's checked before it's staged

A backup is a `.tar.gz`, optionally wrapped in age encryption. Before anything is staged, Wharf checks it's a complete backup of the expected format — missing any of the databases, the identity files, or the manifest refuses the upload outright rather than staging something partial.

## Backing up Wharf itself

Everything that makes a controller *this* controller lives in its data volume, `/data` in the container: `wharf.db`, `keys.db` and the `identity/` folder. With the Compose file of the [quick start](/guide/quick-start) that volume is `wharf-data`, named `wharf_wharf-data` when the project folder is called `wharf`. Two things can copy it:

| | Download (above) | [Scheduled backup to S3](#scheduled-backup-to-s3) | [Volume backup](/guide/volume-backups) of the data volume |
|---|---|---|---|
| **What it copies** | Both databases and the identity, in a consistent snapshot | The same snapshot | The files of the volume, while the controller runs |
| **Encryption** | Your passphrase, or none | Always, to a public key whose private half only you hold | The repository password, always |
| **Where it goes** | Wherever you put the file | An S3 bucket, on a schedule | A SMB share or an S3 bucket, on a schedule |
| **To read it you need** | The file, and the passphrase if you set one | The file, and the private key | The share or the bucket, and the repository password |

**Prefer the snapshots**, the download or the scheduled backup to S3. The volume backup is an ordinary named-volume backup and it works, but it copies the SQLite files while Wharf is writing to them, which can leave a copy that does not open cleanly. And the repository password that decrypts it is kept in the `keys.db` it contains: lose the machine, and a copy of that password kept only inside Wharf goes with it. If you also use a volume backup of the controller as a second line, keep the repository password in a password manager, from the day you create the destination.

Keep these **away from the machine**, since none of them can be recovered from it once it is gone:

- the downloaded file, and its passphrase, kept apart from each other;
- if you use the scheduled backup to S3: the **private key** it showed once, and, to fetch the files, the bucket's address and keys;
- if you use a volume backup of the controller: the repository password, and the destination's details (for a SMB share: server, share, folder, user name and password; for an S3 bucket: endpoint, bucket, prefix, access key and secret key, and the CA certificate if there is one);
- the Compose file and the `.env` next to it. `WHARF_ADMIN_USER` and `WHARF_ADMIN_PASSWORD` are only used to create the first account of a controller that has none, but Compose will not start without them.

What is not in the data volume is not in either backup: the agents' own folders on their hosts (`/opt/wharf-agent/identity` and `/opt/wharf-agent/stacks` in the usual install) are bind mounts. If the machine you lose also ran an agent, enroll that agent again on the new one.

## When the machine is lost

Both routes below start from a machine with Docker, the Compose file and the `.env`. Nothing needs the old controller.

### From a downloaded backup

1. Start a fresh controller with `docker compose up -d`. It comes up empty, with only the account from `.env`.
2. Sign in, and under **Settings → Backup & Restore → Restore from a backup**, choose the file, give the passphrase (or, for a scheduled backup, the private key) if there is one, and **Stage restore**.
3. Restart the controller: `docker compose up -d --force-recreate`. The data of the backup replaces everything, the accounts included, so sign in with an account from the backup.
4. The agents reconnect on their own, since the restored identity is the certificate they pinned. They find the controller at the address they were given with `--controller`: keep that address on the new machine, or update the agents.

### From a volume backup, without Wharf

Use this when the only copy you have is a volume backup of the controller's data volume. The Wharf interface cannot restore anything here, since a new controller starts with no destinations, so the data is restored with plain restic, from any machine with Docker. You need the repository password and the share's details.

**If the destination is an S3 bucket**, there is nothing to mount: skip the steps that create and remove `recovery-repo`, and give restic the bucket instead. In steps 2 to 4, replace `-v recovery-repo:/repo` with `-e AWS_ACCESS_KEY_ID=ACCESS_KEY -e AWS_SECRET_ACCESS_KEY=SECRET_KEY` and `-r /repo/FOLDER/HOST_ID` with `-r s3:ENDPOINT/BUCKET/PREFIX/HOST_ID`. The host id is the name of the folder under the prefix: look for it in the bucket with your S3 client (or in the NAS folder, with versitygw). For an endpoint signed by a private CA, add `-v "$(pwd)/ca.pem:/ca.pem:ro"` before the image name and `--cacert /ca.pem` after it.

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
