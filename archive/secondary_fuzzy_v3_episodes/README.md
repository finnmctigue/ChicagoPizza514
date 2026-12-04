# Archived episode-policy build

This preserves the executed `secondary_fuzzy_v3_episodes` build before priority 3
relaxed Google-place address uniqueness. It contains 499 restaurants: 252 exact
baseline links and 247 fuzzy links. The notebook, CSV, and diagnostics are
snapshots for comparison with the current shared-address policy.

Use the project-root `secondary_clean.ipynb` and `secondary_data.csv` for the
active workflow. Rerunning the archived notebook from the project root would
overwrite secondary outputs with the old policy; inspect it as a snapshot.
