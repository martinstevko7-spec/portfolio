# Avergento Prospector: lead research and scoring

Built with Claude Code · Python, SQLite · Oct 2026 – present · code is private

## The problem

Finding leads by hand meant searching for each business, opening its page and website, deciding whether it fit, and writing a first message. That took most of my day.

## What I built

A local tool that finds candidate businesses every night, reads their public sales pages, and has Claude judge each one against a written rubric.

1. **Find.** Public web search results and the businesses' own sales pages. No paid scrapers, no API keys, no logins. robots.txt is checked in code, and sites that disallow crawling are never opened.
2. **Filter.** Plain code drops anything outside the basic limits and anyone already in the database.
3. **Judge.** Claude scores each lead against `rubric.md` and returns strict JSON: a score per criterion, a verdict (qualified, review or rejected) and a one-line reason.
4. **Check.** Leads only reach the dashboard after their live page has been checked, because search summaries go stale.
5. **Use.** A local dashboard, a CSV export for Sheets, and a reply-rate-by-opener view, so I can see which first messages work.

It syncs between my Windows PC and a MacBook, backs up the database before every bulk write, and has a pytest suite and a `doctor` command that checks the setup.

## Results

- 830 leads qualified so far, each with a written reason.
- An early test of the search-based approach (Aug 2026, 15 queries): about 8 new unique leads per query, and follower counts in 79% of results. Only 1 of 118 overlapped with the 360 profiles an earlier paid-scraper run had found, so it reached new people. The paid route would have cost $80+ for the same volume. This one costs nothing.
- The same test showed that rephrasing a query overlapped 50% with the original, while different queries overlapped about 6%. So the tool tracks which search terms it has already used and goes after new ones.

## How the AI output is checked

- **Reasons, not just labels.** Every verdict says why, so a wrong call is easy to spot and fix in the rubric.
- **"Insufficient text" is an answer.** When a page says too little, the rubric tells Claude to score low and say so, never to guess.
- **No invented numbers.** Follower counts and bio text are copied from the source or left empty.
- **Review is a real bucket.** Unsure cases go to review and get a second check. They never get pushed into qualified.

The judging step is the [`rubric-judge`](../skills/rubric-judge/SKILL.md) skill in this repo, in a general form.
