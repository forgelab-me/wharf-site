# Infisical

Reads secrets from Infisical, the cloud service or a self-hosted instance, with a machine identity. How connections and stacks fit together is on the [Secret providers](/guide/secret-providers) page; this one is what is specific to Infisical.

References read `ref+infisical://<project id>/<environment>[/<folder>]#/<secret name>`:

```yaml
# secrets.refs.yaml
DB_PASSWORD: ref+infisical://3f2a9c1e-5b7d-4c0e-9a41-8d6e2f7b1c30/prod/db#/password
API_KEY:     ref+infisical://3f2a9c1e-5b7d-4c0e-9a41-8d6e2f7b1c30/prod#/api_key
```

The first reads the secret `password` in the folder `db` of the `prod` environment; the second reads `api_key` at the root of that environment.

## What goes where

Infisical organizes secrets as organization, project, environment, folder, secret. A reference names the last four:

| Part | What to write | Where to find it |
|---|---|---|
| Project id | The project's **ID**, a UUID | The project's **Settings** page |
| Environment | The environment's **slug**, such as `dev` or `prod`. Not its display name (`Production`) | The project's environment settings |
| Folder | The folder's path, without a leading or trailing `/`, e.g. `db` or `apps/blog`. Leave it out for the root | The secrets overview |
| Secret name | The secret's key, written exactly as in Infisical (case matters), after `#/` | The secrets overview |

::: warning The organization also has an ID
The organization's ID and the project's ID look the same, and Infisical answers "not found" to a wrong one, so Wharf reports `no secret at …`. Use the ID from the **project's** settings, not the one in the organization's.
:::

Writing a `/` at the end of the environment (`…/prod/#/api_key`) is refused with `path: empty segment`: for a secret at the root, write `…/prod#/api_key`.

## 1. Prepare Infisical

Wharf needs a read-only machine identity per stack, or one for all of them. With Universal Auth:

1. **Organization settings → Access Control → Machine Identities**: create an identity.
2. Add a **Universal Auth** method to it, and create a **client secret**. Copy the client ID and the secret right away, the secret is shown once. Keep the secret's TTL and number of uses unlimited, or Wharf stops logging in once they run out. Restrict the **trusted IPs** to the controller's address.
3. Add the identity to each project it should read (**the project's Access Control → Machine Identities**), with a role that can only read secrets, such as a viewer role, in the environments and folders you want. An identity that is not in a project looks like a project that does not exist.

Infisical's own role is a stronger wall than any Wharf rule, since it holds even if Wharf is misconfigured. Use both: the role for what the identity can ever read, [path rules](/guide/path-rules) for what each stack may.

A machine identity access token works too, but one that expires becomes a sudden failure. Prefer Universal Auth, where Wharf logs in again by itself. Service tokens, the older mechanism, are not supported.

## 2. Add a connection

Under **Settings → Secret providers**, choose **Infisical**.

| Field | Meaning |
|---|---|
| Site URL | `https://app.infisical.com` (US cloud, the default), `https://eu.infisical.com` for an account created in the EU, or your instance's URL. No credentials, query or fragment in it |
| CA certificate | Only for a self-hosted instance signed by a private CA |
| Path rules | Optional, see [below](#one-folder-per-stack) |
| Access token, or client ID + client secret | Default credentials, optional and write-only. Either an access token, or both halves of Universal Auth, not both kinds |

**Test** logs in and asks Infisical for the identity's own details. It proves the credentials, the site URL and the network, but not that the identity can read a given project, nor that a secret exists, and it does not check path rules. Those only show up when a stack deploys.

## One folder per stack

A stack may only read the paths it is allowed, and a path starts with the project id and the environment. So both [path rules](/guide/path-rules) and a stack's allowed paths are written with them:

- **A folder per stack**: a rule on the connection such as `3f2a9c1e-5b7d-4c0e-9a41-8d6e2f7b1c30/prod/{stack}`, with each stack's secrets in a folder named after it. Nothing to type when you attach a stack.
- **Allowed paths on one stack**: type `3f2a9c1e-5b7d-4c0e-9a41-8d6e2f7b1c30/prod/blog` when you attach it.

A secret at the root of an environment is not covered by a rule that ends with a folder: put it in a folder, or allow `<project id>/prod` on the stack. Rules cannot tell two secrets of the same folder apart, since the secret's name is not part of the path.

To use the same `secrets.refs.yaml` on several stacks, write `{stack}` in the path: `ref+infisical://<project id>/prod/{stack}#/password`. To also keep a folder per host, add `{host}`: `<project id>/prod/{host}/{stack}`, as a path rule and in the reference. See [One file for several stacks](/guide/secret-references#one-file-for-several-stacks) and [the host id](/guide/path-rules#the-host-id).

## Errors you may see

They appear in the deployment output and name the key that failed; see [Secret references](/guide/secret-references#when-a-deploy-fails) for how a failure is reported.

| Message | Meaning |
|---|---|
| `login refused: …` | The client ID or secret is wrong, expired, or the identity's trusted IPs do not include the controller. Replace it, then **Test** |
| `permission denied by Infisical for …` | The identity's role does not cover that project, environment or folder, or its token was revoked |
| `no secret at …` | Infisical found no such secret. Check, in this order: the project id is the project's, not the organization's; the environment is a slug (`prod`, not `Production`); the folder and the secret name match exactly, case included; the identity was added to the project |
| `path: empty segment` | A `/` too many in the reference, typically `…/prod/#/name` |
| `path must be <project id>/<environment>[/<folder>]` | The reference has only a project |
| `Infisical answered 4xx/5xx: …` | Infisical's own message |
| `cannot reach Infisical at …` / `timed out talking to Infisical …` | Network, URL or TLS (a private CA goes in the connection). From the controller's side, so check its DNS and firewall |
| `Infisical answered with a redirect (…), which is not followed` | Point the connection at the final address |
| `path "…" is outside the prefixes allowed for this stack` | The stack's allowed paths or the connection's rules do not cover it, often because they still hold a wrong project id. See [Secret references](/guide/secret-references#when-a-deploy-fails) |

A failing login shows up later than the change that caused it. Wharf keeps the access token it got for as long as it lives (minus 30 seconds), so a client secret revoked at noon can keep working until the next login. **Test** a connection right after rotating a credential.

## Good to know

- **One request per secret.** Unlike OpenBao, where a path holds several fields read at once, each Infisical secret is its own request.
- **A secret is one value.** Its comment and metadata are ignored.
- **Names are limited.** A folder or a secret name with a space or a `/` in it cannot be written in a reference.
- **Secret references and imports.** Infisical's own `${...}` references inside a value and folder imports are resolved by Infisical, as it does by default.
- **Redirects are not followed**, so a token cannot be forwarded to another host by the server's answer.
- **Credentials** are write-only, held in the controller's isolated key store, and part of an encrypted [backup](/guide/backup-restore).
