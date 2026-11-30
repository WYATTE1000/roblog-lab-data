# roblog-lab-data

Data files for the ISM 6217 big-data lab: *From noisy CNC logs to AI-classified faults*
(Databricks Free Edition, medallion lakehouse, AI-assisted SQL).

| File | Source | Type | Rows |
|---|---|---|---|
| `roblog_events_2026-05.csv.gz` | SM robotic CNC cell event log, Apr 26 – May 26 2026 | Semi-structured text log | 659,832 |
| `openfda_ortho_recalls.json.gz` | openFDA device recall API, orthopedic devices, newest 1,000 (snapshot 2026-11-29) | Nested JSON with free-text recall reasons | 1,000 |

The third source, the **AI4I 2020 Predictive Maintenance Dataset**, is downloaded directly from the
UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/601

### roblog_events columns
- `ROWID`: log row ID (not always in time order)
- `CELLID`: robotic cell number (1–10)
- `MACHID`: machine (MIKRON_5, MIKRON_6, MIKRON_8, MIKRON_9, ROBODRILL_7)
- `DATETIME`: event timestamp
- `EVENT`: free-text event message (e.g. `CNC ERROR => ...`, `PLC STEP => ...`, `IDLE.`)

Download the `.gz` files as-is; Databricks reads compressed CSV and JSON directly.
