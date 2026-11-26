# Tax Kit Downloads — GitHub Pages package (READY TO PUSH, not yet pushed)

Prepared Nov 26, 2026. This folder is the complete contents of a new GitHub repo
named **`tax-kit-downloads`** under Douglas's account **wknd-wiings**
(repo name checked Nov 26, 2026 — no existing repo with that name).

## To publish (Douglas's go is the trigger)
1. Create the empty repo `tax-kit-downloads` on github.com/wknd-wiings (Public).
2. Push this folder's contents to the repo's `main` branch.
3. Repo Settings → Pages → Source: Deploy from branch `main`, folder `/ (root)`.
4. Wait for the Pages build, then confirm each URL below loads.
5. Only then swap the KDP files' `[STAGING — DOWNLOAD PAGE URL PENDING HOSTING — DO NOT PUBLISH]`
   token for the matching kit URL below (find-and-replace, one URL per kit).

Cost: $0 (GitHub Pages on the existing account).

## FINAL URL MAP — the exact address each kit's KDP files will carry

| Kit | KDP files carry this URL |
|---|---|
| Side Gig Driver Tax Kit (EN + ES) | https://wknd-wiings.github.io/tax-kit-downloads/driver/ |
| Single-Owner Business Tax Kit (EN + ES) | https://wknd-wiings.github.io/tax-kit-downloads/single-owner/ |
| Marketplace Seller Tax Kit (EN + ES) | https://wknd-wiings.github.io/tax-kit-downloads/marketplace/ |

Download center (index): https://wknd-wiings.github.io/tax-kit-downloads/

## Structure
- `index.html` — download center landing page linking to the three kits
- `driver/` — Side Gig Driver download page + 8 spreadsheet files (EN/ES mileage & expense logs)
- `single-owner/` — Single-Owner download page + 8 spreadsheet files (EN/ES mileage & expense logs)
- `marketplace/` — Marketplace Seller download page + 12 spreadsheet files (EN/ES expense, mileage, sales/inventory logs)
- `.nojekyll` — tells GitHub Pages to serve the files exactly as-is

All download links inside the pages are relative (`files/…`) and were verified
Nov 26, 2026 to resolve to files inside this package (31/31 links: 28 file
downloads + 3 landing-page kit links).
