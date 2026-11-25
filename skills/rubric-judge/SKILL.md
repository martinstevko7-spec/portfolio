---
name: rubric-judge
description: Score a batch of records (leads, applications, listings, tickets) against a written rubric and return strict JSON with a score per criterion, a verdict and a one-line reason. Use when the user asks to "judge", "score", "qualify" or "sort" a batch of records against their criteria.
argument-hint: "[batch-size=25]"
---

# /rubric-judge

A general version of the judging step in my lead-research tool. The rubric lives in a
file next to this one (`rubric.md`). Change the rubric, not this skill, when the
judgments are wrong.

## Loop
1. Read `rubric.md` once per session.
2. Get the next batch from the tool (`./tool batch next`). Each line is one record as
   compact JSON.
3. Score every record in the batch. Return a JSON array with **exactly** those records,
   in the same order, nothing extra.
4. Pipe it into `./tool batch apply`. The tool parses the JSON and computes each verdict.
   Records missing from your array stay pending and come back in a later batch.
5. Repeat until it says nothing is waiting.

Don't explain scores in chat. The `why` field is the explanation.

## Output shape

```json
{"id": "rec-123", "scores": {"fit": 0.9, "evidence": 0.8, "language": 1},
 "verdict": "qualified", "why": "runs a paid 1:1 program, booking link on own site"}
```

- Scores run from 0 to 1. The thresholds that turn scores into a verdict live in code,
  not in the prompt, so they can be tested and changed in one place.
- `why` is one line and points to evidence in the record.

## Rules
- **Judge only from the text given.** Never guess from a name or handle alone.
- **"Insufficient text" is a valid answer.** Empty or vague records get low scores and
  the reason `insufficient text`.
- **Never invent facts.** Numbers and quotes are copied from the record or left out.
- **Unsure goes to review.** Don't push a borderline record into qualified to fill a
  quota.
- **Don't re-judge records that already have a verdict.** The tool dedupes.
