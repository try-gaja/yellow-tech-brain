---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-28 | company | llms.txt, llms-full.txt, home, about, industries, customers, customer stories, AI Academy, AI Factory, policy page, careers, guides | curl -sL raw HTML: server-rendered, the llms files carry the 60 guides with summary and FAQ | none |
| 2026-11-28 | company | LinkedIn company page, founder's post, podcast transcript, EUR-Lex | Firecrawl scrape; the founder's post in the browser | EUR-Lex HTTP 202 to curl; the LinkedIn post refused by the scraper |
| 2026-11-28 | competitors | Yellow Tech's three ranking guides, Datapizza, Talent Garden and Accenture pages | curl -sL raw HTML, 30 reads; Firecrawl scrape, 6 | the Talent Garden master page rendered its footer only; datapizza.tech/it/about empty; two AI Refinery URLs, a 404 and a compressed binary |
| 2026-11-28 | competitors | third-party lists and pages about Yellow Tech | Exa and Firecrawl search, 8 | none |
| 2026-11-28 | audience | customer stories, clients page, job pages, logo domains | curl -sL raw HTML, 29; Firecrawl enrichment for headcounts, 2 | the AI Trainer job page 404; LinkedIn jobs 403; amazon.it a challenge page |
| 2026-11-28 | audience, deeper pass | associations, regulators, surveys | Firecrawl scrape 13 and search 15; ScrapeGraph for ANIA's newsletter | ANIA Panorama 403 to Firecrawl; ABI, ANIASA, Assilea and Assolombarda read as excerpts; Firecrawl jobs 4 calls, 0 rows |
| 2026-11-28 | narrative | Meta and LinkedIn ad libraries, LinkedIn posts, Trustpilot, partner directories | Chrome, about 55 page loads on one tab; Firecrawl scrape 2, search 10 | Playwright 403 on Trustpilot and on the Meta library; curl 403 on Trustpilot |
| 2026-11-28 | voice | site copy, press kit, logo SVGs, stylesheets, LinkedIn and YouTube | curl -sL raw HTML, 22; the signed-in browser for LinkedIn and YouTube | the YouTube page 401 to the scraper |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
