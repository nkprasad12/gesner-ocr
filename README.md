# Gesner (1749) OCR Corpus Snapshot

Diplomatic digital edition of Johann Matthias Gesner, *Novus Linguae et Eruditionis Romanae Thesaurus* (Leipzig, 1749), generated via dual-transcription OCR with automated discrepancy triage and human review.

## Progress Summary

- **Total dictionary columns**: 4,962
- **Processed (`columns/`)**: 2,972 (1,854 human-reviewed + 1,118 awaiting review)
- **Missing scans**: 26
- **Remaining**: 1,964
- **Exported at**: 2026-12-02T18:07:02Z

## Directory Layout

- `columns/<col>.txt` — Plain-text lines per printed column with minimal inline XML markup.
- `qa/` — Human review decision logs (`damage_gaps.jsonl`, `review_flags.jsonl`, `agreed_errors.jsonl`, `s_f_decisions.jsonl`, `ligature_decisions.jsonl`).
- `low_confidence.jsonl` — Lines flagged as low-confidence or unreadable during review (`status="low_confidence"`).
- `status.json` — Overall counts and per-column review status (`human_reviewed`, `ocr_unreviewed`, `missing_scan`, `remaining`).

## Inline XML Tag Schema

- `<hw>...</hw>` — Primary dictionary entry headword.
- `<hw type="alt">...</hw>` — Alternate or variant headword form.
- `<i>...</i>` — Italicized text span.
- `<gr>...</gr>` — Polytonic Greek span.
- `<sic corr="...">printed</sic>` — Unambiguous 1749 typographical error paired with its normalized correction.
- `<gap reason="damage"/>` — Physical page or ink damage obscuring text in the digitized scan.

## License

This snapshot and its transcribed text annotations are shared under the [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) license.
