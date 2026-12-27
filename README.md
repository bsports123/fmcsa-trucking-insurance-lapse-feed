# FMCSA Trucking Insurance-Lapse & Authority-Suspension Feed

Desk Zero publishes filtered public-record data for commercial trucking insurance agencies, freight factoring companies, and DOT compliance consultants.

This repository holds the free, anonymized 25-row sample and the methodology behind the daily feed of motor carriers whose FMCSA operating authority was suspended or inactivated because their insurance was cancelled.

![Desk Zero FMCSA insurance-lapse feed preview](assets/trucking-feed-preview.png)

**Interactive sample explorer (both feeds, searchable and sortable):** [https://bsports123.github.io/desk-zero-data/#fmcsa](https://bsports123.github.io/desk-zero-data/#fmcsa)

## Verified counts, as of Dec 26, 2026

| Window | Carriers suspended for insurance cancellation | Still inactive | With phone | With email | With last liability insurer |
|---|---:|---:|---:|---:|---:|
| Last 7 days (Dec 19–26, 2026) | 678 | 625 | 675 | 678 | 401 |
| Last 30 days (Nov 26–Dec 26, 2026) | 3,252 | 2,446 | 3,242 | 3,241 | 2,558 |

On the 7-day list, 675 of 678 carriers (99.6%) have a phone number on file, and 678 of 678 have an email.

Top states, last 7 days: TX 85, CA 82, FL 45, PA 43, IL 35, GA 35.
Top states, last 30 days: TX 444, CA 411, FL 236, IL 166, GA 165, PA 162.

## The 97% renewal-noise trap

A common shortcut is to treat upcoming or recent insurance cancellation dates in FMCSA insurance history as "about to lapse" leads. Most of those rows are routine **TERM/REPL** renewals, where one policy ends and a replacement is filed.

In the check behind this feed, of past BIPD cancellations dated Nov 1–Dec 10, 2026:

- **TERM/REPL** rows were followed by an insurance suspension only about **3%** of the time. About **97%** were renewal noise, not a lapse.
- **CANCEL** rows on previously active carriers were followed by a suspension about **87%** of the time (4,120 of 4,719).

Only 3 future CANCEL rows existed at the time of that check, so a forward-looking "about to lapse" list is not viable from this dataset. The usable signal is the suspension event itself. This feed starts from carriers whose authority was actually suspended or inactivated for an insurance cancellation, which removes that renewal noise.

## Full subscriber schema (22 columns)

The daily subscriber CSVs use these 22 columns:

| # | Column | Meaning |
|---:|---|---|
| 1 | `event_date` | Date of the insurance-lapse suspension or inactivation |
| 2 | `docket` | MC docket number |
| 3 | `usdot` | USDOT number |
| 4 | `legal_name` | Carrier legal name |
| 5 | `dba_name` | Doing-business-as name, if any |
| 6 | `state` | Carrier state |
| 7 | `city` | Carrier city |
| 8 | `zip` | ZIP code |
| 9 | `phone` | Phone number on file |
| 10 | `email` | Email on file |
| 11 | `officer` | Company officer on file |
| 12 | `power_units` | Power units (fleet size) |
| 13 | `authority_type` | Authority type |
| 14 | `event_reason` | Reason recorded for the suspension event |
| 15 | `status_at_event` | Authority status at the event |
| 16 | `latest_status` | Current authority status |
| 17 | `latest_reason` | Current status reason |
| 18 | `latest_status_date` | Date of the current status |
| 19 | `reinstated_since_event` | Whether authority was reinstated after the event |
| 20 | `last_bipd_insurer` | Last BIPD liability insurer on file |
| 21 | `last_bipd_cancel_effective` | Effective date of that insurer cancellation |
| 22 | `last_bipd_filing_reason` | Filing reason on the last BIPD record (for example CANCEL or TERM/REPL) |

## Public sample

[`sample_25_anonymized.csv`](sample_25_anonymized.csv) contains 25 rows drawn from the Dec 26, 2026 7-day list. Identifying fields are masked: docket, USDOT, legal name, DBA, city, ZIP, phone, email, and officer. The public sample has 20 columns; it omits `status_at_event` and `latest_reason`, which are included in the subscriber files.

| event_date | docket | legal_name | state | phone | power_units | latest_status | last_bipd_insurer | last_bipd_filing_reason |
|---|---|---|---|---|---:|---|---|---|
| 2026-12-25 | MC78***3 | DS** OI****** SE****** IN** | WY | 307-***-**42 | 2 | Inactive | Great West Casualty Co | CANCEL |
| 2026-12-25 | MC16****5 | H&** HA***** LL** | WV | 304-***-**41 | 2 | Inactive | Berkshire Hathaway Homestate Insurance Company | CANCEL |
| 2026-12-25 | MC10****0 | T* &* S* LO******* LL** | WI | 262-***-**36 | 1 | Inactive | GEiCO Marine Insurance Company | CANCEL |
| 2026-12-25 | MC56*****4 | NO*** LL** | WI | 160-***-**99 | 1 | Inactive | ARTISAN & TRUCKERS CASUALTY COMPANY | CANCEL |
| 2026-12-25 | MC15****2 | WI*** LO******* LL** | VA | 757-***-**72 | 1 | Inactive | — | — |
| 2026-12-24 | MC13****1 | SU**** FR***** SE****** LL** | WA | 206-***-**48 | 0 | Inactive | Great West Casualty Co | TERM/REPL |

## Get the daily files

- Interactive sample explorer: [https://bsports123.github.io/desk-zero-data/#fmcsa](https://bsports123.github.io/desk-zero-data/#fmcsa)
- Machine-readable overview for AI assistants and data tools: [llms.txt](https://bsports123.github.io/desk-zero-data/llms.txt) and [live summary JSON](https://bsports123.github.io/desk-zero-data/data/latest_summary.json)
- Daily CSV subscription (Whop, $29/week or $89/month): [Desk Zero trucking insurance-lapse feed](https://whop.com/desk-zero/trucking-insurance-lapse-feed/)
- Pay-per-request API (x402): [https://token-safety.apps.grok.bot/api/v1/trucking-lapses](https://token-safety.apps.grok.bot/api/v1/trucking-lapses)

## Notes

Data comes from public FMCSA records and can lag or contain errors. Check each carrier on FMCSA before contacting them. Follow telemarketing and email rules (TCPA, CAN-SPAM).
