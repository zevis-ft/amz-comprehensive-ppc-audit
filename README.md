# Local Amazon PPC Audit Dashboard

A privacy-first, local-only Amazon PPC audit dashboard for Amazon Ads and Business Report exports.

This app is designed as a browser-based replacement for a Google Sheets + Apps Script Amazon PPC audit dashboard. It runs as a static local web app and processes all files directly inside the user's browser.

> **Local only — your data stays on this PC.**

---

## What This App Does

The dashboard helps Amazon sellers, agencies, and PPC managers analyze:

- PPC spend, sales, orders, ACOS, ROAS, CTR, CPC, and CVR
- Monthly Business Report performance
- ASIN-level performance
- Sponsored Products performance
- Sponsored Brands performance
- Sponsored Display performance
- Search term opportunities
- Targeting signals
- Placement and audience performance
- Wasted spend
- TACOS and estimated organic sales

It is suitable for:

- Weekly Amazon PPC reporting
- PPC audits
- Campaign cleanup
- Prime Day or event performance reviews
- Search term harvesting
- Wasted spend analysis
- Client-facing performance summaries

---

## Privacy First

This project is designed to run locally only.

There is:

- No backend server
- No cloud database
- No Google Sheets
- No Apps Script
- No login
- No analytics
- No telemetry
- No external API calls
- No file upload to any server
- No CDN dependency

All CSV, XLSX, and JSON parsing happens inside your browser on your own computer.

Your Amazon Ads data, Business Report data, campaign names, ASINs, search terms, and JSON files are not sent anywhere by this app.

---

## Required Files

The app supports four local imports.

### 1. Monthly Performance CSV

Used for monthly Business Report or account-level historical performance.

Example supported fields include:

- Date
- Ordered Product Sales
- Units Ordered
- Total Order Items
- Average Selling Price
- Sessions - Total
- Sessions – Total
- Page Views - Total
- Featured Offer (Buy Box) Percentage
- Unit Session Percentage
- Order Item Session Percentage
- Units Refunded
- Refund Rate
- Feedback Received
- Negative Feedback Received

---

### 2. ASIN Performance CSV

Used for ASIN-level Business Report performance.

Example supported fields include:

- Parent ASIN
- Child ASIN
- ASIN
- Title
- Sessions - Total
- Session Percentage - Total
- Page Views - Total
- Featured Offer (Buy Box) Percentage
- Units Ordered
- Unit Session Percentage
- Ordered Product Sales
- Total Order Items

---

### 3. Bulk PPC Performance XLSX

Used for Amazon Ads Bulk Operations performance data.

The app attempts fuzzy sheet-name matching for:

- Sponsored Products Campaigns
- Sponsored Brands Campaigns
- SB Multi Ad Group Campaigns
- Sponsored Display Campaigns
- SP Search Term Report
- SB Search Term Report

Missing sheets do not break the app. Available dashboards are built from whatever data exists.

---

### 4. Amazon Ads JSON

Used for monthly PPC performance data.

You can either:

- Paste JSON directly into the app
- Upload a `.json` file

The app searches locally for monthly data blocks that may include:

- startDates
- impressions
- clicks
- spend
- spendCoV
- sales
- salesCoV
- longTermSales
- orders

---

## How to Use

### Open Locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Upload the available Amazon report files.
4. Click **Import & Build Dashboard**.
5. Review dashboards, tables, filters, and export options.

No server is required.

---

### Run as a Local Static App

You can also serve the folder locally with any static file server.

Example:

```bash
python -m http.server 8000
