# Progress toward text mining and predictive modeling

As of December 1, 2026. Current scope: all Chicago restaurants, despite the project name.

## Work already completed

- **Source integration:** Google place metadata and reviews have been linked to Chicago food inspections using normalized names/addresses, unique business matches, and coordinate agreement within 25 meters. Yelp coverage was checked but supplied no eligible Chicago restaurants.
- **Cleaning and quality controls:** The pipeline deduplicates reviews, flags conflicting identities and invalid dates/ratings, preserves missing values, and records matching and exclusion decisions. Monthly records use the latest eligible inspection strictly before the review month.
- **Analysis datasets:** `data/final data/cleaned_restaurants.csv` contains **252 restaurants**; `reviews.csv` contains **125,254 reviews**, including **68,144 with text**. The linked histories contain **5,343 inspection events**. The narrower temporal dataset contains **13,271 restaurant-months**, **103,049 reviews**, and **249 restaurants**.
- **Existing features:** Restaurant summaries include review counts, mean/median ratings, and inspection outcome counts/shares. Monthly summaries include rating measures, text counts, low-rating share, and prior inspection information. These are descriptive features; historical predictors require appropriate time cutoffs.
- **Descriptive analysis and documentation:** Preparation scripts, a data dictionary, and descriptive analysis code/notebook provide missingness checks, summaries, tables, and plots. Methods already reference the local `datamining` and `ISA591` course material.
- **Recorded verification:** The saved merge verification reports `passed`, including reconciliation of accepted links, inspection events, monthly aggregates, and prior-inspection timing. The final export audit records key and coverage checks. These are existing audit results, not a new full pipeline run.

Evidence: [README](README.md), [merge verification](data/reports/initial_merge_verification.json), [export audit](data/reports/final_data_build_audit.json), and [data description](<data/final data/dataset_description.txt>).

## Remaining work and proposed sequence

No completed predictive modeling or comparative text-mining evaluation was found in the reviewed project files. Predictive validity and reliability have not yet been established.

1. **Define the prediction task:** Specify the outcome, observation unit, prediction date/horizon, and intended use before constructing labels or selecting evaluation metrics.
2. **Compare text methods:** Test binary/count bag-of-words, TF-IDF, VADER sentiment, topic features, and Word2Vec embeddings. Compare light cleaning with course-based tokenization/stopword removal; preserve negation and retain original text for sentiment scoring. Evaluate structured-only, text-only, and combined features on consistent eligible samples.
3. **Grid-search models:** Include **XGBoost, Random Forest, and MLP/neural network**, plus a simple baseline. Tune model and text-processing settings within training folds; fit vocabularies, embeddings, topic models, imputation, and scaling within those folds.
4. **Assess preliminary results:** Use splits appropriate to restaurant dependence and prediction timing, an untouched final test set, task-appropriate metrics, fold variability, convergence checks, and error analysis. Choose methods using validation results rather than repeated test-set comparisons.

Review coverage ends in 2021 while inspections extend into 2026. Lifetime summaries and undated Google metadata can leak future information. The current cohort also uses whole-history screening and future observation bracketing; prospective prediction requires revisiting cohort construction.

## Local code to adapt

- `bigdata/module7/demo2_isa514-m07.ipynb` and `bigdata/hw/hw4/spamsol.ipynb`: cleaning, count/binary vectors, TF-IDF, and sentiment; `bigdata/module8/`: topic modeling, Word2Vec, and classification/regression grid searches.
- `datamining/module5/ISA591_Module5_4_Bagging_and_Random_Forests.ipynb` and `datamining/module8/ISA591_Module8_1_Neurons_Summation_and_Activation.ipynb`: Random Forest and MLP examples.
- `ISA591/Class Notebooks/[16] Intro to Decision Trees (Hyperparameters).ipynb`, `[19] Intro to Decision Trees (Boosted Trees).ipynb`, and performance notebooks `[11]`–`[13]`: grid search, XGBoost, and evaluation.

These are implementation references for the next stage; their example results are not results for this project.
