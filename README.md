# How to Scrape Glints: Indonesia, Singapore, Malaysia & Vietnam Job Postings with Salary, Skills and Work Model (Glints API)

> **Run it now, no code: [glints-jobs-scraper on the Apify Store](https://apify.com/bibian/glints-jobs-scraper)** &nbsp;|&nbsp; $0.0012 per job posting ($1.20 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Glints scraper: job postings from Indonesia, Singapore, Malaysia and Vietnam with employer, city, contract, remote, salary, skills and full text, as JSON, CSV or Excel, with no login. [Glints](https://glints.com) is the job board of Southeast Asia's young workforce and of the employers who hire them: on 1 December 2026 its Indonesian site alone listed about 74,000 postings. The site shows a visitor who is not logged in the first 30 results of a search and offers no export. This guide shows how to get the postings as a clean dataset instead of writing a scraper: one row per posting with the employer, the district, city and province, the pay as numbers with the currency (rupiah, Singapore dollars, ringgit or dong) when the employer published one, the contract, the work model, the skills, the experience in years, the education level, the dates and the full text. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: Glints scraper, Glints API, Indonesia job postings dataset, Indonesian salaries by role, Southeast Asia job market data, Singapore job postings data, Vietnam jobs data, how to scrape Glints, jobs in Bali data, monitor new jobs in Jakarta daily.

## What you get from the Glints scraper

- **Search like on the site, or paste a page.** Type keywords and places, pick one or several of the four markets, a contract or a work model, or paste a search page or a location page copied from glints.com. With nothing typed in, the run browses the market's whole list of jobs, most recently updated first, as far as `maxItems` asks (up to 10,000).
- **Pay as numbers.** `salaryMin` and `salaryMax` come with an ISO currency and a period (`IDR`, `month`). The site shows a pay on part of the postings only: 2 of the 10 postings of the pre-filled test run carried one, 8 of 10 in the daily-watch test, 10 of 10 in the barista test. The others have four `null` fields. Nothing is estimated.
- **Remote, hybrid or on site from the site's own tag.** `remote` carries the tag the job has; `employmentType` carries Full time, Part time, Contract, Internship or Project based (delivered as `freelance`).
- **Skills, experience and education as fields.** `5-10 years` is also `minExperienceYears` and `maxExperienceYears`; `Bachelor degree`, the job category and its path, the skills and the benefits the employer ticked are separate columns.
- **Four markets, one schema.** Indonesia, Singapore, Malaysia and Vietnam return the same fields with a country code, and `maxItems` is shared between the markets and searches you pick.
- **A daily watch that charges only for what is new.** Tick `onlyNew`, set `updatedWithin` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered.
- **No contact data.** E-mail addresses, phone numbers, WhatsApp and Telegram links and the names of contact persons are removed from the descriptions, and an employer named like a private person is withheld.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 2 December 2026, 06:35 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the Glints fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`glints:<job id>`), the job's identifier on the site, and `glints.com`; the same from one run to the next |
| `url`, `title` | The posting's page on Glints (the link to cite) and the title as published |
| `companyName`, `confidentialCompany`, `companyUrl` | The employer, `null` with `true` when it is withheld (a private person), and its page on the site |
| `locationLabel`, `city`, `region`, `district`, `postalCode`, `country` | The place as the site shows it (`Kuta Utara, Kab. Badung, Bali`); the city (a regency in Indonesia and Malaysia), the province or state, the district below the city; `null` for the postal code; `ID`, `SG`, `MY` or `VN` |
| `remote` | `remote`, `hybrid`, `onsite` or `unknown`: the site's own tag |
| `employmentType` | `full_time`, `part_time`, `contract`, `internship`, `freelance` (the site's Project based) or `unknown` |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The basic pay as numbers, the ISO currency (`IDR`, `SGD`, `MYR`, `VND`...) and `month`, `day`, `hour` or `year`; a bonus is not counted; all `null` when the job shows no pay |
| `datePosted`, `dateUpdated`, `validThrough` | Creation date, date of the last update (the site renews it when the employer edits the job) and closing date, in ISO 8601 |
| `experienceLevel`, `minExperienceYears`, `maxExperienceYears` | The experience as the site writes it (`1-3 years`, `5+ years`) and as numbers |
| `educationLevel` | `Bachelor degree`, `Diploma`, `High school`... |
| `industry`, `jobCategory`, `jobCategories` | The employer's sector; the job's category and its path from the broadest (`Computer & Software`, `Operation & Technical Support`, `Network Engineer`) |
| `skills`, `benefits` | The skills and the benefits the employer ticked; empty lists when none |
| `brandName`, `isCompanyVerified` | The employer's brand when it differs from its name; whether Glints verified the employer |
| `isSourcedFromAnotherBoard`, `applyUrl` | `true` for a job Glints copied from another board; where to apply (the other board's page for those, the posting's page otherwise) |
| `searchUrl`, `scrapedAt` | The pasted page the posting came from, when there is one, and the extraction time |
| `description` | The posting as plain text, contact data removed; only with `includeDescriptions` on (default) |

With `includeDescriptions` on (default) the run opens the postings ten at a time to add the description; off, a search of 30 postings costs a single request (see the notes below).

Five real rows from the pre-filled test run (the first page of Jakarta Selatan):

| Title | Employer | District | Work model | Contract | Pay (IDR / month) | Created |
|---|---|---|---|---|---|---|
| DRIVER DOMISILI JAKARTA SELATAN | PT Puriasri Bhaktikarya | Cilandak | hybrid | contract | - | 2026-12-01 |
| Senior Network Engineer | withheld (see notes) | Setiabudi | onsite | contract | 11,000,000-12,000,000 | 2026-12-02 |
| Sales Lapangan Isp Penempatan sesuai domisili | PT. Gloria Jasa Mandiri | Tebet | onsite | full_time | - | 2026-12-02 |
| Customer Service Representative | PT Preloved And Thrift Indonesia | Kebayoran Baru | remote | full_time | 2,500,000-3,500,000 | 2026-12-01 |
| Head HRGA Legal | PT Global Loket Sejahtera | Kebayoran Baru | onsite | contract | - | 2026-11-03 |

The rows without a pay show the site's choice: the employer did not publish one.

## Use cases

- **Watch the hiring market of Southeast Asia.** Which employers, categories and levels are hiring in Jakarta, Surabaya, Bali, Kuala Lumpur, Singapore or Hanoi, with the pay band when the employer published one.
- **Benchmark pay in local currency.** The postings that publish a band give a minimum and a maximum amount per month, so a pay report by category, city or years of experience is one group-by.
- **Track remote, hybrid and internship jobs.** Every row says `remote`, `hybrid`, `onsite` or `unknown`, and `employmentType` includes internships.
- **Cover four markets in one dataset.** One schema, a `country` code on every row.
- **Feed a job alert or an aggregator.** A stable `id`, the creation, update and closing dates, the posting's page (`url`) and its application link on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Copy a page from the site.** Open a search or a location page on Glints, copy the address bar into **Search URLs** and get what the page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of glints.com (`/id/opportunities/jobs/explore?keyword=barista&locationId=...`) or location pages (`/id/job-location/indonesia/bali`, `/sg/job-location/singapore`) for Indonesia (`/id`), Singapore (`/sg`), Malaysia (`/my`) and Vietnam (`/vn`). The filters in the address (keyword, place, contract, work mode, last update, sort) are applied; the page number is ignored. A single job, a company page or another site is refused with a message. |
| `countries` | The markets the fields below search: `ID` (default), `SG`, `MY`, `VN`. `maxItems` is shared between them. Pasted URLs always use the market they come from. |
| `keywords` | A job title or skill (`barista`, `data analyst`). Several alternatives separated by commas (`barista, waiter`) make one search each. Glints matches the title and the text, best matches first. |
| `locations` | Provinces, cities or districts as Glints names them (`Bali`, `Jakarta Selatan`, `Surabaya`, `Kuala Lumpur`, `Singapore`, `Hà Nội`). One search each; a place Glints has no page for is reported and skipped. Empty means the whole market. |
| `employmentTypes` | Keep only these contracts: `full_time`, `part_time`, `contract`, `internship`, `project_based`. Empty means any. |
| `workModes` | Keep only jobs tagged `remote`, `hybrid` or `onsite`. Empty means any. |
| `updatedWithin` | `any`, `1` (24 hours), `7` or `30` days. Glints refreshes the date of a job when its employer edits or renews it, so this is the date the site sorts by, not the creation date. Applies to every search, pasted URLs included. |
| `sortBy` | `relevance` (best match, default) or `latest` (most recently updated) for the 30 jobs a search shows. Browsing a market is always most recently updated first. |
| `onlyWithSalary` | Keep only the jobs that state a pay. Applies to every search, pasted URLs included. |
| `maxItems` | The run stops once this many jobs are saved (default 50, at most 10,000). |
| `onlyNew` | For scheduled runs: skip jobs an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | Open every job to add the description as plain text, with phone numbers, e-mail addresses and named contacts removed (default on). |

The fields make a search of their own when you fill them in; they do not narrow a pasted URL (except `onlyWithSalary` and `updatedWithin`).

Ready-to-copy inputs. The three searches below were run on the Apify cloud on 2 December 2026 (06:35 to 06:41 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included).

A daily watch on the whole Indonesian market, charged only for what is new (set it on a daily schedule; 200 is a safety cap). With no keyword, place or URL the run browses the market's list, most recently updated first, and `updatedWithin` keeps the last 24 hours. The test returned 10 postings in 7 seconds for $0.0145 at the free-plan price; 8 of them state a pay. Their creation dates run from 24 September to 2 December, because a renewed job moves to the top of the site's list. A second run with the same input, started right after, returned 10 other postings, none of the first run's: `onlyNew` kept them out.

```json
{
  "countries": ["ID"],
  "updatedWithin": "1",
  "onlyNew": true,
  "maxItems": 200
}
```

Baristas in Bali. A keyword search shows 30 jobs at most per market and place. The test returned 10 postings with descriptions in 32 seconds for $0.0145; all 10 state a pay, from 2,000,000 to 7,000,000 rupiah a month, and their creation dates run from 10 March to 2 December:

```json
{
  "countries": ["ID"],
  "keywords": "barista",
  "locations": ["Bali"],
  "maxItems": 30
}
```

A wider export: the jobs updated in the last week with a stated pay, in the four markets, without descriptions (faster and lighter). The test returned 10 postings in 7 seconds for $0.0145: 9 from Indonesia and 1 from Singapore, all with a pay. The run reads the markets in turns, one batch at a time, so a quota of 10 says little about Malaysia and Vietnam:

```json
{
  "countries": ["ID", "SG", "MY", "VN"],
  "updatedWithin": "7",
  "onlyWithSalary": true,
  "includeDescriptions": false,
  "maxItems": 1000
}
```

Two location pages of Jakarta Selatan and Bali (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json)). The test returned 10 postings in 10 seconds for $0.0145. All 10 came from the first page, Jakarta Selatan, none from Bali: the pages are read in turns, in batches, and the first batch filled the quota of 10. Leave `maxItems` at 50 or more to read both.

```json
{
  "searchUrls": [
    "https://glints.com/id/job-location/indonesia/dki-jakarta/jakarta-selatan",
    "https://glints.com/id/job-location/indonesia/bali"
  ],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/glints-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with two Indonesian location pages and 50 postings; type a keyword and a place and the run searches that instead.
2. Add keywords and places, pick the markets, a contract or a work model, or paste a Glints page address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Updated within** set to the last 24 hours in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the glints-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~glints-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Barista jobs in Bali. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    countries: ['ID'],
    keywords: 'barista',
    locations: ['Bali'],
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

function describePay(job) {
    const unit = `${job.salaryCurrency}/${job.salaryPeriod}`;
    if (job.salaryMin && job.salaryMax) return `${job.salaryMin}-${job.salaryMax} ${unit}`;
    if (job.salaryMin) return `from ${job.salaryMin} ${unit}`;
    if (job.salaryMax) return `up to ${job.salaryMax} ${unit}`;
    return 'pay not stated';
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        const posted = (job.datePosted ?? '').slice(0, 10) || 'date not stated';
        console.log(`${job.title} | ${job.companyName ?? 'private employer'} | ${job.locationLabel ?? 'place not stated'} | ${job.employmentType} | ${describePay(job)} | ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the glints-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~glints-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Job titles can hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Barista jobs in Bali. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "countries": ["ID"],
    "keywords": "barista",
    "locations": ["Bali"],
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


def describe_pay(job):
    low, high = job.get("salaryMin"), job.get("salaryMax")
    unit = f"{job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    if low and high:
        return f"{low}-{high} {unit}"
    if low:
        return f"from {low} {unit}"
    if high:
        return f"up to {high} {unit}"
    return "pay not stated"


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    posted = (job.get("datePosted") or "")[:10] or "date not stated"
    print(f"{job['title']} | {job.get('companyName') or 'private employer'} | {job.get('locationLabel') or 'place not stated'} | {job.get('employmentType')} | {describe_pay(job)} | {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because job titles can hold characters the default code page cannot print.

## Pricing

Pay per result: **$0.0012 per job posting** ($1.20 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.00096 per posting, $0.96 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). A run that saves 100 postings costs about $0.12 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used less than 100 MB. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (2 December 2026); the [Store page](https://apify.com/bibian/glints-jobs-scraper) is the reference.

## Limits and honest notes

- **A search shows 30 jobs.** Glints shows a visitor who is not logged in the first 30 results of a search and asks to log in for the next page; the Actor never logs in. To read more, add keywords or places (one search each) or leave keywords, places and URLs empty to browse the whole market.
- **How big is each market.** On 1 December 2026 the site's lists held about 74,000 jobs for Indonesia, 4,600 for Vietnam, 320 for Singapore and 40 for Malaysia: browsing Malaysia ends there, whatever `maxItems` says.
- **The order is not the creation order.** Glints sorts by relevance or by last update. The daily-watch test above returned jobs created between 24 September and 2 December. `datePosted` is the creation date, `dateUpdated` the last update; `updatedWithin` filters on the second.
- **Pay is shown on part of the postings.** 2 of 10 in the pre-filled run, 8 of 10 in the daily watch, 10 of 10 in the Bali baristas. The pay fields are `null` when the employer chose not to show one, or when Glints hides it. A pay stated in one bound only gives that bound.
- **Speed.** The tests above took 7 to 32 seconds for 10 postings with descriptions (at most one request per second, ten postings per request). Browsing a market opens every job, with or without descriptions, because the list gives only addresses.
- **A small quota goes to the first page.** The pages and markets are read in turns, in batches: with `maxItems` at 10 the first batch fills it.
- **Some employers are named like people.** The Actor withholds an employer that looks like a private person (`companyName` `null`, `confidentialCompany` `true`), best effort. In the pre-filled test run one employer line was a brand followed by a person's name; it was not caught, and it was withheld by hand in `sample-output.json`. Check the employer field before you publish a list.
- **Contact data is removed on a best-effort basis.** E-mail addresses, phone numbers, WhatsApp and Telegram links and contact names are taken out of the descriptions. A brand's own social handle that an employer prints in a text is left in. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Filters of a pasted URL.** The Actor applies keyword, place, contract, work mode, last update and sort. Other filters of the site's explore page (pay range, category, experience, company) are named in a warning of the run log and not applied.
- **Credit.** Glints is a site of its own operator. The `url` field is the link to the job on the site.
- **Polite by design.** At most one request per second, only the site's public job data and lists, never a login; pages that robots.txt closes are not opened (a pasted search URL is read for its filters only).
- This is an unofficial tool, not affiliated with Glints. Check the rules that apply to your use of the data, for example data protection law.

## FAQ

**Do I need an account, cookies or a proxy for Glints?**
No. The Actor reads what a visitor who is not logged in can read, and handles the site's firewall itself.

**Which markets are covered?**
Indonesia, Singapore, Malaysia and Vietnam. Other Glints sites are not included.

**Why does a search return 30 jobs at most?**
That is what the site shows without a login. Add keywords or places to run several searches, or browse a whole market with no keyword, place or URL.

**How do I get only new jobs every day?**
Set `updatedWithin` to `1`, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Why is `salaryMin` empty?**
The employer chose not to show a pay, or Glints hides it. The Actor reports what the posting states and nothing else.

**Can I paste a search from the site?**
Yes: a search page or a location page of one of the four markets. The keyword, place, contract, work mode and sort in the address are applied; the page number is ignored.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Foundit Scraper: Singapore, Malaysia & HK Jobs](https://apify.com/bibian/foundit-jobs-scraper): the Foundit job board for the same region, in the same one-schema approach.
- [MyCareersFuture Scraper: SG Jobs](https://apify.com/bibian/mycareersfuture-jobs-scraper): Singapore's official job portal, with salary and skills.
- [Asia Pacific Jobs Scraper: AU, NZ & Singapore](https://apify.com/bibian/asia-pacific-jobs-scraper): SEEK and MyCareersFuture in one run, one schema.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
