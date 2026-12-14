# Know Your Intermediary (KYI) — investor portal prototype

A browser-based prototype that lets an investor check whether a mutual fund, investment adviser (IA), research analyst (RA), mutual fund distributor (MFD), stock broker / authorised person or depository participant (DP) is genuine before paying or investing.

> Prototype for discussion. Not an official SEBI or AMFI service. Data is a snapshot taken on 13 Dec 2026 and does not update by itself.

## What it does

- **Verify** — paste a name, registration number (INA/INH/MF), website, app or social link, email, UPI ID or ARN and get a verdict:
  - registered / not registered with SEBI
  - official website, app or social account of a fund house (as filed with AMFI)
  - look-alike links and messaging-group links flagged
  - UPI IDs that do not use the `@valid` handle flagged
  - ARNs/EUINs on AMFI's suspended or terminated list flagged
- **Investment advisers / Research analysts** — browse SEBI's register, filter by state, city, name or registration number
- **Mutual funds** — all registered fund houses with their official websites
- **MF distributors** — AMFI's suspended and terminated ARN/EUIN list
- **Brokers / APs** — SEBI-registered stock brokers with segments and exchanges; authorised persons are checked through the [NSE member directory](https://enit.nseindia.com/MemDirWeb/searchMembers_Beta?step=searchTradeMembersList)
- **Depository participants** — DPs registered through CDSL and NSDL
- **Data structures** — field-level structure of the four fed blocks: complaints (SCORES 2.0), regulatory actions and appeals, `@valid` UPI IDs and collection accounts, scheme documents / expense ratios / commission disclosures
- **Report fraud** — steps and official channels

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: HTML, CSS and JavaScript, no build step |
| `data.json` | Snapshot data loaded by the page |

## Data sources (snapshot 13 Dec 2026)

| Data | Source |
| --- | --- |
| 63 registered mutual funds, 1,111 investment advisers, 2,476 research analysts | [SEBI — Recognised intermediaries](https://www.sebi.gov.in/sebiweb/other/OtherAction.do?doRecognised=yes) |
| Official websites, email domains, apps and social handles of fund houses | AMFI member details pages (amfiindia.com/member/…) |
| 4,292 stock broker registrations (6 segments) and 962 depository participants (CDSL, NSDL) | [SEBI — Recognised intermediaries](https://www.sebi.gov.in/sebiweb/other/OtherAction.do?doRecognised=yes) |
| Suspended / terminated ARNs and EUINs | [AMFI — Suspended ARN list](https://www.amfiindia.com/locate-distributor/suspended-arn) |

For IAs and RAs only the name, registration number, city/state and validity are included; contact details from the register are not.

## Run locally

The page loads `data.json` with `fetch`, so open it through a local web server rather than by double-clicking:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish with GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. The site appears at `https://<your-username>.github.io/know-your-intermediary/`.

## Not in this prototype

Live feeds (SCORES 2.0 complaints, the regulatory action register, `@valid` UPI records, scheme disclosures), the full active ARN register, and websites/handles of IAs and RAs, which are not yet on a public register.
