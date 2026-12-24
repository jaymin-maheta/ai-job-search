# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

Primary (your market's job boards - scaffold one with `/add-portal`):
- **naukri.com** - large general job board in India
- **linkedin.com/jobs** - LinkedIn job listings (filter: India / Ahmedabad / Remote); also covered by the community `linkedin-search` CLI once installed
- **in.indeed.com** - Indeed India

These boards are defaults chosen during setup; the candidate has not named preferred boards or target companies.

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies

## Query Categories

**Query language for this profile:** English. Tech postings in India are normally written in English, so skip Hindi and Gujarati variants unless the user asks for them.

Queries are grouped by priority. Write **each category in every language from your Languages table** (see Language scope above). Combine each query with your location terms (e.g. your city, region, or metro area) where the site supports it.

Each priority has two kinds of block. **Plain terms** blocks are what the portal CLIs consume: one term per line, one CLI call per term, no `OR`, no `site:` prefix, and no location (the CLI's location flag, or the city in `--query` where that portal's SKILL.md says so, carries it). Quote a multi-word phrase only if the portal's `Query syntax:` line says quoting is honoured. **WebSearch-only** blocks are Google syntax (`site:`, quotes, `OR`) for the fallback path and are never passed to a CLI.

**Organize by function, not job title.** The same underlying work carries different titles across companies and markets (a "Data Scientist" role at one employer may be posted as "Insights Analyst" or "Data Consultant" at another). Name each priority category after the function it covers, and list several plausible job titles as query variants within that category rather than betting an entire priority tier on one exact title string.

### Priority 1: UI engineering and Angular development

The two target roles: UI Engineer and Angular Developer.

#### Plain terms (portal CLIs)

```
UI Engineer
Angular Developer
Senior Angular Developer
Senior UI Developer
```

#### WebSearch-only (`site:` fallback)

```
site:naukri.com "Angular Developer" Ahmedabad
site:naukri.com "UI Engineer" India
site:naukri.com "Angular Developer" remote
site:linkedin.com/jobs "Angular Developer" India
site:linkedin.com/jobs "UI Engineer" India
site:in.indeed.com "Angular Developer" Ahmedabad
```

### Priority 2: Domain and specialist frontend work

Design systems, modernization and the product domains on the resume.

#### Plain terms (portal CLIs)

```
design system engineer
Angular PrimeNG
Angular healthcare
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "design system" Angular India
site:naukri.com Angular PrimeNG India
site:naukri.com Angular healthcare OR SaaS OR IoT India
```

### Priority 3: Adjacent frontend roles

The same underlying work under other titles.

#### Plain terms (portal CLIs)

```
Frontend Engineer
Frontend Developer Angular
React Developer
UI UX Developer
```

#### WebSearch-only (`site:` fallback)

```
site:naukri.com "Frontend Developer" Angular Ahmedabad
site:linkedin.com/jobs "Senior Frontend Engineer" Angular India
site:linkedin.com/jobs "React Developer" India remote
site:naukri.com "UI UX Developer" Ahmedabad
```

### Priority 4: Broader frontend net

Wider net across India and remote.

#### Plain terms (portal CLIs)

```
TypeScript developer
Web Developer Angular
Frontend Lead
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "TypeScript" frontend India remote
site:naukri.com "Frontend Lead" Angular India
```

## Location Filter

The candidate is based in Ahmedabad and ready to relocate, so distance alone does not exclude a job in India:
- **Ideal:** Ahmedabad and Gandhinagar, or remote within India
- **Acceptable:** any other Indian city, on-site or hybrid (relocation is fine)
- **Borderline:** roles outside India, or remote roles limited to another country's residents - flag, since target countries and work authorization abroad are not confirmed
- **Too far:** none set

## Language Filter

Your working languages and levels are in CLAUDE.md's Languages table. When filtering scraped results, apply `04-job-evaluation.md`'s Language Gate: a posting requiring a language you haven't declared at all is excluded; a posting requiring a higher level than you declared in a language you do work in is not excluded, flag it clearly instead (see `job-scraper/SKILL.md`'s Step 3 "Quick Fit Assessment" for how the flag surfaces in `/scrape` output). Postings simply *written* in a language you don't work in, that don't require it on the job, are fine.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
