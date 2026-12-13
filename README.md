---
license: cc-by-4.0
task_categories:
  - other
pretty_name: US Cash Advance Apps Fee Directory (2026)
tags:
  - finance
  - fintech
  - cash-advance
  - earned-wage-access
  - overdraft
  - united-states
  - overdraftapps
language:
  - en
---

# US Cash Advance Apps Fee Directory (2026)

**Publisher:** [Overdraft Apps](https://overdraftapps.com/)  
**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)  
**Live canonical JSON:** https://overdraftapps.com/data/cash-advance-apps.json  
**Live canonical CSV:** https://overdraftapps.com/data/cash-advance-apps.csv  
**Methodology:** https://overdraftapps.com/methodology/  
**Dataset last verified (per row):** 2026-12-05 (39 apps in live export as of package build)

## Summary

Structured comparison of United States cash advance and earned-wage access apps: advance limits, subscription fees, express or instant fees for a **$100** advance, editorial ODA scores (1–10), state exclusions, and links to full reviews.

**Median estimated all-in cost to move $100** (subscription prorated plus express when disclosed): **$10.16** across 38 apps with `cost100_estimate` in this export.

## Methodology (short)

1. Fees and limits are checked against each app’s public disclosures and in-app copy, then stored per app with `last_verified`.
2. `cost100_estimate` is an editorial same-day $100 scenario combining monthly subscription (prorated to a single draw where applicable) plus disclosed express or instant fees. See https://overdraftapps.com/methodology/ for score weights and update rules.
3. ODA scores are editorial rankings, not consumer star ratings.

## Schema (`dataset.csv` / `apps[]` in JSON)

| Field | Description |
|-------|-------------|
| `position` | Directory sort order on overdraftapps.com |
| `name` | Brand name |
| `product` | Product line name |
| `oda_score` | Editorial ODA score (1–10) |
| `max_advance` | Stated maximum advance |
| `subscription_fee` | Monthly membership as published |
| `express_fee_100` | Disclosed instant/express fee for a $100 example |
| `cost100_estimate` | Estimated all-in $100 same-day cost (USD) |
| `free_trial` | Whether a free trial is offered |
| `tips_solicited` | Whether tips are solicited on the advance path |
| `multiple_draws` | Multiple draws per pay cycle where disclosed |
| `states_excluded` | Semicolon-separated state codes not served |
| `editors_pick` | Editor’s Pick flag on the directory |
| `card_url` | In-page directory anchor |
| `article_review_url` | Full review article |
| `last_verified` | ISO date fee row was last checked |

## Hub and review links (start here)

- [Cash advance apps directory](https://overdraftapps.com/)
- [Methodology](https://overdraftapps.com/methodology/)
- [About us](https://overdraftapps.com/about-us/)
- Sample high-intent reviews: [Tilt](https://overdraftapps.com/tilt-cash-advance/), [Sezzle Cash](https://overdraftapps.com/sezzlecash-review/), [Payslice](https://overdraftapps.com/payslice-review/), [Current](https://overdraftapps.com/current-app-review/), [Cleo](https://overdraftapps.com/cleo-app-review/), [B9](https://overdraftapps.com/b9-cash-advance-review/)

## Sister dataset (Canada)

Canadian earned-wage and short-term credit products: [PockBox canada-short-term-credit](https://huggingface.co/datasets/pockbox/canada-short-term-credit) and https://pockbox.com/data/canada-short-term-credit.json

## Citation

Harad, M. (2026). *US Cash Advance Apps Fee Directory*. Overdraft Apps. https://overdraftapps.com/data/cash-advance-apps.json
