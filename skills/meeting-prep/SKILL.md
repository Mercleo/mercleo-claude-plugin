---
name: meeting-prep
description: Prepare a short brief on a contact or organisation in Mercleo before a call or meeting, with their details, recent activity and open deals. Use when someone asks to prep for a meeting, catch up on a contact, or see where things stand with an organisation in Mercleo.
---

# Meeting prep from Mercleo

Build a one-screen brief the person can read in a minute before they talk to someone.

## Steps

1. Find the person or organisation with the Mercleo connector's `search_contacts` tool. Search by name, email or organisation.
   - If several contacts match, list them with their organisation and ask which one is meant. Don't guess.
   - If nothing matches, say so and suggest another spelling or the organisation's name.
2. Open the contact with `get_contact` to read their details, recent activity and deals.
3. If the person asked about an organisation, use `list_deals` to see the deals with that organisation.

## The brief

Keep it short, with these parts in this order:

- **Who**: name, title and organisation, and how to reach them, as Mercleo has them
- **Recent activity**: the last few touches, newest first, with dates
- **Open deals**: each deal's name, stage and value, and anything that looks stalled
- **To raise**: two or three things worth bringing up, drawn only from what Mercleo shows

Say plainly when Mercleo has no activity or no deals. Use only what the tools return: don't fill gaps from general knowledge about the person or company.
