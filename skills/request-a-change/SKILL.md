---
name: request-a-change
description: Ask Mercleo to make a change, such as creating an audience, that the person or an approver in their workspace approves before it happens. Use when someone asks Claude to create, update or change something in Mercleo.
---

# Request a change in Mercleo

Changes through the Mercleo connector are requests. Nothing changes in Mercleo until the person, or an approver in their workspace, approves the request: on the approval card in Claude where it appears, or in Mercleo's Needs you.

## Steps

1. Read the changes this person can request with `list_requestable_changes`. Each one has a key and the payload it takes.
2. Pick the change that matches what the person asked for. If none matches, say that it isn't available through the connector yet and suggest doing it in Mercleo.
3. Fill in the payload from what the person said. Use the read tools, such as `search_contacts` or `list_audiences`, to find ids and names. Ask about anything you would otherwise have to guess.
4. Tell the person in one or two lines what the request will do, then send it with `request_change`.
5. Tell them the request is waiting for approval, and where to approve it.
6. When they come back to it, check where it stands with `check_change_request` before saying whether it ran.

## Rules

- One request per change. Don't bundle unrelated changes.
- Never say a change has happened until `check_change_request` reports it done.
- Payments, invoices and refunds aren't available through the connector.
