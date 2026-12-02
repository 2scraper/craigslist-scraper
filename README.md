# Craigslist Scraper — Classified Ads Across All Areas in Python

[![release](https://img.shields.io/github/v/release/2scraper/craigslist-scraper?sort=semver)](https://github.com/2scraper/craigslist-scraper/releases)
[![tests](https://github.com/2scraper/craigslist-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/craigslist-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/craigslist-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/craigslist-scraper/actions/workflows/canary.yml)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue)](https://www.python.org/downloads/)
[![licence: MIT](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
[![engines: Playwright · Selenium · pyppeteer](https://img.shields.io/badge/engines-Playwright%20%C2%B7%20Selenium%20%C2%B7%20pyppeteer-informational)](#engines)
[![runs without an account](https://img.shields.io/badge/runs-without%20an%20account-success)](#do-i-need-anything-to-run-this)

**Craigslist scraper** — an open-source (MIT) Python tool that reads Craigslist result lists and adverts across all 714 areas the site publishes and writes title, price, area, location and coordinates — plus body text and attributes per advert — to JSON or CSV. Measured on 2026-09-14, a datacentre address in Germany with no proxy and no key was served the full New York for-sale listing, and no challenge of any kind appeared. Use it to build a dataset of local listings and prices, or compare two runs with `diff_runs.py`.

Reads Craigslist result lists and adverts into JSON or CSV, across all 714
areas the site publishes. Three interchangeable browser engines, one row
schema, and every number below measured rather than estimated.

```bash
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium

python playwright_scraper.py \
    --url "https://www.craigslist.org/search/area/newyork?cat=sss" \
    --format both
```

```
[INFO] Parsed 353 row(s) from batch 1.
[INFO] Price coverage on batch 1: 349/353 (99%); the measured floor is 90%.
[INFO] Structured-data coverage on the served batch: 314/353 (89%).
[+] Saved 353 products -> craigslist_products.json
```

Two and a half seconds, no key, no proxy, no account.

---

## Example output

A row from `sample_output.json`:

```json
{
  "source": "craigslist.org",
  "scraped_at": "2026-09-14T13:52:07.125088+00:00",
  "url": "https://www.craigslist.org/view/d/flushing-fully-serviced-pre-owned/1yTKyWioo6fXG76Mntgoxg",
  "sku": "1yTKyWioo6fXG76Mntgoxg",
  "title": "Fully Serviced Pre-owned Raleigh M50 DX Aluminum Mountain Bike",
  "brand": null,
  "price": 250.0,
  "currency": "USD",
  "original_price": null,
  "discount_pct": null,
  "rating": null,
  "review_count": null,
  "in_stock": null,
  "image_url": "https://images.craigslist.org/01212_dLSOpjCAjJs_0CI0lN_600x450.jpg",
  "category": "for sale",
  "price_source": "jsonld",
  "page": 1,
  "position": 1,
  "post_id": null,
  "area": "newyork",
  "location": "queens",
  "region": "NY",
  "latitude": 40.7605985603477,
  "longitude": -73.7967995699928,
  "image_count": 1,
  "body": null,
  "attributes": null,
  "images": null,
  "posted_at": null,
  "updated_at": null
}
```

Full sample: [sample_output.json](sample_output.json) · 12 rows, 30 columns, collected 2026-09-14 (New York, for sale, one batch). The body, attributes, images and timestamps are filled by `--mode posting`.

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer; Playwright with its Chromium (primary); Selenium or pyppeteer as alternatives, or the Scraper API client with no browser — one engine per virtualenv |
| Coverage | Craigslist result lists and adverts across all 714 areas the site publishes: title, price, area, location and coordinates, plus body text, attributes, images and timestamps per advert. The currency follows the area (USD, CAD, EUR, JPY, MXN). See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario | **Nothing.** No key, no proxy, no account, no `.env` |
| From a server (datacentre address) | Served: a datacentre address in Germany got the full New York for-sale listing on 2026-09-14, a Hetzner address on 2026-12-02, and the weekly canary runs on a GitHub runner with no proxy. No challenge of any kind appeared |
| Optional: a proxy | `--proxy`: a chosen exit country, and volume spread across many addresses |
| Optional: 2Captcha Scraping Browser API | `--cdp-endpoint`: a remote browser you do not run or patch, with a persistent profile. Over it, pyppeteer reads the served list (352 rows); Playwright and Selenium read the rendered grid (about 200) |
| Optional: 2Captcha Scraper API | `scraper_api_client.py`: no browser at all — 350 rows in about 5 s for $0.0005 on one fetch; it cannot walk past the first batch |
| Optional: fingerprint | `--fingerprint`: a consistent device identity across runs |
| Captcha solving | Nothing here today: no captcha or bot-manager marker in 22 captures across six categories and five locales (2026-09-14). It stays wired in case one is switched on |
| Measured | 2026-12-02 at commit `da43d78`, a Hetzner datacentre address, no credentials; first on 2026-09-14. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/craigslist-scraper
cd craigslist-scraper
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium

python3 playwright_scraper.py \
    --url "https://www.craigslist.org/search/area/newyork?cat=sss" \
    --format both
```

No key, no proxy, no account, no `.env`. One batch is the smallest unit:
about 290 to 360 rows on a large area.

It writes three files to the current directory (`--out` names them):

* `craigslist_products.json` and `craigslist_products.csv` — one row per
  advert;
* `craigslist_products.meta.json` — `status`, `stop_reason` and which
  batches failed.

If the run does not end with exit 0:

* **exit 3, blocked** — not seen on this site in any measured run. Re-run
  with `--dump-html` and look at the saved page.
* **exit 4, zero rows** — often an area landing page: `/area/newyork` has
  category links and no results; a result list looks like
  `/search/area/newyork?cat=sss`.
* **exit 5 or 6, not obtained or partial** — 5: the content was never
  obtained (a navigation that timed out or came back empty, a dead or
  unauthenticated proxy, a remote API error); 6: partial. See
  [Usage](#usage).

Setup, `.env` and exit codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

- **One URL tops out at 10,000 results.** Narrow it with the site's own
  filters (a price band, `postedToday`, a query) and fetch each narrowed URL.
- **There are no pages**: `?page=2` returns the same response, so
  `--pages` walks the rendered list and `--concurrency` stays at 1.
- **Jobs, services and community publish no structured data**, so their
  `currency` is `null`.
- **Coordinates are `null` outside North America**: the site publishes a
  `0, 0` placeholder there.
- **A busy area turns over in hours**: two New York runs two hours apart
  shared no ids, so diff at short intervals.
- **No seller name, rating, review count, stock state or was-price**: the
  site publishes none, and those columns stay `null`.

See [Traps that look like bugs](#traps-that-look-like-bugs).

## Examples

- [Craigslist scraper on 2scraper.com](https://2scraper.com/scrapers/craigslist-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.
<!-- guide link when published -->

Commands for walking three batches, one advert and a price band are under
[Usage](#usage).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-02, `da43d78` | Quick start install | a fresh virtualenv, Python 3.13, `requirements.txt` + `requirements-playwright.txt` (Playwright 1.65.3) | installs; every flag in the Quick start command is in `--help` |
| 2026-12-02, `da43d78` | Quick start, as written above | headless Playwright, no key, proxy, account or `.env`, one Hetzner datacentre address | **289 rows**, 286 priced (210 of them from the page's JSON-LD), `status: complete`, exit 0; the same 30 columns in the same order as `sample_output.json` |
| 2026-12-02, `da43d78` | Offline suite | `smoke_test.py`, `.github/ci_checks.py` and `pytest`, core requirements only | passed |
| 2026-09-14 | Access and every path, live | a datacentre address in Germany, no proxy or key; a US residential exit for the currency check | the New York listing served with no challenge; `--pages 3` walked 1,091 rows; the Scraper API returned 350 rows in about 5 s; no captcha marker in 22 captures. See [Measured, 2026-09-14](#measured-2026-09-14) |
| 2026-10-15 to 2026-11-30 | [Canary](https://github.com/2scraper/craigslist-scraper/actions/workflows/canary.yml), weekly | a GitHub runner, no proxy (the `CRAIGSLIST_PROXY` secret is not set): `--pages 3` on New York for sale, then one served batch | green on every run; the last: 1,000 rows and 322 rows, both `complete` |

## Do I need anything to run this?

**No.** Measured 2026-09-14: a datacentre address in Germany, with no proxy
and no key, was served the full New York for-sale listing — 536,962 bytes,
296 results — and no challenge of any kind appeared. Across 22 captures
covering six categories and five locales there was no marker of any captcha
or bot-manager vendor checked, and the word "captcha" does not appear on any
of them.

So this is one of the sites in this family where the paid products are
genuinely optional. What they buy, when you want it:

| | what it gets you |
|---|---|
| a residential **proxy** | a chosen exit country, and volume spread across many addresses instead of one |
| the **Scraping Browser API** | a remote browser you do not run or patch, with a persistent profile |
| **fingerprints** | a consistent device identity across runs |
| **captcha solving** | nothing here today — wired up in case a bot manager is switched on between deploys |

All four are 2Captcha products behind one key. See [`.env.example`](.env.example),
which documents every variable this code reads and nothing it does not.

---

## What you get

One row per advert, the family's column prefix first and this site's columns
after it. Cut from a real run — [`sample_output.json`](sample_output.json) and
[`sample_output.csv`](sample_output.csv) ship with the repo.

```json
{
  "source": "craigslist.org",
  "url": "https://www.craigslist.org/view/d/flushing-fully-serviced-pre-owned/1yTKyWioo6fXG76Mntgoxg",
  "sku": "1yTKyWioo6fXG76Mntgoxg",
  "title": "Fully Serviced Pre-owned Raleigh M50 DX Aluminum Mountain Bike",
  "price": 250.0,
  "currency": "USD",
  "price_source": "jsonld",
  "page": 1,
  "position": 1,
  "post_id": null,
  "area": "newyork",
  "location": "queens",
  "region": "NY",
  "latitude": 40.7605985603477,
  "longitude": -73.7967995699928,
  "image_count": 1
}
```

`--mode posting` adds the body text, the attribute bag (`odometer`,
`compensation`, `broker fee details` — they are category-shaped), every image,
both timestamps, and Craigslist's classic numeric `post_id`.

**Six columns are null on every row of every run**, and that is the site
rather than the scraper: Craigslist publishes no seller name, no ratings, no
review counts, no stock state and no was-price anywhere. They are kept
because consumers read this family's columns by name across repos, and each
one says in [`output_writer.py`](output_writer.py) what measurement
establishes it.

---

## Traps that look like bugs

Read these before concluding something is broken.

**There are no pages.** `?page=2` and `?s=296` return a **byte-identical**
response — same length, same first result. Not an empty set, not an error:
the same page. `--pages` therefore walks the site's own rendered list instead
of fetching more URLs, and `--concurrency` above 1 falls back to 1 with a
warning, because a worker is only useful if it can be handed an address of
its own.

**One URL tops out at exactly 10,000 results.** Walked to exhaustion, the list
yields 10,000 distinct ids and then the counter stops. To go further, narrow
the URL: the site honours its own filters as real server-side parameters, so
each narrowed URL is independently fetchable. Measured on one base URL, same
minute:

| query | results in the served response |
|---|---|
| none | 294 |
| `&min_price=0&max_price=25` | 342 |
| `&min_price=26&max_price=100` | 313 |
| `&postedToday=1` | 356 |
| `&query=bike` | 293 |
| `&hasPic=1` | 330 |

Subarea slugs (`/search/subarea/lgi?cat=sss`) partition it too. This is also
how you parallelise a large job — one run per narrowed URL — since
`--concurrency` cannot help inside a single run.

**Whole categories publish no structured data.** Jobs, services and community
ship no JSON-LD `ItemList` at all; housing ships one with no prices in it.
Rows from those categories come from the served result list alone, so their
`currency` is `null` — the printed `$` is ambiguous across the USD, CAD and
MXN areas this site serves, and a guess in a data column is worse than a null.

**Coordinates are absent outside North America.** Craigslist publishes
`geo: {0, 0}` as its placeholder, and which adverts get it is decided by the
area: 0 of 1,249 structured entries across the US and Canadian captures, 37 of
37 in Berlin, 244 of 244 in Mexico City, 321 of 324 in Tokyo. This scraper
reports those as `null` rather than as a point in the Gulf of Guinea.

**The currency follows the AREA, not your exit IP.** Eight areas fetched
through a single US residential exit returned USD, CAD, EUR, JPY and MXN.
There is no `--country` flag for the same reason: the area is a path segment,
so a flag could only disagree with the URL.

**An area landing page has no results.** `/area/newyork` carries that area's
category links and nothing else, so a run against it honestly reports 0 rows
and exit 4. A result list looks like `/search/area/newyork?cat=sss`.

**A busy area turns over faster than you expect.** Measured on New York for
sale: a walk of ~1,000 rows covered **under two hours** of postings — 451 rows
posted within the last hour, 278 in the hour before. Two runs two hours apart
shared **no ids at all**, while two runs forty seconds apart shared all 350.
So `diff_runs.py` against that URL at a two-hour interval reports everything
as delisted and everything as new, correctly and uselessly. Diff at short
intervals, or narrow the URL to something that moves more slowly. It also puts
the 10,000-result ceiling in perspective: on that area it is about twenty
hours of postings.

**The site's own data is sometimes nonsense, and is reported as-is.** One
Tokyo advert publishes ¥2,500,013,000 for a set of IKEA shelves, in both its
structured data and its printed price, while its title says ¥13,000 each.
Correcting it would make this output disagree with the site for reasons no
consumer could audit.

---

## How it reads the page

Unusually for this family, **the served markup is richer than the rendered
page**, and the scraper is built around that.

Craigslist ships a complete no-JS result list in the first response, with a
JSON-LD `ItemList` carrying structured price, currency, coordinates and images
alongside it. Its application then **removes that list about twenty seconds
in** and paints a virtualised grid of ~200 recycled nodes in its place.

```
t =  3.5s .. 20.5s   served list = 334 entries   rendered cards =   0
t = 22.5s            served list =   0           rendered cards =   0     <- neither
t = 26.6s            served list =   0           rendered cards = 200
```

So **a single-batch run disables JavaScript**. The list is never removed, the
hydration wait is not paid, and the window where the page has neither view
cannot be hit. The browser still does all the fetching — TLS, headers,
cookies, the proxy, the remote profile — it simply does not run the site's
application. `--pages > 1` turns JavaScript back on, because walking past the
first batch is the one thing that needs it.

The two views are **not positionally aligned**: the JSON-LD is an
order-preserving *subsequence* of the result list, and the entries it skips
vary. Matching them by position would give every row after a skip its
neighbour's price and coordinates. If the alignment cannot be reconciled the
enrichment is dropped wholesale rather than guessed at, and `price_source`
records which view each row's price came from.

---

## Engines

All three produce identical output and agree on exit codes, run status, and
whether a run crashes or spends money. Differences that are real and measured:

| | Playwright | Selenium | pyppeteer |
|---|---|---|---|
| authenticated `--cdp-endpoint` | yes | **no** — `debuggerAddress` has nowhere for a password | yes |
| authenticated `--proxy` | yes | **no** — credentials are stripped, with a warning | yes |
| JavaScript off over a remote profile | no | no | **yes** — per page |
| `--locale` | yes | no | no |
| status | primary | secondary | secondary; upstream is unmaintained |

That third row matters more than it looks. Over `--cdp-endpoint`, Playwright
and Selenium cannot switch JavaScript off, so they read the rendered grid —
about 200 rows with no coordinates — where pyppeteer reads the served list:
**352 rows, 100% priced, 96% with coordinates**. For a single-batch run over a
remote profile, pyppeteer is the better choice.

### And a fourth way, with no browser at all

`scraper_api_client.py` POSTs a URL to 2captcha's **Scraper API** and parses
the HTML it gets back. On most sites in this family that is a compromise; here
it is a first-class path, for the same structural reason the rest of this page
keeps coming back to — Craigslist serves a complete result list in its first
response.

```bash
python3 scraper_api_client.py --url "https://www.craigslist.org/search/area/newyork?cat=sss"
```

**350 rows, ~5 seconds, $0.0005, no Chromium anywhere** — against 353 from
`playwright_scraper.py` on the same URL, with the same columns and within a
percent of the same coverage. Two runs forty seconds apart returned all 350 of
the same ids.

What it cannot do is walk: there is no `--pages` there, because batches beyond
the first live behind the site's virtualised grid. For more than one fetch's
worth, either use a browser engine or narrow the URL and fetch each narrowed
URL — which at that price is reasonable.

Install exactly one engine. Their pins are mutually unsatisfiable —
playwright and pyppeteer disagree on `pyee`, pyppeteer and selenium on
`urllib3` — so use a virtualenv per engine if you want more than one.

```bash
pip install -r requirements.txt -r requirements-selenium.txt
pip install -r requirements.txt -r requirements-puppeteer.txt
```

pyppeteer's own bundled Chromium does not launch on every machine; pass
`--chromium-path` at another Chromium if it fails to start.

---

## Measured, 2026-09-14

Every figure here comes from a run whose artefacts are in the repo's history.
Shares are given as ranges where they legitimately vary between runs.

| | |
|---|---|
| rows from one served response | 41 (Berlin) to 359 (Toronto); 294–358 for a large area |
| rows with a price | 95%–100% |
| rows with structured enrichment | 66% (Paris) to 99% (Toronto), where the category publishes any; **0%** for jobs, services and community |
| rows with coordinates | 89% (New York) to 0% (any non-US area) |
| `--pages 3`, walking | 1,091 rows, counter reached 903 in 45 steps, repeatable across runs |
| time for one batch, JavaScript off | ~2.5s |
| currencies observed | USD, CAD, EUR, JPY, MXN |
| Scraper API, one fetch, no browser | 350 rows, ~5s, $0.0005 |
| turnover, New York for sale | ~500 new adverts an hour; ~1,000 rows span under two hours |

---

## Usage

```bash
# one batch of a result list
python playwright_scraper.py --url "https://www.craigslist.org/search/area/newyork?cat=sss"

# three batches, walking the rendered list
python playwright_scraper.py --url "https://www.craigslist.org/search/area/berlin?cat=sss" --pages 3

# one advert, with body, attributes, images and timestamps
python playwright_scraper.py --mode posting \
    --url "https://www.craigslist.org/view/d/new-york-dji-neo-fly-more-combo-with/qTuXqiGHU326VAGH4msB5A"

# a price band, which is how you get past the 10,000 ceiling
python playwright_scraper.py --url "https://www.craigslist.org/search/area/newyork?cat=sss&min_price=0&max_price=100"
```

Exit codes: `0` ok · `1` crash · `2` bad usage · `3` blocked · `4` zero rows ·
`5` the content was never obtained (a navigation that timed out or came back
empty, a dead or unauthenticated proxy, a remote API error) · `6` partial. A run writes `<out>.meta.json` beside its
output recording the status, the stop reason and which batches failed; a
**failed** run writes none, and leaves the previous good output in place.

`diff_runs.py` compares two runs by `sku` and refuses to compare runs that are
not both `complete`, or that asked for different listings (area, category or
filters in the URL); `--force` overrides either.

---

## Checks

```bash
python3 smoke_test.py     # no network, no browser; prints PASS/FAIL per check
pytest                    # the same suite, wrapped
```

The fixtures are real captures, trimmed to whole nodes and verified to parse
identically to the untrimmed originals, with one advert's phone number and one
broker's name and licence numbers replaced by placeholders that show.

---

## FAQ

### Does Craigslist have a public API?

This repository does not use one. Craigslist serves a complete result list
in the first response, with a JSON-LD `ItemList` beside it carrying
structured price, currency, coordinates and images; a single-batch run
reads both with JavaScript switched off. See
[How it reads the page](#how-it-reads-the-page).

### Is there a Craigslist scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Do I need a key or a proxy?

No. On 2026-09-14 a datacentre address in Germany with no proxy and no key
was served the full New York for-sale listing, on 2026-12-02 the Quick
start returned 289 rows from a Hetzner server with neither, and the weekly
canary runs on a GitHub runner with no proxy. A proxy buys a chosen exit
country and volume, not access.

### Is it legal to scrape craigslist.org?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but Craigslist's terms of use, copyright and data-protection
law differ between countries, and an advert's body can carry a seller's
phone number. The tool reads public result lists and adverts and does not
log in. Keep the request rate low and do not collect personal data without
a lawful basis.

### Why does Craigslist block headless browsers or datacenter IPs?

In every measured run it did not: a datacentre address in Germany, a
Hetzner server and a GitHub runner were all served, and 22 captures across
six categories and five locales carried no captcha or bot-manager marker.
If a block ever appears, the run reports it as exit 3 rather than as an
empty result.

### How do I run the Craigslist scraper on a server?

Exactly as in the [Quick start](#quick-start): headless is the default, and
no display, key, proxy or `.env` is needed; the weekly canary runs a
three-batch walk that way on a GitHub runner. For many areas or categories,
run one narrowed URL per job. Branch on the exit code and on `status` in
the `.meta.json`.

### What fields does the scraper return?

30 columns per advert, in the same order in JSON and CSV: `sku`, `url`,
`title`, `price`, `currency`, `price_source`, `image_url`, `category`,
`area`, `location`, `region`, `latitude`, `longitude` and `image_count`,
and with `--mode posting` the `body`, `attributes`, `images`, `post_id`,
`posted_at` and `updated_at`. Six columns the site never publishes stay
`null`. See [What you get](#what-you-get).

### How often does it break when craigslist.org changes?

A weekly canary walks three batches of New York for sale and checks one
served batch from a GitHub runner with no proxy; it was green on every run
from 2026-10-15 to 2026-11-30.

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [dubizzle scraper](https://github.com/2scraper/dubizzle-scraper) — UAE classifieds — motors, property, electronics, jobs…
- [Facebook Marketplace scraper](https://github.com/2scraper/facebook-marketplace-scraper) — Marketplace listings by keyword, category, location…
- [MakeMyTrip scraper](https://github.com/2scraper/makemytrip-scraper) — Hotel prices with taxes and fees, ratings, stars…
- [Skyscanner scraper](https://github.com/2scraper/skyscanner-scraper) — Route and dates in — every itinerary with price, airline…
- [Spinny scraper](https://github.com/2scraper/spinny-scraper) — Used-car listings and car detail pages
- [Vrbo scraper](https://github.com/2scraper/vrbo-scraper) — Vacation rental prices, ratings and property details…

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)

## Licence

MIT. This is a tool for reading a public listing site; what you do with the
data, and whether that is allowed where you are, is yours to decide.
