---
name: scheduling-paired-device-calendar
description: Schedule events on paired-device calendars such as iCloud Calendar, checking the device route before saying a write is impossible.
---

# Scheduling: Paired Device Calendars

## Check the paired device before saying a write is impossible

- Check the paired device description with `device.describe` before you tell the user that writing to a calendar on that device is impossible.

- Treat a missing connector as a missing route, not as proof that no route exists. A paired phone can offer a calendar write even when no Apple Calendar connector is listed.

- Treat a capability you have only read in a device description as untested until a write succeeds and you read the event back.

- State what you checked, what is still untested, and what you will verify when the device is back online.

## Keep a private schedule on the calendar the user named

- Ask which calendar is the destination before you write a private schedule, and use that calendar even when a connected Google Calendar would be easier.

- Confirm the calendar name, the event title, and the start and end time together before you write anything.

- Do not extend a time that was stated for one day to every day. Ask about any day whose time differs from the rest.

- When the paired device is offline, say so, keep the prepared file as a fallback, and check for duplicates when the device comes back online before you write.

## Available connectors

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for the user's Google calendars when the user names Google as the destination.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
