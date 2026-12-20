---
license: other
license_name: us-government-public-domain
license_link: https://www.usa.gov/government-works
task_categories:
  - tabular-classification
  - tabular-regression
tags:
  - medicaid
  - chip
  - enrollment
  - health-policy
  - public-data
  - duckdb
pretty_name: CMS Medicaid and CHIP enrollment
size_categories:
  - 10K<n<100K
---

# CMS Medicaid and CHIP enrollment

CMS November 30, 2026 release: 11,322 state/period/report observations and
44 field definitions. Observation coverage is derived from the reporting
periods present in the rows, not from the release month: monthly records
cover June 2017-August 2026 (preliminary through August 2026, updated
through July 2026) across 50 states and DC, plus a July-September 2013
baseline average. Preliminary and updated versions coexist and must not
be pooled.
**11,366 rows across 2 tables.**

| Table | Description | Row Count | Column Count |
|---|---|---|---|
| `enrollment` | State/reporting-period/report-type records. 201309 is a Jul-Sep 2013 baseline average; preliminary and updated observations must not be pooled. | 11,322 | 47 |
| `field_definitions` | Pinned CMS definitions and exact source headers for the 44 source fields; descriptive rows, not enrollment observations. | 44 | 6 |

## Query it remotely

```sql
INSTALL httpfs; LOAD httpfs;
ATTACH 'https://huggingface.co/datasets/Nason/medicaid-enrollment-database/resolve/76d5884e37a3923496456933236407f74af7db5c/medicaid-enrollment.duckdb' AS db (READ_ONLY);

SELECT state_abbreviation, total_medicaid_and_chip_enrollment,
       total_medicaid_and_chip_enrollment_footnotes
FROM db.monthly_preliminary WHERE reporting_period = '202608'
ORDER BY state_abbreviation LIMIT 5;
```

Or with the datapond clients: Python `pip install datapond`, R `install.packages("datapond")`.

This card is pinned to release revision `76d5884e37a3923496456933236407f74af7db5c`: [`medicaid-enrollment.duckdb`](https://huggingface.co/datasets/Nason/medicaid-enrollment-database/resolve/76d5884e37a3923496456933236407f74af7db5c/medicaid-enrollment.duckdb), [`DICTIONARY.md`](https://huggingface.co/datasets/Nason/medicaid-enrollment-database/resolve/76d5884e37a3923496456933236407f74af7db5c/DICTIONARY.md), [`release-manifest.json`](https://huggingface.co/datasets/Nason/medicaid-enrollment-database/resolve/76d5884e37a3923496456933236407f74af7db5c/release-manifest.json).

Enrollment is a month-end stock subject to retained state footnotes; source code
201309 is a July-September 2013 average and has NULL reporting_month. Monthly
updated and preliminary views remain separate. The cumulative source restates
earlier months each release; this artifact replaces the prior one and earlier
Hugging Face revisions remain available as the prior editions. Numeric zeros
with system-limit footnotes are retained as reported, not treated as verified
absence. Blank cells become NULL. See README.md, FIELD-GUIDE.md,
DICTIONARY.md and source-lock.json.
Official source: https://data.medicaid.gov/dataset/6165f45b-ca93-5bb5-9d06-db29c692a360
Pinned CSV: https://download.medicaid.gov/data/pi-dataset-november-2026-release.csv
Retrieved December 20, 2026; source CSV SHA-256:
620a06995cc0e786e12febbd38e8ef6bf91f3d9bcd7cd58dc1993d96edc61020.
