# Auckland Property Scout — public research release

Release: **20261201**  
Database build: **2026-12-01T02:49:50.894482+00:00**  
Code revision: **f802c07f51d4a8217d34df98db2fd8da12ab0107**

This bundle is a compact, reproducible snapshot of the Auckland Property Scout
research database. It contains derived listing facts, delisted history, model
predictions, dated price/change history, text features, topic/term associations and
aggregate metrics.

## Files

- `auckland_property.sqlite.gz` — full compact SQLite database (canonical release)
- `*.csv.gz` — table extracts for quick analysis
- `schema.sql` — database schema
- `manifest.json` — checksums, counts and provenance
- `auckland_property_release.zip` — all of the above in one download
- `LICENSE.md` — data/code licensing and source attribution

## Verify

```bash
python -m release.verify --release .
```

## Reproduce

```bash
python -m pip install pandas numpy scikit-learn statsmodels
gunzip -c auckland_property.sqlite.gz > auckland_property.sqlite
python3 -m release.verify --release .
```

The release deliberately omits raw Trade Me descriptions, photos, agent contact
details and member IDs. Those remain in the private working cache; publishing them
would redistribute third-party page content. Derived text features and topics are
included so the value-language analysis can be inspected and rerun from the
released tables.

## Counts

```json
{
  "listings": 2773,
  "listing_snapshots": 68726,
  "listing_events": 8678,
  "listing_price_history": 3362,
  "listing_price_dynamics": 2773,
  "property_sales": 3875,
  "listing_signals": 2773,
  "listing_sale_outcomes": 22,
  "sale_feedback_calibration": 19,
  "model_predictions": 6062,
  "text_features": 2642,
  "text_term_associations": 104,
  "sales": 731
}
```
