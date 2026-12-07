# VA Graphics site (vag.vipulanand.in)

Static site served by GitHub Pages from the `vipul` branch (root).

## Layout

- `index.html` – studio home page (has a Daily Dispatch section and a nav link)
- `dispatch/index.html` – Daily Dispatch archive, months with latest first
- `dispatch/YYYY-MM/index.html` – month page listing every dispatch of that month, latest first
- `dispatch/YYYY-MM/YYYY-MM-DD.html` – one daily dispatch (single self-contained HTML file, images embedded)
- `dispatch/YYYY-MM/weekly-roundup-YYYY-MM-DD.html` – weekly round-up, dated by its last day
- `dispatch/2026-11/2026-11-22.html` – the 15–22 Nov weekly dispatch that opened the archive

## Source and adding a new dispatch

Dispatches are made in Google Drive, folder "dispatch vag", in a sub-folder per month ("december 2026") with one file per day named `YYYY-MM-DD.html`.
To publish a new one: copy the file to `dispatch/YYYY-MM/`, add a card to the month page and to `dispatch/index.html`, and update the three "latest" cards on the home page.
Each dispatch page carries a small back bar linking to `/dispatch/` and its month page.
