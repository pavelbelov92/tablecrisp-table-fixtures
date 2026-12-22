# Web Table & Excel Export Torture-Test Fixtures

An open-source (MIT) collection of real-world HTML, Markdown, ARIA, and CSV table fixtures designed to benchmark web-to-Excel (`.xlsx`) and CSV exporters against silent spreadsheet corruption bugs.

## What These Fixtures Test

| Fixture | Format | Failure Modes Tested |
| :--- | :---: | :--- |
| [`01-excel-scientific-notation-and-zeros.csv`](fixtures/01-excel-scientific-notation-and-zeros.csv) | CSV | 18-digit order IDs (`7.20592E+18` truncation), 15-digit IMEIs, leading-zero ZIP/SKU (`00451` → `451`), date-like ratios (`3-4` → `4-Mar`, `10/12` → `12-Oct`), negative accounting currency `($45.00)` |
| [`02-european-semicolon-locale.csv`](fixtures/02-european-semicolon-locale.csv) | CSV (`;`) | Semicolon delimiter, UTF-8 Cyrillic & German accents (UTF-8 BOM check), decimal-comma numbers (`1.234,56`, `0,923824`), leading zeros + 16-digit IDs |
| [`03-colspan-rowspan-merged-headers.html`](fixtures/03-colspan-rowspan-merged-headers.html) | HTML | Multi-row `<thead>` with `colspan` & `rowspan`, footnote citations `<sup>[1]</sup>` vs. real units `km<sup>2</sup>`, currency & percent typing |
| [`04-chatgpt-multi-table-reply.md`](fixtures/04-chatgpt-multi-table-reply.md) | Markdown | Multi-table AI chat reply with surrounding prose, leading-zero plan codes (`00101`), ratios, and multi-sheet workbook splitting |
| [`05-aria-grid-virtual-table.html`](fixtures/05-aria-grid-virtual-table.html) | ARIA HTML | Non-`<table>` `role="grid"` / `role="row"` / `role="gridcell"` layout used by Airtable, Power BI, AG Grid, and MUI DataGrid |
| [`06-formula-injection-and-xml-edge-cases.csv`](fixtures/06-formula-injection-and-xml-edge-cases.csv) | CSV | Spreadsheet formula-injection payloads (`=CMD|...`), leading `+` phone strings, NBSP/zero-width characters, multi-line quoted cells |
| [`07-ambiguous-decimals-and-phones.md`](fixtures/07-ambiguous-decimals-and-phones.md) | Markdown | Decimal commas with three digits (`0,125` must not become `125`), US thousands (`12,500` must not become `12.5`), euro prices that can be read two ways (`€1.859`), phone numbers that lose their `+` |

## Expected Clean Excel (`.xlsx`) Behavior

A correct OOXML exporter should:
1. Keep **12+ digit numeric IDs**, **leading-zero codes**, and **ambiguous ratios** as explicit Excel Text (`numFmtId="49"`, `@`) so Excel neither truncates digits past 15 nor re-parses values on edit.
2. Keep **real numbers, currencies, and percentages** as numeric cells (`t="n"`) with enough decimal places to avoid hiding source precision (e.g., `0.923824` stays `0.923824`, not `0.92`).
3. Read `0,125` as `0.125`, never as `125`. Decide per column whether the comma or the dot marks decimals. If a value such as `€1.859` can be read two ways, keep the original text instead of guessing.
4. Keep international phone numbers such as `+14155550123` as text with the plus sign.
5. Unfold `colspan` / `rowspan` headers without shifting columns.
6. Strip illegal XML 1.0 control characters and unpaired UTF-16 surrogates so Excel opens the workbook without repair warnings.

## Test Any Fixture in Your Browser

You can paste or drop any file from `fixtures/` except `05` into the free local browser converters (100% client-side, zero uploads, zero sign-up):

- HTML / Markdown / CSV to Excel (`.xlsx`): https://tablecrisp.com/html-to-excel
- Excel `7.20E+18` & leading-zero CSV fixer: https://tablecrisp.com/fix-excel-scientific-notation-csv
- Microsoft Edge Add-on (`~146 KB`, `activeTab`-only): https://microsoftedge.microsoft.com/addons/detail/ngjlhdnbfombkccgabjkelbflfghmbga

The web converters do not read `role="grid"` markup yet. To test `05-aria-grid-virtual-table.html`, open the file in a browser and use an extension that reads the rendered page.

## License

MIT — use freely in your own unit tests, CI pipelines, or spreadsheet exporter benchmarks.
