---
sidebar_position: 4.5
---

# OSC Remote Control

QLab can move TroupeIT's current cue without a script running in the booth. QLab 5 sends OSC over TCP to `osc.troupeit.com`. Live View and every other open copy of the show follow that cue.

Use this when the booth Mac can open an outbound connection to port 9000. If you are on QLab 4, or the booth cannot reach that address, use the [QLab Bridge](./qlab-bridge) instead.

## Create a token

Stage managers and producers create the token. Tech crew and performers do not see this menu.

1. Open the show
2. Click **Setup**
3. Click **Remote Control / OSC**
4. Click **Create token** (or **Create a new token** if one already exists)
5. Copy the token before you close the window. It starts with `osc_` and is not shown again

Creating a new token revokes the one that was active. Cues that still contain the old token stop updating the show. **Revoke** turns remote control off without issuing a replacement.

:::warning OSC is not encrypted
The token travels in the clear with every message. Treat it like a password for this show: share it only with the people running QLab, and revoke it if it leaks.
:::

## Point QLab at TroupeIT

In QLab 5, open **Workspace Settings → Network** and edit **Network Patch 1** (the import script writes cues for patch 1):

| Setting | Value |
|---------|--------|
| Type | OSC message |
| Network | TCP |
| Destination | `osc.troupeit.com` |
| Port | `9000` |

Each network cue sends one message. The show item id is the second argument:

```
/troupeit/cue "<token>" "<show_item_id>"
/troupeit/cue/clear "<token>" "<show_item_id>"
```

`/troupeit/cue` makes that item the current cue. `/troupeit/cue/clear` clears it. Both arguments are OSC strings, in quotes.

The [QLab import script](./qlab-integration) can write the cue message for you. When it asks where to send network cues, choose **osc.troupeit.com, port 9000** and paste the token.

## What people see

Firing the network cue updates the current cue for everyone watching that show, including [Live View](./live-view). QLab closes idle TCP connections after a few seconds, so every message includes the token. You do not keep a local program running.

## If updates stop

- The network patch must be TCP to `osc.troupeit.com`, port `9000`. `127.0.0.1` is the local bridge, not this path
- The token in the cue must be the current one. A replaced or revoked token is ignored
- The show item id must still exist on that show. Re-download and import if the schedule was rebuilt
- The booth must be able to open outbound TCP port 9000
