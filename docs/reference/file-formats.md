---
sidebar_position: 5
---

# File Formats

This page documents the file formats used when downloading show assets from TroupeIT.

## Download ZIP File

When you download a show from the Download page, you receive a ZIP file containing all assets and metadata for your show.

### ZIP File Contents

The downloaded ZIP file includes:
- **metadata.tsv** — tab-separated cue list
- **Audio files** — music attached to acts
- **Video and image files** — other media attached to those acts

## File Naming Convention

Media files in the download are the sanitized original filename with a two-digit prefix and an underscore:

```
01_original_filename.mp3
```

The prefix is the order of that file in the export. The [QLab import](../running-a-show/qlab-integration) looks for that name next to `metadata.tsv`.

## metadata.tsv Format

`metadata.tsv` is a tab-separated cue list. There is no header row. Each row is one cue, in this column order:

| Column | Description |
|--------|-------------|
| sequence | Show item order |
| show_item_id | Id sent by QLab network cues and [OSC remote control](../running-a-show/osc-remote-control) |
| type | `Audio`, `Video`, or `Memo` |
| color | Cue color from TroupeIT, such as `red_bg` or `blue_bg` |
| title | Cue title |
| notes | Sound cue or note text. Line breaks are flattened to spaces |
| filename | Media filename in this download. Empty for memos and acts with no file |

The [QLab import](../running-a-show/qlab-integration) reads this file and refuses any other name.
