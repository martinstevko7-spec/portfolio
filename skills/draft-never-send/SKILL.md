---
name: draft-never-send
description: Prepare today's outreach drafts for review. Takes the next qualified leads from the local lead database, opens a draft for each one with the first message typed in, skips anyone who was already contacted, and never sends anything. After the user says which drafts they sent, marks those leads as contacted. Use when the user asks to "prep the outreach", "get today's drafts ready" or "open the next N leads".
argument-hint: "[n=20] [segment]"
---

# /draft-never-send

A general version of a skill I run every day. The real one works with my own lead
database and message channel. This one keeps the structure and the rules.

Arguments: `$ARGUMENTS`.
- `n`: how many ready drafts the user wants. Default 20.
- `segment`: only leads from this segment.

The job is done when the user has **n drafts open, each in a thread that has never had a
message**. Skipped leads don't count toward n: replace each one with the next spare and
keep going. Stop early only for a login page, a warning from the platform, or no leads left.

## Hard rules
- **Never send.** No Enter key, no clicking Send, no timers, no "send the rest". You type
  the draft into the box. The user reads it and sends it.
- **Any earlier message means the lead was already contacted**, however old it is. That
  thread is never one of the n.
- **Marking waits for the user's word**, never for what a screen looks like.
- Never log in, follow, like or browse feeds. A login page stops the run.
- Report handles or names, not message texts and not raw database rows.

## 1. Pick the leads
Ask the lead database for the next `n + 10` qualified leads that were never contacted,
best first. The extra 10 are spares, because some will turn out private, gone or already
contacted.

Read each draft before you use it. A draft that ends in `...` or stops mid-sentence was
cut off: skip that lead, list it under **odd**, and say the draft needs rewriting.

## 2. Open the drafts
Keep four lists: **ready**, **skipped**, **already**, **odd**.

For each lead, in groups of 5:
1. Open the lead's thread in a new tab.
2. Run a check script that reads the whole thread and returns one result.
3. Only if the thread is empty and the message box is empty, insert the draft and confirm
   the box now holds exactly that text.

| Result | Do |
|---|---|
| `OK` | Add to **ready**. Keep the tab. |
| `EARLIER_MESSAGES` | Mark the lead as already contacted, close the tab, add to **already**, take a spare. |
| `PRIVATE` / `GONE` | Mark it as can't-contact with the reason, close the tab, add to **skipped**, take a spare. |
| `NO_BOX` / `MISMATCH` | Earlier messages can't be ruled out. Try once more, then close the tab, mark nothing, add to **odd**, take a spare. |
| `LOGIN` | Stop and tell the user. Never log in. |

## 3. Check again before reporting
Re-read every tab in **ready** with a read-only script: no typing, no clicks. Anything
other than `OK` is handled as above and replaced with a new lead.

## 4. Report, then wait

```
Ready, in tab order (n):
1. lead-a
2. lead-b
...
Already contacted, marked and closed (k): lead-c lead-d
Skipped (k): lead-e private · lead-f gone
Odd, not marked: lead-g (why)
Check them and send. Tell me when you're done, and name any you didn't send.
```

Then stop. Do nothing in the tabs while waiting.

## 5. Mark them as contacted
When the user says they're done, mark every lead in **ready** as contacted, minus any
they say they skipped. Back up the database first, then check each row was written.
If a check fails, stop and name the backup file.

Reply in 3 lines: how many were marked, today's count, and anything not marked and why.
