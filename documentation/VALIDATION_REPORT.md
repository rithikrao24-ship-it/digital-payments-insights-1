# Validation report

- All five uploaded CSVs were loaded and checked.
- Each dataset contains records for 2018–2022 and 36 distinct state labels.
- No null cells were found in the inspected source columns after preparation.
- Unnamed exported index columns were removed.
- JavaScript syntax check of the interactive dashboard script: PASS (`node --check`).
- Dashboard file includes 13 user controls and a reset action.
- No Tableau Desktop execution test was possible in this environment; the HTML dashboard is the tested browser deliverable, not a Tableau workbook.

## Known limitations
- Map coordinates are approximate state centroids; district pins reuse parent-state centroids.
- The dashboard is based on static CSV extracts, not live payment events.
- Cross-fact filters are intentionally not forced where the underlying fact table has no such dimension.
- Review source licensing/redistribution permissions before publishing data publicly.
