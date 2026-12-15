# KJO Labs · CSV Check

[Open the live app](https://jayceowenk.github.io/#demo) · [Command-line edition](https://github.com/jayceowenk/automation-toolkit) · [Profile](https://github.com/jayceowenk)

Inspect a comma-separated file before import. Open a local UTF-8 CSV up to 2 MiB or paste text with a header. Processing happens in the browser. The JSON download contains counts and up to ten record numbers with their field counts, without cell contents.

## Run locally

Open `index.html` in a modern browser. No package install, build step or server is required.

## Verify a change

1. Restore the sample. Expect three columns, three data records, one blank and one uneven record.
2. Add a location to the Monitor record. Check again. The blank quantity remains.
3. Fill in the quantity. Check again and download the JSON. Both issue counts should be zero.
4. Change the input. The previous download should be disabled. An unclosed quote should show an error.
5. Open a small CSV with a quoted comma. Check that it counts as one field.

The embedded parser mirrors [csv-check.cjs](https://github.com/jayceowenk/automation-toolkit/blob/main/csv-check.cjs) so the page can work offline. Compare reports from both editions after parser changes. Blank lines count as records. This tool checks shape and missing values, not data types.
