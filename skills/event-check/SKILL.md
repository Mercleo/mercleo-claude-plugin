---
name: event-check
description: Check upcoming Mercleo events, how many people have registered and whether there is still room. Use when someone asks about registrations, attendance, capacity or how an event is filling up.
---

# Event check from Mercleo

## Steps

1. List upcoming events with the Mercleo connector's `list_events` tool. If the person named an event, find it in that list. If more than one could be meant, ask which.
2. For each event in question, read its registrations with `get_event_registrations` and its room left with `get_event_availability`.

## The answer

For each event give:

- Its name and date
- Registrations so far, and capacity when the event has one
- Whether it still has room, and how many places are left
- Ticket types that are sold out or close to it, when the tools show them

For several events, use a small table. Point out an event that is nearly full or that has few registrations close to its date, without guessing at reasons Mercleo doesn't show.

The connector reads events and registrations only. To change an event, use the `request-a-change` skill.
