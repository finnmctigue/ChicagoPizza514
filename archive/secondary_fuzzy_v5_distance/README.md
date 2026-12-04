# Archived distance-policy build

This preserves the executed `secondary_fuzzy_v5_distance` policy before priority 5
allowed missing address fields with stronger corroboration. The selected
100-meter build contains 790 restaurants: 252 original exact links and 538 fuzzy
links. Its comparison yielded 671 restaurants at 25 meters and 770 at 50 meters.

The notebook, CSV, and diagnostics are historical snapshots. Use the project-root
`secondary_clean.ipynb` and `secondary_data.csv` for the active workflow. Rerunning
this archived notebook from the project root would overwrite current secondary
outputs with the previous policy.
