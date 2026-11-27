# Martin Števko · AI workflows built with Claude Code

I build small tools with Claude Code that take a repeated job off my plate, and then I check that they're right. Nothing in my tools counts as true just because the model said so.

Nitra, Slovakia · remote, CET · [LinkedIn](https://www.linkedin.com/in/martin-%C5%A1tevko-13182944b/) · [70-second video of the tools](https://drive.google.com/file/d/1ah3qk8itwnP6ljHpl0zJNxvYpygMV4vN/view?usp=drivesdk)

## The work

| Project | What it does | Proof |
|---|---|---|
| [Avergento](case-studies/avergento-dm-assistant.md) | AI assistant that answers Instagram DMs for online coaches | 4-week client pilot, 139 conversations, postmortem, 62 test files |
| [Avergento Prospector](case-studies/prospector.md) | Finds leads and has Claude judge each one against a written rubric | 830 leads qualified, each with a one-line reason |
| [Byty Nitra](case-studies/byty-nitra.md) | Collects rental ads from 5 Slovak portals every morning and merges duplicates | 326 ads became 136 flats, all 136 groups checked by hand, 290+ tests |
| AI video channel @GoWildAgainReal | AI-generated Shorts (Sora, Premiere Pro), Jan – Mar 2026 | 27M views and 59.3K subscribers from 10 Shorts |

All three apps were built with Claude Code. My own coding is Python basics from school (functions, lists, strings, files); the rest is me directing Claude Code, reading what it wrote, and testing it.

## How I check AI output

The same few rules show up in every project:

- **Code decides, not the prompt.** When a decision matters (send a booking link, hand a chat to a human, count a booking), the model fills in a fixed JSON form and plain code makes the call.
- **A claim is not a fact.** A lead saying "I booked it" doesn't count as a booking. Only the calendar confirming it does.
- **Every verdict carries a reason.** The Prospector never just says "qualified". It says why in one line, so I can spot a bad call in seconds.
- **Precision first, then check by hand.** Byty Nitra would rather show a duplicate than hide a real flat. I still read all 136 merged groups before I trusted the matching.
- **A human presses send.** My outreach skill types drafts and stops. I read each one and send it myself.

## Skills I run every day

Cleaned, general versions of Claude Code skills I use daily. The originals hold business details, so these keep the structure and the rules and drop the rest.

- [`draft-never-send`](skills/draft-never-send/SKILL.md): prepares outreach drafts for a list of leads, skips anyone who was already contacted, and never sends.
- [`rubric-judge`](skills/rubric-judge/SKILL.md): has Claude score a batch of records against a written rubric and return strict JSON with a reason for each verdict.
- [`project-rules`](skills/project-rules/CLAUDE.example.md): an example of the rules file I keep in a project, so Claude follows the same procedures in every session.

## Certificates

- **Claude Code in Action**, Anthropic Claude Academy, Nov 2026 · [verify](https://academy.claude.com/verify/f5fb715e266906938ffa40f9acfecc5c)
- **Claude Code 101**, Anthropic Claude Academy, Nov 2026 · [verify](https://academy.claude.com/verify/4a4f2447a547364d01a158b654785c40)
- **Claude 101**, Anthropic Claude Academy, Nov 2026 · [verify](https://academy.claude.com/verify/c72008f88a7258598a2800376f3966f4)

<a href="https://academy.claude.com/verify/f5fb715e266906938ffa40f9acfecc5c"><img src="images/claude-code-in-action.png" alt="Claude Code in Action badge" width="260"></a> <a href="https://academy.claude.com/verify/4a4f2447a547364d01a158b654785c40"><img src="images/claude-code-101.png" alt="Claude Code 101 badge" width="260"></a> <a href="https://academy.claude.com/verify/c72008f88a7258598a2800376f3966f4"><img src="images/claude-101.png" alt="Claude 101 badge" width="260"></a>

## About me

First-year Digital Economics student at Constantine the Philosopher University in Nitra. Maturita 2026 (Computer Science in Python, Physics). Slovak native, English B2.

The app repositories are private because they hold client and business data. I'm happy to show the code and the running apps on a call.
