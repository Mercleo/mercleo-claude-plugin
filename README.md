# Mercleo for Claude

Mercleo is the platform associations and member organisations use to run their contacts, sales, marketing and events. This plugin connects Claude to your Mercleo workspace and adds a few skills for everyday Mercleo work.

## What it includes

- **The Mercleo connector** at `https://api.mercleo.com/mcp`. You sign in with your Mercleo account, and Claude then works in your workspace as you: it sees only what you can see there.
- **Skills** that put the connector to work:
  - `meeting-prep`: a short brief on a contact or organisation before a call, with their recent activity and open deals
  - `event-check`: registrations and remaining room for upcoming events
  - `email-results`: how your recent emails performed, in plain words
  - `draft-member-email`: write an email with you and save it in Mercleo as a draft
  - `request-a-change`: ask Mercleo to make a change, such as creating an audience, that you approve before it happens
  - `meeting-follow-up`: turn a meeting's action items into Work tasks, approved once for the whole list
  - `set-up-mercleo`: for owners and admins new to Mercleo, a guided setup of the areas their workspace has, one question at a time (a first event, membership types), with each change approved first

## What you can do

- Find contacts and open one contact's details, recent activity and deals
- List deals in your sales pipeline and your saved audiences
- Check upcoming events, their registrations and whether they still have room
- See how your recent emails performed
- Save an email Claude writes for you as a draft. It is never sent from Claude
- Search Mercleo's help for how-to answers
- See what your workspace still has to set up (owners and admins), and set it up with Claude one question at a time
- Turn a meeting's action items into Work tasks, with owners and due dates, approved once for the whole list
- Ask for a change, such as creating an audience. Nothing changes until you or an approver in your workspace approves it, in Claude or in Mercleo's Needs you

Payments, invoices and refunds are never available through the connector.

## Before you start

You need a Mercleo workspace on a plan with API access, with AI and AI apps switched on in Settings › AI. Owners and admins can switch connected AI apps off for the workspace, and anyone can disconnect from Settings › AI › Connected apps.

Setup steps: https://mercleo.com/docs/inglis/connect-claude

## Data this plugin sends

The plugin runs no code on your computer. Its only network destination is Mercleo's own server, `api.mercleo.com`:

- When you sign in, Mercleo's sign-in page at `auth.mercleo.com` handles your account and Claude receives a token for your workspace.
- When Claude uses a Mercleo tool, it sends that tool's inputs (for example a search term, an email draft or a change request) to `api.mercleo.com`, and Mercleo returns the records you have access to.
- The skills are instructions for Claude. They send nothing on their own.

Mercleo handles that data under its privacy policy: https://mercleo.com/legal/privacy

## Support

https://mercleo.com/contact
