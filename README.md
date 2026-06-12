# MC_Lead Distribution Queue Dashboard

A lightweight static dashboard that monitors the Salesforce (CXM Production) MC_Lead distribution queue. Hosted on GitHub Pages.

## What it shows

- **Summary stats** — total leads in queue, breakdown by source, stale count (>1 hour)
- **Queue by Lead Source** — bar chart and table (List, Web, etc.)
- **Queue by Campaign** — donut chart and table (Abandoned Cart campaigns, etc.)
- **Stale Leads table** — Lead ID, Source, Contact Size, Language, Region, Tier, Created date, Age

## Data filters

| Filter | Value |
|--------|-------|
| Record Type | MC_Lead |
| Excluded Sources | Phone, Chat |
| Excluded Statuses | Disqualified |
| Queue Owners | Lead Administrator, Segment Integration, Lead Router Integration |
| Time Window | Last 5 days |

## How data gets updated

The dashboard reads from `data.json`, which is regenerated from Salesforce via a Cursor session. The page auto-refreshes every 5 minutes to pick up changes.

To manually refresh data, run a Salesforce query in Cursor and update `data.json`, then push to this repo. GitHub Pages auto-deploys within minutes.

## Local preview

Open `index.html` in a browser. It loads `data.json` via fetch, so you may need a local server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
