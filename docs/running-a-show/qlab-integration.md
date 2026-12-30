---
sidebar_position: 4
---

# QLab Integration

TroupeIT can build a [QLab](https://qlab.app/) workspace from a show download. The import script creates a group for each cue, with the media (or a memo) and an optional network cue that tells TroupeIT which item is current.

:::note macOS only
QLab runs on macOS. The import script is an AppleScript.
:::

## Before you import

1. On the show, open **Files → Download** and download the ZIP. Tech crew and above can download. **Files** stays disabled until the show has an act
2. Unzip it. You need `metadata.tsv` and the media files in the same folder
3. If you want QLab to drive Live View, create a remote-control token first. See [OSC Remote Control](./osc-remote-control). QLab 4, and booths that cannot reach `osc.troupeit.com`, use the [QLab Bridge](./qlab-bridge) instead
4. Open QLab and create or open a workspace

## Run the import

Download the script from the show's download page, or from:

- Compiled: https://app.troupeit.com/applescripts/import_to_qlab.scpt
- Source: https://app.troupeit.com/applescripts/import_to_qlab.applescript

Double-click the compiled script, or run it from Script Editor. QLab must already be running with a workspace open.

The script asks you to:

1. Select `metadata.tsv` from the unzipped download
2. Choose whether to **Generate Network Cues for TroupeIT**. These use Network Patch 1
3. If you said yes, choose a destination:
   - **Local bridge** — UDP to `qlab_bridge.py` on the booth Mac. See [QLab Bridge](./qlab-bridge)
   - **osc.troupeit.com, port 9000** — TCP straight to TroupeIT. Paste the token from **Setup → Remote Control / OSC**. It must start with `osc_`
4. Choose whether to generate SMPTE timecode cues for each act

When it finishes, set Network Patch 1 to match the destination you picked. For direct remote control that is `osc.troupeit.com`, TCP, port `9000`. The script reminds you of this in the summary.

## What gets created

Each row becomes a group:

- A network cue, if you asked for one. Direct remote control names it **TroupeIT OSC** and sends `/troupeit/cue` with your token and the show item id. The local bridge names it **TroupeIT Bridge** and sends the show item id only
- An optional timecode start/stop pair
- An audio or video cue, or a memo for notes, breaks, and acts with no media

Titles, notes, and cue colors come from the show. Video files are detected by extension (`.mkv`, `.mp4`, `.mov`, `.m4v`, `.avi`, `.webm`).

For the ZIP layout and `metadata.tsv` columns, see [File Formats](../reference/file-formats).

## Workflow

```
TroupeIT show → Files → Download → Unzip → Run AppleScript → QLab workspace
```

Add a remote-control token before the script if those network cues should update Live View on their own.
