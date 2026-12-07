# Infisical Certificate Manager

Reads a TLS certificate and its private key from the Certificate Manager of Infisical, the cloud service or a self-hosted instance, instead of copying them into each repository. The certificate can be a PKCS#12 file (a `.pfx`, for the applications that ask for one) or PEM (for the ones that ask for a certificate and a key, such as Traefik). How connections and stacks fit together is on the [Secret providers](/guide/secret-providers) page; this one is what is specific to certificates. The [Infisical](/guide/infisical) page covers plain secrets, which use a connection of their own.

References read `ref+infisicalcert://<application id>/<common name>#/<field>`:

```yaml
# secrets.refs.yaml
API_PFX:          ref+infisicalcert://0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90/api.example.com#/pfx
API_PFX_PASSWORD: ref+infisicalcert://0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90/api.example.com#/pfx_password
TLS_CERT:         ref+infisicalcert://0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90/api.example.com#/fullchain
TLS_KEY:          ref+infisicalcert://0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90/api.example.com#/key
```

**Wharf only reads.** It never issues, renews, revokes or deletes a certificate: that stays in Infisical. A certificate that Infisical renews is picked up by the next deploy, which a [certificate policy](#redeploy-when-a-certificate-is-renewed) can start for you.

## What goes where

| Part | What to write | Where to find it |
|---|---|---|
| Application id | The ID of the Certificate Manager **application** that holds the certificate, a UUID | Infisical, on the application |
| Common name | The certificate's common name, as in Infisical (not case sensitive) | The application's certificates |
| Field | What to read, after `#/`: one of the fields below | |

Certificate Manager no longer has projects or folders for certificates: applications take their place, so a reference names an application, not a project.

| Field | Value | Use it for |
|---|---|---|
| `pfx` | The PKCS#12 file. It is a **file**: the stack's `secrets/<KEY>` holds the file itself, not text | An application that wants a `.pfx` |
| `pfx_password` | The password of that file, made up by Wharf at each deploy (32 characters) | The same application |
| `cert` | The certificate, PEM | |
| `chain` | The intermediate certificates, PEM. An error if Infisical holds none | |
| `fullchain` | The certificate followed by its chain, PEM. The certificate alone when there is no chain | A TLS server such as Traefik |
| `key` | The private key, PEM | The same server |

## How the certificate is chosen

Wharf asks Infisical for the **active** certificates of that common name in the application and takes the one that expires last. Two certificates with the same name (an old one and its renewal) are not a problem: after the renewal, the next deploy uses the new one. A certificate that is expired, revoked, renewed or deleted is never picked. A name that matches only part of another name is not enough: the match is exact.

`pfx` and `pfx_password` of the same certificate come from one export in the same deploy, so they always go together. The password is new at every deploy and Wharf keeps no copy of it: use both references in the same stack, and let the application read the password from the same deploy.

## 1. Prepare Infisical

1. Put the certificates in a Certificate Manager **application**: imported ones (**Import**, with the private key) or ones Infisical issues. An imported certificate needs its private key: without it, `pfx`, `key` and the bundle cannot be read.
2. **Organization settings → Access Control → Machine Identities**: create an identity with a **Universal Auth** method and a client secret, like on the [Infisical](/guide/infisical#_1-prepare-infisical) page. Restrict the **trusted IPs** to the controller's address. Use an identity of its own for certificates rather than the one that reads secrets: it can read private keys.
3. Give it the **Product Member** role on Certificate Manager, and add it to the application with the **Operator** role. This is the combination the feature was tried with. With the Product Member role alone, Infisical refuses even the search (`You are not allowed to read on certificates`). Reading a private key is not documented as belonging to a given application role: if a lower role works for you, keep it.

The Operator role also lets an identity issue and renew certificates in the application. Wharf does not use that, but anyone who holds the identity's credentials can.

## 2. Add a connection

Under **Settings → Secret providers**, choose **Infisical Certificate Manager**. The fields are the ones of the [Infisical connection](/guide/infisical#_2-add-a-connection): the site URL (`https://app.infisical.com`, `https://eu.infisical.com` or your instance), a CA certificate for a private CA, [path rules](/guide/path-rules), and default credentials (an access token, or Universal Auth).

**Test** logs in and asks Infisical for the identity's own details. It does not prove that the identity can read the application or a certificate: that only shows up when a stack deploys.

Then attach the connection to the stack. The path a reference reads is `<application id>/<common name>`, so an allowed path of `0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90` covers every certificate of the application, and `0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90/api.example.com` only that one. Path rules and `{stack}` work like on the other providers.

## 3. Use it in the compose file

A certificate reaches a container in one of two ways. Prefer PEM whenever the application can read it.

### PEM: nothing is left on the host

`cert`, `chain`, `fullchain` and `key` are text, so a Compose secret can take them from the stack's variables with `environment:`. Compose then creates the file **inside the container**, and Wharf deletes the `.env` it wrote right after `docker compose up`: no copy stays in the stack's folder on the host.

```yaml
# secrets.refs.yaml
TLS_CERT: ref+infisicalcert://0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90/api.example.com#/fullchain
TLS_KEY:  ref+infisicalcert://0b6c2f4e-8d1a-4c57-9e3b-6a1f5d7c2e90/api.example.com#/key
```

```yaml
# compose file
services:
  traefik:
    image: traefik:v3
    secrets:
      - tls_cert
      - tls_key

secrets:
  tls_cert:
    environment: TLS_CERT
  tls_key:
    environment: TLS_KEY
```

The files are `/run/secrets/tls_cert` and `/run/secrets/tls_key`, readable by every user of the container. The name after `environment:` has to be the name on the left of the line in `secrets.refs.yaml`. Point the application at them. For Traefik's file provider, a dynamic configuration:

```yaml
tls:
  certificates:
    - certFile: /run/secrets/tls_cert
      keyFile: /run/secrets/tls_key
```

An ASP.NET Core application, such as Sentinet, reads the same pair in its Kestrel endpoint, without a password:

```json
"Certificate": {
  "Path": "/run/secrets/tls_cert",
  "KeyPath": "/run/secrets/tls_key"
}
```

The content stays in the container's own writable layer, under Docker's data directory on the host and readable by root: what is gone is the copy in the stack's folder.

### PKCS#12: a file that stays on the host

For an application that insists on a `.pfx`. The file is binary, which an environment variable cannot carry, so it can only come as a `file:` secret. Wharf writes it in the stack's `secrets/` folder on the host, mode 0600, and keeps it for as long as the stack exists, as a bind mount needs its source whenever the container restarts. It comes with its password:

```yaml
services:
  api:
    image: example/api
    secrets:
      - api_pfx
    environment:
      CERT_PATH: /run/secrets/api_pfx
      CERT_PASSWORD: ${API_PFX_PASSWORD:?}

secrets:
  api_pfx:
    file: ./secrets/API_PFX
```

Wharf writes a `secrets/<KEY>` file only for the keys your compose file uses as `file:`, as described on the [Secrets](/guide/secrets#using-a-secret-in-your-compose-file) page, and the name after `./secrets/` has to be the name on the left of the line in `secrets.refs.yaml`. For `pfx`, that file holds the PKCS#12 file itself. Read as a variable (`${API_PFX}`) or through an `environment:` secret, the same key is its base64 text, which is all a variable can hold and not a file an application can open: use `file:` for `pfx`. A PEM field can use `file:` too, if you prefer a file on the host.

**Needs agent 0.12.0 or later** for `pfx`. An older agent would write the base64 text instead of the file; so the controller refuses the deploy and says so, rather than let the application fail on a file it cannot read. Update the agent first (see [Hosts](/guide/hosts#agent-version)). The PEM fields work with any agent that supports [secret references](/guide/secret-references).

## Redeploy when a certificate is renewed

A certificate renewed in Infisical changes nothing on its own: the stack keeps running the file it was deployed with until it is deployed again. A policy makes Wharf notice the renewal, the way it notices a new image digest (see [Image update policies](/guide/image-policies)).

On the stack's page, every certificate its `secrets.refs.yaml` reads gets a row under **Certificates**: one per application and common name, however many fields of it are used (`pfx`, `key`, …), and whatever the case the name is written in. A row appears after the first **successful** deployment that read the certificate — Wharf never guesses ahead of a deploy, so a stack that already read certificates before this existed needs one deploy to get its rows — and goes when a successful deployment no longer reads it. A stack that reads no certificate has no such panel.

| Policy | Behavior |
|---|---|
| **Pinned** | Never checked, so no traffic to Infisical. The default. |
| **Auto** | Redeployed automatically once a check finds a newer certificate. |
| **Propose** | Flags **New certificate available** on the page and sends a [notification](/guide/notifications), once per certificate. **Apply** then deploys the stack. |

**Newer** means another certificate of that name in that application, which expires later than the one the stack runs. **Applied** is the certificate the last successful deployment used, with its expiry date and the start of its Infisical id. It is the one that deployment itself picked, noted while it resolved its references and kept only once the deployment succeeded: a deployment that fails changes nothing, and a certificate issued while a deployment was running is not counted as applied. **Available** is the newest one the last check found. If the reference in `secrets.refs.yaml` changes, what was known about the old one is forgotten.

A single global check runs every hour — not per stack, not configurable — over every row that is not pinned, so changing a policy from **Pinned** takes effect at the next one. It asks Infisical what it asks at a deploy to choose a certificate (the active certificates of that name in the application) and nothing else: **it never reads a certificate, a PKCS#12 export or a private key**, so watching for a renewal reads none. Two things keep it from reading more than a deploy would:

- It uses each stack's **own connection**, with the credentials and the allowed paths the stack has when it deploys. A stack whose [allowed paths or path rules](/guide/path-rules) do not cover `<application id>/<common name>` is not checked for it — the row says why — and is never given an answer that another stack's check found.
- The question is asked **once** for all the stacks that read the same certificate through the same connection, not once per stack. Two stacks on different connections (or the same one with different credentials) ask separately.

A check that fails (permission denied, Infisical unreachable) is written on the row with its time, and the last good answer stays. An automatic redeploy is recorded in the [audit log](/guide/audit-log) as `stack.cert_update_auto`, with the certificate's name and its old and new Infisical ids — never a value — and listed on the stack's page with the trigger `cert-update`. One redeploy covers every certificate of the stack that moved, and none is queued while a deployment of the stack is already waiting.

### Declare the policy in the compose file

Instead of choosing on the stack's page, a service can say it in its labels, so the policy is reviewed in Git like the rest:

```yaml
services:
  traefik:
    image: traefik:v3
    labels:
      wharf.cert.policy: auto
```

| Label | Values |
|---|---|
| `wharf.cert.policy` | `pinned`, `auto` or `propose` |

The certificates a stack reads come from its `secrets.refs.yaml`, not from one service, so the label belongs to the **stack**: it sets the policy of **every** certificate the stack reads, whichever service carries it (put it on the one that uses them). There is no per-certificate label: a stack that needs two policies is two stacks.

- **It is read after every successful deployment**, once the rows of the certificates that deployment read exist. A stack's very first deployment therefore already gets its rows with the policy of the label, with no step in between.
- **A policy the compose file declares is the source of truth.** The selector of every row is shown locked (*set by the compose file*), and a change made from the page is refused. Remove the label and the setting is the page's again, with the value it last had.
- **Declaring `pinned` is a policy like the others**: it stops the hourly check and forgets what the last one found, as choosing it on the page does.
- **A value Wharf cannot use never fails a deployment** that has already succeeded. A value that is not a policy, a label that is not known (`wharf.cert.polcy`), or two services that declare different policies (Wharf does not guess which one the stack means) change nothing, leave the setting unlocked, and are shown under the selector.
- An image's update policy has its own labels: see [Image update policies](/guide/image-policies#declare-them-in-the-compose-file).

**Expiry.** If the certificate a row runs ends within 14 days and the check finds nothing newer — what a renewal that did not happen looks like from here — Wharf sends a notification, once, and the row shows **Expires soon**. A pinned row is not looked up, so it cannot be told apart from a renewed one and is never reported; neither is a row whose check failed. What has been announced is kept in memory: after a controller restart, a condition that still holds is announced once more.

## Errors you may see

They appear in the deployment output and name the key that failed; see [Secret references](/guide/secret-references#when-a-deploy-fails). A failed check of a certificate row shows the same messages on its row.

| Message | Meaning |
|---|---|
| `path must be <application id>/<common name>, …` | The reference has no application id, the id is not a UUID, or something follows the common name. A reference to a project (`<project>/<environment>`) belongs to the [Infisical](/guide/infisical) provider |
| `unknown field "…": use one of …` | After `#/`, write one of the fields above |
| `login refused: …` | The client ID or secret is wrong or expired, or the identity's trusted IPs do not include the controller |
| `permission denied by Infisical for … (You are not allowed to read on certificates)` | The identity lacks the Product Member role of Certificate Manager, is not in the application, or its role is too low. See [Prepare Infisical](#_1-prepare-infisical) |
| `no active certificate named "…" in application …` | No active certificate has exactly that common name in that application: check the application id, the name, and that the certificate is not expired |
| `the certificate "…" has no private key in Infisical` | It was imported without its key. Import it again with the PFX |
| `the certificate "…" has no chain in Infisical` | `#/chain` is asked for a certificate Infisical holds no intermediate for. Use `#/cert`, or import it again with its intermediates |
| `Infisical does not know certificate …` | The certificate was deleted between the search and the read |
| `… hold a file (a PKCS#12 certificate), which needs agent 0.12.0 or later` | Update the agent, then deploy again |
| `Infisical answered 4xx/5xx: …` | Infisical's own message |
| `cannot reach Infisical at …` / `timed out talking to Infisical …` | Network, URL or TLS (a private CA goes in the connection). Check the controller's DNS and firewall |

## Good to know

- **Three requests per certificate at most** in a deploy: the search, then the PKCS#12 export or the bundle. Several fields of the same certificate in one deploy share them. The hourly check of a [policy](#redeploy-when-a-certificate-is-renewed) is the search alone.
- **A renewed certificate takes a deploy.** Every deploy recreates the stack's containers, so each one reads the new file, with no other action. Nothing redeploys by itself when Infisical renews a certificate unless a [policy](#redeploy-when-a-certificate-is-renewed) is set to **Auto**: a [polling stack](/guide/stacks#triggers) only deploys when its branch moves. Without a policy, click **Deploy now** (or trigger a deploy) after a renewal.
- **The private key passes through the controller** and over the encrypted channel to the agent. With an `environment:` secret it only ends up in the container; with `file:` it is also written in `secrets/<KEY>` with mode 0600 on the host, like any other secret. It is never written to the audit log: only the keys' names are.
- **Credentials** are write-only, held in the controller's isolated key store, and part of an encrypted [backup](/guide/backup-restore).
- **Redirects are not followed**, so a token cannot be forwarded to another host by the server's answer.
