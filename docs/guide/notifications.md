# Notifications

Admin-only, under **Settings → Notifications**. One webhook, fired on the handful of events worth knowing about without staring at the UI.

| Event | When it fires |
|---|---|
| Deployment failed | Immediately |
| A [volume backup](/guide/volume-backups) or restore failed, or could not restart a container it stopped | Immediately |
| An [update is held back](/guide/image-policies#hold-back-an-update-that-is-worse) because the new image is worse than the running one | When it is found, once per image digest |
| An update goes ahead **without** the vulnerability check (scanning off, the new image's scan failed, or nothing to compare with) | When it is applied, once per image digest |
| A container [runs out of memory](/guide/events#alerts), keeps crashing (3 times in 10 minutes), becomes unhealthy and recovers, or is restarted by [auto-heal](/guide/events#auto-heal) | When the host's agent reports it, each category with its own switch (below) |
| An enrolled agent goes dark | Checked every few minutes |
| An agent falls behind on updates | Checked every few minutes |
| The controller itself falls behind | Checked every few minutes |
| A [certificate policy](/guide/infisical-certificates#redeploy-when-a-certificate-is-renewed) set to **Propose** finds a renewed certificate | Checked every hour, once per certificate |
| The certificate a stack runs ends within 14 days and no newer one exists | Checked every hour, once |

The container alerts come from the [events](/guide/events) each agent sends, so they need agent 0.13.0 or later and cover containers Wharf did not start too. A second panel, **Container alerts**, switches each of the four categories (out of memory, crash loop, unhealthy, auto-heal) on or off; all are on by default. A single crash that Docker recovers from is in the journal only.

Notifications are sent by the controller, so they cannot tell you that the controller itself is down: for that, watch its [health check](/guide/monitoring) from outside.

The periodic checks are debounced: each notifies once when the condition starts, and resets once it clears, rather than repeating on every check for as long as it stays true. A routine controller restart — which briefly disconnects every agent while they reconnect — doesn't fire a false "agent disconnected" wave, since the check only runs a few minutes apart, not the instant the tunnel drops.

## Setting it up

Pick a **Kind** and paste a **Webhook URL**:

| Kind | Where the URL comes from |
|---|---|
| Slack | An [incoming webhook](https://api.slack.com/messaging/webhooks) for the channel you want |
| Discord | A channel's webhook URL, from that channel's settings |
| ntfy | A topic URL, e.g. `https://ntfy.sh/your-topic-name` |
| Generic | Any endpoint that accepts a POST with `{"text": "..."}` as JSON |

**Send test** fires a real notification through the exact same code path a real event would, so a successful test means it'll actually work when something happens. Replacing a target only needs a new URL if you're changing it — leaving the URL field blank keeps the one already stored, same as a registry credential's password field.

The URL itself is treated as a credential: stored in the same isolated store as every stack's secrets, never shown again once saved, and never written to the [audit log](/guide/audit-log) — only the kind is.
