# LeadSales GT Channels — B2B Sales Lead Generation Agent

Find, qualify, enrich, prioritize, and prepare personalized B2B outreach for sales teams.

**Repository keywords:** B2B lead generation, sales prospecting, lead research, Google Maps business leads, company enrichment, lead scoring, personalized cold email, CRM export, sales automation.

## What it does

1. Finds target businesses by industry, geography, business type, and search intent.
2. Uses multiple discovery paths: search-engine queries, business directories, company websites, licensed business-data sources, and human-reviewed map discovery.
3. Enriches each prospect with verified company facts, public business contact channels, likely needs, size indicators, and source evidence.
5. Drafts individualized first-touch emails or messages and follow-ups based on evidence—not invented personalization.
6. Exports clean CSV files and prepares CRM-ready records.
7. Runs recurring research jobs on a VM with deduplication, logs, rate limits, and review gates.

## Quick start

Give the agent:
- What you sell and the customer outcome it creates.
- Target industries and excluded industries.
- Country, region, city, or radius.
- Ideal customer profile (ICP), company size, and buyer roles.
- Discovery sources to use and sources to avoid.
- Required lead volume and freshness window.
- Output format: CSV, CRM import, or both.
- Outreach language, tone, offer, and approval rules.

The agent must run the intake in `skills/leadsales-gt-channels/SKILL.md` before research. It must not silently fill critical gaps.

## Free vs Pro

Free (this repo, ~60% of Pro): intake, discovery, evidence-backed enrichment, personalized outreach drafts, CSV export. **No lead scoring and no qualification filtering in Free.**

### Standard
- Guided campaign intake and ICP definition.
- Multi-query prospect discovery from permitted sources.
- Evidence-backed company enrichment.
- Configurable lead scoring and A/B/C prioritization.
- Personalized outreach drafts for human review.
- Deduplicated CSV export and basic run summary.

### Pro — premium differentiators
- Scheduled VM runs and recurring territory/industry monitoring.
- Multi-source verification and confidence scoring for important fields.
- Independent second-pass validation of lead fit, contact details, duplicate detection, and score calculations.
- Change detection: newly discovered businesses, changed websites, new branches, and stale contacts.
- CRM field mapping, upsert rules, and controlled sync after approval.
- Campaign-level analytics: source yield, qualified-lead rate, reply outcomes, meetings, and conversion by segment.
- Audit trail with source URLs, timestamps, evidence snippets, reviewer decisions, and suppression history.
- Exception queue for uncertain, conflicting, or policy-sensitive records.

Pro features are premium workflow capabilities. They must not be advertised as available in a deployment until the corresponding integrations, scheduler, validation routines, and access controls are implemented.

## Safety, source use, and outreach rules

- Do not buy bulk lead lists or use leaked, private, or access-controlled data.
- Do not bypass CAPTCHAs, login walls, access controls, robots restrictions, rate limits, or platform restrictions.
- Do not run unauthorized automated queries against Google Search.
- Google Maps is a discovery aid, not a permission to scrape or export Maps content. Do not bulk copy/store Google Maps business names, addresses, phone numbers, reviews, or other Maps content outside permitted Google services. Use an authorized Places/API workflow within its terms, or use Maps for human review and then verify business facts on the business's own website or another permitted source.
- Use public business contact channels only where collection and intended outreach are lawful. Publicly visible does not automatically mean unrestricted use.
- Determine applicable direct-marketing and privacy rules by recipient country, business type, and channel before outreach. Keep identity clear, honor opt-outs, and maintain a suppression list.
- Never send messages automatically by default. Generate drafts, mark them `PENDING_APPROVAL`, and wait for explicit human approval. A separately configured and legally reviewed sending workflow may be enabled by the operator.
- Never invent a person's name, role, company size, pain point, technology stack, revenue, or buying intent. Label estimates and inferences clearly.

## Files

- `skills/leadsales-gt-channels/SKILL.md` — agent operating instructions.
- `skills/leadsales-gt-channels/examples/intake-example.yml` — example campaign configuration.
- `skills/leadsales-gt-channels/schemas/lead-record.csv` — recommended CSV column header.

## Intended users

B2B sales teams, distributors, wholesalers, manufacturers, agencies, and small businesses that need repeatable prospecting by industry and geography.

## Important limitation

This skill produces research and sales-preparation outputs. It does not guarantee that a prospect is interested, that an inferred pain point is correct, or that outreach is legally permitted in every jurisdiction. Human review remains required before contact.


## Install

```bash
npx skills add enzymeXcleaner/leadsalesGTchanels
```

## Support

If this skill saves your team prospecting time, consider sponsoring via [PayPal.me/Uyenlovenatural](https://www.paypal.me/Uyenlovenatural). Sponsors help fund FMCG/GT-channel presets, worked examples, and validation tooling.

## Licence

MIT — see `LICENSE`.
