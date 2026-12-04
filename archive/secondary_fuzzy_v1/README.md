# Previous secondary matching policy

This directory preserves the first secondary build (`secondary_fuzzy_v1`), before
the priority 1 change allowing disjoint historical license periods at an address.
That build contained 332 restaurants: 252 preserved exact links and 80 additional
fuzzy matches.

The executed notebook, CSV, and diagnostic outputs are historical snapshots.
Use the project-root `secondary_clean.ipynb` and `secondary_data.csv` for the
current workflow. The archived notebook expects the original project-root
execution context; running it there would overwrite the current secondary
outputs, so inspect it here rather than rerunning it as the active workflow.

The current policy retains the previous name, coordinate, ZIP/unit, stable
within-license history, and Google-place ambiguity safeguards. It replaces the
blanket multiple-license exclusion with nonoverlapping observed inspection
intervals and requires dated review support for fuzzy pairs. Observed intervals
are not proven operating or ownership dates.
