# Events and auto-heal

**Events** (in the sidebar, under Docker Resources) is the journal of what Docker does to the containers of your fleet: one that ran out of memory, one that crashed, one whose health check started failing. It also shows what happened **outside Wharf** — a container someone started by hand, one that belongs to no stack — because the agent reads the host's own event stream, not Wharf's actions. (What Wharf itself does at your request is in the [audit log](/guide/audit-log).)

It exists because standalone Docker keeps none of this. Under Swarm a failed task is replaced and the cluster remembers it; on a single host an out-of-memory kill is visible only in `docker events`, which forgets everything, and a container whose health check fails stays `unhealthy` for ever, because a restart policy only reacts to a container that *exits*.

::: info Needs agent 0.13.0
A host whose agent is older shows no events. The page lists the hosts concerned; update their agent and the journal fills in from then on.
:::

## What is recorded

| Event | What happened |
|---|---|
| **Out of memory** | The kernel killed the container for lack of memory. |
| **Crashed** | It died with a non-zero exit code and nobody asked it to stop. |
| **Unhealthy** / **Healthy again** | Its `HEALTHCHECK` started failing, or passes again. |
| **Healed (restarted)**, **Heal failed**, **Heal gave up** | What [auto-heal](#auto-heal) did. |
| **Exited** | It finished with exit code 0 without being asked (a one-shot job). |
| **Stopped** | It died right after a kill: `docker stop`, `compose down`, a redeploy. |
| **Started** | It started. |

Wharf tells a crash from a requested stop without asking Docker: `docker stop` and `docker kill` send a kill signal just before the container dies, a crash or an out-of-memory kill does not. An out-of-memory kill is recorded once, not also as a crash.

Filter by host, by kind, or by stack (click a stack id in the list). Events are kept **30 days**, and at most 5 000 per host — a container that dies and restarts every second cannot fill the database. Only containers are recorded: image, volume and network events are not.

While a host's tunnel is down its agent keeps the events in memory and sends them when it reconnects. An agent that is itself restarted loses what it had not yet sent.

## Auto-heal

A container opts in with a label in the compose file:

```yaml
services:
  api:
    image: ghcr.io/acme/api:1
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/health"]
      interval: 30s
      retries: 3
    labels:
      wharf.heal: restart
      wharf.heal.max: "5"      # optional, 3 by default
```

When Docker marks it `unhealthy`, the agent restarts it. It first checks that the container still exists and is still unhealthy (a redeploy or a manual restart in the meantime must not be doubled).

- **`wharf.heal: restart`** turns it on. Absent, or any other value, means never.
- **`wharf.heal.max: N`** is the most restarts in 30 minutes (1 to 100, default 3). Past that the agent **gives up** and says so, once, rather than restart for ever a container that will not recover. Restarts older than 30 minutes stop counting, so a container that fails again later is healed again.
- The container needs a `HEALTHCHECK` (its image's or the compose `healthcheck:`). Without one Docker never calls it unhealthy, so there is nothing to heal.

The agent decides on the host, from the container's own labels. So it works while the tunnel is down or the controller is stopped — when you need it most — and there is no setting to synchronise. The price is that there is no switch in the interface: the policy lives in the compose file, in Git, where it is reviewed like the rest. A label change takes effect when the container is recreated (the next deploy).

A heal restarts the container only. It never recreates it and never redeploys the stack.

## Alerts

With a [notification target](/guide/notifications) configured, Wharf sends a message for the events that need a person. Each category has its own switch under **Settings → Notifications → Container alerts**, all on by default:

| Alert | When |
|---|---|
| Out of memory | A container is killed for lack of memory — at most one message per container every 10 minutes. |
| Crash loop | A container crashed **3 times in 10 minutes** — one message, and again only after 30 quiet minutes. A single crash that Docker recovers from stays in the journal. |
| Unhealthy | A container becomes unhealthy, and when it is healthy again. |
| Auto-heal | A container was restarted, the restart failed, or Wharf gave up. |

Stops, starts and clean exits never notify. An event older than an hour (an agent catching up after a long outage) is recorded but not announced.
