# Byty Nitra: daily rental-ad collection

Built with Claude Code · TypeScript, Next.js, Postgres · Oct 2026 – present · code is private

## The problem

Rental flats in Nitra are spread over five Slovak portals. The same flat often shows up several times, posted by an agency on three portals or twice on one. Checking all of them every morning took a long time, and half of what I read was repeats.

## What I built

- **Collectors** for 5 portals (Nehnuteľnosti.sk, Bazoš, Topreality, Bazar.sk, Zoznam realít) that save every ad to a Neon Postgres database each morning. They respect robots.txt.
- **Scheduling:** GitHub Actions runs them daily. One portal blocks GitHub's servers, so that collector runs as a Windows scheduled task on my PC instead.
- **Duplicate matching** that shows each flat once.
- **A dashboard** on Vercel (password-protected) with filters and favourites, plus a daily email digest of new flats.
- **290+ automated tests** (vitest).

## The matching, and why it's strict

The rule I gave Claude Code was: hiding a real flat is worse than showing a duplicate. So two ads are linked only when:

- the hard facts don't conflict (for example, rents in one group stay within 10% of each other), and
- there's real evidence they're the same flat: copied description text, the same photos, or a near-identical title on the same street.

Similar price and size alone never link two ads. A group grows only if every ad in it fits with every other ad, so one ad without a street can't join two different streets together.

The text-similarity thresholds came from the live data, not a guess: unrelated pairs scored below 0.3, real copies between 0.4 and 1.0.

## Result

326 ads turned into 136 flats. I read all 136 merged groups by hand before I trusted the matching.

The grouping also keeps history: an ad that was deleted and posted again, or a flat that moves to another portal later, stays one flat in the market history.
