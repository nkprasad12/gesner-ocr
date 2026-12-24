# Gesner (1749) OCR Corpus Snapshot

Diplomatic digital edition of Johann Matthias Gesner, *Novus Linguae et Eruditionis Romanae Thesaurus* (Leipzig, 1749), generated via dual-transcription OCR with automated discrepancy triage and human review.

## Progress Summary

- **Total dictionary columns**: 4,962
- **Processed (`columns/`)**: 4,962 (4,962 through the review process + 0 awaiting it)
- **Missing scans**: 0
- **Remaining**: 0
- **Exported at**: 2026-12-24T07:40:30Z

## What was checked

This text has not been proofread in full.

- Each column was transcribed twice, independently, by machine. The two versions were compared line by line.
- About 87% of lines matched. Most of the rest were settled automatically: small differences by rule, larger ones by a third machine reading of the scan.
- A person looked at the lines that were still in doubt, and at a random sample of the others. That covers one or more lines in 2,649 of the 4,962 columns; in the other columns no line was checked by a person.
- In the random sample, 1 of 509 lines where the two versions matched was wrong. Where they differed in wording, numbers or Greek and the difference was settled automatically, 14 of 163 were wrong.

## Directory Layout

- `columns/<col>.txt` — Plain-text lines per printed column with minimal inline XML markup.
- `qa/` — Human review decision logs (`damage_gaps.jsonl`, `review_flags.jsonl`, `agreed_errors.jsonl`, `s_f_decisions.jsonl`, `ligature_decisions.jsonl`).
- `low_confidence.jsonl` — Lines flagged as low-confidence or unreadable during review (`status="low_confidence"`).
- `layout/` — Line indents and word gaps measured from the scans; see `layout/README.md`.
- `status.json` — Overall counts and per-column status. `human_reviewed` means the column has been through the process above, not that every line was read (`human_reviewed`, `ocr_unreviewed`, `missing_scan`, `remaining`).

## Inline XML Tag Schema

- `<hw>...</hw>` — Primary dictionary entry headword.
- `<hw type="alt">...</hw>` — Alternate or variant headword form.
- `<i>...</i>` — Italicized text span.
- `<gr>...</gr>` — Polytonic Greek span.
- `<sic corr="...">printed</sic>` — Unambiguous 1749 typographical error paired with its normalized correction.
- `<supplied source="...">...</supplied>` — Text lost or unreadable in the main scan, taken from another copy (`ONB`: Austrian National Library) or restored by the editor (`editorial`).
- `<gap reason="damage"/>` — Physical page or ink damage obscuring text in the digitized scan.

## License

This snapshot and its transcribed text annotations are shared under the [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) license.
