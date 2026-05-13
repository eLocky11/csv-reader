# csv-lens 🔍

A lightweight CLI tool for exploring CSV files — search columns or rows by keyword and inspect their values at a glance. Built with HWInfo sensor logs in mind, but works with any well-formed CSV.

---

## Motivation

HWInfo exports detailed hardware sensor logs as CSV files with dozens (sometimes hundreds) of columns. Finding the one column you care about — say, GPU core temperature or CPU package power — by hand is tedious. `csv-lens` lets you search, filter, and display exactly what you need without opening Excel or writing a one-off script every time.

---

## Features (v1 — MVP)

- Load any CSV file from the command line
- Auto-detect delimiter (`,` `;` `\t`)
- Search columns by keyword (case-insensitive substring match)
- Print matched column(s) as a clean table in the terminal
- Show basic column stats: min, max, mean (for numeric columns)
- Search rows by keyword across all fields
- Configurable number of rows to display (`--head`, `--tail`, or `--all`)

---

## Planned Features

### v1.x — Quality of Life
- [ ] Multiple keyword search (`--col temp gpu` matches all columns containing both words)
- [ ] Export filtered result to a new CSV file
- [ ] Regex search mode
- [ ] `--list` flag to print all column names without loading data
- [ ] Interactive column picker (arrow keys, multi-select)

### v2 — Data Exploration
- [ ] Side-by-side column comparison
- [ ] Time-series summary (useful for HWInfo: detect spikes, averages over time)
- [ ] Column correlation hints
- [ ] Profile mode: full statistical summary of the whole file

### v3 — Visualization
- [ ] ASCII/Unicode sparklines in the terminal (via `plotext` or `blessed`)
- [ ] Optional GUI mode with `tkinter` or `textual` TUI framework
- [ ] Live file watching mode (tail -f style) for ongoing HWInfo sessions

---

## Usage (v1)

```bash
# Search columns by keyword
python main.py data/hwinfo_log.csv --col "gpu temp"

# Search rows containing a keyword
python main.py data/hwinfo_log.csv --row "critical"

# Limit output rows
python main.py data/hwinfo_log.csv --col "cpu power" --head 20

# Show column stats only
python main.py data/hwinfo_log.csv --col "fan" --stats
```

---

## Project Structure

```
csv-lens/
├── main.py           # Entry point, CLI argument parsing
├── loader.py         # CSV loading and delimiter detection
├── search.py         # Column/row search logic
├── display.py        # Terminal table rendering
├── stats.py          # Basic numeric statistics
├── requirements.txt
└── README.md
```

---

## Requirements

See `requirements.txt`. Install into your venv:

```bash
pip install -r requirements.txt
```

---

## Why this project?

This is a personal learning project focused on:
- File I/O and CSV parsing in Python
- Working with `pandas` for data manipulation
- Building CLI interfaces with `argparse`
- Clean terminal output with `rich`
- Structuring a small Python project properly

Small enough to build in an afternoon, open enough to keep growing.