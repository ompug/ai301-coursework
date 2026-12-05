I added a Python scraper for Pingo Doce supermarket locations to the open source project All the Places. My pull request was merged after exporting 508 stores from the company's official locator.

The scraper collects addresses, contact details and regular opening hours. Testing caught four stores with missing schedules and one with an invalid latitude, so I adjusted how those records were handled.

I compared the output with the source data and ran the project's checks. Its automated crawler also returned 508 stores.

This taught me to look past a successful run and check individual records. A correct total can still hide bad data, and a small contribution needs clear evidence for someone else to review.

https://github.com/alltheplaces/alltheplaces/pull/20681
