# Adding Pingo Doce stores to All the Places

## Overview

I added a Python spider for Pingo Doce's Portuguese supermarkets to All the Places, a project that collects location data from official websites. The project was missing this brand even though its locator provided usable data. I built the spider, adjusted it after two data problems showed up, and checked the exported records. The upstream crawler returned 508 stores, and my PR merged on November 18, 2026. [PR #20681](https://github.com/alltheplaces/alltheplaces/pull/20681)

## What happened

I chose issue #7950 from the course tracker after checking for active claims and competing PRs. The thread linked the official locator endpoint, which gave me a clear starting point.

At base commit `0e6c8ea`, the spider registry had no Pingo Doce entry. Searching the source for the brand and its Wikidata identifier also returned no match. Meanwhile, the official endpoint returned 508 stores. That gave me a baseline for the missing coverage.

The response put its records under `data.stores`. Each record included a store ID, coordinates, address, contact information and opening schedules. I used the existing JSONBlobSpider and DictParser, then added the field mappings this source needed. The shared pipelines already handled phone normalization, country identification and brand information.

My first schedule loop assumed every weekly schedule was a dictionary. A live crawl reached an empty list and raised:

```text
AttributeError: 'list' object has no attribute 'items'
```

I checked the response and found four stores with empty weekly schedules. I changed the loop to handle that representation:

```python
# First version
for day, hours in location["schedules"]["full"].items():

# Revised version
for day, hours in (location["schedules"]["full"] or {}).items():
```

The next crawl completed. Comparing all parsed IDs with the source confirmed that all 508 stores were present. A coordinate check then caught store 794 with latitude zero, placing it outside Portugal. I kept its other information and removed that coordinate pair:

```python
if float(item["lat"]) == 0:
    item.pop("lat")
    item.pop("lon")
```

The final export contained 508 features, including 507 with geometry. I also inspected individual records. Store 451 had the expected Lisbon address, coordinates `[-9.140362, 38.713742]`, a normalized phone number and hours of `Mo-Su 08:00-21:00`.

The shared brand tests returned `3 passed, 1 warning`. The warning concerned a deprecated import in an installed pytest plugin. The applicable pre-commit naming, formatting, import and lint checks passed. I followed the project's shared-check approach for individual spiders.

After I opened the PR, the upstream automated crawler independently reported:

```text
508 items
Resulted in a success
Geometry is missing on 1 items
```

The warning matched the documented source coordinate problem. The PR then merged as commit `c2c603b9bc1a0af66bbdf348b93c3389d57c5376`. That completed the contribution and confirmed the output count outside my local environment. [Upstream crawl report](https://github.com/alltheplaces/alltheplaces/pull/20681#issuecomment-6997481870)

## Limitations and what's next

The spider handles regular weekly hours. Dated holiday exceptions still need support. Four source records had no weekly schedule, and one had unusable coordinates. The 508-store count reflects the response during verification and can change.

Next, I would check how the project represents holiday exceptions and add that behavior with focused validation. I would also check whether the source has corrected store 794's coordinates. This work taught me to compare IDs and inspect field values alongside the item count.
