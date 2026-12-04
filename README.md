# ChicagoPizza514

Historical Chicago restaurant reviews and food inspections. The current scope is
all Chicago restaurants, following [merge_plan.md](merge_plan.md).

## Initial exact merge

Run from this directory with Python 3.13, `pyarrow`, `pandas`, and timezone data:

```powershell
python -u build_initial_merge.py
python -m pytest -q -p no:cacheprovider test_initial_merge.py
python verify_initial_merge.py
```

The primary merged dataset is
`data/processed/initial_exact/restaurant_month.parquet`, with an identical
spreadsheet-friendly `restaurant_month.csv`. Each row is one accepted Google
restaurant/business episode/calendar month with observed reviews, linked to the
latest unambiguous inspection strictly before that month. Dates use
`America/Chicago`.

Check that `data/reports/initial_merge_audit.json` has `status: complete` before
using outputs. `--match-only` prepares scope and crosswalk tables without scanning
reviews; it does not produce a completed monthly dataset. Reruns replace this
pipeline's derived files. Raw sources are never modified. Large derived outputs
and temporary files are ignored by Git.

### Exact acceptance policy

Only links passing **all** these checks are accepted:

- Exact normalized Google name and every inspection DBA name; every nonblank AKA
  must agree too. Normalization handles case, accents, punctuation, apostrophes,
  and `&`/`AND`, but does not remove company suffixes or use fuzzy similarity.
- Exact explicitly parsed street, house number/suffix, unit, Chicago/IL locality,
  and five-digit ZIP. Ranges and unresolved building/unit layouts are pending.
- One inspection license and one Google place at the address, including
  nonrestaurant competitors. Overlapping house-number ranges block acceptance.
- The entire license history has the same identity/location and restaurant
  facility type. No terminal status may precede a later scored inspection.
- All coordinates are populated, pass the broad Chicago sanity screen, and lie
  within **25 meters** between Google and every inspection. This corroborates an
  exact match; it never generates a spatial-only match.

Accepted links are verifiable against the supplied source records. These checks
do **not** independently prove ownership, opening/closing dates, or error-free
source data. `business_valid_from` and `business_valid_to` remain empty. The
observed scored-inspection span is separately recorded and is not represented as
a proven operating interval. The 25-meter cutoff is a conservative policy, not a
calibrated probability of a correct link.

### Review and month eligibility

Google reviews are streamed after selecting Chicago restaurant IDs. Full-record
SHA-256 deduplication spans the complete selected stream, including writer batch
boundaries. Conflicting `(user_id, gmap_id, time)` variants are all retained and
flagged; none enter the primary monthly analysis. Missing-user and invalid-rating
records remain in the scoped review table but are ineligible for the primary
dataset. Ratings without text remain eligible for rating aggregates.

Dates are preserved as raw values, UTC timestamps, and Chicago local dates.
Unparseable dates, pre-2010 dates outside inspection coverage, and dates after the
fixed November 22, 2026 audit date are excluded from monthly analysis, not guessed
or rewritten. Missing values are not filled with zeros.

A primary month must be wholly bracketed by scored inspection observations:
its first day must follow the first scored observation, and the first day of the
next month must be no later than the last scored observation. The selected prior
event must be unique on its date, be Pass / Pass w/ Conditions / Fail, and be no
more than **365 days** old. The one-year cap is an explicit initial policy to
avoid carrying old outcomes forward indefinitely; it is not a validated shelf
life for inspection evidence. A recent No Entry event or same-day tie excludes
the month; the pipeline does not skip backward to find a convenient Pass.

The review flag `eligible_for_monthly_candidate` precedes these month-level
checks. Use `monthly_eligibility_audit.csv` for final inclusion/exclusion. Only
months with observed eligible reviews are emitted; absence of a row does not
prove zero review activity. `text_count` counts eligible ratings with text;
`low_rating_share` is the share rated 1 or 2.

Whole-history screening and bracketing use later observations to select a
conservative **retrospective** cohort. Although the joined inspection always
precedes the month, this dataset is not a ready-made prospective prediction
training cohort. Its selection favors stable identities and sufficient coverage.
Undated Google snapshot ratings and operating status are kept in the place table,
not included as monthly predictors.

### Outputs

All large tables are under `data/processed/initial_exact/`:

| File | Grain and purpose |
| --- | --- |
| `restaurant_month.parquet` / `.csv` | Primary merged table: accepted restaurant episode, source, and month |
| `chicago_restaurants.parquet` | One core Chicago Google place, including unmatched places |
| `chicago_restaurant_reviews.parquet` | One deduplicated core review, with IDs and eligibility/conflict flags |
| `chicago_restaurant_inspections.parquet` | One core inspection event, including unmatched events |
| `restaurant_inspection_crosswalk.csv` | One place/license candidate with evidence, source Inspection IDs, decision, and reasons; unmatched places have an empty-license row |
| `place_scope_audit.parquet` | Every deduplicated Google place with geographic/category scope |
| `inspection_scope_audit.parquet` | Every inspection event with its scope decision |
| `monthly_eligibility_audit.csv` | Candidate review months with their first exclusion reason |
| `filter_audit.json` | Source hashes, filter reconciliation, coverage, parameters, and persisted-output checks |

The compact audit and accepted business-link evidence are also available in
`data/reports/initial_merge_audit.json` and
`data/reports/initial_merge_accepted_links.csv`. Exclusion-reason diagnostic flags
can overlap; ordered filter counts are separately labeled and reconcile.

The Yelp business file is rechecked, including a broad coordinate screen. Its
current Chicago restaurant cohort is empty, so dependent Yelp review/tip/check-in/
user files are not scanned or merged. New eligible Yelp coverage causes the build
to stop for a scope update rather than silently ignoring it.

Open `pizza.ipynb` to inspect the completed monthly table, audit counts, and small
source-table previews without loading the raw statewide review file.

## Final restaurant and review files

`data/final data/` contains two linked CSV datasets:

- `cleaned_restaurants.csv`: one row for each of the 252 accepted restaurants,
  combining Google metadata with inspection-history and review summaries.
- `reviews.csv`: 125,254 deduplicated reviews belonging to those restaurants.
  Join on `restaurant_id`. All 252 restaurants have reviews. The flag
  `included_in_primary_month` identifies the narrower 103,049-review temporal
  subset covering 249 restaurants. The 44 pre-2010 reviews remain available for
  date-independent ratings and are explicitly excluded from temporal analysis.

`dataset_description.txt` documents sources, collection/provenance limits,
preparation, every final attribute, date ranges, benefits, and limitations.
Open `descriptive_analysis.ipynb` and run all cells to see the analysis, tables,
and three charts inline. It uses descriptive methods from the local `datamining`
and `ISA591` course notebooks, with exact notebook/cell references, and saves
tables, figures, and a narrative report in `data/final data/analysis_outputs/`.
The original `descriptive_analysis.py` remains available for command-line runs.

```powershell
python prepare_final_data.py
python "data/final data/descriptive_analysis.py"
```

The export uses the verified processed tables and validates keys, counts, and
monthly review membership. Read IDs/ZIPs as strings; the analysis script provides
an example. The final CSVs and generated analysis outputs stay local and are
ignored by Git. Their preparation audit is `data/reports/final_data_build_audit.json`.

## Main process file guide

The main workflow uses these files in roughly execution order. Large raw and
derived data files are local inputs/outputs and may not be tracked by Git.

| Stage | Files | Role |
| --- | --- | --- |
| Source data | `meta-Illinois.json`, `review-Illinois.json`, `Food_Inspections_20261103.csv` | Original Google metadata, Google reviews, and Chicago inspections. |
| Yelp coverage check | `yelp_academic_dataset_business.json` | Determines whether Yelp contributes eligible Chicago restaurants; currently none. Dependent Yelp files are not integrated. |
| Initial profiling | `analyze_merge_inputs.py`, `profile_current_datasets.py` | Inspect source structure, counts, coverage, and data quality. The earlier pizza-specific profile is not the accepted all-restaurant cohort. |
| Integration | `build_initial_merge.py` | Applies scope filters, matches businesses, deduplicates reviews, and builds monthly data. |
| Integration testing | `test_initial_merge.py` | Tests matching, eligibility, and processing rules. |
| Independent verification | `verify_initial_merge.py` | Reconciles business links, source inspections, and monthly aggregates. |
| Integrated-data exploration | `pizza.ipynb` | Previews processed datasets and matching evidence. |
| Final dataset preparation | `prepare_final_data.py` | Produces the two final CSVs, data dictionary, and build audit. |
| Descriptive analysis | `data/final data/descriptive_analysis.ipynb`, `data/final data/descriptive_analysis.py` | Summaries, missingness checks, tables, and charts. |

### Principal processed datasets

Under `data/processed/initial_exact/`:

- `chicago_restaurants.parquet`
- `chicago_restaurant_reviews.parquet`
- `chicago_restaurant_inspections.parquet`
- `restaurant_inspection_crosswalk.csv`
- `restaurant_month.parquet` and `restaurant_month.csv`
- `monthly_eligibility_audit.csv`
- `place_scope_audit.parquet` and `inspection_scope_audit.parquet`
- `filter_audit.json`

See the Outputs table above for each file's grain and purpose.

### Final analytical inputs

- `data/final data/cleaned_restaurants.csv`
- `data/final data/reviews.csv`

### Main validation records

- `data/reports/initial_merge_audit.json`
- `data/reports/initial_merge_accepted_links.csv`
- `data/reports/initial_merge_verification.json`
- `data/reports/final_data_build_audit.json`

### Documentation and plans

- [README.md](README.md): workflow and reproduction instructions.
- [merge_plan.md](merge_plan.md): integration design.
- [instructions.txt](instructions.txt): original matching guidance.
- [dataset_description.txt](<data/final data/dataset_description.txt>): provenance, preparation, and attribute dictionary.
- [modeling_progress.md](modeling_progress.md): brief progress summary.
- [integration_feature_engineering_details.md](integration_feature_engineering_details.md): detailed integration and feature documentation, plus the proposed NLTK VADER workflow.

Text-mining and model-training scripts have not yet been implemented.
`engineer_text_features.py` is a proposed script described in the detailed
document, not an existing pipeline file.

### Archived early reports

Historical profiling output and the outdated report generator are preserved in
[archive/early_reports](archive/early_reports/README.md). These files are outside
the main workflow; their project-status narrative predates the completed merge.
The current source profile and required build/verification audits remain in
`data/reports/`.

## Secondary fuzzy-matched dataset

Run all cells in [secondary_clean.ipynb](secondary_clean.ipynb) to generate
`secondary_data.csv` in the project root. This is a separate restaurant-level
dataset that preserves the original exact links and adds unambiguous fuzzy
matches from the same scoped Google restaurant population. Original cleaned
files and monthly outputs are not overwritten.

The missing-address December 2, 2026 build contains **805 restaurants**: the original
252 exact matches plus **553 additional fuzzy matches**, including **43** with
different normalized street addresses. Its 85 columns summarize **307,885
reviews**, including **289,335** within the selected observed episode periods,
after excluding four conflicting review records. Compared with the previous
790-restaurant distance-policy build, the missing-address policy added **15** restaurants
and removed **none**; all previously selected inspection records are unchanged.
All 15 additions have a Google unit missing from the inspection records and meet
the stronger missing-field evidence requirements. No scoped Google addresses
were recovered by the missing-ZIP parser in this snapshot. Accepted restaurants
total **686 at 25 meters**, **785 at 50 meters**, and **805 at 100 meters**.
The selected export contains 99 matches in the 25–50-meter band and 20 in the
50–100-meter band, all passing the stronger extended-distance evidence checks.
None of the accepted episodes triggered the maximum-minus-median coordinate
diagnostic flag. Shared Google addresses occur for **194 accepted restaurants**;
unresolved Google competitors blocked **778 candidate pairs** at the expanded
search radius (not necessarily distinct restaurants).
Across the raw source, **2,203 licenses** were split into multiple episodes;
**114 accepted restaurants** use episodes from those split licenses. The 805
accepted episodes cover **798 distinct licenses**, demonstrating why license
alone is no longer a unique key. All notebook code
cells executed successfully, and the primary cohort's counts and aggregate
values reconciled with the original restaurant export.

The secondary policy allows Google and inspection street strings to differ.
It requires a minimum fuzzy name score of 90/100 across every DBA and nonblank
AKA in the selected business episode, consistent known ZIP/unit values, and
stable episode location. Under `secondary_fuzzy_v6_missing_address`, changing license
histories are split chronologically on name-family, location/facility changes,
or observations following a terminal status. Same-date identity conflicts are
isolated and excluded. Returning identities are not merged across intervening
businesses, and missing AKA values alone do not cause splits.

Priority 3 replaces blanket Google-place address uniqueness with competitor
checks. Multiple Google listings at the same street can be accepted when their
business names or explicit unit identifiers distinguish them. Every other Google
listing at the address is checked, including nonrestaurants and listings that
fail other eligibility rules. Similar or fully contained names, missing names,
or conflicting metadata remain blocking unless reliable explicit unit evidence
distinguishes the listing; conflicting metadata always blocks. Different unit
identifiers must be the same kind (unit versus unit or floor versus floor), and
missing units do not establish a distinction. No competitor is dismissed solely
because its coordinates or dated reviews are missing.

Priority 1's period safeguards now compare episodes: other episodes at the
inspection address must have nonoverlapping observed inspection intervals.
Shared endpoint dates count as overlap; invalid competing license IDs remain
blocking. Each fuzzy candidate also requires at least one eligible dated review
in its selected episode period.
Multiple eligible candidates are excluded rather than resolved by
choosing the highest score. The notebook documents the scoring algorithm and
all retained safeguards.

The inspection-episode overlap rule remains unchanged. Consequently, this Google
address change does not automatically admit simultaneous food-court operators
whose inspection periods overlap at the same inspection street.

Priority 4 compares **25, 50, and 100 meters** and exports the 100-meter scenario
with stronger corroboration for any match whose maximum event distance exceeds
25 meters: minimum name similarity **95/100**, matching house number/suffix, and
street similarity **90/100**. Known ZIP/unit consistency and the other safeguards
still apply.
Every inspection in the selected episode must be within the scenario limit;
no distant records are discarded to rescue a match. The archived priority 4 run
reproduced its previous 25-meter cohort; the current run compares all three
distances under the revised missing-address policy. Each scenario resolves ambiguity separately,
so widening the radius can also remove previously unambiguous matches.

The selected 100-meter policy is exploratory, not a statistically validated
optimal radius. Distance bands and all newly accepted links need review. A
`coordinate_outlier_flag` identifies episodes whose maximum event distance
exceeds their median by more than 25 meters; this is a diagnostic policy, not a
calibrated statistical outlier test.

Priority 5 permits missing ZIP/unit information only with stronger supporting
evidence: **95/100 name similarity**, **95/100 street similarity**, the same house
number/suffix, and **all inspections within 25 meters**. Known conflicting values
still block acceptance, and malformed supplied values are not treated as missing.
Both sources omitting a unit retains the prior unreported-unit convention rather
than asserting verified equality. Missing units never distinguish same-name
competing listings.

A Google address with an explicit Chicago/IL locality but no ZIP may be recovered
if its street parses unambiguously. Unknown building prefixes, ranges, malformed
ZIPs, and unclear unit layouts are not guessed. Original values remain available,
and missing ZIPs/units are not filled from the other source. Within a license
episode, blank optional fields no longer cause artificial splits, but accumulated
known values must stay consistent: a missing record cannot bridge two different
known units or ZIPs. This may change episode boundaries and aggregate coverage.

`secondary_data.csv` contains one row per accepted Google restaurant and selected
license episode, matching evidence, episode-only inspection summaries, and
summaries of eligible deduplicated reviews. `license_episode_id` is the unique
inspection-side key; different accepted episodes can share a license number.
Multiple eligible episodes for one Google place remain ambiguous and excluded.
`match_method` distinguishes `preserved_exact` from `accepted_fuzzy`, and new
fuzzy links have `manual_review_required=True`. Their scores are policy-based
similarities, not calibrated confidence probabilities. Review text remains in
the scoped review Parquet file: join its `source_place_id` to the CSV's `gmap_id`.
Original monthly eligibility flags do not apply to the new fuzzy cohort.

The CSV records `license_episode_id`, `episode_number`, `license_episode_count`,
`episode_boundary_reason`, `observed_period_start`, `observed_period_end`, and
competitor counts/evidence in `competing_episode_periods_json`. `period_review_count`,
`period_reviews_with_text`, `period_mean_rating`, and the first/last period review
dates summarize reviews within the selected observed episode interval. Lifetime
review summaries remain for comparison and must not be mistaken for reviews
attributable to that license period. Observed inspection intervals are not proven
operating or ownership intervals. Google-address evidence is recorded separately
in `google_places_at_address`, `shared_google_address`,
`google_competitor_blocking_count`, and `google_competitor_evidence_json`.
Distance fields include `match_distance_min_m`, `match_distance_median_m`,
`match_distance_max_m`, `match_distance_band`, `extended_distance_match`,
`house_number_equal`, counts of inspection coordinates beyond 25/50 meters,
and `coordinate_outlier_flag`.
Missing-address evidence is recorded in `zip_match_status`, `unit_match_status`,
`missing_address_evidence_used`, `google_address_recovered`,
`original_google_zip`, `original_google_unit`, `inspection_zips_json`, and
`inspection_units_json`.
The previous secondary datasets, diagnostics, and executed notebooks are preserved
in `archive/secondary_fuzzy_v1/`, `archive/secondary_fuzzy_v2_periods/`, and
`archive/secondary_fuzzy_v3_episodes/`, and
`archive/secondary_fuzzy_v4_shared_addresses/`, and
`archive/secondary_fuzzy_v5_distance/`. The 252 exact baseline links retain their
previously verified complete histories.

Diagnostic outputs under `data/reports/secondary_clean/` are:

- `candidate_matches.csv`: nearby candidate pairs, scores, and decisions.
- `address_evidence.csv`: missing, agreeing, invalid, and conflicting address-field evidence per candidate.
- `recovered_google_addresses.csv`: original and recovered fields for scoped addresses lacking a ZIP.
- `distance_comparison.csv`: accepted counts and ambiguity at 25, 50, and 100 meters.
- `distance_scenario_candidates.csv`: candidate decisions for all three scenarios.
- `extended_distance_inspections.csv`: every inspection distance for accepted matches beyond 25 meters.
- `google_address_competitors.csv`: shared-address Google listings and their distinction/ambiguity evidence for each candidate episode.
- `license_eligibility.csv`: episode counts and eligible-episode counts per license.
- `episode_eligibility.csv`: each episode's boundaries, eligibility, and exclusions.
- `inspection_episode_assignments.csv`: every raw inspection and its assigned episode.
- `place_decisions.csv`: coverage and final decisions for scoped Google places.
- `build_audit.json`: thresholds, counts, source/output hashes, and validation status.

The notebook requires pandas, NumPy, PyArrow, SciPy, and the existing
`build_initial_merge.py` normalization helpers. Matching uses Python's standard
library `difflib`; no additional fuzzy-matching package is needed. This remains
a retrospective dataset: lifetime aggregates and full-history selection must be
reworked before prospective prediction. Newly accepted fuzzy links have not been
manually validated.
