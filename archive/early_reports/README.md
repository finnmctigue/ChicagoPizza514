# Archived early reports

Archived December 1, 2026. These files preserve earlier profiling and reporting
work; they are not part of the active merge, export, or descriptive-analysis
workflow. The report's project-status narrative predates the completed merge.

| File | Original location | Purpose |
| --- | --- | --- |
| `build_dataset_report.py` | Project root | Early report generator. |
| `merge_input_profile.json` | Project root | Preliminary pizza-specific matching profile. |
| `dataset_analysis.html` | `data/reports/` | Generated early dataset report. |
| `dataset_overview.png` | `data/reports/` | Generated overview figure. |
| `supplemental_inspection_profile.json` | `data/reports/` | Supplemental inspection diagnostics. |

The archived files are preserved unchanged. The Python generator resolves its
inputs relative to its own location, so it is not runnable directly from this
archive. To reproduce the historical report, restore a copy of the generator to
the project root; it reads `data/reports/current_dataset_profile.json` and the
raw inspection CSV, and writes its outputs under `data/reports/`. Its narrative
would still describe the earlier project state.

`analyze_merge_inputs.py` remains in the project root because the current source
profiler imports its helpers. Running its historical profiling entry point would
recreate `merge_input_profile.json` in the project root. The current profiler,
`current_dataset_profile.json`, raw sources, and merge/export verification records
remain in their original locations.
