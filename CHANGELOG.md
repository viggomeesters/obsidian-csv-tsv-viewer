# Changelog

## [0.2.3] - 2026-12-22

- Security: update the bundled CSV parser (papaparse) to 5.7.2. Older versions took quadratic time on a quoted, single-column CSV ([GHSA-2m3w-6mh6-8j3w](https://github.com/advisories/GHSA-2m3w-6mh6-8j3w)), so opening such a file could freeze Obsidian. No change in how files are shown.

## [0.2.2] - 2026-12-15

- Quoted fields and delimiters in the source view take their colours from the theme (Obsidian's `--code-*` variables) instead of fixed colours, so they follow the theme and light/dark. Delimiters use the theme's punctuation colour, still bold.

## 0.2.1 - 2026-11-16

- Maintenance verification for Obsidian 1.15.1 on macOS desktop.
- Add reproducible official Obsidian lint checks; no runtime code change.

## 0.2.0 - 2026-11-10

- Add optional first-row column headers.
- Add an option to ignore hash comments in the table and delimiter detection. Source retains the original text.

## 0.1.1 - 2026-10-25

- Detect pipe-delimited CSV using consistent row widths while preserving hash-prefixed data.
- Cross-platform production build.
- Current Community installation documentation.


All notable changes to CSV TSV Viewer are documented here.

## 0.1.0 - 2026-06-07

- Initial public release.
- Add read-only `.csv` and `.tsv` file view.
- Add table view with sticky header, row numbers, search/filter, and row/column/delimiter summary.
- Add source view with line numbers and lightweight delimiter highlighting.
- Add comma/semicolon detection for CSV and tab delimiter for TSV.
- Add parse warnings for parser errors, uneven rows, byte order marks, and large-file render caps.
