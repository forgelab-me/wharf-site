# Volume backups

Wharf can copy the named Docker volumes of a host to a SMB (CIFS) share or to an S3 bucket on a schedule or on demand, and restore them. The copies go into an encrypted, deduplicated [restic](https://restic.net) repository, so the destination only ever holds ciphertext, a second copy of an unchanged volume costs almost nothing, and old snapshots can be thinned out by a retention rule.

| | |
|---|---|
| **What is backed up** | Named Docker volumes, one snapshot per volume. Not bind mounts, not anonymous volumes, not compose files |
| **Where to** | A SMB share (NAS, Windows or Samba file server), or an S3 bucket (AWS, MinIO, Garage, Backblaze B2, [versitygw](#prepare-a-bucket-s3) in front of a NAS…) |
| **How it is stored** | One restic repository per host and destination, encrypted with a password Wharf generates |
| **When** | A cron schedule, or **Back up now** |
| **Consistency** | Copy while the containers run, or stop the containers that use the volumes for the copy |
| **Restore** | Into a **new** volume, never over the original |

It needs [agent](/guide/hosts) 0.9.1 or later on the host that owns the volumes, and 0.15.0 or later (with controller 0.30.0) for an S3 destination.

![The Backups page: jobs, and the history of their runs](/screenshots/backups.png)

## In five steps

1. On your file server, [prepare a share](#prepare-the-share) and a user for the backups, or [a bucket](#prepare-a-bucket-s3) and a key.
2. **Settings → Backup destinations → Add a SMB share** (or **Add an S3 bucket**), and **save the repository password** Wharf shows once.
3. **Backups → New job**: pick the host, tick the stacks or volumes (or give a label), set a schedule and how to treat the containers.
4. On the job's page, **Initialize the repository** (once per host), then **Back up now**.
5. Look at the run, and try a **Restore…** into a new volume once, so you know it works before you need it.

## How it works

```mermaid
flowchart LR
    C["Controller<br/>jobs, schedule, history,<br/>passwords in the key store"]
    A["Agent (on the host)"]
    H["restic helper container<br/>volumes mounted read-only"]
    S[("SMB share or S3 bucket<br/>encrypted repository")]

    C -- "run, with the credentials<br/>for this run only (mTLS)" --> A
    A -- "starts" --> H
    H -- "ciphertext" --> S
    A -. "how it went" .-> C

    classDef accent fill:#2dd4bf22,stroke:#2dd4bf,color:#2dd4bf;
    class C accent;
```

*The controller never touches the data: the volumes are read on their own host, and the bytes go from there to the destination.*

For each run, the agent starts the official `restic/restic` image with your volumes mounted read-only next to it. For a **share**, it first has Docker mount the share as a temporary volume, and removes that volume at the end, so the share's password is known to the agent only for the length of a run. For a **bucket**, nothing is mounted: restic talks to the S3 endpoint itself, over the network, with the keys passed to the helper as environment variables. Nothing restic-related runs inside the controller.

## Prepare the share

Wharf writes to the share with one user, so give it a share of its own and a user that can do nothing else.

- **On a NAS** (Synology, TrueNAS, QNAP…): create a user such as `wharf-backup`, a shared folder such as `backups`, give only that user read and write on it, and make sure SMB 2 or 3 is enabled. SMB 1 is not supported.
- **On Windows**: a shared folder, with the user's rights granted both on the share and on the folder.
- **On Linux with Samba**, the whole of what is needed in `smb.conf`:

```ini
[global]
   workgroup = WORKGROUP
   security = user
   map to guest = never
   server min protocol = SMB2

[backups]
   path = /srv/backups
   read only = no
   valid users = wharf-backup
```

Then add the user with `smbpasswd -a wharf-backup`.

Check it from the host that will run the backups before going further (`smbclient` is in the `smbclient` package of most distributions):

```bash
smbclient //nas.example.lan/backups -U wharf-backup -c ls
```

The host also needs the `cifs` kernel module, which most Linux distributions include, and must be able to reach the file server by the name or address you give Wharf.

## Prepare a bucket (S3)

Any S3-compatible service works: AWS S3, Backblaze B2, MinIO, Garage, Ceph… What Wharf needs is an **endpoint**, a **bucket** (it can create it, see below), and an **access key and secret key** that may read and write that bucket. Give it a key of its own, limited to this bucket.

Nothing is mounted on the host: the restic helper reaches the endpoint over the network, so the host only needs a route to it, and, for `https`, a certificate it can verify.

### A NAS that only speaks SMB: versitygw

If all you have is a NAS that shares folders over SMB, [versitygw](https://github.com/versity/versitygw) turns a folder into an S3 endpoint. Each top-level folder is a bucket and each object is a plain file, so the NAS stays the place where the data lives. A minimal Compose file, run on any machine that can reach the NAS and that the agents can reach:

```yaml
services:
  s3:
    image: ghcr.io/versity/versitygw:latest
    command: ["--port", ":7070", "posix", "--sidecar", "/side", "/data"]
    environment:
      ROOT_ACCESS_KEY: wharf-backup
      ROOT_SECRET_KEY: ${S3_SECRET}      # a long random string
    volumes:
      - data:/data                       # the buckets: the folder you want to see on the NAS
      - side:/side                       # gateway metadata, outside /data (the gateway refuses it inside)
    ports:
      - "7070:7070"

volumes:
  side: {}
  data: {}                               # or a bind mount, or a CIFS volume: see below
```

Then use `http://<that machine>:7070` as the endpoint, with the key above. This is what Wharf's S3 support was tested against.

- **The data volume can be a CIFS volume on the NAS**, as for any Compose volume (`driver_opts` with `type: cifs`), which puts the objects on the NAS. Keep the gateway's own `/side` metadata on a local volume. A CIFS mount is slower than a local disk and does not support everything a local filesystem does (extended attributes, in particular), so **check a backup and a restore** before relying on it.
- **Plain `http` sends the keys and the encrypted data in the clear** on your network. For anything beyond a trusted LAN, give the gateway a certificate (`--cert` and `--key`) and use `https`: see [a private CA](#a-private-ca).
- The example uses the gateway's root key to keep it short. If your gateway supports separate users, give Wharf its own.

### What you will see on the NAS

The objects are real files: `<bucket>/<prefix>/<host id>/config`, `keys/`, `index/`, `snapshots/`, `data/00…ff/`. But a restic repository is **not** readable by browsing it: the data is cut into encrypted, deduplicated chunks, named by a hash. Seeing the files tells you the backup is there and how big it is, not what is in it. To look inside, [browse a snapshot](#_5-browse-and-download-files) in Wharf, restore it into a new volume, or use `restic` with the [repository password](#without-wharf).

### A private CA

If the endpoint is `https` with a certificate signed by your own authority (or a self-signed one), paste that certificate into the destination's **CA certificate** field. Wharf hands it to the restic helper for that destination only, and **never turns certificate checking off**. Only certificates are accepted there: a private key is refused.

## 1. Add a destination

**Settings → Backup destinations → Add a SMB share** or **Add an S3 bucket** (admin only).

![The backup destinations](/screenshots/backup-destinations.png)

![A destination: the share, the account, and what can be done from its page](/screenshots/backup-destination.png)

| Field | Meaning |
|---|---|
| Name | A name for the list, e.g. `nas-backups` |
| Server | The host name or IP address of the file server. The Docker daemon of each host resolves it, so it has to resolve there |
| Share | The share's name, e.g. `backups` |
| Folder | Optional, inside the share. Each host gets its own repository under it, named after the host's id |
| SMB version | `3.0` by default. Use `2.1` or `2.0` for an old server |
| User name, Domain | The account Wharf's agents write to the share with. The domain is optional |
| Password | Write-only: never shown again once saved. It cannot contain a comma, which would end the mount options |

Use a user and a share that exist only for these backups, with the least rights that let it read and write there.

For an **S3 bucket**:

| Field | Meaning |
|---|---|
| Name | A name for the list, e.g. `s3-backups` |
| Endpoint | `https://s3.example.lan:7070` or `http://192.168.1.20:7070`: scheme, host and port, no path. Each host reaches it from where its agent runs, so it has to resolve and be reachable there |
| Bucket | The bucket's name (3 to 63 lowercase letters, digits, dots and dashes). Initializing a host's repository creates it when it is missing and the key may do so |
| Prefix | Optional, inside the bucket. Each host gets its own repository under it, named after the host's id |
| Region | Optional. Leave it empty for a self-hosted gateway; AWS and Backblaze B2 need theirs |
| Access key, Secret key | The key Wharf's agents use. The secret key is write-only: never shown again once saved |
| CA certificate | Optional, for an `https` endpoint signed by your own authority: see [a private CA](#a-private-ca) |

On creation Wharf generates the **repository password**, the one that encrypts the backups, and shows it **once**. Save it somewhere safe. Without it the backups cannot be read by anyone. It is kept in the controller's key store, so it is part of the controller's encrypted [backup](/guide/backup-restore) too, and an administrator can show it again from the destination's page (**Reveal the repository password**, recorded in the [audit log](/guide/audit-log)), which is what you need to restore on another machine.

![The repository password, shown once when the destination is created](/screenshots/backup-repo-password.png)

::: warning Keep a copy of the repository password outside Wharf
The password lives in the controller's key store, so if the controller is lost, the copy inside it is lost with it, and the backups can no longer be read. This matters most when you back up the controller's own data volume, which holds that key store. Put the password in a password manager now, while it is on screen. See [Backing up Wharf itself](/guide/backup-restore#backing-up-wharf-itself).
:::

**Test** mounts the share from a host you pick and writes a file to it. It tells you whether the share is reachable and writable, and whether that host already has a repository there.

For a bucket, **Test** asks the endpoint, from the host you pick, for that host's repository. It proves the route, the certificate, the keys and the bucket, in a few seconds, and says which of them is wrong (*the endpoint refused the secret key*, *does not know this access key*, *the bucket does not exist*…). It writes nothing: a key that may read but not write is only found by **Initialize the repository** or the first backup.

## 2. Create a job

**Backups → New job.** Pick the host first, because volumes are listed per host.

![A job: its volumes, schedule, consistency and retention, the repository and the history](/screenshots/backup-job.png)

| Field | Meaning |
|---|---|
| Name | e.g. `nightly-databases` |
| Destination | One of the above |
| Stacks and volumes | What to back up, as a tree of the host's stacks and their volumes: see [Choosing the volumes](#choosing-the-volumes) |
| Labels | Optionally, every volume that has one of some labels |
| Schedule | A 5-field cron expression, in controller time (`0 3 * * *` is every night at 3:00). Empty means manual only |
| Consistency | **Copy while the containers run**, or **stop the containers that use the volumes, copy, start them again** |
| Keep | How many snapshots of each volume to keep: the last N, and/or N daily, weekly, monthly. All empty keeps everything |
| Enabled | The schedule only runs while this is ticked |

### Choosing the volumes

![Choosing the volumes: stacks with their volumes, label rules, and what would be backed up now](/screenshots/backup-volumes.png)

A job backs up the **union** of three things, and the page lists what that makes **right now**, with the reason each volume is in:

- **A stack, ticked as a whole.** Every volume of that stack (more exactly, of that Compose project), *now and later*: a volume added to the stack is in the job at its next run. The stack shows **whole stack, new volumes included**.
- **Volumes ticked one by one.** A fixed list: a volume added to the stack afterwards is **not** taken. The stack's box is then partly ticked.
- **Labels.** One rule per line, `wharf.backup` (any value) or `wharf.backup=nightly` (this value). Every volume with a label that matches **any** line is taken, and a new volume that carries it is taken as soon as it exists.

**Unticking a volume under a ticked stack leaves it out of this job.** The stack then reads **whole stack except 1**, and the volume is crossed out. A volume left out is never backed up by this job, **whatever else selects it**: its stack, a label, or a tick. The exclusion belongs to the job, not to the volume: another job can still back it up, and a volume recreated under the same name stays left out here.

The stacks are the Compose projects found in the volumes' `com.docker.compose.project` label, so it works for a stack Wharf deployed (the project is the stack's id) and for any other Compose project on the host, without anything to add to your files. Volumes with no project are under **Without a stack**.

To choose by a label of your own, put it on the volume in the compose file:

```yaml
volumes:
  db-data:
    labels:
      wharf.backup: "nightly"
```

::: warning Docker does not change the labels of a volume that already exists
A label added to a compose file does not reach a volume that was created earlier: Compose warns that the volume does not match the file and leaves it alone. Put the labels on volumes you create, or choose by stack, which needs nothing on the volume.
:::

The job's volumes are worked out at **every run**, from what the host reports (it changes within seconds of a volume being created or removed, and at the latest every 45 seconds). A run records the volumes it really backed up. A job that selects **nothing** at that moment (a label that is gone, a stack that was removed) is recorded as an error and starts nothing, never as an empty success. Stacks and labels come from the labels the agent reports, which is why backups need agent 0.9.1.

### The repository

Each host has its own restic repository on the destination, and it has to be created before anything is written to it. On the job's page, **Initialize the repository**, once. It is a separate, explicit step so that a mistyped folder never turns into a new empty repository by accident.

Wharf remembers whether each host's repository exists, from what it has seen (a test, an initialization, a run), and the job's page says so:

| The page shows | Meaning |
|---|---|
| **repository ready** | It exists. There is no initialize button |
| **not known yet** | Nothing has told yet (a repository made before this was shown, say). **Test the destination**, or initialize it if it is new |
| a red banner, **backups and restores are blocked** | It is known to be missing. The buttons are disabled and the page offers **Initialize the repository** |

While it is known to be missing, a scheduled run is recorded in the history as an error `REPO_NOT_INITIALIZED` (and notified) instead of being started. Changing a destination's server, share or folder (or its endpoint, bucket or prefix) makes Wharf forget what it knew, since the repositories may now be elsewhere.

### Consistency, and databases

A database that is writing while its files are copied can give a copy that does not start. Docker has no snapshot of a volume, so there are two choices:

- **Copy while the containers run.** No downtime. Fine for files that rarely change, risky for a database.
- **Stop the containers.** Every running container that mounts one of the volumes is stopped, the volumes are copied, and the containers are started again, **even if the backup fails**. They come back before retention runs. It costs a few minutes of downtime, and it is the safe choice for databases. If a container cannot be stopped, no copy is made; if one cannot be restarted afterwards, the run ends with a warning and a notification, never silently.

Wharf's own agent container is never stopped.

### Retention

After a successful copy, Wharf applies the job's retention rule to **each volume's** snapshots: `forget` and `prune`, so the space is given back.

- With no rule, nothing is ever removed.
- A dry run comes first. A rule that would remove **every** snapshot of a volume is skipped, with a warning, and nothing is removed.
- Retention only runs on a volume whose new snapshot was written **and read back**. A run that ended in error never removes an older snapshot.

## 3. Run it and read the history

**Back up now** starts a run at once. Scheduled runs appear in the same history, with the user `backup-schedule`. A run goes through `running` to one of:

| Status | Meaning |
|---|---|
| `success` | Every volume was backed up and the snapshot was read back |
| `warning` | The data is safe, with a caveat: some files could not be read (the snapshot is valid but incomplete), retention was skipped, or a container could not be restarted |
| `error` | At least one volume failed. The run page says which, and why |

The run page lists each volume with its snapshot id, its size, how much it **added** to the repository (a second backup of an unchanged volume adds almost nothing) and what retention did. A large volume can take a while: the page refreshes by itself until the agent reports.

![One run: each volume with its snapshot, its size, what it added to the repository, and what retention did](/screenshots/backup-run.png)

Only one run touches a given volume of a host at a time: a second one is refused and recorded as `CONCURRENCY`, so a backup never overlaps a restore of the same volume. A run that never reports (the agent crashed, or lost contact for good) is marked `LOST` after 13 hours.

A failed run sends a [notification](/guide/notifications), a skipped scheduled run (the host was offline, say) shows in the history as an error, and every start is in the [audit log](/guide/audit-log).

## 4. Restore

On the job's page, **Restore…**: pick the volume, pick one of its snapshots (newest first) and name the **new** volume. The snapshot is restored into it, with its files, ownership and permissions. A name that already exists is refused, and a snapshot that is not of this volume on this host is refused.

The original volume is never touched. Check the copy, then point your stack at the new volume, or copy files across with the [volume browser](/guide/docker-resources).

### Without Wharf

The repository is a plain restic repository. With the share mounted on any machine and the repository password from the destination's page:

```bash
restic -r /mnt/backups/wharf/<host id> snapshots
restic -r /mnt/backups/wharf/<host id> restore latest --tag volume:<name> --target /restore
```

For a bucket, restic reads it directly, from any machine that can reach the endpoint:

```bash
export AWS_ACCESS_KEY_ID=<access key> AWS_SECRET_ACCESS_KEY=<secret key>
restic -r s3:https://s3.example.lan:7070/<bucket>/<prefix>/<host id> snapshots
```

(add `--cacert ca.pem` for a [private CA](#a-private-ca)). Each snapshot is tagged `wharf` and `volume:<name>`, taken with the host name `wharf-<host id>`, and holds the volume under `/volumes/<name>`.

### The controller's own volume

To back up Wharf itself, and to restore it when its machine is gone, see [Backing up Wharf itself](/guide/backup-restore#backing-up-wharf-itself).

## 5. Browse and download files

On the job's page, **Browse files…**: pick the volume and one of its snapshots (newest first), then walk the folders as they were when the snapshot was taken. A file has **Download**, a folder has **.zip** and **.tar**, and so has the folder you are in (**Download this folder**), which is how you take a whole volume.

- **Nothing is restored and nothing is written.** The agent of the host that made the backup reads the repository, with the keys it already uses, and lists one folder at a time. A folder with more than 2000 entries shows the first 2000 and says so: download it as an archive to get them all.
- **The data goes through the controller without being kept.** The agent sends the file to the controller over its own certificate-checked connection, and the controller passes it on to your browser. It is always a download, never shown in the page, so a file is never opened by the browser.
- **A download is a read of the data in clear**, which the repository's encryption protects against everyone but Wharf's administrators. It is admin only, and every download is in the [audit log](/guide/audit-log) (`volume_backup.browse_download`: the job, the volume, the path and the snapshot).
- **Up to 4 GiB per download.** A bigger folder is cut and the download fails, rather than ending as a short file that looks whole: restore it into a volume instead. A host sends two downloads at most at once.
- **Symbolic links** are listed, and come in an archive as links. Their target is not shown.

It needs agent 0.16.0 or later on the host. The snapshot is opened at the folder of one volume, so a path can never leave it.

## Security

- **The share or the bucket sees only ciphertext**: restic encrypts on the host, before anything is written. The S3 service sees object names and sizes, not contents.
- **The SMB password, the S3 secret key and the repository password live in the controller's key store**, are write-only, never shown in a log, an audit entry or an error message, and are sent to the agent for one run only.
- **An S3 key is never on a command line.** It is given to the helper as an environment variable by name, so it does not appear in a process list, and it is removed from anything the agent reports. There is no mounted volume to inspect either. The access key (like a SMB user name) is a setting and is shown on the destination's page; the secret key never is.
- **Certificates are always checked.** A private CA can be given for a destination; there is no switch to skip the check.
- **While a run is on, the share's password is in the options of the temporary Docker volume**, which `docker volume inspect` shows to anyone who can use Docker on that host (they can already read everything on it). The volume is removed when the run ends, and a crash's leftovers are removed when the agent next starts. The agent creates it through Docker's API, so the password never appears in a process list.
- **Browsing and downloading give an administrator the contents of a backup.** They are for people who can already open the volume's files (see the [volume browser](/guide/docker-resources)): a file is sent only on a click, it is not kept by the controller, and each download is audited.
- **A host that is compromised can delete its own backups**, since it writes to the share with a user that has write rights. Give that user the least rights it needs, and use your file server's own snapshots (ZFS, btrfs, Windows shadow copies) as a second line that a host cannot reach.
- **The helper is the restic project's own image**, pinned by digest: it is pulled from Docker Hub the first time (about 46 MB, for `amd64`, `arm64`, `arm/v7` and `386`).

## Requirements and limits

- Agent 0.9.1 or later, with access to the Docker socket (the usual install); agent 0.15.0 or later for an S3 destination.
- For a share: the host's kernel needs the `cifs` module (most Linux distributions have it) and the host must reach the file server. For a bucket: the host must reach the endpoint, and nothing else is needed.
- The host must be able to pull `restic/restic` from Docker Hub once.
- **Named volumes only.** Bind mounts, anonymous volumes and the compose files are not backed up.
- A restore goes into a **new** volume. Restoring over a live volume is not offered.
- Browsing needs agent 0.16.0 or later. A download is limited to 4 GiB, and a folder listing to 2000 entries.
- A password or user name with a comma is refused.
- A job belongs to one host. A host runs one backup at a time, the next one waits.

## Errors you may see

| Message | Meaning |
|---|---|
| `the repository is not initialized for this host` | Use **Initialize the repository** on the job's page, once |
| `the repository password is wrong` | The destination's repository password was changed outside Wharf, or the folder holds another repository |
| `the repository is locked by another operation` | Another restic is using it, or an interrupted run (an agent restart, a stopped helper) left its lock behind. A run waits up to five minutes for the lock. If nothing is running, use **Remove stale locks** on the job's page (agent 0.17.0 or later): it removes the locks restic considers abandoned, those with no refresh for 30 minutes. A more recent lock stays until it ages; if you are sure nothing else uses the repository (no run, no other Wharf or restic on it), **Remove every lock**, under *The repository stays locked*, removes it too, and is refused while a run of this host and destination is in progress |
| `removing locks needs agent 0.17.0 or later` | Update the agent of that host |
| `docker could not run the helper: … permission denied` | The share refused the user name or password |
| `docker could not run the helper: …` (a timeout or no route) | The host cannot reach the file server, or the name does not resolve **on that host** |
| `pull the restic image: …` | The host cannot pull `restic/restic` from Docker Hub |
| `the host … is not connected right now` | The agent is offline. A scheduled run is recorded as an error |
| `volume backups need agent 0.9.1 or later` | Update the agent |
| `an S3 destination needs agent 0.15.0 or later` | Update the agent of that host |
| `the endpoint refused the secret key` | The secret key is wrong (or, with AWS and similar, the region is) |
| `the endpoint does not know this access key` | The access key is wrong |
| `the bucket does not exist` | Create it, or **Initialize the repository**, which creates it when the key may |
| `the keys are valid but not allowed to use this bucket` | The key has no right on this bucket |
| `the endpoint's certificate is not trusted` | Paste the CA that signed it in the destination. If it is already there, the host reaches another server than the one you mean: a name with several addresses (a LAN one and a public one, for instance) serves two different certificates. Check what the name resolves to **from that host and from a container on it** (`docker run --rm alpine nslookup <name>`). A CA given to a destination replaces the system authorities for that destination, so a publicly signed certificate is refused too |
| `the endpoint cannot be used: … dial tcp … connection refused / timeout` | The host cannot reach the endpoint: check the address, the port and the firewall **from that host** |
| `browsing a snapshot needs agent 0.16.0 or later` | Update the agent of that host |
| `that file or folder is not in this snapshot` | The path does not exist in that snapshot (it may be a newer file): pick another snapshot |
| `this host is already sending two downloads` | Wait for one to finish |
| `the host did not start sending in time` | The agent did not answer: check that it is connected, then try again |
| `a backup or restore of the volume … is already running on this host` | Wait for the other run |
| `this volume does not exist on the host` | The volume was removed or renamed since the job was set up |
| `some files could not be read; the snapshot is valid but incomplete` | A file was unreadable or vanished while being copied (a warning) |
| `the snapshot was written but cannot be read back; nothing was removed` | An integrity problem: nothing was removed, check the share |
| `retention was not applied: the policy would remove every snapshot` | The rule keeps nothing for this volume: change it |
| `a volume named … already exists` | Choose another name for the restored volume |
| `that snapshot is not a backup of this volume on this host` | The snapshot id does not belong to the chosen volume |
| `STOPPED_RESTART_FAILED` | The data is backed up, but a container could not be started again: start it yourself |
| `LOST` | The agent never reported how the run ended |

## Questions

**How do I add a volume to a job?** Tick it in the tree, or give it a label the job selects, or create it in a stack the job takes whole. Nothing else to do: the next run takes it.

**Can the same label serve several jobs?** Yes. A volume left out of one job (unticked there) is still taken by the others.

**Why is a stack's box only partly ticked?** The job takes some of its volumes, by label or by tick, but not the whole stack: a volume added to the stack later is not taken.

**Does it back up my compose files and bind mounts?** No: named volumes only. Keep the compose files in Git, which is what [stacks](/guide/stacks) are for. A bind mount is a folder of the host, and is not in a volume.

**What if the controller is down at 3:00?** The schedule belongs to the controller, so nothing starts and nothing is recorded. The next scheduled time runs normally. A backup that was already running keeps going on the host and reports when the controller is back.

**Can two hosts use one destination?** Yes. Each gets its own repository, in a folder named after its id, so they never share or lock each other.

**Can I use the same share for several jobs?** Yes. The jobs of one host share that host's repository, and identical data is stored once.

**Why does a wrong key fail within seconds on Test and Initialize, but not in the middle of a backup?** restic retries a failing S3 request for fifteen minutes. Wharf stops the commands that open or create the repository after a few retries, because someone is waiting for the answer, and tells you what restic last said. A running backup keeps restic's patience, so a network blip in the middle of a long transfer does not lose the run.

**Can I change a destination from SMB to S3?** No: the type is fixed once created, because the repository is a different place. Add an S3 destination, point a job at it, and initialize. The old snapshots stay where they are.

**How do I move to another share?** Edit the destination. Wharf forgets the state of its repositories, and the new place starts empty: copy the old repository folder across (it is an ordinary folder) and **Test**, or initialize a new one and start over.

**How do I delete old backups?** Set a retention rule; Wharf thins the snapshots out after each run. To drop one volume's history completely, remove it from the job and delete its snapshots with restic, with the repository password.

**How big is the first backup?** About the size of the volume, a little less if it compresses. After that, only what changed is added: a run page shows **Added** for each volume.

**Can I restore a volume that was removed?** Yes. The restore page also offers the volumes the job has ever backed up, not only the ones that exist now.

**Can I see the files of a backup?** Yes: **Browse files…** on the job's page, see [Browse and download files](#_5-browse-and-download-files). The repository itself stays opaque on the share or in the bucket, since that is what keeps it encrypted.

**Can I look at a backup without Wharf?** Yes, it is a plain restic repository: see [Without Wharf](#without-wharf).
