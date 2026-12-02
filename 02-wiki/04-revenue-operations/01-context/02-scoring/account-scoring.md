---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-26
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.smartness.com/en/case-studies · 05-projects/complete-your-brain/history.md -->

**How well an accommodation business fits Smartness, from 0 to 100, read from its website, its Booking.com and Airbnb listings, its booking engine and the job boards.** [HYPOTHESIS] The weights are our reading of the ICP and the 26 customer stories on 2026-11-26, and are re-derived after the first 30 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, Austria or Germany, **10** | The other European markets the company sells in, Switzerland, the UK and Ireland, Spain, Belgium, **5** | Outside Europe and North America, **0** |
| 2 | Property type | An independent leisure hotel, B&B, residence, holiday apartments or a property manager, **5** | A business hotel, a hostel or a campsite, **3** | Part of a chain or a brand, **0** |
| 3 | Size | 10 to 60 rooms, or 30 to 150 managed units, **25** | 5 to 9 rooms or 61 to 120, or 10 to 29 managed units, **13** | Under 5 rooms, or a resort above 120 rooms with its own revenue team, **0** |
| 4 | Their customers | Leisure guests booking through Booking.com and Airbnb, with a listing on both, **10** | A mix of leisure and business guests, **5** | Groups and contracted rates only, **0** |
| 5 | A change of management | A new generation, director or owner in the last two years, **10** | The same owner for years, present in the business, **5** | No owner or manager on site, **0** |
| 6 | The flat rate | The same nightly rate on Booking.com for a weekday and a weekend of the coming season, and a booking engine from a PMS Smartness connects to, **20** | A booking engine from a PMS Smartness connects to, with rates that move, **10** | No booking engine and no online listing, **0** |
| 7 | Momentum | A renovation, an extension or an opening in the last six months, **10** | In the last twelve, **5** | None, **0** |
| 8 | Hiring at the front desk | Several reception, reservations or revenue roles open, **10** | One role, **5** | None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The property's address on its website or its Booking.com listing |
| Property type | The website and the Booking.com category; a chain's logo or booking engine on the site |
| Size | The number of rooms or units on the website or Booking.com; for a property manager, the listings on its Airbnb host profile |
| Their customers | The Booking.com and Airbnb listings and their reviews; meeting rooms and group rates on the website |
| A change of management | The "about us" page, local press, the LinkedIn profile of the manager, the hotel's posts on a handover |
| The flat rate | Two searches on Booking.com for the same room, a weekday and a weekend of the coming season; the booking engine's domain on the website's "book now" button |
| Momentum | The website's news, local press, "newly renovated" on Booking.com |
| Hiring at the front desk | Job boards: Indeed, Hotelcareer, Jobintourism, the hotel's own page |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
