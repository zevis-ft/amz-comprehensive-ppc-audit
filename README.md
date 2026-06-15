# Amazon PPC Audit Dashboard

A privacy-first, local-only Amazon PPC audit dashboard built by **Zevis**. Runs entirely in your browser — no server, no cloud, no data leaves your machine.

---

## What it does

| Section | What you see |
|---|---|
| **Overview** | Aggregate KPIs (Spend, Sales, ACOS, ROAS, TACOS), ad type breakdown, campaign summary |
| **Monthly** | Month-over-month BR + PPC trend charts with MOM delta columns |
| **ASINs** | Child ASIN performance with BR data + PPC overlay, Buy Box %, organic sales estimate |
| **SP** | Sponsored Products campaigns, keyword performance, product targeting |
| **SB** | Sponsored Brands campaigns and creative performance |
| **SD** | Sponsored Display campaigns and audience targeting |
| **Placements** | Placement modifier and audience performance |
| **Search Terms** | Customer search terms, harvest candidates, waste flagging |
| **Targets & Signals** | Keywords and product targets with action signals |
| **Wasted Spend** | True wasted / Concern / Micro Spend / ACOS >100% categorisation |

---

## Files to upload

### 1. Bulk PPC Performance XLSX *(primary)*
Amazon Ads Bulk Operations export (`bulk-*.xlsx`). Contains Sponsored Products Campaigns, Sponsored Brands Campaigns, SB Multi Ad Group Campaigns, Sponsored Display Campaigns, SP Search Term Report, and SB Search Term Report sheets.

> **Note:** The parser filters to `Entity = Campaign` rows only, extracting Impressions, Clicks, Spend, Sales, Orders, ACOS, ROAS per campaign. Bidding Adjustment, Keyword, and Product Ad rows are skipped for the performance view (kept in Targets & Signals).

### 2. Amazon Ads JSON *(optional)*
Campaign-level JSON from the Ads API or SellerPulse export. Supports the `{ "report": { "data": [...] } }` envelope. Fields used: `campaignName`, `programType`/`campaignType`, `impressions`, `clicks`, `spend`/`spendCoV`, `sales`/`salesCoV`, `orders`, `acos`, `roas`, `cpc`, `currencyCode`, `statusName`.

### 3. Monthly BR Performance CSV *(optional)*
Account-level Business Report export. Columns: Date, Ordered Product Sales, Units Ordered, Sessions - Total.

### 4. ASIN Performance CSV *(optional)*
Child ASIN Business Report. Columns: (Parent) ASIN, (Child) ASIN, Title, Sessions - Total, Units Ordered, Ordered Product Sales, Featured Offer (Buy Box) Percentage, Unit Session Percentage.

---

## How to use

### Option A — Open directly in browser
```
open index.html
```
Works in Chrome, Edge, Safari, Firefox. File `//` access is fine for reading; Export CSV also works. Export Report (fetch) requires HTTPS.

### Option B — Local dev server
```bash
python -m http.server 8080
# then open http://localhost:8080
```

### Option C — GitHub Pages
Push to a repo, enable Pages from `main` branch root. The dashboard will be live at `https://yourusername.github.io/amazon-ppc-dashboard/`.

---

## Key design decisions

- **Single-file HTML** — no build step, no npm, no bundler
- **Native ZIP decompression** via `DecompressionStream` for XLSX parsing (no SheetJS CDN needed in this build)
- **Chart.js** from cdnjs for charts
- **Bulk Ops format awareness** — ACOS/ROAS in bulk exports are already decimal ratios (0.67 = 67%); the parser detects and handles both formats
- **Entity filtering** — only `Entity = Campaign` rows carry performance metrics in bulk exports
- **Zevis design system** — Plus Jakarta Sans, pastel SaaS tokens, sidebar nav, ASIN thumbnail rendering

---

## Privacy

- No backend
- No API calls (except Google Fonts CDN and Chart.js CDN)
- No analytics
- No cookies
- All CSV/XLSX/JSON parsing runs in your browser's JavaScript engine

---

## .gitignore note

Real client data (`.csv`, `.xlsx`, `.json`, `.txt` report files) is excluded by `.gitignore`. Only add synthetic sample data to the `samples/` folder.

---

## Waste thresholds

| Category | Condition |
|---|---|
| **ACOS >100%** | Orders > 0 and ACOS > 100% |
| **True Wasted** | ≥15 clicks, 0 orders, spend > 38% of AOV |
| **Concern** | ≥8 clicks, 0 orders, spend > 25% of AOV |
| **Micro Spend** | <10 clicks, spend <$3, 0 orders |

---

## Harvest signal thresholds

A search term is flagged as a harvest candidate when:
- Orders > 3, or
- Clicks > 10 AND orders > 0 AND ACOS < 60%

---

## License

Internal / agency use. Add your preferred license before open-sourcing.
