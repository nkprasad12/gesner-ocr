# Page layout measurements

Measured from the scans by image processing. No text was read from the images here.

- `lines.jsonl.xz`: one record per line of text.
  - `c` column, `l` line in `columns/<c>.txt`, `s` line found in the scan (0 = none)
  - `in` indent from the left margin, `out` space left at the right margin
  - `g` for each space in the text: `[character position with markup removed, gap width]`; width 0 means the gap was not seen
  - `x` wide blank runs that match no space in the text: `[position, width]`
  - `q` match quality, lower is better; `y` height of the line in the scan, in pixels
  - `dmg` the line was repaired, or is within three lines of a repair; `src` measured from a second copy; `chk` do not rely on this record
- `raw_lines_v1.jsonl.xz` to `raw_lines_v4.jsonl.xz`: the blank runs found on every line, before matching to the text (very narrow ones left out). Use this to redo the matching without the scans.
- `raw_lines_second_copy.jsonl.xz`: the same for 156 columns of a second copy.
- `letter_widths.json`: average letter widths used in the matching.

Widths and indents in `lines.jsonl.xz` are in hundredths of the line spacing. An ordinary space is about 40.

Known limits: about 4% of spaces were not seen; widths are less reliable when `q` is above 0.5; the left margin is misjudged in a few columns.
