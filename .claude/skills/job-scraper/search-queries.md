# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. The queries below are in English only, because tech roles in the target markets are mostly advertised in English. Add Bangla queries if Dhaka results are thin. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

Primary (your market's job boards - scaffold one with `/add-portal`):
- **linkedin.com/jobs** - LinkedIn job listings (Bangladesh / Dhaka, and remote worldwide); also covered by the community `linkedin-search` CLI once installed
- **bdjobs.com** - general job board for Bangladesh
- **himalayas.app** - remote jobs; also covered by the community `himalayas-search` CLI once installed
- **weworkremotely.com** - remote jobs
- **relocate.me** - tech jobs with relocation support

These boards are defaults. The candidate has not named preferred boards or target companies yet.

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies

## Query Categories

Queries are grouped by priority. Write **each category in every language from your Languages table** (see Language scope above). Combine each query with your location terms (e.g. your city, region, or metro area) where the site supports it.

Each priority has two kinds of block. **Plain terms** blocks are what the portal CLIs consume: one term per line, one CLI call per term, no `OR`, no `site:` prefix, and no location (the CLI's location flag, or the city in `--query` where that portal's SKILL.md says so, carries it). Quote a multi-word phrase only if the portal's `Query syntax:` line says quoting is honoured. **WebSearch-only** blocks are Google syntax (`site:`, quotes, `OR`) for the fallback path and are never passed to a CLI.

**Organize by function, not job title.** The same underlying work carries different titles across companies and markets (a "Data Scientist" role at one employer may be posted as "Insights Analyst" or "Data Consultant" at another). Name each priority category after the function it covers, and list several plausible job titles as query variants within that category rather than betting an entire priority tier on one exact title string.

### Priority 1: Full-stack and backend product engineering

These match the strongest and most desired career direction.

#### Plain terms (portal CLIs)

```
senior full stack engineer
full stack developer
node.js developer
node.js backend engineer
typescript backend engineer
nestjs developer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "senior full stack engineer" remote
site:linkedin.com/jobs "full stack" "node.js" Dhaka Bangladesh
site:bdjobs.com "full stack" Dhaka
site:himalayas.app "full stack engineer" "node.js"
site:weworkremotely.com "backend" "node.js" OR "typescript"
site:relocate.me "full stack" OR "backend" "node.js"
```

### Priority 2: AWS and serverless engineering

These match the specialization the candidate wants to keep building.

#### Plain terms (portal CLIs)

```
aws serverless
aws developer
aws lambda
serverless engineer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "serverless" "AWS" engineer remote
site:linkedin.com/jobs "AWS Lambda" "node.js" OR "typescript" remote
site:himalayas.app "serverless" "AWS"
site:relocate.me "AWS" "serverless"
```

### Priority 3: Cloud platform and video streaming engineering

Adjacent roles the candidate could pivot into.

#### Plain terms (portal CLIs)

```
cloud engineer
platform engineer
video streaming engineer
terraform aws
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "platform engineer" "AWS" "Terraform" remote
site:linkedin.com/jobs "cloud engineer" "AWS" Dhaka OR remote
site:linkedin.com/jobs "video streaming" engineer "AWS"
site:himalayas.app "platform engineer" "AWS"
```

### Priority 4: Broader software engineering

Wider net for general software roles.

#### Plain terms (portal CLIs)

```
software engineer
react developer
next.js developer
laravel developer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "software engineer" "React" "AWS" remote
site:bdjobs.com "software engineer" Dhaka
site:relocate.me "software engineer" "React"
```

## Location Filter

The candidate lives in Dhaka, Bangladesh (UTC+6). Classify each result:
- **Ideal:** remote, and open to people living in Bangladesh or worldwide
- **Acceptable:** on-site or hybrid in Dhaka; or any country where the employer offers relocation or visa support
- **Borderline (keep and flag):** relocation roles silent on visa support; remote roles that do not say which countries they hire from; roles needing fixed hours far from UTC+6
- **Too far (exclude):** remote roles limited to residents of another country or region ("US only", "EU only"); on-site roles abroad that refuse sponsorship

## Language Filter

Your working languages and levels are in CLAUDE.md's Languages table. When filtering scraped results, apply `04-job-evaluation.md`'s Language Gate: a posting requiring a language you haven't declared at all is excluded; a posting requiring a higher level than you declared in a language you do work in is not excluded, flag it clearly instead (see `job-scraper/SKILL.md`'s Step 3 "Quick Fit Assessment" for how the flag surfaces in `/scrape` output). Postings simply *written* in a language you don't work in, that don't require it on the job, are fine.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
