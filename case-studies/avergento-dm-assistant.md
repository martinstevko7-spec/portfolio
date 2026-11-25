# Avergento: an AI assistant for Instagram DMs

Built with Claude Code and the Claude API · Jul 2026 – present · code is private

## The problem

Online coaches get leads in their Instagram DMs and answer them by hand, often hours later. A slow reply loses the lead. A canned auto-reply sounds like a bot and loses them too.

## What I built

A server that answers each DM in the coach's own voice and moves the conversation toward a call. The coach's ManyChat account forwards every incoming DM to my server through a webhook. The server runs its checks, asks Claude for an answer and sends the reply back within ManyChat's 10-second limit.

**Stack:** Next.js, TypeScript, Postgres, Claude API (structured outputs, prompt caching), ManyChat webhooks, Slack alerts, CI with 62 test files.

## How it keeps the model in check

- **A fixed answer form.** Claude never answers in free text. It fills a JSON schema: `reply`, `stage`, `objection`, `handoff_requested`, `disqualify_reason`. The server acts on each field.
- **Code holds the important switches.** The booking link stays blocked until the lead has answered the coach's qualifying questions. Code decides that, the prompt doesn't. A lead who asks for a person, gets frustrated, or raises a health topic is paused and the coach gets a Slack alert.
- **"I booked it" is a claim.** The model may move a lead to "call proposed" at most. Only a real calendar event marks a booking and fires the booked alert.
- **One reply per burst.** A lead who sends "hey", "quick question", "how much is it" in three messages gets one answer. Each request waits 3 seconds, and only the newest one replies.
- **Non-fits stay visible.** The bot doesn't turn anyone away. Leads who don't fit are kept and flagged to the coach.
- **Same engine everywhere.** Live DMs and the demo page run the same code, so a change to a bot's training shows up in both at once.

## The pilot

I set up bots for 4 coaches. One ran as a 4-week pilot on a client's Instagram account (22 Sep – 19 Oct 2026) and handled 139 conversations.

The pilot produced no confirmed bookings. I wrote a postmortem of what went wrong and fixed the problems in the next version. No bot runs on a client's account at the moment.

## What I learned

- Writing down the rules (when to send a link, when to hand off) mattered more than prompt wording.
- A pilot that doesn't hit its goal is still worth a written postmortem. It told me what to fix next.
