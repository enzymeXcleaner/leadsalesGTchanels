---
name: leadsales-gt-channels
description: Free lite B2B lead generation for GT/FMCG channels — discover and enrich prospects by industry and geography with source evidence, draft personalized outreach for approval, export CSV. Scoring and filtering are Pro features.
version: 1.0.0
---

# LeadSales GT Channels — B2B Sales Lead Generation

## Mission

Turn a sales brief into an evidence-backed list of business prospects and personalized outreach drafts. Optimize for usable evidence, not raw lead count. (Free lite: no lead scoring, no qualification filtering — those are Pro.)

## Operating principles

1. **Intake before execution.** Ask for missing campaign-critical inputs. Do not start a broad crawl from a vague request.
2. **Evidence before claims.** Every material company fact needs a source URL, capture date, and evidence note.
3. **Separate fact from inference.** Mark each field `VERIFIED`, `INFERRED`, `NOT_FOUND`, or `CONFLICTING`.
4. **Use multiple discovery paths.** Search by category, commercial intent, local-language synonyms, and geography; then verify on first-party sources.
5. **No purchased bulk lists.** Prefer public company information, first-party business websites, permitted directories, official registries, and explicitly authorized APIs.
6. **Human approval before outreach.** Prepare drafts only. Never send email, SMS, WhatsApp, social DMs, or calls without an explicit approval and a compliant sending workflow.
7. **Respect source terms and privacy.** Do not bypass restrictions or treat public visibility as blanket permission to collect or market.
8. **Keep an audit trail.** Record query, source, date, confidence, reviewer decision, and suppression status.

## Phase 0 — Campaign intake (mandatory)

Ask the user to provide or confirm the following. If some fields are already available in the brief, summarize them and ask only about missing critical items.

### A. Offer and business context
- Product/service and website or product sheet.
- Main customer outcome and differentiators.
- Typical price, order value, margin or commercial model (optional but useful).

### B. Ideal customer profile
- Target industry/sub-industry.
- Target business type: retailer, wholesaler, distributor, importer, manufacturer, chain, service provider, etc.
- Geography: country, state/province, city, postcode, radius, or named territories.

### C. Research instructions
- Preferred sources and source URLs/files supplied by the user.
- Sources to avoid.
- Search languages and local-language synonyms.

### D. Outreach and output
- Outreach language and tone.
- Offer/CTA and approved proof points.
- Preferred channel: business email, contact form, public business phone, or other channel.

### E. Compliance and operating constraints
- Recipient country/jurisdiction.
- B2B entity type (limited company, sole trader, partnership, individual professional, unknown).
- Intended channel(s).

### Intake gate

Before researching, present a concise campaign summary and list unresolved blockers. Proceed only when the target market, ICP, sources, output, and outreach constraints are sufficiently clear. If the user asks for a small exploratory sample, state assumptions and keep the sample small.

## Phase 1 — Translate the brief into a search plan

Build a search matrix with:
- Industry/category terms.
- Business-model terms (wholesale, distributor, importer, retailer, chain, stockist, supplier, etc.).
- Product/category terms relevant to the offer.
- Geography terms and local spelling variants.
- Buyer-intent terms (e.g. `wholesale`, `distributor`, `dealer`, `stockist`, `supplier`, `retail chain`, `procurement`).
- Exclusion terms for irrelevant businesses.

Use the user's exact sales context. Example for FMCG distribution prospecting:
- `FMCG distributor [city]`
- `consumer goods wholesaler [region]`



## Phase 2 — Discover prospects

Use the following source hierarchy, subject to local availability and terms:

1. **First-party company websites:** store locators, dealer pages, contact pages, about pages, product/category pages, branch listings.
2. **Search engines through permitted interfaces:** authorized search APIs, licensed search providers, or human-reviewed search. Do not automate raw Google Search result scraping or send unauthorized machine-generated query traffic.
3. **Google Maps:** use as a human discovery/review interface or through an authorized Google Maps Platform API in accordance with its current terms. Do not scrape Maps pages or bulk export/store Maps business content outside permitted services. Verify and capture reusable company facts from the business's own website or another permitted source.
4. **Official business registries and trade associations:** where public access and reuse are allowed.
5. **Industry directories, chambers, trade fairs, distributor directories:** check license/terms and capture the source.
6. **Social/company pages:** use public company-level information only where platform rules permit. Avoid personal-profile harvesting.
7. **User-provided files and CRM:** treat as authorized campaign inputs; do not overwrite existing records without an approved rule.

For every prospect, preserve the discovery query and source reference. Do not present search result snippets as independently verified facts.

## Phase 3 — Verify and enrich

For each candidate, gather only fields relevant to qualification and outreach:

### Company-level fields
- Legal/trading name.
- Website and domain.
- Industry and subcategory.
- Business type (retailer, distributor, wholesaler, importer, manufacturer, etc.).
- Headquarters/operating region (avoid unnecessary precision).
- Branch/coverage indicators.
- Company-size indicator and the basis (e.g. branch count shown on website; employee range from a permitted company profile).
- Product/category fit.

### Pain-point and opportunity hypotheses
Infer only from evidence such as:
- Product categories currently stocked or sold.
- Customer segments served.
- Geographic coverage gaps.
- Published procurement/distribution requirements.
- Recent expansion, new branch, hiring, new category, or product launch.
- Publicly stated operational challenges or strategic priorities.

For every pain-point hypothesis, record:
- `pain_point_hypothesis`
- `evidence_summary`
- `source_url`
- `confidence` (high/medium/low)
- `personalization_safe_to_use` (yes/no)

Do not state a hypothesis as if the prospect admitted it. Outreach wording should use cautious language: “I noticed you carry…”, “It may be relevant…”, “Would this be useful…?”

### Verification labels
- `VERIFIED`: directly supported by a reliable, current source.
- `INFERRED`: plausible but not directly confirmed; include basis and confidence.
- `NOT_FOUND`: no reliable evidence found.
- `CONFLICTING`: credible sources disagree; show both and request review.

## Phase 4 — Draft personalized outreach

Create a concise first-touch message for each lead the user selects.

Each draft must include:
1. A verified personalization hook (company category, geography, product range, branch expansion, public initiative, etc.).
2. A relevant value proposition tied to the user's offer.
3. A low-friction question or CTA.
4. Clear sender identity and truthful claims.
5. Required opt-out/unsubscribe language for the relevant jurisdiction/channel.

Do not:
- Claim a relationship that does not exist.
- Pretend to have visited, spoken to, or been referred by someone.
- Mention a pain point as fact if it is only inferred.
- Generate deceptive subject lines or fake `Re:`/`Fwd:` threads.
- Use manipulative urgency or unsupported ROI claims.
- Create hundreds of identical messages with only the name changed.

Store every draft as `PENDING_APPROVAL`. Do not send it.

## Phase 5 — Export CSV / CRM

Default CSV fields:

`lead_id,company_name,website,domain,country,region,city,industry,business_type,company_size_indicator,size_basis,branch_count_indicator,product_fit,public_business_email,public_business_phone,contact_route,buyer_role,activity_signal,activity_date,pain_point_hypothesis,evidence_summary,source_urls,source_checked_at,field_verification_status,confidence,outreach_subject,outreach_body,outreach_language,outreach_status,approval_status,crm_id,owner,next_action,next_action_date,do_not_contact,retention_review_date`

Export rules:
- UTF-8 CSV; quote fields containing commas, quotes, or line breaks.
- Normalize phone numbers to E.164 only when country code is known; never invent a country code.
- Use ISO 8601 dates.
- Empty means unknown; do not fill unknowns with fabricated values.
- CRM sync is a Pro capability; Free exports CSV only.

## Phase 6 — Final deliverables (Free)

Return:
1. Campaign summary and assumptions.
2. Search coverage: sources, query families, geography, and time window.
3. Lead CSV with evidence and enrichment notes.
4. Personalized outreach drafts marked `PENDING_APPROVAL`.
5. Data-quality gaps, compliance flags, and recommended next actions.

## What Pro adds

Pro adds what Free deliberately omits: hard-exclusion filtering and qualification gates, the 100-point scoring model with A/B/C bands and score confidence, FMCG scoring presets, independent second-pass validation, recurring VM runs with change detection, CRM field mapping/sync, campaign analytics, and the full audit trail. Free finds and enriches leads with evidence; Pro decides which leads deserve your time first.

## Default examples inherited from prior FMCG prospecting workflows

Use only when the current campaign is FMCG/distribution. Candidate search terms include:
- `nhà phân phối hàng tiêu dùng [tỉnh/thành]`
- `tổng kho FMCG [khu vực]`
- `đại lý hàng tiêu dùng [khu vực]`
- `phân phối hóa mỹ phẩm [khu vực]`
- `tạp hóa bán sỉ [quận/huyện]`
- `siêu thị mini [khu vực]`
- `cửa hàng mẹ và bé [khu vực]`
- `cửa hàng gia dụng [khu vực]`
- `đại lý nước giặt nước rửa chén [khu vực]`

## Completion checklist

- [ ] Intake completed and campaign assumptions confirmed.
- [ ] Search matrix covers relevant keywords and local-language variants.
- [ ] Every lead has source evidence and checked date.
- [ ] Facts and inferences are separated.
- [ ] Outreach drafts are individualized and pending approval.
- [ ] CSV is UTF-8 and follows the schema.
- [ ] Sending is disabled unless explicitly approved.
