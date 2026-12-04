# Merge criteria ranked by importance for accuracy

The implemented merge requires **all criteria to pass**; it does not assign weights. The ranking below is a reasoned assessment of their importance for avoiding incorrect business links, not an empirically measured ranking.

| Rank | Criterion | Why it matters |
| --- | --- | --- |
| **1** | **Unique business at the address:** one valid inspection license and one Google place; competing businesses and overlapping address ranges block acceptance. | Prevents linking different restaurants that occupy the same location. |
| **2** | **Consistent identity across the full license history:** names, location, units, and restaurant facility type must remain consistent; terminal statuses cannot precede later scored inspections. | Prevents attaching another operator's historical inspections. |
| **3** | **Exact normalized business names:** Google's name must match every inspection DBA name and every nonblank AKA name. | Confirms business identity beyond sharing an address. |
| **4** | **Exact normalized address:** street number/name, unit, Chicago/IL locality, and five-digit ZIP must agree. Unresolved layouts are excluded. | Confirms the specific location and distinguishes units within shared buildings. |
| **5** | **Coordinate agreement:** valid coordinates for Google and every linked inspection, all within **25 meters** of the Google location. | Provides an additional geographic check against incorrect address matches. |
| **6** | **Restaurant and geographic scope:** qualifying Chicago Google restaurant categories and Chicago inspection records classified as restaurants. | Keeps the integrated dataset within the intended population. |

Normalization standardizes formatting such as capitalization, punctuation, street abbreviations, and `&` versus `AND`. The completed merge does **not** use fuzzy matching.

## Monthly analytical merge

Additional rules protect temporal accuracy:

1. Select the latest inspection **strictly before the review month**.
2. Require a unique event on that latest date, with no same-day ambiguity.
3. Require a scored result: **Pass, Pass w/ Conditions, or Fail**. Do not skip a latest unscored event to select an earlier scored outcome.
4. Require that inspection to be **no more than 365 days old**, measured at the start of the review month.
5. Require the entire review month to fall within the observed scored-inspection span: month start must follow the first scored observation, and the next month's start must be no later than the last scored observation.
6. Include only deduplicated reviews with valid ratings, user IDs, dates, and no identity conflicts. Reviews must belong to an accepted business and pass the observed-span eligibility checks. Missing review text does not disqualify an otherwise eligible rating.

## Interpretation limits

The 25-meter and 365-day thresholds are conservative policies rather than validated guarantees of accuracy. Accepted links establish agreement within the supplied records, not independent proof of ownership or business operating dates.

Whole-history screening and observation bracketing use later evidence to select a retrospective cohort. Strictly prior inspection joins alone do not make this a prospective prediction dataset.

Implementation: [build_initial_merge.py](build_initial_merge.py). Supporting details: [integration_feature_engineering_details.md](integration_feature_engineering_details.md).
