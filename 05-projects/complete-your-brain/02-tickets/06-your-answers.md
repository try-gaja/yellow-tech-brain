---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Are 500+ organisations, 300+ agents and 20,000+ people trained your current counts, as yellowte.ch says?
- [ ] Do the 500+ organisations count companies only, without the high schools?
- [ ] Is the team more than 40 people, as the careers page says?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Was Yellow Tech started in 2023 and incorporated in April 2024?

### [[01-foundations/01-identity/mission-and-vision.md]]

- [ ] Is your vision an Italian AI ecosystem, as "Stiamo contribuendo a costruire l'ecosistema AI italiano" says?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Is process mapping sold on its own, before an agent is chosen?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is the pilot, an assessment plus a first use case in 4 to 8 weeks, your smallest sale?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is AI Academy priced per person trained, and each agent per build plus its run?

### [[02-wiki/01-product-marketing/01-context/01-messaging/faq.md]]

- [ ] When a customer stops, does it keep its agents, its policy and its trained champions?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are companies of 50 to 1,000 people the ones you win first?
- [ ] Is the public administration a buyer you pursue, through tenders?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is about 50 employees the smallest company you take on?

### [[01-foundations/02-audience/02-segments/03-ai-in-use-with-no-rules.md]]

- [ ] At insurers, does the board or the ICT risk function buy the AI policy?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Are AI licences already bought for the staff your best sign of a fit?

### [[02-wiki/01-product-marketing/01-context/02-personas/learning-and-development-head/profile.md]]

- [ ] Head of learning and development is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/cio/profile.md]]

- [ ] CIO is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-ai-transformation/profile.md]]

- [ ] Head of AI transformation is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Can "92% tempo risparmiato" be shown with the client, the task and the period behind it?
- [ ] Is the 4.8 out of 5 from a client survey, and on how many answers?
- [ ] Are you listed as OpenAI Select Partner and ElevenLabs Partner, as the home page says?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Is the AI Master funded by Regione Lombardia sold to companies as well as professionals?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you read a prospect's AI seat usage export as a free first step?

### [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]]

- [ ] Are Datapizza, Talent Garden and Accenture the rivals you meet, or should we research EPICODE too?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
