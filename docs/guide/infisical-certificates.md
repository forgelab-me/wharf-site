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

**Wharf only reads.** It never issues, renews, revokes or deletes a certificate: that stays in Infisical. A certificate that Infisical renews is picked up by the next deploy.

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

A PKCS#12 file, with its password:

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

PEM for a server that reads files, such as Traefik's file provider (a dynamic configuration that points at `/run/secrets/tls_cert` and `/run/secrets/tls_key`):

```yaml
services:
  traefik:
    image: traefik:v3
    secrets:
      - tls_cert
      - tls_key

secrets:
  tls_cert:
    file: ./secrets/TLS_CERT
  tls_key:
    file: ./secrets/TLS_KEY
```

Wharf writes a `secrets/<KEY>` file only for the keys your compose file uses as `file:`, as described on the [Secrets](/guide/secrets#using-a-secret-in-your-compose-file) page. For `pfx`, that file holds the PKCS#12 file itself. If you read the same key as a variable (`${API_PFX}`), you get its base64 text, which is all a variable can hold.

**Needs agent 0.12.0 or later** for `pfx`. An older agent would write the base64 text instead of the file; so the controller refuses the deploy and says so, rather than let the application fail on a file it cannot read. Update the agent first (see [Hosts](/guide/hosts#agent-version)). The PEM fields work with any agent that supports [secret references](/guide/secret-references).

## Errors you may see

They appear in the deployment output and name the key that failed; see [Secret references](/guide/secret-references#when-a-deploy-fails).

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

- **Three requests per certificate at most**: the search, then the PKCS#12 export or the bundle. Several fields of the same certificate in one deploy share them.
- **A renewed certificate takes a deploy.** Every deploy recreates the stack's containers, so each one reads the new file, with no other action. But nothing redeploys by itself when Infisical renews a certificate: a [polling stack](/guide/stacks#triggers) only deploys when its branch moves. Click **Deploy now** (or trigger a deploy) after a renewal.
- **The private key passes through the controller** and over the encrypted channel to the agent, and is written in `secrets/<KEY>` with mode 0600 on the host, like any other secret. It is never written to the audit log: only the keys' names are.
- **Credentials** are write-only, held in the controller's isolated key store, and part of an encrypted [backup](/guide/backup-restore).
- **Redirects are not followed**, so a token cannot be forwarded to another host by the server's answer.
