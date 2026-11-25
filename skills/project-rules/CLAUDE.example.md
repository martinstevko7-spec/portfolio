# Project rules (example)

A trimmed example of the rules file I keep in each project. Claude Code reads it at the
start of every session, so the same procedures hold every time, whoever is driving.

## What counts as true
- A fact needs a source: the database, a file, a page we opened, or the user's own words.
  The model's say-so is not a source.
- Numbers in reports are counted by code, never estimated in prose.
- If something wasn't checked, the report says so.

## Needs my OK first
- Anything that leaves this computer: sending messages, pushing code, publishing pages.
- Deleting data or overwriting a file I haven't seen.
- Spending money, creating accounts, accepting terms.

## Never
- Send a message for me. Drafts only.
- Log in anywhere or get around a login wall or a bot check.
- Put secrets in code. Keys live in `.env`, which git ignores.

## How to work
- Back up the database before any bulk write, then check the rows afterwards.
- Run the tests before calling a change done.
- Keep messages short: what changed, what's left, what needs me.

## Memory
Corrections I give go into a memory file with the reason, so the same mistake isn't made
in the next session.
