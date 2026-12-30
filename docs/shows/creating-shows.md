---
sidebar_position: 1
---

# Creating Shows

Each event can have multiple shows (for different days, stages, or venues).

## Create a Show

1. From the event page, click **New Show**
2. Enter show details:
   - **Title**: Show name
   - **Venue**: Location name
   - **Room**: Specific room or stage (optional)
   - **Door Time**: When doors open
   - **Show Time**: When the show starts
3. Click **Create Show**

## When to Create Multiple Shows

Create separate shows for:

- Different days of a multi-day event
- Different stages at the same venue
- Different rooms at a conference
- Matinee and evening performances

Each show has its own cue sheet, schedule, and live view.

## Editing a show

Stage managers and producers can change a show after it exists:

- Click the pencil beside the show title to rename it in place, then save
- Click the **Call time**, **Doors**, or **Show** time tile to open the show editor
- On the show, open **Setup → Change details**

Tech crew and performers can read those times. The tiles open the editor only for stage managers and producers. The strip also shows **Duration** and **Projected End**.

## Show toolbar

The show page keeps actions on one toolbar:

| Button | Who | What it does |
|--------|-----|----------------|
| **Add act** | Stage manager and above | Search company acts and add one |
| **Add note / break** | Stage manager and above | Add an intermission, header, or other non-act cue |
| **Live view** | Tech crew and above, once the show has cues | Open [Live View](../running-a-show/live-view) |
| **Files** | Everyone sees it; it stays disabled until the show has an act | Download, print, and export. See [Downloading show assets](../running-a-show/downloading-assets) and [Exporting and printing](../running-a-show/exporting-printing) |
| **Setup** | Stage manager and above | Remote control, show details, and show ready |

**Setup** contains:

- **Remote Control / OSC** — token for QLab. See [OSC Remote Control](../running-a-show/osc-remote-control)
- **Change details** — title, venue, room, and times
- **Mark show as ready** / **Unmark show as ready** — producers only

## Marking a show ready

Producers mark a show ready when the schedule is set and the crew can use it. Stage managers can edit the show and cannot flip this flag.

1. Put at least one act on the show. With no acts, the menu item is disabled and the tooltip says **Add an act before marking this show ready**
2. Open **Setup → Mark show as ready**, or open the show editor and click **Mark show ready**
3. Confirm

TroupeIT emails producers on the company who still have email notifications on. The subject is **Show ready:** plus the show title. The activity feed says someone **marked the show ready**.

On the dashboard, the event card shows a green **SHOW READY** badge when every show on that card is ready, and a **PARTIAL READY** badge when only some are. Cancelled events do not show either badge.

To take it back, use **Setup → Unmark show as ready** or **Clear show ready** in the editor. Producers are emailed that show ready was cleared, and the activity feed says someone **cleared show ready**.
