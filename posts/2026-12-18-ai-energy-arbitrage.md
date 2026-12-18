---
title: "Looking for 500 MW at Retired Power Plants"
date: 2026-12-18
meta: "AI Infrastructure"
url: https://lispmeister.github.io/deeprecursion/posts/2026-12-18-ai-energy-arbitrage.html
---

# Looking for 500 MW at Retired Power Plants

According to the first version of our map, there was “nothing left on site” at the Sutton power plant in Wilmington, North Carolina. We’d missed five operating generators.

All five were in the spreadsheet we’d used to draw the map.

We were looking for sites in the US where we could draw a total of 500 MW to run AI data centers. Would it be quicker to bring the computers to an existing switchyard than to bring a new transmission line to the computers?

That’s the bet behind [AI Energy Arbitrage Opportunities](https://lispmeister.github.io/AI-energy-arbitrage-opportunities/). We started with retired power plants. We also went looking for factories that had stopped reporting emissions to the EPA and wind and solar farms that had generated unusually little electricity for their size. Of the **980 records** our [Python scripts](https://github.com/lispmeister/AI-energy-arbitrage-opportunities) turned up on December 12, 977 had coordinates.

[![US energy site map with dense clusters in the Midwest, along the East Coast and around the Gulf of Mexico. Open the project page.](../assets/images/ai-energy-arbitrage-overview.png)](https://lispmeister.github.io/AI-energy-arbitrage-opportunities/)

*Red circles mark coal plants and gold circles mark gas and oil plants. Larger circles mean more retired generating capacity. An open circle means we don’t have that figure.*

## What we asked the spreadsheet

The US Energy Information Administration publishes a [monthly inventory of generators](https://www.eia.gov/electricity/data/eia860m/). Open the [October 2026 workbook](https://www.eia.gov/electricity/data/eia860m/xls/october_generator2026.xlsx) and look for plant 2713 on the *Retired* sheet. You’ll find six machines at L. V. Sutton Steam. Three burned coal and three burned oil. Their nameplates add up to **762.9 MW**.

Now look for 2713 on the *Operating* and *Planned* sheets.

Nothing.

Our Python script did exactly that lookup. We had [419 plant IDs](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/6cc8c2ab51a6091cb7510fc458e43a2e1fc146bb/site/data/meta.json) with retired generators and no operating or planned units under the same ID. Somewhere between the Python and [line 90 of the JavaScript](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/6cc8c2ab51a6091cb7510fc458e43a2e1fc146bb/site/assets/app.js#L90), “under the same ID” became “on site.”

Try the lookup again. This time match on latitude and longitude.

*The [Sutton timeline](2026-12-18-ai-energy-arbitrage.html#sutton) switches between the two lookups. Plant ID 2713 returns six retired generators. The same coordinates also return five operating generators under ID 58697.*

Rows 16,532 through 16,536 on the *Operating* sheet belong to L. V. Sutton Combined Cycle, plant **58697**. All five generators have exactly the coordinates of the old steam plant. Three came online in November 2013, the month the coal units retired. The other two came online in July 2017, the month the last two oil turbines retired.

That’s **851 MW** of operating nameplate capacity in the October inventory. [Duke Energy’s account of the demolition](https://news.duke-energy.com/releases/sutton-plant-implosion-showcases-duke-energy-transition-to-cleaner-energy-in-the-carolinas) tells us what happened on the ground. The gas plant had been running for more than two years by the time Duke took down the coal plant’s smokestacks.

We [widened the search to 100 meters](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/scripts/grid.py#L247-L299). Of the 419 IDs, 416 had usable coordinates. [Nineteen](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/CODE-REVIEW-001.md#nearby-operating-and-planned-plants) had another ID with operating or planned equipment that close. We keep both IDs. A hundred meters is close enough to make me look up the other plant. I wouldn’t draw a property line with it.

## How to lose 14,603.7 MW

At Lake Catherine in Arkansas we managed to lose a generator without changing plant IDs.

Units 1 and 2 were 40 MW apiece. Unit 3 was 119.5 MW. All three retired in December 2013. Unit 4 was still running when the EIA took its October snapshot. At **552.5 MW**, it was bigger than the other three put together. Its scheduled retirement date was December 2027.

We’d built a watchlist of plants with at least 100 MW scheduled to retire between 2026 and 2030. Lake Catherine was missing.

The [first version of the code](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/6cc8c2ab51a6091cb7510fc458e43a2e1fc146bb/scripts/10_build_sites.py#L80-L98) gave each plant one status. Once 50 MW had retired, a plant with a running generator got `retired_partial`. The [watchlist query](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/6cc8c2ab51a6091cb7510fc458e43a2e1fc146bb/scripts/20_summarize.py#L15-L19) wanted `retiring_planned`.

Had the first three units kept running, Unit 4 would have made the list.

We [changed the query](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/scripts/10_build_sites.py#L376-L378) to add up the nameplate ratings of the units scheduled to retire in that window and apply the cutoff to that sum. Try raising the cutoff to our original target of 500 MW.

*The [interactive watchlist](2026-12-18-ai-energy-arbitrage.html#watchlist) replays both queries on the December 12 data. Expand the list to inspect the plants the first query dropped.*

| Minimum scheduled | Original list | Corrected list | Scheduled MW missed |
|---:|---:|---:|---:|
| 100 MW | 40 | 63 | 14,603.7 |
| 250 MW | 28 | 46 | 13,728.8 |
| 500 MW | 21 | 34 | 11,768.5 |
| 1,000 MW | 15 | 20 | 6,334.3 |

At 100 MW we got **23 plants** back. The input file hadn’t changed by a byte. We’d even had the right number in the [original Lake Catherine row](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/6cc8c2ab51a6091cb7510fc458e43a2e1fc146bb/data/processed/sites.csv#L23) all along.

The [regression test](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/tests/test_records.py#L37-L45) now insists that 2013 and 2027 both survive the trip through the pipeline, and that the field for the year the plant closed stays blank.

## Across the Wabash and back

What if we split the computing across several smaller sites? We wrote a [greedy search](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/scripts/20_summarize.py#L167-L237) to try it. Pick a retired plant between 50 and 300 MW. Look within 150 km of it for others in that size range, stay in the same grid region and add the largest qualifying plants first until the sum reaches 500. Skip any plant where our 100-meter check turned up a neighbor.

The [first result](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/data/processed/summary/bundles_multisite_500mw.csv) starts at Frank E. Ratts in Indiana with 233.2 MW, crosses the Wabash into Illinois for 153 MW at Hutsonville and comes back to Indiana for 141.9 MW at Broadway. That gives us **528.1 MW**.

Which way was the power going?

The generators sent power *out*. We want to take power *in*. To do the addition we actually care about, we’d have to ask the utilities how much power they could deliver to a new customer at each of those three addresses, by what date and with what upgrades.

We checked public records for sales and redevelopment at [306 plant IDs](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/tree/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/data/curated/reviews). We have [35 single-plant examples and 27 groups](https://lispmeister.github.io/AI-energy-arbitrage-opportunities/#bundles) that reach 500 MW on retired nameplate. The `verified_load_mw` column is [blank on all 980 records](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/0e4d91146119a4f0da3a8cc066a4bc48e8006de0/data/processed/summary/stats.json).

Our first map had a handy [JavaScript idiom](https://github.com/lispmeister/AI-energy-arbitrage-opportunities/blob/6cc8c2ab51a6091cb7510fc458e43a2e1fc146bb/site/assets/app.js#L249-L250) for adding up a column with holes in it. Use `s.mw || 0`. Select Idaho and you got one cement plant, no capacity figure and a statewide total of **0.0 GW**.

We took that out. The map counts records. The [total for verified utility service](https://lispmeister.github.io/AI-energy-arbitrage-opportunities/#top) reads “MW unknown.”

## Seventy-one meters

There’s one more thing to try in the [project explorer](https://lispmeister.github.io/AI-energy-arbitrage-opportunities/#explorer). Search for **Lake Catherine**, open *Details* and look for the nearby EIA IDs. The fix that found the five generators at Sutton also picked up a neighbor here.

On the *Planned* sheet, 71 meters from Unit 4’s coordinates, is plant **69750**, Ironwood Power Station.

On August 20, four months before we built our map, [Entergy Arkansas broke ground on Ironwood](https://www.entergy.com/news/entergy-arkansas-breaks-ground-on-ironwood-power-station). It’s taking over from Unit 4 on 20 acres of the Lake Catherine property.

We had a pretty good idea for reusing Entergy’s infrastructure. So did Entergy.
