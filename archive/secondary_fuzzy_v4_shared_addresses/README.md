# Archived 25-meter shared-address build

This preserves the executed `secondary_fuzzy_v4_shared_addresses` policy before
priority 4 introduced 25/50/100-meter comparisons. It contains 671 restaurants:
252 original exact links and 419 fuzzy links. All selected inspection coordinates
were within 25 meters of the matched Google place.

The notebook, CSV, and diagnostics are historical snapshots. Use the project-root
`secondary_clean.ipynb` and `secondary_data.csv` for the active workflow. Rerunning
this archived notebook from the project root would overwrite current secondary
outputs with the previous policy.
