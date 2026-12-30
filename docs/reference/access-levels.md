---
sidebar_position: 2
---

# Access Level Reference

Complete reference for what each role can do in TroupeIT.

## Company Access Levels

| Level | Role | Can Do |
|-------|------|--------|
| 8 | Producer | Everything: create and cancel events, edit shows, mark a show ready, manage members, billing, edit any act in company |
| 4 | Stage Manager | Manage shows: edit cue lists, advance cues in live view, issue an OSC remote-control token, manage submissions |
| 2 | Tech Crew | View show details, participate in live view, add notes |
| 0 | Performer | Create own acts, submit to events, view schedules and the submission list, write personal Live View notes |

## Detailed Permissions by Role

### All Members

- View company information
- See event and show schedules
- Use live view during shows
- Participate in chat

### Performers (Level 0+)

- Create and edit their own acts
- Submit acts to events accepting submissions
- View the event's submitted-acts list (read-only)
- Write personal notes on cues in Live View (visible only to them)

### Tech Crew (Level 2+)

- View technical details in cue sheets
- Access backstage information
- Add company-visible notes on cues in Live View

### Stage Managers (Level 4+)

- Edit show schedules
- Add/remove acts from shows
- Control live view cue position
- Manage submissions
- Add show notes
- Open **Setup → Remote Control / OSC** and create or revoke that show's token

### Producers (Level 8)

- Create and delete events
- Cancel an event, and put a cancelled event back on
- Create and delete shows
- Mark a show ready, and clear it. This emails other producers. Stage managers cannot do this
- Invite and remove members
- Change member access levels
- Edit any act submitted to their events
- Manage company settings

### Owners

- All Producer capabilities
- Manage subscription and billing
- Delete the company
- Transfer ownership

## Special Considerations

- Only one member can be the Owner at a time
- Ownership can be transferred to another Producer
- Removing a member doesn't delete their acts (they retain ownership)
