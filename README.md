# HTML tables

Work for the Tables lesson in The Odin Project, Intermediate HTML and CSS course.

The lesson assigns two MDN tutorials to code along with, then MDN's planet data table challenge. Open `index.html` for links to every table.

## What is in here

- `basics/` follows MDN's HTML table basics. A first table, the dogs table (header cells), the animals table (`colspan` and `rowspan`) and the school timetable (`colgroup`, `col` and a `caption`).
- `advanced/` follows MDN's table accessibility article. The spending record (`thead`, `tbody`, `tfoot`) and the items sold table done twice, once with `scope` and once with `id` and `headers`.
- `planets/` is the MDN challenge, built in the order of its brief.
- `builds/` is my own table. Every repo I built from scratch in The Odin Project, with real commit counts.

MDN's starter files were committed untouched before each exercise, so the commit after shows only my changes.

## Things worth remembering

- A table is for data that has rows and columns. It is not a layout tool.
- `tr` is a row, `td` a data cell, `th` a header cell. Columns are never written. They form from the cells.
- A row after a `rowspan` has one cell fewer, because the tall cell already fills that slot.
- `caption` goes straight after the opening `table` tag.
- `scope` tells a screen reader what a header is a header for: `col`, `row`, `colgroup` or `rowgroup`.
- Cells are painted over columns. A background on a `col` only shows if the cells have no background of their own.
