# Config file templates

Some applications read their secrets from a config file (a JSON with a connection string, an `.ini`, a `.conf`) and not from an environment variable or a `/run/secrets` file. For a Git stack you can keep that file in the repository **with placeholders** and let the agent fill them in at deploy time. The repository holds no secret; the file that reaches the container does.

It is optional and for Git stacks only: a local stack has no files besides its compose file.

## Writing a template

Name the file after the one your compose file uses, and add `.wharf.tmpl`:

```
config/app.json.wharf.tmpl   →   config/app.json
```

```json
{
  "Database": {
    "Host": "database",
    "Password": "${DB_PASSWORD|json}"
  },
  "ApiKey": "${API_KEY|json}"
}
```

The compose file only knows the result. It never mentions the template:

```yaml
configs:
  app_config:
    file: config/app.json     # rendered from config/app.json.wharf.tmpl

services:
  app:
    image: ghcr.io/example/app:1.4.0
    configs:
      - source: app_config
        target: /config/app.json
```

The variables are the stack's own, the ones `${KEY}` reads in the compose file, whichever way they arrive: [`secrets.enc.yaml`](/guide/secrets), or [`secrets.refs.yaml`](/guide/secret-references) with OpenBao, Vault or Bitwarden. A secret does not have to be used anywhere else to be used here.

## The syntax

| Write | You get |
|---|---|
| `${NAME}` | The value of the variable, as it is |
| `${NAME\|json}` | The value escaped to sit **between the quotes of a JSON string** (`"` and `\` escaped, newlines as `\n`) |
| `$${` | A literal `${` |
| `$` on its own | A literal `$` |

Use `|json` for any value inside a JSON string: a password holding a `"` or a `\` would otherwise break the file, and the application would fail to start with a parse error far from the cause. A value the application reads as it is (an `.ini`, a `.conf`) takes the plain `${NAME}`.

A value is data, never syntax: a secret that happens to contain `${OTHER}` reaches the file as those characters, not as a second substitution.

## The rules are strict on purpose

- **An unset variable is an error**, not an empty string. A typo in a name must not become a blank password.
- **A malformed placeholder is an error**: `${ NAME }`, `${na-me}`, an unknown filter, a `${` that is never closed. Write `$${` where you mean a literal `${`.
- **All or nothing.** Every template is checked before any file is written. If one fails, nothing is deployed, no rendered file is left behind, and the error lists every problem of every template with its file and line (never a value):

  ```
  render .wharf.tmpl files: 2 problem(s), nothing was deployed:
    config/app.json.wharf.tmpl:4: ${API_KEY} is not set: this stack has no secret with that name
    config/app.json.wharf.tmpl:9: malformed placeholder ${ DB_HOST }: expected ${NAME} or ${NAME|json} (write $${ for a literal ${)
  ```
- **A rendered file never replaces a file of the repository.** If both `app.json` and `app.json.wharf.tmpl` are committed, the deploy fails: keep only one.
- **Symlinks are refused**, and so is a template over 1 MiB.
- **Only `.wharf.tmpl` counts.** A plain `.tmpl` (a Go template, say) is never touched, so a repository that also holds an application's source is safe.

## What ends up on the host

The rendered file holds your secrets in plain text, and it has to stay for as long as the container may restart, like a `file:` secret under `secrets/`. It sits in the stack's directory next to its template, and the next deploy wipes it with the re-clone.

It keeps **the permissions of its template**, which after a clone is `0644`: the same as the file had before it held a secret, and readable by a container that does not run as root. The directory it is in, `/opt/wharf-agent/stacks`, is where to limit who can read the host's disk. Do not commit the rendered file; a `.gitignore` entry for it is a good idea if you also run the compose file by hand.

## Good to know

- **Changing a secret takes a deploy.** Every deploy recreates the stack's containers, so each one reads the new file.
- **The compose file is separate.** `${...}` in the compose file is still Compose's own, filled from the stack's variables as before; a template is only read by the agent, and Compose never interpolates a file referenced by `file:`.
- **The deployment output** lists the files rendered (`note: rendered config/app.json from .wharf.tmpl files`), never their content.
- **Needs agent 0.11.0 or later.** An older agent does not know the suffix: it would deploy without the rendered file and Compose would fail on the missing `file:`. Update the agent first (see [Hosts](/guide/hosts#agent-version)).
