# CSV Check · Browser edition

**v1.0.0** · Local processing · Single-file app

[Open CSV Check](https://jayceowenk.github.io/csvcheck.github.io/#demo) · [**csvcheck.github.io**](https://github.com/jayceowenk/csvcheck.github.io) · [Examples and expected reports](https://github.com/jayceowenk/CSV-Check) · [Node.js edition](https://github.com/jayceowenk/automation-toolkit)

Inspect a delimited export before importing it. The app identifies short and long records, counts blank fields, and shows where to look in the source. Run it offline by downloading [index.html](index.html) and opening it in a modern browser. There is no build or package installation.

## Inspect a file

1. Choose the delimiter. Comma, tab, semicolon and pipe are supported. The app does not guess the separator.
2. Use **Open file** to inspect a UTF-8 file, or paste text and press **Check data**. Ctrl+Enter or Command+Enter also runs the check.
3. Turn on **Fail on blanks** for required fields. A structural mismatch always fails. A header-only file passes with a warning.
4. Download the JSON for counts and up to ten examples per issue type. To reproduce the result, copy the command shown below the report and replace `input.csv` with your path.

The app reads up to 2 MiB in memory. The data stays in the page. No external scripts, analytics, storage or upload endpoints are used. A downloaded report contains counts and positions, without header or cell values. It does not include the strict setting. Use the same settings when comparing results.

## Browser checks

| Action | Expected result |
| --- | --- |
| Load Inventory with gaps | 3 columns, 3 rows, blank at record 3 column 2, short record 4 |
| Load Corrected inventory | Pass, zero issues |
| Select Quoted addresses | Two data records despite an embedded newline |
| Load Missing owner and toggle Fail on blanks | Pass becomes fail. The JSON counts stay the same |
| Load Extra field | Tab selected and record 3 flagged |
| Load Unclosed quote | Input error at record 2, column 2. Download disabled |
| Edit the text after any valid check | Previous results and download clear |
| Open an oversized file | Existing editor content stays intact. No stale download |

## Maintenance

The parser sits between the CSV CORE markers in [index.html](index.html). Keep it identical to the corresponding block in the toolkit. With all three repositories side by side, run `node ../CSV-Check/verify.cjs` from this folder to check source parity and the fixture suite. Test the interface separately using the table above.

CSV Check measures structure and empty fields. It does not check data types, business rules or whether values are safe to execute as spreadsheet formulas.

Developed with assistance from OpenAI Codex.
