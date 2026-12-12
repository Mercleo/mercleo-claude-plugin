---
name: meeting-follow-up
description: Turn a meeting's action items into Mercleo Work tasks that the person approves first. Use after a meeting, or when someone shares meeting notes or a transcript and asks to create tasks, action items or follow-ups in Mercleo.
---

# Meeting follow-up into Mercleo Work

Turn what was agreed in a meeting into Work tasks, with one approval for the whole list. Nothing is created until the person, or an approver in their workspace, approves it.

## Find the meeting

Use what the person points to, in this order:

1. The meeting you are in, or one they name, if this conversation has its notes, action items or transcript (for example a Claude meeting page).
2. A meeting from a connected notetaker (such as Granola, Fireflies, Fathom or Read AI), when they name it.
3. Notes or a transcript they paste or attach.

If you can't tell which meeting they mean, ask. Don't pick one for them.

## List the action items

- Take only things someone agreed to do: an owner (or "we"), an action, and a date when one was said.
- Write each as a short task title that starts with a verb ("Send the venue shortlist to Dana"). Add one or two sentences of context only when the title alone would be unclear later.
- Leave out discussion, ideas nobody took on, and anything about a person's pay, performance, health or time off. Those don't go into Work.
- Keep dates as said. Turn "Friday" or "next week" into a date only when the meeting's date makes it clear, and say which date you chose.

## Match owners and projects

1. Find each owner with the Mercleo connector's `list_members`, searching by the name said. Use a member's id only when exactly one member matches. Otherwise leave the task unassigned and put the name as said in `saidOwner`.
2. Find the project with `list_projects`. If the person named one, use it. If the tasks clearly belong to different projects, split them. If you can't tell, ask once with the likely projects.
3. Check for tasks that already exist with `search_work` on the main words of each title. Leave out a task that is clearly already there, and say which ones you left out.

## Request the tasks

1. Show the person the list in a short table: task, owner, due date, project. Ask them to correct anything before you send it.
2. Read `list_requestable_changes` and use the **Create tasks** change (`items.createTasks`). Send every task in one request with `request_change`. There is no limit on how many. Set `source` to the meeting's title and date.
3. Tell them the request is waiting for approval, and where to approve it: on the card in Claude where it appears, or in Mercleo's Needs you.
4. When they come back to it, check with `check_change_request` before saying the tasks exist.

## Rules

- One request for the whole meeting, never one per task.
- Never guess an owner. An unmatched name stays unassigned with the name as said.
- Never say the tasks were created until `check_change_request` reports the change done.
- If Create tasks isn't in `list_requestable_changes`, say that adding Work tasks isn't switched on for this workspace yet, and give them the list to add in Mercleo themselves.
