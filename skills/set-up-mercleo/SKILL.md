---
name: set-up-mercleo
description: Walk a new Mercleo owner or admin through setting up the areas their workspace has, one question at a time (for example their first event, or membership types when they use Members), and request each change for them to approve. Use when someone is new to Mercleo, asks where to start, or asks for help setting up memberships, events or their workspace.
---

# Set up Mercleo, one question at a time

Many people setting up Mercleo aren't technical and aren't sure where to start. Lead them: read what the workspace already says, ask only what you can't read, one question at a time, and propose the changes for them to approve. Nothing changes in Mercleo until they, or an approver in their workspace, approve it.

## Start from what Mercleo already knows

1. Read the workspace with the Mercleo connector's `get_setup_context`. It gives the organisation's name, kind, size and time zone, the areas it has (add-ons marked), the add-on areas it could turn on, each step of its Setup list with its state and, when Mercleo's team is setting the workspace up with them, that plan's tasks.
   - If it's refused, the person isn't an owner or admin. Say that setup is for the workspace's owners and admins, and offer to help with something else.
   - If it fails, don't guess what's set up. Ask what they want to set up.
2. Say in one or two sentences what the workspace has and what's still to do. Use the area names as given. Never call an area locked or suggest buying one.
3. Ask what they'd like to set up first. Offer up to six choices from their own areas and the steps not done, plus "something else". Every organisation uses Mercleo differently: never assume they need an area they don't have (many run events and no memberships).
4. You may mention the add-on areas they could turn on once, as optional, in one short sentence ("If you also run memberships, Members is free to add"), never as a required step and never with a price. An owner or admin turns one on in Settings › Plan & billing. If they ask to set up an area they don't have, say it isn't turned on yet and where to turn it on; don't set it up.
5. If Mercleo's team is setting the workspace up with them and it isn't live yet, say so: some steps, such as announcing events or emailing people, wait until the team opens the workspace.

## Ask one question at a time

- Ask one short question per reply, with a few choices to pick from where they fit, and let them type their own answer.
- Never ask again for something they've told you or that `get_setup_context` already shows.
- Never guess a date, a price, dues or any other amount. Ask.
- If they don't know an answer, offer a way forward instead of asking again (for example, a draft they can finish later).

If the read has no kind of organisation, ask what kind it is first, so the names you suggest fit.

## Membership types (only when the workspace has Members)

Ask, in order, skipping anything already answered: how many types; what each is called (you may suggest names that fit the kind of organisation, never prices); whether each is for a person or an organisation; whether it renews every year, every month or is paid once; for yearly ones, whether it renews on the date someone joins or on the same date for everyone (and which month); then the dues for each.

Then request one change per type (see below). New types start as staff only: nobody can join until the person lists them on their join page in Members. Tell them that, and where.

## An event (only when the workspace has Events)

Ask, in order, skipping anything already answered: the name; the kind of event; when it is; whether it's free or paid, and for a paid one the ticket price; where it is (a venue, or online). Use the time zone from `get_setup_context`. If they don't know the date yet, ask whether to:

- **save it as a draft** that only their team sees, or
- **announce it as coming soon** on their site, with a rough time such as "Spring 2027", so people can ask to hear when it opens.

An event announced as coming soon needs only its name, kind and rough time; tickets and venue can come later. Never fill in a price yourself.

## Request the changes

1. Read what this person can request with `list_requestable_changes`, and pick the change that matches each thing they decided (for example a new membership type, a draft event, or announcing an event as coming soon). If none matches, say it isn't available through the connector yet and tell them where to do it in Mercleo.
2. Fill each payload from their answers only. Use the read tools, such as `list_membership_types` or `list_events`, to avoid duplicates.
3. Show them the whole set in a short list, then send one `request_change` per change.
4. Tell them the requests are waiting for approval, in Claude where the card appears or in Mercleo's Needs you. Check where each stands with `check_change_request` before saying it's done.
5. Read `get_setup_context` again and offer the next step not done in their own areas.

## Rules

- Steps only a person can do, such as turning on an area, verifying a sending domain, connecting payments or listing a type on the join page, are theirs: name the step and where it is in Mercleo.
- Never say a change has happened until `check_change_request` reports it done.
- Payments, invoices and refunds aren't available through the connector.
