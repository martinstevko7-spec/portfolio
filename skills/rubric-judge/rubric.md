# Rubric (example)

Replace this with your own criteria. Keep each one scored 0 to 1, with a short note on
what a 1 and a 0 look like, so two people would score the same record the same way.

## Criteria

- **fit**: 1 = clearly the kind of business we serve. 0 = a store, a media page, an
  aggregator, or a personal account with nothing for sale.
- **evidence**: 1 = clear proof they already sell the thing we help with: a named offer,
  a booking or application link, prices, client results. 0 = no offer anywhere.
- **language**: 1 = works mainly in a language we support. Country doesn't matter.

## Verdicts (applied in code)

- **qualified**: every criterion at or above its threshold.
- **review**: close to a threshold, or missing data that a later check can fill.
- **rejected**: any hard criterion at 0.

## Known traps

Write down every wrong call you find here, with the fix. For example:
- A page that reposts other people's offers is not itself selling anything: fit 0.
- Something that only *talks about* the topic isn't selling it: evidence 0.
