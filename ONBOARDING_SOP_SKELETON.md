# RevWhisper — Master Onboarding SOP (Skeleton)

This is the target end-state: the complete onboarding procedure a VA follows for every new client. Each step references a sub-SOP, template, tool, or skill that must exist before this SOP is executable.

**Status:** SKELETON — steps are defined, sub-SOPs are not yet written. Items marked with `[NEEDS]` don't exist yet. Items marked with `[EXISTS]` are built and ready.

---

## Phase 1: Client Info Collection

### 1.1 Verify Intake Submission

- Open intake submission on onboarding dashboard (`app.revwhisper.com/dashboard/onboarding`) `[EXISTS — needs fixes, Task #0a]`
- Verify all fields populated: client name, email, PMS provider, co-host access confirmed, listing URLs, drive link, lowest nightly rate, last yaers nights available, 12 month revenue

### 1.2 Provision Client in RevWhisper OS

- Automatic: intake submission bridges into OS via webhook, creating client + listings with "onboarding" status `[NEEDS — Task #0b / #2]`
- Manual step: go to OS and complete missing fields (market, internal name, bedrooms, bathrooms, max_guests, property_type)
- Get property address from Airbnb co-host access for AirDNA lookup
- Configure rank config (pull days, primary guest count, 90-day horizon)
- **Tool:** OS onboarding checklist view `[NEEDS — Task #2b]`
- **Sub-SOP:** `sops/provision-client-in-os.md` `[NEEDS]`

### 1.3 Airbnb Co-Host Access

- Verify client has added RevWhisper as co-host with full permissions
- If not done → send co-host tutorial Loom `[NEEDS — Task #0a]`
- Accept invite and verify all permissions active
- Get property address from co-host access (needed for AirDNA Rentalizer input)

### 1.4 PMS Credentials

- Log into client's PMS using credentials from Supabase Vault
- Verify all permissions active
- Store credentials in 1Password (when set up)
- **Sub-SOP:** `sops/pms-access-setup.md` `[NEEDS]`

### 1.5 Download Client Photos & Materials

- Download all photos from client-provided drive link
- Store in client folder (Google Drive / SharePoint)
- Upload to Supabase Storage for persistent access
- **Sub-SOP:** `sops/download-client-assets.md` `[NEEDS]`

### 1.6 Revenue Baseline

- Pull total revenue and nights available from intake form (client self-reported)
- Cross-reference with PMS booking data
  - Pull PMS 12 month history?
- Document discrepancies
- **Template:** `sops/templates/pms-findings-template.md` `[NEEDS — Task #14]`

### 1.7 Gap Check

- Review all collected info against required fields
- Send RFI for anything missing
- **Template:** `sops/templates/emails/rfi-request.md` `[NEEDS — Task #12]`
- **Checklist:** Onboarding Google Sheet — "Client Info Collection" tab `[NEEDS — Task #3]`

---

## Phase 2: Onboarding Call Prep

### 2.1 Listing Audit -> Needs Work

- Run RevWhisper Chrome extension "listing audit" on each listing
- Wait for completion (status widget shows progress at bottom-right of page)
- HTML checklist auto-downloads to ~/Downloads on completion? -> no
- Human-verify every field in the checklist (32 sections with status dropdowns)
- Create RFI if additional info needed from client
- Create improvement plan: prioritized list of changes to recommend on the call
- **Tool:** RevWhisper Chrome Extension (ID: gnbpghlbbclgigcpgoiabnbgcmobainn) `[EXISTS]`
- **Sub-SOP:** `sops/run-listing-audit.md` `[NEEDS — Task #4]`
- **Output:** Self-contained HTML checklist + JSON export + improvement plan per listing

### 2.2 Review Analysis -> Now in listing audit

- Pull all guest reviews (Chrome extension or Guesty)
- Run review analysis pipeline
- Extract: positive themes, negative themes, recurring issues, exact guest language
- **Tool:** Review analysis API route `[NEEDS — Task #7]`
- **Sub-SOP:** `sops/run-review-analysis.md` `[NEEDS]`
- **Output:** Structured review themes per listing (stored in `review_analyses` table)

### 2.3 PMS / Booking Data Analysis -> Maybe?

- Explore past booking data in PMS
- Document: avg guest count, booking composition, connected OTAs, booking patterns, anomalies
- **Template:** `sops/templates/pms-findings-template.md` `[NEEDS — Task #14]`
- **Output:** Completed PMS findings template per listing

### 2.4 Pricing Configuration Audit -> If we have it from previous, otherwise document pricing from Airbnb / Guesty?

- Document current pricing setup from PMS / PriceLabs / Airbnb
- **Template:** `sops/templates/pricing-config-template.md` `[NEEDS — Task #15]`
- **Output:** Completed pricing config template per listing

### 2.5 Search Ranking Pull -> WRONG (Needs work)

- Done automatically by OS once deployed (cron-scheduled)
- Navigate to listing, set primary and 2 other guest counts (we can remove other guest counts eventually?)
- **Tool:** RevWhisper OS `/listing/[id]` → Ranking tab `[EXISTS — needs deployment, Task #1]`
- **Sub-SOP:** `sops/pull-search-rankings.md` `[NEEDS]`
- **Output:** Rank baseline data viewable in OS





### 2.6 Revenue Projection + Comp Set + Market Analysis -> Bryan to Write

This is the most complex and important part of onboarding prep. Produces the revenue projection Excel workbook and the market understanding needed for the performance call.

#### 2.6a AirDNA Rentalizer Analysis

- Get property address from Airbnb co-host access (from Step 1.3)
- Input into AirDNA Rentalizer with correct bed, bath, guest count
- Click "Edit Comps" → set +/- bed range
- Drop bottom-end comps — we're looking for potential annual range, not the floor
- Download projected monthly revenue
- Review occupancy trends, revenue trends, ADR trends to understand market and speak to these on the call
- Save Rentalizer report with standard naming convention
- **Sub-SOP:** `sops/calculate-revenue-projection.md` `[NEEDS — Task #8]`
- **Decision needed:** AirDNA Comp Set vs Rentalizer — which is better for comp selection?

#### 2.6b Comp Analysis

- Take comp candidates from AirDNA Rentalizer picks
- Run `/compalizer` skill to produce structured comparison `[NEEDS — Task #8b]`
  - Amenity comparison, location comparison, overall quality comparison vs target home
  - Revenue numbers for each comp
- Output feeds into Sheet 1 of the revenue projection Excel template
- **Note:** This is separate from OS competitors tab. OS shows search rank competitors (who appears near you in search). Comp set = revenue comparables (who earns similarly).

#### 2.6c Market Analysis

- Extract all tables from AirDNA Trends tabs
- Note key metrics for the call: occupancy trends, ADR trends, revenue trends
- Booked listings table is interesting for future reference
- This feeds into Sheet 3 of the revenue projection Excel template
- **Decide:** What specific metrics to present on the call
- **Decision needed:** PriceLabs market data ($45/mo for 5,000 listings) — worth it for cross-referencing?

#### 2.6d Assemble Revenue Projection Excel

- **Sheet 1: Comp Analysis** — from compalizer output (Step 2.6b)
- **Sheet 2: Monthly Revenue Projection** — annual target spread by seasonality from AirDNA "Projected monthly revenue over the next year"
- **Sheet 3: Market Notes** — from AirDNA Trends extraction (Step 2.6c)
- **Template:** `templates/revenue-projection-template.xlsx` `[NEEDS — Task #8]`

#### 2.6e Enter Projection into OS

- Enter annual projection + monthly weights into OS Revenue Projection form
- Write methodology statement
- **Tool:** OS `/listing/[id]` → Revenue tab → Projection form `[EXISTS]`
- **Output:** Revenue projection stored in OS, rendered in onboarding report

**Overall goals from this section:**

1. Projected revenue (annual + seasonal monthly breakdown)
2. Qualitative understanding of comps
3. Quantitative understanding of the market



### 2.7 Photo Audit -> Photo Audit skill build? (Define output of skill)

- Run photo audit skill
- Verify manually
- Score: hero photo, sequencing, per-photo quality, caption quality
- Determine enhancement tier per photo
- **Template:** `sops/templates/photo-audit-template.md` `[NEEDS — Task #5]`
- **Sub-SOP:** `sops/run-photo-audit.md` `[NEEDS]`
- **Output:** Scored photo audit per listing

### 2.8 Bootstrap Photos in OS -> Bootstrap skill build? (Current one sucks) (Generate new snapshot with visual captions and captions) (Can we build custom MCP or CLI for this lol)

- Run photo bootstrap skill to scrape photos, generate visual descriptions, seed caption history
- **Skill:** `/bootstrap-listing-photos <listing_code>` `[EXISTS]`
- **Sub-SOP:** `sops/bootstrap-listing-photos.md` `[NEEDS]`
- **Prerequisite:** Photo storage improvement `[Task #6]`



### 2.9 Assemble Onboarding Report

- Generate unified report from OS with all sections:
  - Search rank baseline
  - Listing audit findings + recommendations
  - Review theme analysis
  - Market positioning (methodology only)
  - Revenue projection (range format)
  - Photo audit summary
  - Pricing strategy overview
- **Tool:** OS `/reports` → Generate `[EXISTS — needs new sections, Task #11]`
- **Output:** Branded HTML report uploaded to Supabase Storage, shareable via client URL

---

## Phase 3: Performance Meeting (Onboarding Call)

### 3.1 Present Findings

- Walk client through onboarding report section by section
- Use onepager audit report for screen-share
- Present revenue projection 
- **Deliverable:** Onboarding report (from 2.10) `[EXISTS — needs improvement]`

### 3.2 Get Client Approval

- Get explicit approval per category of changes
- Document modifications or declines
- Note items requiring additional client info
- **Template:** `sops/templates/client-approval-notes.md` `[NEEDS]`

### 3.3 Set Implementation Timeline

- Confirm 5 business day implementation window
- Set expectations for monthly service start
- **Email:** `sops/templates/emails/onboarding-welcome.md` `[NEEDS — Task #12]`

---

## Phase 4: Pre-Implementation

### 4.1 Baseline Snapshot (MANDATORY) (Audit + Pricing Audit?)

- Freeze and document current state BEFORE any changes:
  - All listing copy (title, description, amenities, meta-tags)
  - Photo order and captions
  - Pricing configuration (all rules, discounts, min stays)
  - Current search rank positions (latest from OS)
  - Account-level settings
- **Template:** `sops/templates/baseline-snapshot-template.md` `[NEEDS — Task #10]`
- **Sub-SOP:** `sops/take-baseline-snapshot.md` `[NEEDS]`
- **Output:** Baseline document stored in client folder
- **Purpose:** Cannot show before/after impact without this

---

## Phase 5: Execute Approved Changes

### 5.1 Rules & Settings Changes

- Implement approved account-level adjustments on Airbnb
- Verify each change is live
- **Sub-SOP:** `sops/execute-settings-changes.md` `[NEEDS]`

### 5.2 Listing Enhancements

- Update copy (title, description) — can use rotation skill or manual
- Update amenities and meta-tags
- Apply review language parity where approved
- Verify completeness scoring improvement
- **Skill (optional):** `/rotate-listing-content` `[EXISTS — buggy, Task #17]`
- **Sub-SOP:** `sops/execute-listing-enhancements.md` `[NEEDS]`

### 5.3 Photo Changes

- Reorder photos per approved sequencing
- Update captions (can use rotation skill)
- Flag photos needing professional reshoot → hand off to client
- **Skill (optional):** `/rotate-listing-content` Part B `[EXISTS]`

### 5.4 PriceLabs Setup — Full Configuration

- Full configuration of ALL PriceLabs settings with understanding of each setting's impact
- Base price strategy, min stay rules, promotions, discounts, seasonal adjustments
- Set up dynamic pricing rules
- Handle transfer from previous pricing manager if applicable
- **Sub-SOP:** `sops/configure-pricelabs.md` `[NEEDS — Task #13]` — must be comprehensive, covering every setting

### 5.5 OTA-Specific Adjustments

- Apply VRBO / other OTA pricing through PMS
- **Note:** Primary optimization is Airbnb; PMS used for other channel pricing

---

## Phase 6: Post-Implementation QA

### 6.1 Verify All Changes

- Walk through every approved change, confirm live
- Screenshot implemented state for records
- **Sub-SOP:** `sops/post-implementation-qa.md` `[NEEDS]`

### 6.2 Post-Implementation Rank Pull

- Pull fresh rankings from OS after changes are live
- Compare to baseline
- **Tool:** OS Rank Check tab `[EXISTS — needs deployment]`

### 6.3 Client Confirmation

- Send implementation summary email
- Confirm handoff to monthly service
- **Template:** `sops/templates/emails/implementation-summary.md` `[NEEDS — Task #12]`

---

## Phase 7: Ongoing Monthly Service

### Daily

- Monitor signal board in OS for anomalies (`/actions`)
- Check PriceLabs pricing alerts
- Review new bookings/cancellations in PMS

### Weekly

- Review updated search rankings in OS (auto-pulled via cron)
- Review competitor pricing movements
- Adjust pricing if pacing is off
- Check for new reviews → flag review language parity opportunities
- Monitor promotion performance

### Monthly

- Generate monthly report from OS `[NEEDS — Task #19]`
- Revenue pacing analysis (actual vs projected range)
- Comp set health check — are comps still relevant?
- Listing rotation assessment — does copy need refreshing?
- Execute rotation if triggered: `/sync-listing-photos` then `/rotate-listing-content` `[EXISTS]`
- Photo performance review — swap/reorder?
- Send monthly client report
- **Template:** Monthly report `[NEEDS — Task #19]`
- **Sub-SOP:** `sops/monthly-service-checklist.md` `[NEEDS]`

---

## Sub-SOP Index

All sub-SOPs referenced above. Checked = exists, unchecked = needs to be created.

### Procedures (how to do things)

- `sops/provision-client-in-os.md`
- `sops/run-listing-audit.md`
- `sops/run-review-analysis.md`
- `sops/pull-search-rankings.md`
- `sops/build-comp-set.md` — Task #9, David
- `sops/calculate-revenue-projection.md` — Task #8, David
- `sops/run-photo-audit.md`
- `sops/bootstrap-listing-photos.md`
- `sops/take-baseline-snapshot.md`
- `sops/execute-settings-changes.md`
- `sops/execute-listing-enhancements.md`
- `sops/configure-pricelabs.md` — Task #13, David
- `sops/post-implementation-qa.md`
- `sops/pms-access-setup.md`
- `sops/download-client-assets.md`
- `sops/monthly-service-checklist.md`

### Templates (things to fill out)

- `sops/templates/pms-findings-template.md` — Task #14
- `sops/templates/pricing-config-template.md` — Task #15
- `sops/templates/photo-audit-template.md` — Task #5
- `sops/templates/baseline-snapshot-template.md` — Task #10
- `sops/templates/client-approval-notes.md`
- `sops/templates/emails/rfi-request.md` — Task #12
- `sops/templates/emails/onboarding-welcome.md` — Task #12
- `sops/templates/emails/implementation-summary.md` — Task #12
- `templates/revenue-projection-template.xlsx` — Task #8 (3 sheets: comp analysis, monthly projection, market notes)

### Skills (to build or fix)

- `/compalizer` — Task #8b (comp analysis, produces Sheet 1 of revenue template)

### Loom Walkthroughs (visual training)

- Co-host invite tutorial (client-facing) — Task #20
- How to run listing audit — Task #21
- How to pull search rankings — Task #21
- How to build a comp set — Task #21
- How to run revenue projections — Task #21
- How to do a photo audit — Task #21
- How to configure PriceLabs — Task #21
- How to take a baseline snapshot — Task #21
- How to execute listing changes — Task #21
- How to do a listing rotation — Task #21

