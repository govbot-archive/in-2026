# Provenance: Indiana 2026 Regular Session

This repo is the archive of one finished legislative session: **Indiana 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-09 to 2026-04-29). It holds only that session's folder:

    country:us/state:in/sessions/2026/

| | |
|---|---|
| Bills | 935 |
| Files | 4,646 |
| Bills with roll-call votes | 240 |
| OpenStates' count when copied | 935 (API 2026-11-28) |
| Copied from | [`govbot-history/in-legislation-data`](https://github.com/govbot-history/in-legislation-data) (until 2026-11-27: `govbot-data/in-legislation`) |
| Source commit | [`8e15303087fad77db143c900a98e0e2bd1afd720`](https://github.com/govbot-history/in-legislation-data/tree/8e15303087fad77db143c900a98e0e2bd1afd720) (2026-11-25T02:03:34-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/in-legislation-scraper`](https://github.com/govbot-history/in-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/in-legislation-data.git src
    git -C src checkout 8e15303087fad77db143c900a98e0e2bd1afd720
    diff -r src/country:us/state:in/sessions/2026 country:us/state:in/sessions/2026   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
